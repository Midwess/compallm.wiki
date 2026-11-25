# OpenAI request codecs

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → OpenAI request codecs

## Scope and contracts

The codec crate implements separate request encoder and decoder pairs for Chat Completions and Responses. Response JSON and SSE codecs, media input, and complete provider compatibility remain outside scope. Provider calls, model resolution, and HTTP handling stay with the caller.

The separate [compatible Chat profile](https://github.com/Midwess/compallm/wiki/Llm-router-compatible-openai-requests) defines function tools and reasoning extensions without broadening these standard codecs.

[Structured output settings](https://github.com/Midwess/compallm/wiki/Llm-router-structured-output) cover the response format modes of each protocol.

Public types live in `codec::llm::text::openai::request`: `OpenAICompletionRequestDecoder`, `OpenAICompletionRequestEncoder`, `OpenAIResponseRequestDecoder`, and `OpenAIResponseRequestEncoder`. Completion types handle Chat Completions bodies, Response types handle Responses bodies. Each pair works over the shared `TextRequestComponent` vocabulary, so a body decoded by one profile can be encoded for another.

## Supported request subset

| Format | Accepted body |
| --- | --- |
| Chat Completions | Required nonempty string model; nonempty messages array with role, string content, assistant tool calls, and tool results; optional stream boolean, stream_options.include_usage, top_p, stop, reasoning_effort, max_completion_tokens with the deprecated max_tokens alias, tool_choice, parallel_tool_calls, tools, and response_format. |
| Responses | Required nonempty string model; string input or nonempty input array of message, function_call, and function_call_output items; optional stream boolean, top_p, max_output_tokens, tool_choice, parallel_tool_calls, tools, reasoning effort, and text.format. |

Chat roles are system, developer, user, assistant, and tool. A tool message carries its tool_call_id and text result; an assistant message may carry tool calls with an id, a function name, and arguments as JSON text. Responses input items map to the same messages: a message item keeps its role and text, a function_call item becomes an assistant tool call, and a function_call_output item becomes a tool message.

Both decoders reject unknown fields, unknown roles, malformed JSON, and truncated input. Chat accepts one token limit through max_completion_tokens or its deprecated max_tokens alias, and rejects a body that sets both. Chat stop accepts a string, an array of at most four nonempty strings, or null; a Responses body has no stop field. Content parts, media items, temperature, seed, and the sampling and provider routing fields of the compatible profile remain unsupported here, so a body that carries them fails explicitly instead of losing them.

### Tools and tool choice

The shared request vocabulary represents tool arrays as `ToolsStarted`, one `Tool(ToolDefinition)` per entry, and `ToolsEnded`. Decoders enter the array and call `parse_next` for each tool instead of collecting declarations in a vector. Encoders write the boundaries and serialize each borrowed tool separately. Empty arrays retain both boundaries. Tool strings and schema text remain owned; nested tool calls and other collections keep their existing representations.

Tool declarations use the native shape of each format. Chat nests the function definition under a type of function; Responses keeps name, description, parameters, and strict at the top level of the entry. Parameters and schemas keep their JSON text, so a decoded schema is written back unchanged. tool_choice accepts auto, none, required, and one named function, which Chat writes as a nested function object and Responses writes as a flat name. parallel_tool_calls is carried as a boolean.

### Reasoning

Chat carries the effort in reasoning_effort and Responses carries it in reasoning.effort. Both accept minimal, low, medium, and high. The encoders write the effort only when one is set, and omit reasoning that the target format cannot express rather than inventing a field for it.

### Output-token configuration

Chat writes max_completion_tokens and Responses writes max_output_tokens. A limit of zero is rejected. A body that sets no limit leaves the field absent, so the provider default applies; the codec never substitutes a fallback of its own.

### Sampling and stopping

Optional top_p accepts a finite number from zero through one, and null normalizes to omission. Native decoders surface top_p once, outside messages, at the source field position. Values keep f64 precision. Standard OpenAI has no top_k field.

Chat stop accepts a string, an array of at most four nonempty strings, or null, and the encoders write it back in the same shape. A Responses target has no stop parameter, so a stop setting is left out of a Responses body.

### Response formats

Chat reads response_format with text, json_object, or json_schema, and json_schema carries a name, an optional description, an optional strict flag, and the schema. Responses reads the same modes under text.format, with the json_schema fields at the top level of the format object.

## Streaming and bounds

Decoders read a body incrementally and report one component at a time. Schema and parameter text is captured as JSON text without rebuilding the document, and no conversation is collected before the caller consumes it. Encoders write one component at a time and accept any output buffer size, including a single byte, so a caller controls how much of a body is in flight. A decoded body needs a model and at least one message before an encoder finalizes it. [Request streaming configuration](https://github.com/Midwess/compallm/wiki/Llm-router-request-streaming) covers the stream flag and the Chat usage option independently of the token limit.

## Encoding and model selection

An encoder is created with a JSON encoder and a configuration, and it writes the model carried by the decoded components. Each attempt uses a fresh encoder.

## Verification and references

`cargo test -p codec --test openai_full_request` checks both pairs, round trips over one-byte, 16-byte, and 16 KiB buffers, the decoded field values, the reasoning effort, the explicit failure on an unsupported field, and the translation of a compatible-profile body into a Responses body. No HTTP calls, migrations, or application startup are required.

Protocol sources: [Chat request reference](https://platform.openai.com/docs/api-reference/chat/create), [Responses request parameters](https://github.com/openai/openai-python/blob/main/src/openai/types/responses/response_create_params.py), and [Responses easy input messages](https://github.com/openai/openai-python/blob/main/src/openai/types/responses/easy_input_message_param.py). These APIs support more than this explicit subset; model-specific capability support is not implied.
