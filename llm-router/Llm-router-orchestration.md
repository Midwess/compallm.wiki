# Byte-stream orchestration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Byte-stream orchestration

## Scope

The consuming application can invoke SEC directly from an async request loop that coordinates byte ingestion, storage, and one existing translator. No Pipeline class, separate orchestration crate, adapter ECS feature, or custom chunk-resource wrapper is required. Consumer wiring is planned rather than supplied by an application module. The adapter remains independent of SEC and HTTP; root `router` is unchanged.

## Lifecycle

The consumer supplies original bytes for retention, a decoder factory, an `AsyncWrite` target, encoder, a fresh `ReplayStore`, and an existing translator. Translation now reads `AsyncRead` directly into a persistent input allocation. Bridging retained/queued byte streams to AsyncRead may add a boundary copy; do not promise copy-free input fan-out across that bridge. The request function should own attempt input/codecs and borrow store/translator as needed. Bounds cover input, queues, cooperative work, request duration, and storage operations.

For each nonempty original chunk, insert `Bytes` directly as an ECS resource and run a request-local chunk stage. Two compatible async closures receive `Owned<Bytes>`: one queues a storage append and awaits acknowledgment, while the other sends the chunk into bounded translator input. SEC permits both I/O branches to overlap even on one core. Complete the stage before reading another chunk and release its payload handle afterward. Empty chunks carry no data and are skipped with bounded cooperative polling.

Drive the ingestion loop, a storage worker, and exactly one `translator.forward()` future concurrently using futures-util. The decoder survives transport boundaries. Stage completion confirms storage attempt and channel acceptance, not completed decoding/provider delivery. Owned snapshots avoid ECS borrow guards across awaits. The caller-driven worker supports non-Send store futures without strengthening `ReplayStore`; source/codec/writer types add no blanket Send, Unpin, or static bounds. Interrupted Executions are discarded.

## Memory, backpressure, and failure

Move original `Bytes` handles into resources; clones share allocations. Do not serialize events or accumulate requests for fan-out. Release processed handles and bound downstream queues; visible lengths do not bound larger backing allocations. The translator retains input/output allocations for its lifetime and borrows output for writes without emitted Bytes. Stream bridges and codec/reader/writer-internal storage are outside that guarantee; future copy-free replay teeing needs an explicit borrowed-read storage contract rather than an implicit promise.

Awaiting stage completion applies backpressure to input. The request deadline covers ingestion, forwarding/writer backpressure, and storage finalization; each append/seal has its own timeout. Async deadlines cannot preempt blocking work.

Storage failure/timeout disables fallback and future writes while live forwarding continues; it is not a fatal SEC-stage error. If an attempt fails while storage remains viable, finish bounded retention through EOF. If both fail, wake pending input waits and stop ingestion. Source errors, size violations, or failed stages prevent successful completion. Only clean source EOF and successful sealing permit a replay-ready outcome; this does not validate JSON or authorize retry.

The consumer should report input, forwarding, and replay results separately, preserving already-observed errors if a deadline interrupts other work. Cancellation drops input and the Execution but cannot imply retry readiness. The caller must explicitly abort/clean storage after failure or cancellation. No automatic async cleanup or rollback of external effects is promised.

## Integration boundary

The loop uses `ReplayStore` directly rather than the source-owning `Replay`, whose retention-before-reader API is unchanged. A successful outcome lets the caller open a new original-byte reader for a fresh decoder/encoder attempt. Callers own HTTP cancellation/joining, response commitment, retry policy, and provider/model selection. Reader-open/read errors remain backend errors, with separate caller deadlines.

Replay retains original bytes only, with no event store, standalone decoder implementation, or event serialization. Fallback must not repeat once-per-request side effects. Production provider codecs and persistent backend implementations are not supplied by the adapter scaffold. Adapter tests validate borrowed writer output, partial writes, source ownership, cancellation, and byte replay independently of any application-local loop.
