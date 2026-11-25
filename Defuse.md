# Defuse architecture

Defuse separates filesystem metadata ownership from content transport. The broker owns namespace records, draft edits, authorization, recovery receipts and metadata persistence. Elastic owns content encoding, local cache I/O, uploads, request cancellation and client durability boundaries. Native and browser adapters provide execution and storage services.

Draft edits remain private until explicit commit. A flush can make a draft recoverable without publishing it to other namespace users.

## Decision: buffered Elastic writes with explicit durability

Elastic acknowledges ordinary content writes after encoded data and descriptors have been written to the host storage adapter and the broker has accepted the edit. These acknowledgements do not promise durable persistence. Elastic sends buffered content requests so the broker does not wait for a separate WAL flush at every content transition. The broker WAL remains enabled for its existing recovery responsibilities.

Explicit sync, synchronous write acknowledgement, automatic writer flushing and graceful shutdown use one ordered persistence path: wait for admitted content edits, flush local files and directory entries, drain segment uploads, then persist broker metadata. The writer task schedules dirty persistence every ten seconds by default. Flush failures remain visible and prevent later writes from succeeding silently.

The active writer owns readiness confirmation. The uploader streams only confirmed prefixes; interrupted-edit validation remains in explicit draft resume. File and directory synchronization reuses completed durable generations until new writes occur.

This policy avoids forcing several independent durability barriers for each buffered write. It follows the filesystem distinction between accepting bytes and guaranteeing persistence. Buffering remains bounded by the existing request, execution-memory, metadata and cache limits.

`sync_writes` makes successful mutations wait for persistence. `ignore_fsync` makes client flush/sync calls skip persistence. Both default to false and cannot be enabled together. Automatic persistence, commit and graceful shutdown still persist when client sync is ignored.

A successful explicit sync establishes a durability boundary; a successful ordinary write does not. Crashes can lose acknowledged edits that have not crossed a completed boundary. The ten-second interval schedules work and is not a maximum loss-window guarantee: active operations and storage latency can delay completion.

[Elastic configuration and flows](https://github.com/Midwess/compallm/wiki/Defuse-elastic)

## Decision: persistent file-content trees

Each file has a root describing its logical byte sequence. Immutable SlateDB pages contain frame slices, zero-filled ranges, or child references with cumulative byte lengths. Binary search follows those lengths to locate a range in O(log N) tree traversal, then visits the pieces needed by the read. Pages contain at most 256 entries. An edit replaces its affected pages and ancestors while sharing unchanged pages.

Physical frames remain 32 KiB. A piece may expose only part of a frame. Frame IDs identify separate descriptors containing their segment location, original authentication identity, digest, rolling checksum and published reference count. Moving a frame inside a file preserves its authentication identity. Segment repacking updates its descriptor without rewriting the tree.

The broker reads archived pages through shared SlateDB values and the existing bounded weak record cache. Search does not deserialize a second tree. Active views retain their backing allocations. Elastic caches frame bytes and bounded operation plans; it has no persistent file-tree cache.

A retained cursor seeks once and keeps at most sixteen shared page views while walking adjacent pieces. Editing uses a bounded path stack and reads archived or pending shared nodes directly. Only replacement arrays are materialized. Coalescing compacts its input buffer in place; serialization reserves the page size, and publication omits intermediate pages that are no longer reachable from the resulting root. Identical replacement pieces retain their existing node IDs.

Every read asks the broker for authorization and a captured view. Plans describe unique physical transfers and ordered slices. Highly fragmented ranges use bounded continuation plans; Elastic rejects a continuation whose file revision changed. A repeated frame is decoded once within each plan.

Ordinary writes retain positional semantics. Replacing three bytes with one byte in an editor means writing the shifted suffix and resizing the file. Elastic recognizes unchanged frames at new offsets using rolling checksums and BLAKE3 confirmation. Matching starts at the existing alignment, follows a discovered shift, and limits unsuccessful scanning. Unmatched bytes become new padded frames. Source reuse is restricted to broker-authorized frames of the same file view.

Draft publication tracks logical edits independently of page changes. Independent same-length edits can merge. Conflicting byte ranges remain conflicts; concurrent length changes are rejected conservatively. Storage-layout compaction does not change the user-content revision.

The unified flush plan can require Elastic to rebuild nearby fragmented content before upload. Selected work is mandatory for that plan. Regions are limited to 128 KiB, with at most eight tasks, 1 MiB of source bytes and 64 distinct source frames per flush. The broker selects regions with at least eight pieces when rebuilding reduces their count by at least half. Elastic reports encoded sizes and checksums before the broker issues checksum-bound upload URLs. Stale source mappings supersede cleanup instead of overwriting newer edits.

Background reclamation removes unreachable tree pages and zero-reference descriptors in batches of at most 256 records. Its current conservative collector defers while drafts protect inodes or writes hold admission, and skips a mark set larger than 65,536 nodes. Segment deletion separately checks active draft roots and bases. Inactive files can remain fragmented until a client flush supplies the content work.

Protocol 24 and metadata format DFV12 require matching binaries and a fresh development volume. Performance acceptance requires paired benchmarks of the shared-view implementation. Preliminary simulations do not establish the warm p95 regression budget.

[Elastic read, write and flush flows](https://github.com/Midwess/compallm/wiki/Defuse-elastic)

The shared-view implementation passes native and WASM checks and core integration scenarios. Tree-only probes show fewer allocations and lower lookup, scan and edit costs. End-to-end overwrite p95 remains variable and has not met the 5% regression budget; that acceptance gate remains unmet. The data structure supports the required reuse, but this does not establish parity with fixed slots.
