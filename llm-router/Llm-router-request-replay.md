# Request replay

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Request replay

## Scope and contracts

The solution separates request decoding from encoding so fallback can change provider and model without replaying provider-specific output. Event decoding, replay, and the ECS request pipeline are implemented as a scaffold; production provider codecs, persistent backends, and HTTP fallback remain outside it.

`adapter::t2t::request::decode` turns byte input into an incremental `RequestEvent` stream. The function and decoding stream live beside `RequestDecoder` in `decoder.rs`; the encoding stream lives beside `RequestEncoder` in `encoder.rs`. One decoder survives the entire input, including transport chunk boundaries. `Text2TextRequestTranslator::forward_events` encodes events into a byte sink with the translator's reusable output scratch. Existing byte-to-byte `forward` remains supported. Response forwarding is unchanged.

Events contain provider-neutral content and bounded fragments, never a resolved provider model name. Provider/model selection belongs to each attempt's encoder configuration. The initial vocabulary is message/text events; unsupported tools and provider-specific semantics fail explicitly until their neutral contracts exist. No whole conversation, large message, or tool argument collection is allowed.

## Retention and framing

`adapter::t2t::request::replay::RequestReplay` owns event-retention lifecycle, not input or encoding. It lives in `t2t/request/replay.rs` with `RequestReplayError` and `RetentionStatus`; its text-to-text framing stays private in `t2t/request/replay/framing.rs`. The generic byte-based `Replay`, `ReplayError`, and `ReplayStore` remain in root `replay.rs`, without a dependency on text-to-text events. Request replay wraps that byte-storage backend contract using versioned event frames. The original-byte API remains unchanged. The `NRS1` format prefixes each bounded payload with a tag and big-endian 32-bit length. Readers reject unknown versions/tags, oversized lengths, invalid ordering, incomplete frames, and missing completion markers. They validate backend EOF after the completion marker and reconstruct events incrementally without loading the retained body.

Retention states distinguish Recording, Ready, Disabled, and Closed. Mark writes/sealing unavailable before awaiting them so cancellation cannot expose partial data. Only validated input completion and successful marker write/seal make retention Ready. Readers start from event zero and are available only when Ready. Backend failures, capacity exhaustion, canceled writes, or input failure make retention unavailable. Cleanup is explicit, retryable, and never turns disabled retention back into Ready. Drop cannot guarantee async cleanup.

The store enforces retained-byte capacity; decoding enforces fragment size, message/text event ordering, and cooperative polling. Decoded fragments are copied into separate allocations so queued events do not retain arbitrarily large transport backing allocations. `PipelineLimits` requires positive input-byte, fragment, channel-capacity, output-chunk, and polling bounds plus request/storage timeouts. The request deadline covers ingestion, encoding, sink backpressure, and retention; each append/seal operation also has a storage timeout. Storage timeout disables fallback, just like storage failure. Consumers select these values; there are no integration defaults.

## ECS integration

The separate `adapter-sec` crate depends on `adapter` and `sec`; neither gains a dependency on the integration. Root `router` remains unchanged. One request pipeline owns input progress and retention; each provider attempt owns its encoder, output sink, and selected model.

`RequestPipeline::new(store, limits).run(source, decoder_factory, target_sink, encoder).await` returns separate input, forwarding, retention, and storage-error outcomes. `report.replay_ready()` reports complete retention, not retry permission or HTTP completion. `pipeline.replay_mut()` provides fresh event readers and explicit cleanup. Backend and encoder futures are driven by the caller; ECS tasks exchange owned events and acknowledgments over bounded channels. Backend futures need not be `Send`. Canceling a run drops its Execution and disables incomplete retention.

After decoding an event, dispatch `RequestEventReceived`. Two independent processors append the event to replay storage and send it into a bounded event channel. Run encoding concurrently with ingestion; awaiting channel delivery without driving the encoder would deadlock. Await both processor branches before dispatching another event. This preserves ordering and bounds outstanding work. Stage completion confirms storage attempt and channel acceptance, not provider delivery. Resource access is declared compatible; async operations use owned snapshots, not ECS borrow guards across awaits. One event invocation is active per request. Execution cancellation requires disposal of that Execution.

Storage append or seal failure disables fallback for that request but does not fail its forwarding stage. Report the storage error separately; skip future writes, retain no replay-ready partial data, and defer cleanup rather than block forwarding on cleanup. Provider or encoder failure stops that attempt; if retention is still viable, stop feeding its channel and continue bounded input decoding/storage through EOF. If retention is disabled, stop unnecessary ingestion. Input errors remain fatal and prevent replay readiness.

When the request completes, callers inspect both forwarding outcome and retention status. A provider failure permits fallback only after Ready and after the supervisor confirms retry eligibility and no committed response. Each fallback opens a fresh event reader and uses a fresh encoder with the new provider/model. Replay bypasses retention and once-per-request persistence. HTTP cancellation/joining, retry limits, and response commitment remain external; this crate does not select providers or open network connections.

## Verification

Tests cover chunk-split decoding, bounded frames, round-trip replay, validated EOF, per-attempt model encoding, concurrent event branches, backpressure, cancellation, early attempt failure with completed retention, and append/seal failures that preserve live forwarding while prohibiting fallback. Backend cleanup failure must not restore readiness. No migrations or application startup are needed.

Run `cargo test -p adapter --test request_replay` and `cargo test -p adapter-sec --test pipeline` for these contracts. Test backends have fixed capacities; they are not persistent production stores.
