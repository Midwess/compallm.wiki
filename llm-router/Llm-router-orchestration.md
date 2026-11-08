# Byte-stream orchestration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Byte-stream orchestration

## Scope

The `.dev/ai-api` application invokes SEC directly in `src/request.rs`. Its implemented `forward_request` async function coordinates byte ingestion, storage, and one existing translator. No Pipeline class, separate orchestration crate, adapter ECS feature, or custom chunk-resource wrapper is required. The HTTP entry point remains unchanged and no inference endpoint is added. The nested workspace depends on the existing adapter/SEC libraries without changing either library or root `router`.

## Lifecycle

The caller supplies source, decoder factory, an `AsyncWrite` target, encoder, a fresh `ReplayStore`, an existing request translator, and explicit `RequestLimits`. The function borrows the store/translator but owns attempt input and codecs immediately, even before polling. Limits bound chunk/request bytes, channel capacity, cooperative iterations, request duration, and storage-operation duration.

For each nonempty original chunk, insert `Bytes` directly as an ECS resource and run a request-local chunk stage. Two compatible async closures receive `Owned<Bytes>`: one queues a storage append and awaits acknowledgment, while the other sends the chunk into bounded translator input. SEC permits both I/O branches to overlap even on one core. Complete the stage before reading another chunk and release its payload handle afterward. Empty chunks carry no data and are skipped with bounded cooperative polling.

Drive the ingestion loop, a storage worker, and exactly one `translator.forward()` future concurrently using futures-util. The decoder survives transport boundaries. Stage completion confirms storage attempt and channel acceptance, not completed decoding/provider delivery. Owned snapshots avoid ECS borrow guards across awaits. The caller-driven worker supports non-Send store futures without strengthening `ReplayStore`; source/codec/writer types add no blanket Send, Unpin, or static bounds. Interrupted Executions are discarded.

## Memory, backpressure, and failure

Move the original `Bytes` handle into the resource; cloned handles share its allocation. Do not add payload copies, accumulation buffers, or event serialization for fan-out. Release the resource's handle after processing and bound downstream queues. Visible chunk-length limits do not bound a larger transport backing allocation. The translator borrows its output scratch directly for writer calls without allocating emitted `Bytes`; writer-internal buffering is outside that guarantee.

Awaiting stage completion applies backpressure to input. The request deadline covers ingestion, forwarding/sink backpressure, and storage finalization; each append/seal has its own timeout. Async deadlines cannot preempt blocking work.

Storage failure/timeout disables fallback and future writes while live forwarding continues; it is not a fatal SEC-stage error. If an attempt fails while storage remains viable, finish bounded retention through EOF. If both fail, wake pending input waits and stop ingestion. Source errors, size violations, or failed stages prevent successful completion. Only clean source EOF and successful sealing permit a replay-ready outcome; this does not validate JSON or authorize retry.

`RequestOutcome` reports input, forwarding, and replay results separately. Forwarding is absent when its future was interrupted by the request deadline; already-observed failures are preserved. Cancellation drops input and the Execution but returns no outcome, so the caller must not infer retry readiness. The caller retains the store and must explicitly abort/clean it after failure or cancellation. No automatic async cleanup or rollback of external effects is promised.

## Integration boundary

The loop uses `ReplayStore` directly rather than the source-owning `Replay`, whose retention-before-reader API is unchanged. A successful outcome lets the caller open a new original-byte reader for a fresh decoder/encoder attempt. Callers own HTTP cancellation/joining, response commitment, retry policy, and provider/model selection. Reader-open/read errors remain backend errors, with separate caller deadlines.

Replay retains original bytes only, with no event store, standalone decoder implementation, or event serialization. Fallback must not repeat once-per-request side effects. Production provider codecs and persistent backend implementations remain outside this change. Verify the application loop with `cargo test --manifest-path .dev/ai-api/Cargo.toml --test request`. Its bounded fixture stores are not production backends. The testbed's separate compatibility suite requires its missing protocol/client API and is not verification of this request loop. No server startup or migrations are involved.
