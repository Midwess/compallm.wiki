# Compatible OpenAI requests

[LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) / Compatible OpenAI requests

## Contract and scope

CompatibleOpenAIRequestDecoder and CompatibleOpenAIRequestEncoder implement the request traits and translator step API in adapter::t2t::copenai::request. The copenai protocol folder is a sibling of openai and anthropic; shared events, scratch, and JSON primitives remain in request. Decoder new() is infallible; encoder new(model, configuration) borrows the target model and validates its 1024-byte bound and positive output-token fallback. No codec constructor takes buffer limits. Standard OpenAI/Anthropic codecs keep their existing subsets. Responses and SSE response translation are outside this increment.

The compatible profile accepts Chat-style messages with function tools and reasoning extensions documented by [OpenRouter](https://openrouter.ai/docs/guides/best-practices/reasoning-tokens). It does not claim universal OpenAI-compatible provider support. Callers select endpoints and model capabilities; the codec performs no model lookup, network calls, tool execution, or credential inspection.

[Structured output settings](https://github.com/Midwess/compallm/wiki/Llm-router-structured-output) add response_format and the optional provider.require_parameters gate without collecting schemas. Other provider-routing preferences remain unsupported.

## Supported body

Require nonempty model and messages. Accept a stream boolean, stream_options.include_usage, tools, tool_choice, parallel_tool_calls, and positive u32 max_completion_tokens or deprecated max_tokens, never both. The encoder replaces the model and finalizes token and [streaming configuration](https://github.com/Midwess/compallm/wiki/Llm-router-request-streaming) after other fields. Explicit token limits override configuration. Unknown fields/options are rejected. SSE response translation remains unimplemented.

Sampling fields are optional. top_p accepts a finite number from zero through one, with null normalized to omission. It uses f64 precision and is emitted during finalization independently from token and streaming settings. top_k accepts an integer from zero through u32::MAX; zero disables its token filter. Preserve top_k without converting it to top_p or inventing a default when absent. Model/backend support is caller-owned: selecting this profile does not prove a model accepts top_k. See the [compatible API parameter reference](https://openrouter.ai/docs/api-reference/parameters#top-k). Standard OpenAI codecs do not accept top_k; Anthropic targets omit supported TopP events. Existing structured-to-native translation limitations remain unchanged.

Optional stop accepts a string, null, or an array of up to four nonempty strings, totaling at most 4 KiB of decoded text. Compatible structured events preserve this field's source shape and order, including empty arrays and null. Native stop-boundary events are also accepted by the compatible encoder; they normalize active stops to arrays during finalization and omit disabled stops. Limits bound stop metadata without buffering conversations. Model support remains caller-owned. Existing compatible-to-native event limitations still apply.

Message roles are system, developer, user, assistant, and tool. Content may be a string or an array of text parts {type:"text",text}; assistant tool/reasoning turns may omit content or use null. Tool messages require tool_call_id and nonnull text content. Assistant tool_calls contain nonempty id, type:"function", and function:{name,arguments}, with arguments carried as a string. Preserve identifiers, order, argument bytes, and text results; do not invent IDs, execute calls, repair missing results, or keep an unbounded call-ID registry. Conversation-level call/result pairing is a caller responsibility.

Function tools have type:"function" and function:{name,description?,parameters?,strict?}. Strict is boolean or null. Parameters is a JSON object whose nested values stream without schema interpretation or normalization. Tool selection supports auto, none, required, and a named function selector. Provider-hosted/custom tools, media, and legacy function_call/function messages are unsupported.

Assistant history supports nullable reasoning and reasoning_content strings, plus reasoning_details records. Known record types are reasoning.summary (summary), reasoning.text (text with optional nullable signature), and reasoning.encrypted (data), with optional nullable id, string format, and u32 index. Preserve nulls, empty strings, opaque data, and record sequence. Duplicate aliases for plaintext reasoning are rejected. An assistant turn without nonnull content needs calls or nonnull reasoning history. Generation-effort/budget controls remain outside scope.

## Events and memory

Extend the shared request vocabulary with structured field/container/scalar boundaries. TextFragment continues to carry a decoded payload length into translator-owned scratch, including string, schema-key, and number fragments. Typed field identifiers keep supported tool and reasoning fields explicit; arbitrary schema keys use streamed key boundaries. Encoders validate event ordering rather than trust hand-built events. The compatible encoder also accepts the existing text-message event subset.

Decoders validate UTF-8, JSON escapes/surrogates, number grammar, required fields, role restrictions, duplicate typed keys, and trailing input. Typed keys use at most 64 decoded bytes; control values, names, and call identifiers use at most 256. General schema keys and payload strings stream without that control bound. Nesting is capped at 64 containers. Schema validation is syntactic; duplicate arbitrary schema keys are preserved. Calls, schemas, messages, and reasoning blobs are never collected in RAM. Field order is unrestricted because structured events preserve fields rather than delaying complete objects until metadata arrives. Discard attempts with late validation errors.

## Reasoning compatibility and verification

Reasoning summaries, text, and opaque continuity data remain distinct. The automatic cross-protocol rule is to preserve supported representations and omit incompatible reasoning without fabricating signatures or ordinary text. This pair preserves its supported extension representations; model/account compatibility still needs caller-provided route knowledge. A format label does not prove backend acceptance. Cross-native mapping/filtering remains unimplemented. The compatible decoder emits structured events for the whole body; older native encoders reject them even for text-only bodies rather than lose tools. Standard text decoders can target the compatible encoder. Retain original replay bytes independently.

Run cargo test -p adapter --test compatible_openai_requests --test request_scratch. Tests cover tool declarations/calls/results, reasoning forms, nesting, arbitrary splits, one-byte output, malformed bodies/events, model/token overrides, large payload streaming, zero processing allocations, and cancellation. No migrations, startup, or provider calls are needed.
