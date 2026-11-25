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

## Reads, writes and upload plans

Each read obtains a broker plan, including when the content is cached locally. The plan identifies the current file view, authorized source frames and ordered byte slices. Elastic stores no file-tree cache. It decodes each distinct frame once per plan and assembles the requested bytes. Continuation plans handle highly fragmented ranges and must retain the captured content revision.

`BeginWrite` admits a positional range and reserves output frame IDs and the tree-page IDs needed to accept that write. This keeps post-admission cache eviction from moving tree-ID allocation into a one-way completion. The response also supplies bounded matching signatures. Elastic first compares existing alignment, then searches for shifted full-frame matches with rolling checksums and BLAKE3 confirmation. Unsuccessful search is limited to 128 KiB; each candidate checksum considers at most four signatures. New bytes are padded to 32 KiB, encoded, stored locally and reported through `EndWrite`. Large preparation batches use the existing parallel execution path.

`BeginFlush` returns the authoritative work plan. It may require nearby frame slices to be combined into new frames. Elastic prepares exactly those outputs, reports their encoded sizes and checksums, then obtains upload authorization through the same response model. It cannot omit required cleanup or substitute another layout. A failed or cancelled plan remains retryable. The broker supersedes cleanup if newer edits changed its sources.

Compaction processes bounded regions within the existing cache and execution budgets. GC reclaims obsolete storage after the broker publishes replacement references and old protections expire. Files without an active client may retain fragmentation.

## Failure and shutdown

A cancelled explicit sync can be retried. A local persistence failure is retained and later writes and syncs report failure. An automatic or synchronous-acknowledgement flush failure terminates the writer; callers do not receive successful synchronous acknowledgements for that failed cycle.

Graceful runtime shutdown settles accepted edits and persists dirty work before background services stop. `Elastic::close` also persists before releasing its uploader and broker session. Keep the host executor and I/O adapters alive until shutdown completes. Process termination or dropping the runtime future is not a graceful durability boundary.

Broker protocol version 24 carries tree-slice read plans, shifted-frame matching signatures and unified preparation/upload plans. Broker and Elastic binaries must use matching protocol versions.
