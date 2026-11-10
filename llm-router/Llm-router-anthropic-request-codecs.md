# Anthropic request codecs

[LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) / Anthropic request codecs

## Scope and decision

Anthropic Messages request codecs use existing text-message events and bounded incremental JSON machinery shared with OpenAI. The adapter implements this text-only subset. Response/SSE, HTTP, credentials, tools, media, and full API compatibility remain outside scope.

Public types are `adapter::t2t::anthropic::request::AnthropicRequestDecoder` and `AnthropicRequestEncoder`. They handle Messages request bodies, implement existing request codec traits, and work with the translator's next/translate/flush loop.

[Structured output settings](https://github.com/Midwess/compallm/wiki/Llm-router-structured-output) support output_config.format and map native schema constraints to OpenAI strict mode. Schema-free JSON mode is unsupported on this target.

## Supported input

Require nonempty model, positive u32 max_tokens, and nonempty messages with user/assistant roles and string content. Optional stream is boolean. Top-level system is a string translated into one leading system message, including empty-text boundaries.

Optional stop_sequences is an array of nonempty strings. The codec bounds it to 32 entries and 4 KiB of decoded text per request. Native decoders emit stop-list/string boundaries with scratch-backed TextFragment payloads. Encoders retain this bounded metadata while messages stream, then emit stop_sequences during finalization. Empty lists normalize to omission. Chat targets map the field to stop and enforce their four-sequence limit without truncation. Responses targets reject active sequences. This accepts stop settings before or after messages, including between system and messages, without collecting the conversation.

Object field order is unrestricted except that `system`, when present, must precede `messages`. This restriction avoids retaining a conversation to reorder system events. Content preceding its role is accepted within the configured decoded-text deferral limit. Consecutive user or assistant messages are preserved; provider-side merging/defaults are not normalized.

Reject duplicates, missing/unknown fields, content-block arrays, message-level system roles, tools, media, sampling, stream:null, malformed/truncated JSON, invalid Unicode, and trailing invalid data. Completion requires validated EOF. Discard failed partial attempts. [Streaming settings](https://github.com/Midwess/compallm/wiki/Llm-router-request-streaming) preserve the stream boolean; Chat-only usage options are omitted on this target. SSE response translation remains separate.

## Encoding and configuration

Decoder `new()` is infallible and also available through Default. Supplied scratch determines fragment and role-late capacities. The translator sizes each window from buffer_bytes, defaulting to 16 KiB; direct consumers choose RequestScratch capacities. Encoder `new(model, configuration)` takes Text2TextTranslatorConfiguration, matching both OpenAI encoders, without a duplicate fragment limit. Require nonempty target model and positive configuration.max_output_tokens. Model identifiers remain limited to 1024 UTF-8 bytes.

Source `max_tokens` is preserved through `RequestEvent::Configuration`, mapping it to the target API's output-token field. `Text2TextTranslatorConfiguration.max_output_tokens` defaults to 32768 and supplies a fallback when an OpenAI source omits its limit; explicit source limits replace that fallback. Encode the budget after the messages array so late source fields need no conversation buffering. See [shared output-token configuration](https://github.com/Midwess/compallm/wiki/Llm-router-openai-request-codecs#output-token-configuration) for validation, aliases, and event ordering. Source model is still validated and deliberately replaced by the target model.

Emit canonical Messages JSON with target model, optional leading system, and role/string-content messages. Finalize max_tokens and stream after messages. Accept one leading system message and one text part per message. Require at least one completed user/assistant message. Reject misplaced system messages and invalid event order.

Anthropic encoding omits TopP sampling events from other request decoders. Its native decoder still rejects sampling fields; no temperature, top_p, or top_k is sent to this target. Omitting a setting uses the provider's default and does not preserve a nondefault sampling effect.

## Bounds and verification

Share incremental string unescaping, UTF-8 validation, JSON escaping, and message state machines with OpenAI. [State-only codecs](https://github.com/Midwess/compallm/wiki/Llm-router-stream-adaptation#adapter-contracts) put bounded fragments and role-late text in translator-owned scratch. Codecs retain constant-size parser/serializer state and borrow target model configuration; never collect whole messages, conversations, or event lists. Decoder advance consumes at most 4096 source bytes or emits one event. Encoder advance consumes a borrowed text suffix and emits at most 4096 bytes, supporting one-byte output slices. Fragments may split UTF-8 scalars.

NeedEvent must precede encoder accept/finish. Errors are terminal. Fresh attempts require fresh codecs. Scratch bounds decoded fragments and deferred text; total request limits and reader-internal storage remain caller responsibilities.

Run `cargo test -p adapter --test anthropic_requests` for round trips, cross-provider translation, system handling, token-budget preservation and fallback, arbitrary boundaries, Unicode, malformed input, limits, and event-order failures. No HTTP calls, migrations, or startup required.

Protocol reference: [Anthropic Messages API](https://platform.claude.com/docs/en/api/messages/create). The API supports more than this string-content subset.
