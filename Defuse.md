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
SlateDB passes each batch to the local WAL in sequence order and applies
it to the memtable. The WAL queues the shared rows in memory. Its background
worker groups appends up to 1 MiB, writes them to disk and syncs at the
configured batch count or time interval. A larger batch runs alone.
Checkpoint callers wait for the worker's durable sequence asynchronously.
A crash can lose an acknowledged write before the next WAL sync.

SlateDB counts queued WAL bytes and memtables toward its 256 MiB unflushed
memory threshold. At that threshold, SlateDB can pause new writes until
storage catches up. Broker health reports queued bytes as `wal_queued_bytes`
and entries awaiting sync as `wal_unsynced_entries`.

When the queue fills, metadata writes and ordinary commits wait up to five
seconds for space. The broker returns `Busy` if that wait expires. Draft
staging can wait until the operation deadline. Cancellation ends the wait
for a slot. Once admitted, the writer finishes the command even if the
client disconnects.

## Segment uploads

When the maximum encoded size of all pending frames on a page fits in 8 MiB,
storage reserves a unique segment and signs a single PUT with `If-None-Match: *`.
Elastic sends the encoded bytes with `Content-MD5` and reports the ETag and
layout. Commit checks the object size and ETag against the report. If a PUT
reply was lost, resume checks the object key. An existing object without a
reported layout stays available for cleanup and the retry gets a fresh key.

## Multipart upload reservations

Larger pages use multipart uploads. The first multipart request starts a
pool per volume, shared across users. Each entry holds a unique segment
reservation. Flush takes the oldest valid entry and binds it to one draft.
On a miss, storage creates the upload on demand. Resume signs new URLs for
the existing multipart upload.

With static credentials, storage prepares four part URLs per reservation and
signs extra parts on demand. Temporary credentials require signing at use.
Part URLs have a 72-hour lifetime, subject to credential expiry. Signed reads
use a separate cache keyed by segment and exact byte range. Storage reuses
each read URL for up to five minutes of its 15-minute lifetime.

The target is the volume's multipart request count in the last minute,
bounded between 128 and 1,024 ready entries. Storage paces refill according
to that demand, with a minimum rate that tapers from 16 to four starts per
30 seconds as the pool fills. Waiting flushes take priority. At most two
background creations run at once per endpoint.

Each broker shares a budget across volumes using the same S3 endpoint.
Four initial slots allow 20 starts per second across direct PUT tickets and
multipart creations. A direct ticket releases its slot after signing.
Elastic uploads directly to storage.

Storage evaluates multipart creation latency in five-second windows with
at least four samples. Two consecutive windows above twice the moving mean
halve concurrency. Two healthy windows add one slot up to 16. HTTP 429 and
503 trigger immediate backoff with jitter. If multipart traffic goes quiet,
foreground demand can restore one slot every ten seconds up to four.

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
