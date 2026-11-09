# OpenAI request codecs

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → OpenAI request codecs

## Scope and contracts

The adapter has separate request encoder/decoder pairs for Chat Completions and Responses, using the existing text-message event vocabulary. This first increment is planned. Response JSON/SSE codecs, tools, media, and complete provider compatibility remain outside scope. Provider calls, model resolution, and HTTP handling remain caller responsibilities.

Public types in `adapter::t2t::openai::request` are `ChatCompletionsRequestDecoder`, `ChatCompletionsRequestEncoder`, `ResponsesRequestDecoder`, and `ResponsesRequestEncoder`. Each implements the existing request codec trait and works with the translator's setters and next/translate/flush steps. Nothing is serialized to replay storage.

## Supported request subset

| Format | Accepted body |
| --- | --- |
| Chat Completions | Required nonempty string `model`; required nonempty `messages` array of `{role, content}` objects with string content; optional `stream: false`. |
| Responses | Required nonempty string `model`; required `input` as a string or nonempty array of `{role, content}` objects with string content; message `type` may be omitted or `"message"`; optional `stream: false`. |

Roles are system, user, and assistant. Responses string input becomes one user message. Each string produces MessageStarted, TextStarted, bounded TextFragment events, TextEnded, and MessageEnded; empty strings still produce their boundaries. JSON object field order is unrestricted within the deferral limit below. Duplicate keys, missing fields, malformed/truncated JSON, invalid UTF-8 or Unicode escapes, invalid surrogate pairs, and trailing non-whitespace are rejected. Finished requires actual validated source EOF.

Unknown fields and unsupported shapes fail explicitly, never silently disappear. This includes developer/tool roles, content-part arrays, Responses instructions and conversation references, previous responses, tool definitions/calls, media, sampling/token settings, and stream true/null. The vocabulary does not yet preserve their semantics. Supporting these requires focused event/schema decisions, not permissive field dropping.

## Streaming and bounds

Decoder `new(fragment_bytes, deferred_text_bytes)` returns a configuration result. Fragment bytes must exceed zero. Zero deferred bytes permits only empty role-late content. Role-first text streams incrementally regardless of message length. If content precedes role, retain decoded text only up to the caller's deferral allowance, then emit bounded fragments once the role arrives. Overflow returns LimitExceeded without growing to the full message. This resource limit intentionally rejects larger role-late messages; it does not claim unlimited ordering compatibility.

Parse strings across arbitrary reader boundaries, validating raw UTF-8 and decoding escapes/surrogates incrementally. Keep only bounded fragment/deferred storage, finite grammar/control metadata, and a small scalar carry. Supported keys/roles/types require only bounded control strings; unknown controls fail explicitly. Source/target model identifiers are limited to 1024 UTF-8 bytes. Validate/discard source model bytes incrementally. Each advance consumes at most a bounded source-byte budget or emits one event, with no whole-document/message parsing or event collection.

Decoded TextFragment events own bounded Bytes payloads because the neutral event contract requires ownership. Those codec allocations are separate from the translator's two persistent transport buffers. Do not advertise allocation-free codecs or zero-copy unescaping. Reader/request-total size limits remain external.

## Encoding and model selection

Encoder `new(model, fragment_bytes)` returns a configuration result; the model must be nonempty and the fragment bound positive. The caller supplies the resolved target model, overriding the source logical model deliberately. Decoders validate but do not expose the source model in content events. Each new provider attempt uses a fresh configured encoder.

Emit canonical JSON with the configured model, stream false, and an array of role/string-content messages (`messages` for Chat, `input` with message type for Responses). Preserve message order. Accept one text part per message; reject malformed event ordering, a second text part, oversized fragments, incomplete UTF-8 at TextEnded, or invalid finalization. Request completion requires at least one completed message.

Escape text/model bytes directly into caller output slices, including slices one byte long. Retain at most one bounded event and constant-size syntax/escape progress; never collect a complete encoded message/body or allocate a serialized copy of it. UTF-8 fragments may split a scalar; validate incrementally across events. Late input validation can follow partial target output, so callers must discard failed attempts rather than treat partial bytes as a complete request.

## Verification and references

`cargo test -p adapter --test openai_requests` checks both pairs, cross-format translation, model override, arbitrary input/output boundaries, escaped strings/Unicode, duplicate/unknown fields, deferral overflow, long role-first text streaming, event-order violations, and exact EOF validation. No HTTP calls, migrations, or application startup are required.

Protocol sources: [Chat request reference](https://platform.openai.com/docs/api-reference/chat/create), [Responses request parameters](https://github.com/openai/openai-python/blob/main/src/openai/types/responses/response_create_params.py), and [Responses easy input messages](https://github.com/openai/openai-python/blob/main/src/openai/types/responses/easy_input_message_param.py). These APIs support more than this explicit subset; model-specific capability support is not implied.
