# Byte-stream orchestration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Byte-stream orchestration

## Scope

The independent `orchestrator` crate drives request-byte lifecycle stages using SEC. This first implementation is planned as an orchestration foundation only: it has no storage/translator processors, provider selection, channels, HTTP integration, decoder implementation, or event serialization. `adapter`, `sec`, and root `router` remain unchanged.

The caller configures a SEC App and creates a fresh Execution per request, optionally inserting request-specific resources. `Orchestrator::new(max_chunk_bytes, max_request_bytes, steps_before_yield, timeout)` requires positive bounds and a nonzero timeout. `run(source, execution).await` owns both arguments and returns `RequestProgress` or `OrchestrationError<I>`. Source items are `Result<Bytes, I>` without blanket Send, Unpin, or static bounds. A run never returns its Execution: failure, timeout, and cancellation dispose of it rather than permit unsafe reuse of interrupted stages.

## Lifecycle

1. Insert empty `RequestChunk` and zero `RequestProgress`; await `RequestStarted` before polling input.
2. Poll one original byte chunk. Skip empty chunks. Reject oversized chunks and total-request overflow before dispatching them.
3. Insert `RequestChunk { bytes, index, offset }` and updated `RequestProgress { chunks, bytes }`. Index and offset are zero-based; progress includes this accepted chunk. Await all `ChunkReceived` processors before reading another source item.
4. Clear the chunk resource to an empty value, releasing the coordinator's payload handle. At clean input EOF, await `RequestCompleted` with final progress and an empty chunk resource, then return progress.

Empty input runs start/completion stages but no chunk stage. Missing stage registrations are no-ops, following SEC semantics. Compatible processors within one stage may run concurrently according to the caller's SEC parallelism configuration. Stages and chunks remain ordered. Processors use `Owned<RequestChunk>` or other owned snapshots for async work; ECS borrow guards must not cross awaits. Processor mutation of progress does not change the coordinator's authoritative counters.

## Memory, backpressure, and failure

The coordinator moves the supplied `Bytes` handle into the current-chunk resource. SEC may clone that handle for owned snapshots; these share the same payload allocation. No copy-from-slice, byte accumulation, re-chunking, or intermediate payload buffer is introduced. Only one chunk invocation is active. Processor-held snapshots remain the processor's responsibility. Bounds apply to visible chunk lengths; a source can supply a small slice backed by a larger allocation, so transport/backing-allocation limits remain the caller's responsibility.

Awaiting a stage applies backpressure directly to input. The coordinator does not read ahead or spawn a task per chunk itself; SEC schedules registered processors. A configurable iteration budget cooperatively self-wakes/yields even for an always-ready stream of empty chunks. The request deadline covers start, input waits, chunk stages, and completion. Codec or processor blocking work cannot be preempted by an async deadline.

Input errors, size violations, stage failures, and timeout return distinct errors. Stage errors identify the lifecycle stage. Failures never invoke successful completion. Cancellation drops input and Execution; no asynchronous abort/cleanup stage is promised, and external effects already performed by processors cannot be rolled back.

## Integration boundary

Future processors can retain original chunks and feed translator input concurrently, but that integration is not present here. It must retain original request bytes, not decoded events; honor bounded downstream buffering; disable fallback on storage failure while continuing live forwarding; and explicitly own HTTP cancellation and store cleanup. Current `Replay` still finishes byte retention before opening readers. This coordinator does not change that contract.

Verify this foundation with `cargo test -p orchestrator`. Tests check lifecycle ordering, independent requests, source ownership/cancellation, shared payload pointers, stage backpressure/concurrency, empty inputs/chunks, limits, errors, and deadlines. No application startup or migrations are needed.
