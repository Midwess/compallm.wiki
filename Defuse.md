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

Elastic checkpoints a prefix of local edits and binds a private draft. It
sends a compressed manifest with stable operation IDs and frame metadata.
BeginFlush evaluates the edits in order. Each accepted page stores immutable
inode versions, original observations, permissions, frame count changes,
and an upload plan together with the manifest digest in SlateDB. A retry
with the same digest resumes the plan. A different digest for the same page
fails the request.

The broker uses a Bloom filter and an XXH3-128 fingerprint to find one
candidate for each zero-padded 32 KiB extent. A fingerprint alone cannot
establish equality. The broker checks access to the entire published frame
before signing a range. Elastic compares canonical LZ4 bytes locally for
draft frames and streams the signed range for published frames.

ResolveFlush binds each decision to the input ID, page and ticket. The broker
rechecks access before accepting a match. A different or unavailable frame
requires a separate upload. The existing live fingerprint mapping stays in
place, so colliding content can require another upload on a later flush.

Elastic uploads the missing frames directly to object storage. EndFlush
checks frame IDs, part sizes and ETags and records the private frame locations.
FinishFlush advances the finished cutoff once every required frame has a
location. Each key changed by a later unfinished flush retains its previous
finished value. Auto-commit rewinds pending changes in bounded batches before
publishing the last finished prefix.

Elastic saves its attempt ID before Commit. The broker checks the lease,
permissions, published heads, namespace guards and capacity. When the base
matches, the prepared version becomes the new head. Concurrent edits to
disjoint logical byte ranges can merge, including inside one physical frame.
Conflicting edits fail as a group. A rename groups both bindings and the moved
inode. Independent groups can still publish.

The broker verifies uploads alongside frame accounting. It totals accepted
frame count changes before crediting or debiting shared segments. The writer
rechecks the observed records and publishes accepted heads, directory indexes,
accounting, graph changes and the receipt in one conditional write. Elastic
checks that receipt after an ambiguous reply. A retry with the same attempt
returns the recorded outcome.

## Versioned metadata

The broker stores one head per published inode in SlateDB. The head points
to an immutable version by a 128-bit ID. A reader resolves both records
in the same snapshot. Directory entries point to stable inode IDs. Updating a
file replaces only the affected tree paths and its head. Ancestor directories
keep their current versions.

The physical tree records frame slices and holes. The logical tree records
the byte ranges that edits changed. Both share immutable nodes. A rebuilt
32 KiB frame can therefore contain bytes outside the edited ranges. Tree
collection marks published and private references. The writer protects new
references during collection. Reader pins, checkpoints and upload reservations
protect the underlying storage.

Use an empty bucket prefix and a fresh client cache for the versioned broker.
The bucket metadata marker is `DFV27-BUCKET` and the namespace marker is `DFV27`.
The broker rejects earlier formats and unmarked nonempty prefixes. Keep
existing volumes with their matching broker until their data has been
exported to a fresh volume. The broker has no in-place migration.

Advisory locks are local to an Elastic client or macOS mount. The broker has
no advisory lock operations. It uses its own transaction locks when applying
metadata changes and checks publication conflicts against the published view.

Inode IDs are full ULIDs. Use matching clients and broker on a fresh volume and
cache. See [Elastic durability](https://github.com/Midwess/compallm/wiki/Defuse-elastic)
for adapter behavior and configuration. The
[local benchmarks](https://github.com/Midwess/compallm/wiki/Defuse-benchmarks)
measure client and broker time during flush and commit.

## Broker metadata writes

Each volume has one metadata writer. The writers share a dedicated Tokio
runtime with one worker thread. Client graph reads run on the main runtime.
When the writer takes a commit and finds the queue empty, it yields once
to let other commits join the batch. It drains queued work immediately
and runs tree GC commands alone.

Each writer drains a queue of 256 commands in arrival order. It combines up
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
The broker acknowledges an applied mutation before the background sync.
A crash can lose an acknowledged write before the next WAL sync.

SlateDB freezes the active memtable when its estimated size reaches 16 MiB
or a metadata checkpoint requests a flush. The background WAL worker syncs
independently. On restart, the broker replays local WAL batches after the
manifest's replay point, with a 512 MiB limit on decoded replay data.

SlateDB counts queued WAL bytes and memtables toward its 512 MiB unflushed
memory threshold. At that threshold, SlateDB can pause new writes until
storage catches up. Broker health reports queued bytes as `wal_queued_bytes`
and entries awaiting sync as `wal_unsynced_entries`.

When the queue fills, metadata writes and ordinary commits wait up to five
seconds for space. The broker returns `Busy` if that wait expires. Draft
staging can wait until the operation deadline. Cancellation ends the wait
for a slot. Once admitted, the writer finishes the command even if the
client disconnects.

## Graph reads

Before opening a graph snapshot, the broker waits for any active cache
publication to finish. It checks the publication generation again after
opening the snapshot. If the generation changed, the snapshot reads mutable
records directly from SlateDB.

Concurrent graph readers can share a lookup for the same inode or directory
entry. Each reader checks that the cached version is visible in its snapshot.
The writer retains published inodes and names in the bounded prefetch cache
so readers can reuse them after the memtable retires. A graph read that loads
a record from a larger SST block retains just the record. A write replaces
or invalidates the retained value before replying.

For a cursor update, the broker checks the inode and its parent links
against the session's held IDs before looking up directory cookies.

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

Storage signs direct PUTs immediately. A multipart cache miss starts a
creation request immediately. Elastic uploads directly to storage.
If the provider explicitly refuses creation with HTTP 429, HTTP 503 or
`SlowDown`, storage retries that request with backoff.

The target is the volume's multipart request count in the last minute,
bounded between 128 and 1,024 ready entries. One background worker per
volume prepares reservations consecutively until it reaches the target.
Refill stops after 15 minutes without a multipart reservation request.
Active volumes start replacing unused uploads
15 minutes before the 24-hour cutoff. Storage aborts expired uploads.
The multipart sweep handles abandoned reservations after a crash.

Allow at least 96 hours before the provider cleans up incomplete uploads.
Increase that window to cover the oldest cached reservation plus the full
draft recovery window if drafts can resume later. Check both server defaults
and bucket lifecycle rules.

Local development and benchmarks use the `chrislusf/seaweedfs:4.58` Docker
image in single-node mode. Compose creates `defuse-dev` without a bucket
lifecycle rule. The broker sweeps abandoned multipart uploads. The local
S3 endpoint is `http://127.0.0.1:9200`. The benchmark containers use
`http://seaweedfs:8333`. Each Compose project stores objects and filer
metadata together on its own `seaweedfs-data` volume.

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
