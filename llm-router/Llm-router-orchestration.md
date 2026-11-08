# Byte-stream orchestration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Byte-stream orchestration

## Scope

The adapter's optional `pipeline` feature implements concurrent request-byte retention and translation. `pipeline.rs` coordinates input, forwarding, storage, and failure handling; `resources.rs` defines original-byte chunk resources and replay status; `processors.rs` dispatches the two SEC branches. No separate orchestrator crate is required. Production provider codecs, persistent stores, HTTP supervision, and provider selection remain outside this integration scaffold. Default adapter builds have no SEC/runtime dependency. Root `router` and SEC itself remain unchanged.

## Lifecycle

`RequestPipeline::new(store, limits)` owns one request's `ReplayStore` and replay lifecycle. `run(source, decoder_factory, target_sink, encoder).await` drives three concurrent futures: the byte-ingestion loop, a caller-driven storage worker, and exactly one `Text2TextRequestTranslator::forward` call using a bounded byte-channel receiver. The translator's decoder survives all transport chunks. Do not translate each chunk as a separate request.

For each nonempty original chunk, insert `RequestChunk { bytes }` and invoke `RequestChunkReceived`. Two compatible SEC processors retain that chunk and feed translator input. They exchange owned `Bytes` handles with bounded channels; retention awaits a storage acknowledgment while translator delivery awaits channel acceptance. Await both branches before dispatching the next chunk. This preserves ordering, not atomic delivery. Stage completion does not mean decoding or provider delivery finished. Empty chunks carry no data and are skipped with cooperative yielding.

SEC definitions configure I/O parallelism of at least two and create a fresh Execution per run. Async processors hold owned snapshots, never ECS borrow guards across awaits. Backend futures are driven by the caller outside SEC tasks, preserving the `ReplayStore` contract without additional Send/static bounds. Input and codec/sink futures similarly have no blanket Send, Unpin, or static requirements. Canceled Executions are discarded.

## Memory, backpressure, and failure

Move the original `Bytes` handle into the resource. Cloned handles share its payload allocation; do not copy, normalize, re-chunk, serialize events, or accumulate request data for fan-out. Clear the resource after its stage. Bounded channels retain only a bounded number of shared handles. Visible chunk-length limits do not bound a larger backing allocation supplied by the transport. Existing translator output scratch-to-Bytes copying remains unchanged; this feature promises no added input payload copies, not zero-copy provider output.

`PipelineLimits` supplies positive chunk-size, request-size, channel-capacity, output-chunk, and polling bounds plus request and storage timeouts. Reject oversized chunks before either branch receives them. The request deadline covers ingestion, sink backpressure, and sealing. Each append/seal operation has a storage timeout. Blocking processor/backend work cannot be preempted by an async deadline.

Append/seal failure or timeout disables fallback, skips subsequent writes, and reports the storage failure separately while live forwarding continues. It must not return a storage error as a fatal chunk-stage error. A forwarding failure closes that attempt's input channel; if retention remains viable, continue bounded input retention through EOF. If forwarding and retention both fail, stop ingestion, including waking an input wait. Callers classify retryable provider failures; replay readiness never makes input/codec errors retryable.

Input failure, size violation, cancellation, or unsuccessful completion prevents incomplete replay readiness. Clean source EOF and successful storage seal make replay Ready; this does not validate JSON or guarantee HTTP completion. Separate report fields preserve input, forwarding, replay-status, and storage-failure outcomes, including already-observed errors when the request deadline expires.

## Integration boundary

`pipeline.open_reader()` returns a fresh owned original-byte reader only when Ready; `close()` explicitly releases storage, remains retryable after cleanup failure/cancellation, and never restores readiness. Separate reader creation and cleanup calls need caller deadlines. Mark writes unavailable before awaiting them so cancellation cannot expose partial data. Each pipeline records one request; fallback uses its readers, not another live `run`. The source-owning `Replay` API remains unchanged; the pipeline uses the same byte-store contract without sharing ownership of a live source. No decoded-event stream, event store, framing, or event serialization is introduced.

HTTP cancellation/joining, response commitment, provider/model configuration, retry limits, and once-per-request side effects remain the consumer's responsibility. Fallback uses a new byte reader and fresh codecs. Store cleanup is explicit rather than blocking live forwarding after a storage failure; Drop cannot guarantee asynchronous cleanup.

Verify with `cargo test -p adapter --features pipeline --test pipeline`. Tests cover shared payload pointers, branch overlap, bounded backpressure, exact original-byte retention, replay with a new model, append/seal failures and timeouts, early forwarding failure, input limits/errors, cancellation, and explicit cleanup. No migrations or application startup are needed.
