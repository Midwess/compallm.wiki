# Stream adaptation and replay

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Stream adaptation and replay

## Adapter contracts

The independent `adapter` crate owns incremental body translation, not orchestration. `Text2TextRequestStream::new(input, decoder, encoder)` and the equivalent response constructor retain their arguments without polling. Input is `Stream<Item = Result<Bytes, E>>`; construction adds no `Send`, `Unpin`, or `'static` requirement. Input is structurally pinned; codec state is private.

Decoders consume byte prefixes and return one neutral event, request more input, or finish. Finishing requires validated input EOF, including rejection of trailing invalid data. Encoders accept one event at a time and write into caller-provided bounded slices. They retain partial-event state and explicitly request another event or finish. Request and response event types are distinct. The initial vocabulary is text-only scaffolding, not a complete provider-neutral schema; unsupported semantics must fail explicitly.

The pull-driven driver drains encoder work before reading more input. It limits output chunk size and codec steps per poll, self-waking when its work budget expires. Input errors and codec-contract failures yield one error and terminate the stream. Source EOF is validated before encoder finalization. Bytes already yielded cannot be recalled. Each codec call must perform bounded work; the polling budget cannot preempt a blocking codec.

Driver limits do not bound all memory: the input can supply a large backing allocation, and codecs must independently bound retained fragments, nesting, metadata, and deferred fields. Arbitrary JSON ordering may require deferral; overflow rejection versus codec-level spooling remains unresolved. Whole conversations, event collections, and large tool arguments must not be accumulated in RAM.

The driver and minimal events are foundation work. OpenAI/Anthropic JSON and SSE codecs, semantic hook composition, replay storage, background workers, and provider fallback are not implemented by this scaffold. No protocol-pair compatibility is promised.

## Processing and replay ownership

The planned consumer supervisor retains original client bytes before provider translation. Request-owned ingestion continues when a failed attempt stops consuming. Required retention uses byte-bounded queues, backpressure, ordered writes, upload limits, and explicit spool completion. Queue acceptance is not disk durability. Required ECS processing completes before forwarding; background effects use bounded workers and completion barriers rather than blocking writes in `poll_next`. Raw-byte hooks cannot assume semantic JSON boundaries. ECS guards must not cross asynchronous waits.

For initial fallback, cancel and join the failed attempt, finish retaining the upload, then open a reader at byte zero. Construct fresh decoder/encoder state and provider-specific model/options for every attempt. Client protocol stays fixed; request encoder and response decoder follow the selected provider. A partially consumed adapter cannot be reconnected to another provider. Different concrete adapter types can be erased at the HTTP integration boundary.

The supervisor owns response commitment, status, headers, pooled HTTP clients, credentials, deadlines, retry eligibility, and attempt-local ECS executions. Never silently restart after committing a response. Canceled SEC executions are discarded. Replay does not guarantee exactly-once provider processing or billing.

Temporary-file replay is the proposed initial storage. Storage implementation, cleanup/cancellation behavior, exact capacity limits, eligible failures, attempt limits, and durability remain consumer requirements to settle before implementing fallback. The root `router` crate is unchanged.
