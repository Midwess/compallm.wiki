# Byte-stream orchestration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Byte-stream orchestration

## Scope

The consuming application owns the request-byte lifecycle loop and invokes SEC directly. No separate orchestration crate is required. `hecs` holds resources, SEC schedules processors, and the consumer loop drives input, lifecycle ordering, backpressure, deadlines, and cancellation. Byte-stream orchestration and storage/translation wiring remain planned, not implemented. `adapter`, `sec`, and root `router` remain unchanged.

## Lifecycle

Configure a SEC App once and create a fresh Execution per request. A small consumer-owned async function reads an original byte chunk, inserts its `Bytes` handle as a request resource, and awaits the configured chunk-processing stage before reading another item. Compatible processors can run concurrently within that stage; chunks remain ordered. Source errors or failed stages stop the loop. Successful completion requires clean EOF and completed processing.

Lifecycle labels and request-resource types belong to the consumer rather than a shared orchestration API. Async processors use owned snapshots; ECS borrow guards must not cross awaits. The consumer must dispose of an Execution interrupted by cancellation rather than attempt to resume its stages.

## Memory, backpressure, and failure

Move the original `Bytes` handle into the resource. Cloned handles share its payload allocation; do not add payload copies, accumulation buffers, or event serialization for fan-out. Release the current resource's payload handle after processing. Processors must bound retained snapshots. Visible chunk-length bounds do not bound a larger backing allocation supplied by the transport.

The loop owns chunk/request size bounds, cooperative yielding for always-ready input, and a request deadline covering input and stages. Awaiting processing applies backpressure to input. Blocking processor work cannot be preempted by an async deadline.

Failures must not invoke successful completion. Cancellation drops owned input and the Execution; asynchronous store or HTTP cleanup requires explicit supervision. External effects already performed by processors cannot be rolled back.

## Integration boundary

Future processors may retain original chunks and feed translator input concurrently. That integration must use bounded downstream buffering and drive translation concurrently with ingestion. Storage failure disables fallback while live forwarding continues. Replay retains request bytes, never decoded events. Current `Replay` completes retention before opening readers; choosing a consumer-owned loop does not change that API or implement live retention.
