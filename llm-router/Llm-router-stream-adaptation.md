# Stream adaptation and replay

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Stream adaptation and replay

## Adapter contracts

The independent `adapter` crate owns incremental body translation, not orchestration. `Text2TextRequestStream::new(input, decoder, encoder)` and the equivalent response constructor retain their arguments without polling. Input is `Stream<Item = Result<Bytes, E>>`; construction adds no `Send`, `Unpin`, or `'static` requirement. Input is structurally pinned; codec state is private.

Decoders consume byte prefixes and return one neutral event, request more input, or finish. Finishing requires validated input EOF, including rejection of trailing invalid data. Encoders accept one event at a time and write into caller-provided bounded slices. They retain partial-event state and explicitly request another event or finish. Request and response event types are distinct. The initial vocabulary is text-only scaffolding, not a complete provider-neutral schema; unsupported semantics must fail explicitly.

The pull-driven driver drains encoder work before reading more input. It limits output chunk size and codec steps per poll, self-waking when its work budget expires. Input errors and codec-contract failures yield one error and terminate the stream. Source EOF is validated before encoder finalization. Bytes already yielded cannot be recalled. Each codec call must perform bounded work; the polling budget cannot preempt a blocking codec.

Driver limits do not bound all memory: the input can supply a large backing allocation, and codecs must independently bound retained fragments, nesting, metadata, and deferred fields. Arbitrary JSON ordering may require deferral; overflow rejection versus codec-level spooling remains unresolved. Whole conversations, event collections, and large tool arguments must not be accumulated in RAM.

The driver and minimal events are foundation work. Production OpenAI/Anthropic JSON and SSE codecs, semantic hook composition, concrete replay backends, background workers, and HTTP fallback are not implemented by this scaffold. No general protocol-pair compatibility is promised.

## Processing and replay ownership

`Text2TextRequestTranslator` owns the original input, injected `ReplayStore`, source decoder factory, and translation limits. The store defines asynchronous ordered append, seal, independent reader creation at byte zero, and abort/cleanup. Implementations may use bounded memory, disk, or remote storage. Seal means a complete replay is available, not necessarily crash durability. Reader types own their read lifetime without borrowing the translator. Backends define cleanup while readers exist and must report eviction or expiry as errors rather than successful truncated EOF.

The initial implementation retains the whole upload through incremental append calls before starting any provider attempt. No task is spawned, and no complete-body collection is performed by the translator. Storage backends must impose capacity limits; callers impose upload deadlines. This increases first-attempt latency. Concurrent live forwarding and retention require a separate request-owned ingestion driver and remain planned, not an implicit guarantee of this API.

`start_attempt(encoder)` seals retention once, opens a fresh reader, and constructs a fresh source decoder. Only one returned attempt stream may be alive; callers cancel/join the HTTP attempt and drop its body before requesting another. A canceled or failed retention operation poisons the translator so partial bytes cannot be sealed or retried. Explicit asynchronous `close` aborts/releases storage and can be retried after cleanup failure; Drop cannot promise asynchronous cleanup. Reader-open failures leave sealed retention available for another attempt.

Client protocol stays fixed; request encoder and response decoder follow the selected provider. `Text2TextResponseTranslator` owns a client-encoder factory and creates a fresh response stream from each provider body and decoder. It neither replays responses nor transfers a failed attempt's decoder state. A partially consumed stream cannot be reconnected to another provider. Different concrete adapter types can be erased at the HTTP integration boundary.

The supervisor owns response commitment, status, headers, pooled HTTP clients, credentials, deadlines, retry eligibility, and attempt-local ECS executions. Never silently restart after committing a response. Canceled SEC executions are discarded. Replay does not guarantee exactly-once provider processing or billing.

Required ECS processing completes before forwarding; background effects need bounded workers and completion barriers rather than blocking writes in `poll_next`. Raw-byte hooks cannot assume semantic JSON boundaries. ECS guards must not cross asynchronous waits. Concrete backends, exact capacity limits, eligible failures, attempt limits, and durability remain consumer requirements. The root `router` crate is unchanged.

## Axum forwarding example

`cargo run -p adapter --example axum_forward` runs an isolated loopback server on port 3000. Configure `ANTHROPIC_API_KEY` and `ANTHROPIC_MODEL`; optional `ANTHROPIC_URL` selects a complete Messages endpoint (HTTPS, or HTTP on loopback for local verification). No application startup or migrations are involved. `POST /translate` accepts JSON with `model` and a nonempty `messages` array; each message has only `role` (`user` or `assistant`) and string `content`. Optional `stream` must be false. Typed target properties supply the target model and 256-token limit. Unknown/duplicate fields, system messages, tools, multimodal content, and streaming model responses are rejected rather than silently dropped.

The handler uses typed target properties, `Body::into_data_stream`, `Text2TextRequestTranslator`, and `reqwest::Body::wrap_stream`. A temporary-file replay implementation caps uploads at 8 MiB. The demonstration decoder buffers at most one 64 KiB JSON value/message, never the complete conversation; larger individual messages are rejected. This is intentionally a bounded-object example, not the fragment-level production codec planned above. A validation pass over the replay file runs before provider dispatch so unsupported input returns a client error without sending a partial provider request. A fresh pass then produces the translated request on demand. Temporary files use private, unique handles with drop cleanup; request/upload and provider timeouts bound work. Admission is capped to eight concurrent handlers.

The server returns the provider's status and response byte stream unchanged, forwarding only content type. It is not an OpenAI-compatible response endpoint and has no fallback, authentication, or production admission policy. Redirects and automatic retries are disabled. Credentials come only from configured server state; errors do not expose provider bodies or secrets. Example support code and tests do not change the library's protocol guarantees.
