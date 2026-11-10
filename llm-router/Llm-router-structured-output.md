# Structured output requests

[LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) / Structured output requests

## Supported formats

The adapter translates JSON output-format settings independently of message content, token limits, sampling, and streaming.

| Protocol | Request field | Modes |
| --- | --- | --- |
| OpenAI Chat | response_format | text, json_object, json_schema |
| OpenAI Responses | text.format | text, json_object, json_schema |
| Compatible Chat (copenai) | response_format | text, json_object, json_schema |
| Anthropic Messages | output_config.format | json_schema |

Chat places name, description, strict, and schema inside response_format.json_schema. Responses places them beside type in text.format. Anthropic carries type and schema in output_config.format. Native text/default modes normalize to omission. Native encoders reject json_object for an Anthropic target because that target has no schema-free equivalent.

Schema content and keyword values are preserved. Wrapper names and descriptions are retained on OpenAI targets and omitted on Anthropic, which has no corresponding fields. Anthropic input generates name:"response" on an OpenAI target and explicitly sets strict:true. OpenAI strict values are retained for OpenAI targets; they cannot relax Anthropic's native schema constraints. No schema-constrained request is downgraded to prompting or JSON-only mode.

## Incremental contract

OutputFormatEvent describes the setting boundaries, mode, optional metadata, and schema boundaries. RequestEvent::SchemaFragment carries raw schema JSON lengths into translator-owned scratch; ordinary TextFragment events carry decoded names and descriptions. Encoders consume these borrowed windows before another decoder advance can reuse them. Direct consumers must handle both payload variants.

Native decoders and encoders validate JSON syntax, UTF-8, escapes, and an object-valued schema without collecting it. Metadata names are nonempty ASCII identifiers of at most 64 bytes. Native wrapper descriptions are limited to 256 decoded bytes. Schema strings and keys have no such metadata-length bound; nesting is limited to 64 containers. Keyword support and semantic JSON Schema validation belong to the selected backend. The adapter does not rewrite schemas or add required properties.

Settings may precede the conversation or follow all messages. Native encoders open message arrays lazily and close them before writing a late format setting. When Anthropic places a schema setting between system and messages, Chat/Responses targets cannot insert it between already-streamed target messages. Those routes return Unsupported; place the setting before system or after messages. Anthropic-to-Anthropic retains that ordering. No schema or conversation spooling is implemented. Errors can follow partial target output, which must be discarded.

## Compatible endpoints

Copenai preserves its structured response_format events and accepts native output-format events through the existing native-to-compatible path. General copenai-to-native event conversion remains unimplemented. It also preserves provider.require_parameters when supplied; other provider-routing fields remain unsupported. This OpenRouter option restricts routing to supporting endpoints, but strictness and supported schema subsets still vary by endpoint. The adapter performs no model discovery or automatic routing changes.

Other text/output_config properties, including verbosity and reasoning effort, remain unsupported. Response validation, refusal handling, truncated-output handling, SSE translation, and response healing are outside this request-setting implementation.

## Verification

Run cargo test -p adapter --test request_streaming --test compatible_openai_requests --test request_scratch. Main flows cover wrapper translation, JSON mode incompatibility, settings before/after messages, Unicode, large schema payloads, zero processing allocations, and cancellation during schema writes. No migrations or provider calls are required.

References: [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs), [Anthropic structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs), and [OpenRouter structured outputs](https://openrouter.ai/docs/guides/features/structured-outputs).
