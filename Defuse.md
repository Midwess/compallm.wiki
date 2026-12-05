# Defuse architecture

Defuse separates filesystem metadata ownership from content transport. The broker owns namespace records, draft edits, authorization, recovery receipts and metadata persistence. Elastic owns content encoding, local cache I/O, uploads, request cancellation and client durability boundaries. Native and browser adapters provide execution and storage services.

Draft edits remain private until explicit commit. A flush can make a draft recoverable without publishing it to other namespace users.

## Decision: buffered Elastic writes with explicit durability

Elastic acknowledges ordinary writes after staging their content in the local
cache and making it available to readers. Native files and browser OPFS use
buffered I/O for this path. Request limits and execution memory bound in-flight
work. The disk cache grows with stored frames. Reclaim removes cached frames
that can be downloaded again and retains frames needed by drafts.
Buffered writes carry the timestamp Elastic reported when it accepted the
write. The broker applies that timestamp when it stages the write and preserves
any newer inode change time.

NFS `WRITE` reports `FILE_SYNC` after buffering. An explicit NFS `COMMIT` syncs
the affected file in the local cache and records its staged edits in the
recovery journal. Explicit Elastic sync and
CLI flush finish object uploads and wait for broker persistence. The CLI
schedules background uploads 30 seconds after changes first become pending by
default. Publication seals and publishes the draft after the required uploads
complete.

[Elastic configuration and flows](https://github.com/Midwess/compallm/wiki/Defuse-elastic)

## Decision: broker-owned metadata revisions

The broker issues opaque revision numbers for cacheable metadata. Elastic sends
its cached revision when revalidating attributes, names, directory pages,
symlink targets, or volume usage. The broker checks access before comparing
revisions and returns either an unchanged result or the replacement value and
revision. A missing name is a cacheable value. Directory page revisions cover
both the listing and the inode attributes returned with it.

Mutation replies include the affected inode IDs and their new revisions. The
broker saves those revisions with the mutation receipt so a retry can replay
the same invalidations. Publication reports carry revisions by page, and an
asynchronous write completion carries the changed inode's revision. Elastic
invalidates the affected cache entries without reading them. Changes made by
other clients become visible when the cached entry revalidates after its TTL.

## Decision: content-addressed file trees and shared frames

Each file has an immutable physical-layout root and a logical-provenance root in SlateDB. Nodes use domain-separated BLAKE3 identities over canonical DFN1 archives. Branch summaries hold logical lengths and fragmentation evidence. Binary search locates an offset in O(log N); retained cursors walk adjacent pieces without repeated root searches.

Leaves reference slices of 32 KiB frames or zero-filled ranges. Stable 256-bit order labels avoid renumbering later pieces after length changes. Key-derived boundaries select pages after at least 64 entries, bounded by 256 leaf entries, 160 branch entries and 32 KiB encoded size. Label exhaustion relabels an enclosing subtree without uploading content.

Frame descriptors retain physical locations and accounting independently of tree nodes. DFR6 authentication binds stable frame ID and plaintext digest under a volume-derived key; inode, original extent and S3 location are excluded. Frames can serve multiple authorized files and survive ciphertext repacking. Volume-wide hash indexing reuses verified published frames. Concurrent duplicate uploads are allowed; unreferenced copies are reclaimed.

BeginWrite returns admission promptly and may start background checks for supplied canonical-frame hashes. Final candidates arrive with EndWrite. Dedup results stay inside the draft until BeginFlush selects required uploads. SlateDB's whole-key Bloom filters use 10 bits/key; a completed missing lookup marks content for upload without another dedup query at flush. A filter positive still needs an exact lookup. No separate broker-wide membership filter is used.

The broker caches validated shared views of SlateDB bytes. Background group prefetch uses the same cache, a bounded queue and eight workers; foreground and speculative loads share per-key load gates. Retained owners and indexes consume reserved portions of the configured metadata-cache RAM budget. No second decoded descriptor payload cache or Elastic tree cache is maintained.

EndWrite follows local payload completion. Broker request intake queues its application; independent work overlaps and dependent edits retain sequence order. Reads, flush and commit cross relevant completion barriers. Asynchronous failures remain observable. Elastic keeps payload caches and connection recovery state, without an operation journal or local authoritative metadata. Unflushed client-process crash recovery is not promised.

Physical cleanup leaves logical provenance unchanged. Hash-guided comparison skips shared subtrees and uses unique provenance to transform independent edits through shorter or longer replacements. Different same-gap insertions, deleted anchors and ambiguous overlapping edits conflict. Ordinary writes remain positional; shifted reuse supplies evidence for safe transformation.

PrepareCommit seals its draft, merges against current publication, then allows final work through BeginFlush. Changed publication preconditions require preparation again. Unified plans retain cleanup tasks through preparation, upload, application or supersession. Source mappings are replaced after upload reports and a current-source comparison. Regions remain bounded to 128 KiB, eight tasks, 1 MiB and 64 source frames per batch, with at least eight pieces and a halving of piece count. Candidate ranking considers physical request reduction and bytes rewritten.

GC persists root scans, mark work and sweep cursors in epochs, processing at most 256 records per pass. Atomic publication barriers enqueue roots; birth epochs and pending preparation roots protect newly created work. Physical and logical traversal marks are separate. Draft bases, active cleanup and segment protections retain sources through failure and retry. Repacking updates descriptors; old S3 objects remain until read, draft, upload and checkpoint protections expire.

Protocol 25, metadata DFV13, nodes DFN1, frames DFR6 and local frame cache DFRAME07 require matching binaries and a fresh volume. Native and WASM checks, cross-file deduplication, shifted concurrent merge and a 1 GiB stress scenario verify the main flows. Five alternating release pairs measured median read p95 155 us versus 161 us and overwrite p95 10.49 ms versus 10.14 ms for fixed slots, within the aggregate 5% gate. Overwrite p50 increased from 5.05 ms to 5.47 ms. Local-fixture measurements under uncontrolled host load do not guarantee production latency.

[Elastic read, write and flush flows](https://github.com/Midwess/compallm/wiki/Defuse-elastic)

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
