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
