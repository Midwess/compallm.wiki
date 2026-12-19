# Defuse architecture

Elastic owns the local filesystem view. The broker owns the published namespace,
volume accounting, authorization, and publication receipts. Clients send
edits to the broker through explicit Flush or Commit.

## Local filesystem and checkpoints

A filesystem operation runs in its caller. An edit updates the visible inode,
name, or extent records and appends its replay record in one redb transaction.
Writes finish their immutable frame appends before committing references to them.
Reads pin frames while resolving their locations. A native read of an indexed
local range holds the backing block open until the copy finishes. The cache
stores packed 32 KiB frames with CRC32C and can open another block while
existing blocks have active writers.

A checkpoint syncs the referenced frames and advances the durable edit boundary.
Reopen rolls back edits beyond that boundary. An initialized client can stage
edits offline from cached bases. Fetching an unknown base is a read-only broker
request; if the base cannot be verified, the operation fails before staging.

## Submission and authorization

Flush fixes a local prefix, checkpoints it, and attaches a private broker draft.
It replays edits in order with their stable IDs, uploads signed parts, and records
confirmed progress. Observed published bases include broker-authenticated proofs.
The broker checks those proofs, authorization, and capacity during replay.

Commit flushes its selected prefix and compares its original, local, and current
published states. Independent edits can merge. Conflicts retain local edits for
inspection. Later edits remain local and any dependency on the submitted prefix
must resolve to its confirmed result. The client saves the commit attempt before
sending it and checks its receipt after an ambiguous reply. An unverifiable
outcome leaves publication unresolved.

The broker stores immutable physical-layout and logical-provenance roots in
SlateDB. Leaves reference slices of 32 KiB frames or holes. Stable frame IDs and
plaintext digests let physical repacking move ciphertext without changing file
identity or the logical comparison used for publication. Draft bases and read,
upload, and checkpoint protections keep referenced storage live through retries.

Advisory locks are local to an Elastic client or macOS mount. The broker has
no advisory lock operations. It uses its own transaction locks when applying
metadata changes and checks publication conflicts against the published view.

Inode IDs are full ULIDs. Use matching clients and broker on a fresh volume and
cache. See [Elastic durability](https://github.com/Midwess/compallm/wiki/Defuse-elastic)
for adapter behavior and configuration.

## Broker metadata writes

One writer drains a queue of 256 commands in arrival order. It combines up
to 64 adjacent metadata requests into one atomic SlateDB write, using up to
1 MiB of keys and values already in the queue. A larger request runs alone,
as does a write that needs tree reclamation markers.

The writer stops the batch at a different command type or a request that
reads or writes a key changed earlier in the batch. It checks each request's
reads and returns validation errors to that caller. The accepted requests
share a sequence number. The writer updates the record cache before replying.
The background WAL worker persists applied writes. A crash can lose an
acknowledged write before the next WAL sync.

When the queue fills, metadata writes and ordinary commits wait up to five
seconds for space. The broker returns `Busy` if that wait expires. Draft
staging can wait until the operation deadline. Cancellation ends the wait
for a slot. Once admitted, the writer finishes the command even if the
client disconnects.

## Multipart upload reservations

Storage starts a pool on the first upload in a volume. It keeps up to 128 unused
multipart uploads, shared across users of that volume. Each holds a unique
segment reservation. Flush takes the oldest valid reservation, records it on
one draft and returns the part URLs that Elastic needs. A cache miss creates
an upload on demand. Resuming a draft signs fresh URLs for its existing upload.

With static credentials, storage prepares 32 part URLs per reservation and
signs extra parts on demand. Temporary credentials require signing at use.
Part URLs have a 72-hour lifetime, subject to credential expiry. Signed reads
use a separate cache keyed by segment and exact byte range. Storage reuses
each read URL for up to five minutes of its 15-minute lifetime.

Volumes on the same endpoint share a creation budget within the broker process.
Waiting flushes take priority. The limit starts at four concurrent creations,
grows by one after 30 healthy seconds up to 16, and halves on throttling or a
latency spike above twice the moving average. Throttling pauses creation with
exponential backoff and jitter. At most two background creations run at once.

| Ready uploads in the volume | Background starts per 30 seconds |
| --- | ---: |
| 0 to 31 | 16 |
| 32 to 63 | 12 |
| 64 to 95 | 8 |
| 96 to 127 | 4 |
| 128 | 0 |

Storage spaces out starts and stops replenishing after 15 minutes without
an upload reservation request. Active volumes start replacing unused uploads
15 minutes before the 24-hour cutoff. Storage aborts expired uploads.
The multipart sweep handles abandoned reservations after a crash.

Allow at least 96 hours before the provider cleans up incomplete uploads.
Increase that window to cover the oldest cached reservation plus the full
draft recovery window if drafts can resume later. Check both server defaults
and bucket lifecycle rules. The local RustFS Compose setting is
`RUSTFS_API_STALE_UPLOADS_EXPIRY=96h`.

## Broker on Railway Serverless

The broker image loads `config/production.toml`. Set these variables on the broker service in Railway to override its background intervals, in seconds. Unset variables use the TOML values and broker defaults. The broker validates the resulting configuration at startup.

| Railway variable | Value | Background work |
| --- | --- | --- |
| `DEFUSE_BROKER_DRAFT_CLEANUP_INTERVAL_SECS` | `1800` | Clean up expired drafts |
| `DEFUSE_BROKER_COMMIT_RECEIPT_CLEANUP_INTERVAL_SECS` | `1800` | Clean up expired commit receipts |
| `DEFUSE_BROKER_RECLAIM_HOT_SCAN_MIN_INTERVAL_SECS` | `1800` | Wait between scans triggered by changes |
| `DEFUSE_BROKER_RECLAIM_SCAN_PAGE_MIN_INTERVAL_SECS` | `1800` | Wait before continuing a reclamation scan |

Keep the production SlateDB manifest poll interval at 5 seconds. The writer uses the manifest to see when compaction frees space. At 256 level-zero tables in a metadata segment, SlateDB waits for compaction before it can flush that segment again.

`DEFUSE_BROKER_METADATA_MAINTENANCE_INTERVAL_SECS` is optional and controls SlateDB garbage collection only. Compaction uses SlateDB's default schedule.

Production uses a 15-second metadata checkpoint interval and a 1-second WAL flush interval. Reclamation can take longer with the Railway settings, especially across multiple scan pages. Keep the WAL volume mounted so the broker can recover on wake.

With Serverless enabled, Railway can suspend the broker after outbound traffic stops. Connected clients send heartbeats. To verify sleep, disconnect clients and check deployment status in Railway. Once the deployment is `SLEEPING`, request `/health` and open a client to confirm recovery. [Railway Serverless](https://docs.railway.com/deployments/serverless)
