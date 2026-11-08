# Byte-stream orchestration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Byte-stream orchestration

## Scope

The consuming application can invoke SEC directly from a small async request loop. No shared Pipeline type, separate orchestration crate, or adapter pipeline/resource/processor modules are required. `hecs` stores resources, SEC schedules registered processors, and the application's loop owns byte-stream progress. This integration remains planned, not implemented. The adapter has no SEC/runtime dependency; SEC and root `router` remain unchanged.

## Lifecycle

Configure SEC once and create a fresh Execution per request. The application reads an original byte chunk, inserts its `Bytes` handle into the Execution, and awaits a consumer-defined stage. Compatible processors may retain original bytes and feed translator input concurrently. Await both before dispatching another chunk, and drive translator progress concurrently with ingestion to avoid channel deadlock.

One translator call owns decoder/encoder state for the entire attempt. Do not translate each transport chunk as a separate request: protocol values can span chunks. Stage completion may confirm storage completion and channel acceptance, not decoding or provider delivery. Stage labels, closures/functions, and request-specific state belong to the consumer rather than a reusable pipeline API.

Async processors use owned snapshots, never ECS borrow guards across awaits. If a backend future is not Send, the consumer can drive storage outside SEC tasks and exchange commands/acknowledgments. This must not strengthen the generic `ReplayStore` contract. Canceled Executions are discarded rather than resumed.

## Memory, backpressure, and failure

Move the original `Bytes` handle into the resource; cloned handles share its allocation. Do not add payload copies, accumulation buffers, or event serialization for fan-out. Release the resource's handle after processing and bound any downstream queues. Visible chunk-length limits do not bound a larger transport backing allocation. Existing translator output scratch-to-Bytes copying remains unchanged.

The application owns chunk/request limits, cooperative yielding, bounded buffering, request deadlines, and storage-operation timeouts. Awaiting stage completion applies backpressure to input. Async deadlines cannot preempt blocking processor/backend work.

Storage failure must disable fallback while independent live forwarding continues; do not propagate it as a fatal SEC-stage error. If an attempt fails while retention remains viable, finish bounded byte retention before considering fallback. If both fail, stop unnecessary ingestion. Readiness does not validate JSON or authorize retry. Input failure/cancellation must never make partial retention ready.

External effects already performed cannot be rolled back. Cancellation drops owned input and the Execution; asynchronous store/HTTP cleanup requires explicit supervision.

## Integration boundary

The adapter exposes byte-based translators and source-owning `Replay`, not ECS orchestration. Current `Replay` completes retention before opening readers; an application loop does not change that API automatically. Concurrent live retention, store cleanup supervision, HTTP cancellation/joining, response commitment, retry limits, and provider/model selection still require consumer implementation.

Replay retains original bytes only, with no decoded-event stream, event store, or event serialization. Fallback creates a new byte reader and fresh codecs without repeating once-per-request side effects.
