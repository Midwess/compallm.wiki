# Request streaming configuration

[LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) / Request streaming configuration

## Contract

Standard OpenAI Chat, Responses, compatible Chat (copenai), and Anthropic Messages request codecs support streaming configuration. It configures the upstream response mode, not the way a request body is read. SSE response decoding, event translation, HTTP content types, cancellation, and client response commitment remain outside scope.

RequestEvent::Streaming { stream: bool, include_usage: Option<bool> } carries the settings directly, outside messages and at most once. Codecs store these fields alongside their other request state. The default is false with no explicit usage option. Native decoders emit the event at root completion when stream or Chat stream_options was supplied, after validating their combination regardless of field order. Missing fields leave the encoder's nonstreaming default unchanged. Streaming fields and Text2TextTranslatorConfiguration.max_output_tokens remain independent, so updating either cannot reset the other.

Compatible Chat continues to use typed structured events for the body, including streaming fields. Its encoder resolves those fields independently from token limits. Existing native text events, including Streaming, remain accepted by the compatible encoder; this does not implement the reverse structured-to-native mapping.

## Fields and validation

All four formats accept stream:true or stream:false; null and other values are rejected. Chat and copenai also accept stream_options:null or an object with optional boolean include_usage. Null means no options; an empty object is allowed only with stream:true. Every nonnull options object requires stream:true, even when include_usage is false. Reject duplicate keys, unknown options, nonboolean include_usage, and malformed/truncated JSON. Arbitrary ordering of stream, options, token settings, and messages remains supported within existing message-deferral rules.

Chat targets write stream_options only for an explicit include_usage value, preserving true or false. Empty/null options normalize to omission. Responses and Anthropic targets write stream but no Chat-only stream_options. They report usage through their native response protocols; include_usage:false cannot disable that native behavior. Responses include_obfuscation and other native stream options are not covered and remain explicitly unsupported.

Encoders emit stream and applicable usage settings during finalization, after messages and the token limit, rather than writing a fixed false header. Late source settings therefore require no body buffering or duplicate output keys. Direct callers provide Streaming once outside messages; reject duplicate or invalid settings and unfinished messages. Caller-selected upstream/client mode overrides remain a separate integration concern.

## Bounds and verification

Parsing uses fixed boolean/options state with existing scratch, transport buffers, and work bounds. No conversation, event list, or serialized options buffer is collected. EOF validation precedes output finalization; failed attempts may have already written partial bytes and must be discarded. Replay retains original request bytes only.

Run cargo test -p adapter --test request_streaming --test request_scratch. Tests exercise native protocol pairings, compatible Chat round trips and native-to-compatible encoding, settings before/after messages, one-byte boundaries, true/false/null/empty options, duplicate and conflicting fields, token-budget independence, direct encoder guards, and allocation-free processing. No provider calls, application startup, or migrations are required.
