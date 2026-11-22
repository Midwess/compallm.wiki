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
2. Local cache flush waits for pending reservations, syncs files and syncs the cache directory.
3. Upload draining finalizes available content and completes required transfers.
4. The broker persists metadata and checks the relevant restart-history obligation before acknowledging success.

File sync retains file-scoped history checks even when the underlying metadata persistence is global. Global flush covers the client’s pending history obligations. Neither operation commits or publishes the draft.

The broker persistence request used by Elastic is independent of `broker.ignore_fsync`, so the Elastic writer’s automatic persistence cycle cannot become a no-op because that broker option is enabled. Ordinary broker Flush/Fsync requests retain their broker-level configuration semantics.

## Failure and shutdown

A cancelled explicit sync can be retried. A local persistence failure is retained and later writes and syncs report failure. An automatic or synchronous-acknowledgement flush failure terminates the writer; callers do not receive successful synchronous acknowledgements for that failed cycle.

Graceful runtime shutdown settles accepted edits and persists dirty work before background services stop. `Elastic::close` also persists before releasing its uploader and broker session. Keep the host executor and I/O adapters alive until shutdown completes. Process termination or dropping the runtime future is not a graceful durability boundary.

Broker protocol version 17 carries buffered content and explicit persistence requests. Broker and Elastic binaries must use matching protocol versions.
