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
