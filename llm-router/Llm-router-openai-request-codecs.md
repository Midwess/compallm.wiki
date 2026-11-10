# OpenAI request codecs

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → OpenAI request codecs

## Scope and contracts

The adapter implements separate request encoder/decoder pairs for Chat Completions and Responses using the existing text-message event vocabulary. Response JSON/SSE codecs, tools, media, and complete provider compatibility remain outside scope. Provider calls, model resolution, and HTTP handling remain caller responsibilities.

The separate [compatible Chat profile](https://github.com/Midwess/compallm/wiki/Llm-router-compatible-openai-requests) defines function tools and reasoning extensions without broadening these standard codecs.

[Structured output settings](https://github.com/Midwess/compallm/wiki/Llm-router-structured-output) map response_format and text.format through incremental schema events, with explicit mode and field-order constraints.

Public types in `adapter::t2t::openai::request` are `OpenAICompletionRequestDecoder`, `OpenAICompletionRequestEncoder`, `OpenAIResponseRequestDecoder`, and `OpenAIResponseRequestEncoder`. Completion types handle Chat Completions; Response types handle Responses request bodies. Each implements the existing request codec trait and works with the translator's setters and next/translate/flush steps. Nothing is serialized to replay storage.

## Supported request subset

| Format | Accepted body |
| --- | --- |
| Chat Completions | Required nonempty string model; nonempty messages array with role/string content; optional stream boolean, stream_options.include_usage, top_p, and stop. |
| Responses | Required nonempty string model; string input or nonempty role/string-content message array; optional message type:"message", stream boolean, and top_p. |

Roles are system, user, and assistant. Responses string input becomes one user message. Each string produces MessageStarted, TextStarted, bounded TextFragment events, TextEnded, and MessageEnded; empty strings still produce their boundaries. JSON object field order is unrestricted within the deferral limit below. Duplicate keys, missing fields, malformed/truncated JSON, invalid UTF-8 or Unicode escapes, invalid surrogate pairs, and trailing non-whitespace are rejected. Finished requires actual validated source EOF.

Unknown fields and shapes fail explicitly. Developer/tool roles, content-part arrays, Responses instructions/references, tools, media, other sampling controls, and stream:null remain unsupported. Output-token limits follow the contract below. [Streaming configuration](https://github.com/Midwess/compallm/wiki/Llm-router-request-streaming) independently maps stream and Chat usage options without implementing SSE responses.

### Sampling

Optional top_p accepts a finite number from zero through one; null normalizes to omission. Native decoders emit RequestEvent::TopP(f64) once outside messages, at the source field position. OpenAI encoders write supplied values during finalization; Anthropic targets omit them. Missing values remain absent, so provider defaults apply. Values use f64 precision and may be written in scientific notation. Number controls are bounded to 256 source bytes. Model support is caller-owned; the codec does not clamp values or substitute another sampling control. Standard OpenAI does not accept top_k.

### Stopping

Chat accepts stop as a string, an array of up to four nonempty strings, or null. Stop-sequence boundary events carry decoded TextFragment payloads outside messages. Native encoders retain at most 4 KiB of stop text and emit arrays during finalization, mapping Chat stop to Anthropic stop_sequences. Null and empty lists omit stopping. A Responses target rejects active sequences because it has no equivalent parameter; empty lists remain harmless. Target count limits are enforced without truncation. Native Responses input still rejects stop. These parameters do not implement response-side text cutting.

## Streaming and bounds

Decoder `new()` is infallible and also available through Default. Fragment and deferral bounds come from supplied RequestScratch, not codec configuration. The translator sizes both scratch windows from its resolved buffer_bytes (default 16 KiB each). Direct consumers choose scratch capacities. Zero deferred bytes permits only empty role-late content. Role-first text streams regardless of message length. Content before role is retained only within deferred scratch, then emitted in scratch-sized fragments once role arrives. Overflow returns LimitExceeded without collecting the full message.

Parse strings across arbitrary reader boundaries, validating raw UTF-8 and decoding escapes/surrogates incrementally. Keep only bounded fragment/deferred storage, finite grammar/control metadata, and a small scalar carry. Supported keys/roles/types require only bounded control strings; unknown controls fail explicitly. Source/target model identifiers are limited to 1024 UTF-8 bytes. Validate/discard source model bytes incrementally. Each advance consumes at most a bounded source-byte budget or emits one event, with no whole-document/message parsing or event collection.

The [state-only request codecs](https://github.com/Midwess/compallm/wiki/Llm-router-stream-adaptation#adapter-contracts) place decoded fragments and role-late text in caller-owned RequestScratch. Production TextFragment events carry a length referring to scratch, not owned Bytes. Direct codec consumers must retain that scratch until encoding finishes. Unescaping/escaping still writes bytes; this is not zero-copy translation. Reader/request-total size limits remain external.

## Encoding and model selection

Encoder `new(model, configuration)` returns a configuration result. All three provider encoders use this signature with `adapter::t2t::Text2TextTranslatorConfiguration`. Model is nonempty, borrowed for the encoder lifetime, and limited to 1024 UTF-8 bytes. No encoder fragment limit needs matching to the decoder: advance consumes borrowed text incrementally within its work budget. The caller supplies the target model, deliberately overriding the source model. Each provider attempt uses fresh codecs. Callers size scratch through the translator or RequestScratch, not codec constructors.

### Output-token configuration

`Text2TextTranslatorConfiguration { max_output_tokens: u32 }` has Default equal to 32768 tokens (32 * 1024). Values must be positive. This is a fallback, not a cap: an explicit source limit replaces the configured fallback without clamping. Model-specific provider limits remain caller responsibilities.

Chat accepts optional `max_completion_tokens`, including deprecated `max_tokens` as an alias; Responses accepts optional `max_output_tokens`; Anthropic requires `max_tokens`. Reject zero, negative, fractional, exponential, null, nonnumeric, overflowing, duplicate, or conflicting alias values. Decode a supplied limit into `RequestEvent::Configuration` carrying the shared configuration. Configuration events occur only outside messages, at the source field's position, and at most once per request. Missing OpenAI limits leave the encoder's configured fallback intact.

Encode the effective value as Chat `max_completion_tokens`, Responses `max_output_tokens`, or Anthropic `max_tokens`. Emit this field during finalization, after the message array, so source fields arriving after messages remain translatable without buffering content or writing duplicate keys. Preserve the numeric budget across providers; reasoning-token accounting and model capability equivalence are not guaranteed.

Emit canonical JSON with the target model and role/string-content messages (messages for Chat, input with message type for Responses). Finalize token and streaming settings after messages. Preserve message order. Accept one text part per message; reject invalid event order, a second text part, inconsistent pending text, incomplete UTF-8, or invalid finalization. Require at least one completed message. Other provider defaults are not normalized; preserving text does not imply complete cross-API equivalence.

Escape text/model bytes directly into caller output slices, including slices one byte long. Accept retains only event metadata; advance borrows pending text, advances its consumed suffix, and validates UTF-8 while emitting at most 4096 output bytes. Retain constant-size syntax/escape/number-formatting progress, never fragments or serialized bodies. UTF-8 fragments may split a scalar across events. NeedEvent must actually be observed before accept/finish. Errors are terminal. Late validation can follow partial target output; discard failed attempts rather than treating partial bytes as a complete request.

## Verification and references

`cargo test -p adapter --test openai_requests` checks both pairs, cross-format translation, model override, arbitrary input/output boundaries, escaped strings/Unicode, duplicate/unknown fields, deferral overflow, long role-first text streaming, event-order violations, and exact EOF validation. `cargo test -p adapter --test output_token_configuration` checks all nine protocol pairings, default/custom fallback, explicit limits before/after messages, deprecated Chat aliases, invalid values, and configuration-event ordering. No HTTP calls, migrations, or application startup are required.

Protocol sources: [Chat request reference](https://platform.openai.com/docs/api-reference/chat/create), [Responses request parameters](https://github.com/openai/openai-python/blob/main/src/openai/types/responses/response_create_params.py), and [Responses easy input messages](https://github.com/openai/openai-python/blob/main/src/openai/types/responses/easy_input_message_param.py). These APIs support more than this explicit subset; model-specific capability support is not implied.
