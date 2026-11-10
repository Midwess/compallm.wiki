# Anthropic request codecs

[LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) / Anthropic request codecs

## Scope and decision

Anthropic Messages request codecs use existing text-message events and bounded incremental JSON machinery shared with OpenAI. The adapter implements this text-only subset. Response/SSE, HTTP, credentials, tools, media, and full API compatibility remain outside scope.

Public types are `adapter::t2t::anthropic::request::MessagesRequestDecoder` and `MessagesRequestEncoder`. They implement existing request codec traits and work with the translator's next/translate/flush loop.

## Supported input

Require nonempty string `model`, positive integer `max_tokens` within `u32`, and nonempty `messages` array. Messages have `role` equal to `user` or `assistant` and string `content`. Optional `stream` must be false. Optional top-level `system` is a string translated into one leading system message, including boundaries for empty text.

Object field order is unrestricted except that `system`, when present, must precede `messages`. This restriction avoids retaining a conversation to reorder system events. Content preceding its role is accepted within the configured decoded-text deferral limit. Consecutive user or assistant messages are preserved; provider-side merging/defaults are not normalized.

Reject duplicate keys, missing fields, unknown fields, content-block arrays, message-level system roles, tools, media, sampling settings, streaming, malformed/truncated JSON, invalid Unicode, and trailing non-whitespace. Completion requires validated source EOF. Late errors can follow partial target output; callers must discard failed attempts.

## Encoding and configuration

Decoder `new(fragment_bytes, deferred_text_bytes)` requires positive fragment bound; zero deferral permits only empty content before role. Encoder `new(model, max_tokens, fragment_bytes)` requires nonempty target model, positive `max_tokens`, and positive fragment bound. Model identifiers are limited to 1024 UTF-8 bytes.

The neutral vocabulary carries text and roles, not model or generation settings. Decoders validate source model and `max_tokens`; callers deliberately select target model and token budget through encoder configuration. Source `max_tokens` is not preserved automatically, including Anthropic-to-Anthropic translation. Callers needing preservation must supply the same value externally. OpenAI encoders have no token-budget setting, so Anthropic-to-OpenAI translation requires caller acceptance of that policy.

Emit canonical Messages JSON with configured model, `max_tokens`, `stream:false`, optional leading `system`, and role/string-content `messages`. Accept at most one system message before conversation messages, and one text part per message. Require at least one completed user/assistant message. Reject misplaced system messages and malformed event order.

## Bounds and verification

Share incremental string unescaping, UTF-8 validation, JSON escaping, and message state machines with OpenAI. Retain bounded fragments, bounded role-late text, constant-size parser state, and bounded model configuration; never collect whole messages, conversations, or event lists. Decoder advance consumes at most 4096 source bytes or emits one event. Encoder advance emits at most 4096 bytes and supports one-byte output slices. Fragments may split UTF-8 scalars.

NeedEvent must precede encoder accept/finish. Errors are terminal. Fresh attempts require fresh codecs. Transport buffers do not bound codec-owned fragments or reader-internal storage; total request limits remain caller responsibilities.

Run `cargo test -p adapter --test anthropic_requests` for round trips, cross-provider translation, system handling, token-budget override, arbitrary boundaries, Unicode, malformed input, limits, and event-order failures. No HTTP calls, migrations, or startup required.

Protocol reference: [Anthropic Messages API](https://platform.claude.com/docs/en/api/messages/create). The API supports more than this string-content subset.
