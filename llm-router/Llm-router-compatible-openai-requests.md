# Compatible OpenAI requests

[LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) / Compatible OpenAI requests

## Contract and scope

CompatibleOpenAIRequestDecoder and CompatibleOpenAIRequestEncoder are planned request codecs in adapter::t2t::openai::request. They implement the existing request traits and translator step API. Decoder new() is infallible; encoder new(model, configuration) borrows the target model and validates its 1024-byte bound and positive output-token fallback. No codec constructor takes buffer limits. Standard OpenAI/Anthropic codecs keep their existing subsets. Responses and SSE response translation are outside this increment.

The compatible profile accepts Chat-style messages with function tools and reasoning extensions documented by [OpenRouter](https://openrouter.ai/docs/guides/best-practices/reasoning-tokens). It does not claim universal OpenAI-compatible provider support. Callers select endpoints and model capabilities; the codec performs no model lookup, network calls, tool execution, or credential inspection.

## Supported body

Require a nonempty model and nonempty messages array. Accept optional stream:false, tools, tool_choice, parallel_tool_calls, and a positive u32 max_completion_tokens or deprecated max_tokens alias, never both. The encoder replaces the source model, writes stream:false, and finalizes the effective max_completion_tokens after the other fields. Explicit source token limits override configuration. Unknown request fields and streaming are rejected, not silently discarded.

Message roles are system, developer, user, assistant, and tool. Content may be a string or an array of text parts {type:"text",text}; assistant tool/reasoning turns may omit content or use null. Tool messages require tool_call_id and nonnull text content. Assistant tool_calls contain nonempty id, type:"function", and function:{name,arguments}, with arguments carried as a string. Preserve identifiers, order, argument bytes, and text results; do not invent IDs, execute calls, repair missing results, or keep an unbounded call-ID registry. Conversation-level call/result pairing is a caller responsibility.

Function tools have type:"function" and function:{name,description?,parameters?,strict?}. Strict is boolean or null. Parameters is a JSON object whose nested values stream without schema interpretation or normalization. Tool selection supports auto, none, required, and a named function selector. Provider-hosted/custom tools, media, and legacy function_call/function messages are unsupported.

Assistant history supports nullable reasoning and reasoning_content strings, plus reasoning_details records. Known record types are reasoning.summary (summary), reasoning.text (text with optional signature), and reasoning.encrypted (data), with optional id, format, and nonnegative integer index. Preserve nulls, empty strings, opaque data, and record sequence. Duplicate aliases for plaintext reasoning are rejected to avoid ambiguous duplication. Generation-effort/budget controls remain outside scope.

## Events and memory

Extend the shared request vocabulary with structured field/container/scalar boundaries. TextFragment continues to carry a decoded payload length into translator-owned scratch, including string, schema-key, and number fragments. Typed field identifiers keep supported tool and reasoning fields explicit; arbitrary schema keys use streamed key boundaries. Encoders validate event ordering rather than trust hand-built events. The compatible encoder also accepts the existing text-message event subset.

Decoders validate UTF-8, JSON escapes/surrogates, number grammar, required fields, role restrictions, duplicate typed keys, and trailing input. Typed control keys and values use bounded inline storage. General schema keys and strings do not. Nesting is capped at 64 containers. Schema validation is syntactic; duplicate arbitrary schema keys are preserved. Calls, schemas, messages, and reasoning blobs are never collected in RAM. Field order is unrestricted because structured events preserve fields rather than delaying complete objects until metadata arrives. A late validation error can follow partial output, so discard failed attempts.

## Reasoning compatibility and verification

Reasoning summaries, text, and opaque continuity data remain distinct. The automatic cross-protocol rule is to preserve supported representations and omit incompatible reasoning without fabricating signatures or ordinary text. This compatible pair preserves the supported extension representations; model/account-level compatibility still needs caller-provided route knowledge. A format label is not proof that another backend accepts a blob. Cross-native reasoning mapping is not implemented by this pair, and older encoders reject unsupported structured events rather than lose tools. Retain original replay bytes independently.

Tests cover tool declarations/calls/results, all supported reasoning forms, schema nesting, arbitrary input splits and one-byte output, malformed bodies/events, model/token overrides, large payload streaming, and cancellation/scratch reuse. No migrations, startup, or provider calls are needed.
