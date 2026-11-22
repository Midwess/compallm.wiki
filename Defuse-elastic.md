# Elastic durability

[Defuse architecture](https://github.com/Midwess/compallm/wiki/Defuse)

## Configuration

```toml
[elastic]
sync_writes = false
ignore_fsync = false
flush_interval_secs = 10
```

`sync_writes = false` acknowledges writes without a forced local cache flush or a durability wait at every broker content transition. Encoded bytes and descriptors still pass through the local I/O adapter; Elastic does not retain an unbounded RAM write queue. Reads can observe accepted edits before persistence.

`sync_writes = true` delays successful mutation acknowledgements until local data is flushed, pending segment uploads are drained and broker metadata is persisted. The owner can combine completed concurrent writes behind a persistence fence. Per-writer ordering and the configured concurrency/memory limits remain in effect.

`ignore_fsync = false` honors `Elastic::flush`, `sync_all` and `sync_data`. When true, those client calls skip persistence. Cancellation, handle validation and previously recorded fatal flush errors still apply. It does not disable automatic persistence, commit or graceful shutdown. Combining it with synchronous writes is rejected.

`flush_interval_secs` is configurable, defaults to ten seconds and must be at least five seconds when loaded from TOML. Run `Elastic::run` continuously to drive the writer, uploads and automatic flushes.

## Persistence flow

1. The writer stops starting new edits at a durability fence and settles admitted edits.
2. Local cache flush waits for pending reservations and syncs file/directory generations not covered by a completed flush. Concurrent callers can share that flush; newer writes remain dirty.
3. Upload draining finalizes available content and completes required transfers.
4. The broker persists metadata and checks the relevant restart-history obligation before acknowledging success.

File sync retains file-scoped history checks even when the underlying metadata persistence is global. Global flush covers the client’s pending history obligations. Neither operation commits or publishes the draft.

The broker persistence request used by Elastic is independent of `broker.ignore_fsync`, so the Elastic writer’s automatic persistence cycle cannot become a no-op because that broker option is enabled. Ordinary broker Flush/Fsync requests retain their broker-level configuration semantics.

## Writer and uploader handoff

The active writer registers frames, stages bytes and confirms a ready prefix. The uploader consumes that confirmed prefix while later appends can continue. Registered but unconfirmed frames are excluded from normal upload work; the broker cannot finalize a segment until its registered frames are ready. A short confirmed prefix can wait until it reaches the multipart boundary without reading unfinished cache data.

Interrupted-edit recovery runs when explicitly resuming a saved draft. It checks the local bytes, syncs recovered data when needed and finishes or fails the interrupted edit. Ordinary upload progress does not take over confirmation from a live writer.

Whole-cache publication reconciliation runs for an initial or changed connection/draft scope, explicit drain boundaries and failures. Successful background uploads continue from broker-owned part records instead of restarting reconciliation on every progress pass. Publication, ETag reporting and lost-response recovery remain broker-authoritative. Notifications and queues remain bounded; no application mutex is added.

File and directory synchronization track in-memory changed/durable generations. A clean file skips another sync. A newer generation cannot inherit an older in-flight flush’s success. Cancellation or failure leaves the required generation dirty. Reopened files start conservatively dirty so recovery does not assume unproven durability.

## Failure and shutdown

A cancelled explicit sync can be retried. A local persistence failure is retained and later writes and syncs report failure. An automatic or synchronous-acknowledgement flush failure terminates the writer; callers do not receive successful synchronous acknowledgements for that failed cycle.

Graceful runtime shutdown settles accepted edits and persists dirty work before background services stop. `Elastic::close` also persists before releasing its uploader and broker session. Keep the host executor and I/O adapters alive until shutdown completes. Process termination or dropping the runtime future is not a graceful durability boundary.

Broker protocol version 18 carries buffered content and explicit persistence requests, with interrupted-edit confirmation excluded from ordinary upload work. Broker and Elastic binaries must use matching protocol versions.
