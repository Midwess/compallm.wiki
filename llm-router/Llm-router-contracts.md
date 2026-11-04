# Router crate contracts

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Crate contracts

## Scope

The scaffold establishes compilable boundaries. These are illustrative Rust contracts, not OpenAI schemas or production request handlers. No provider request is sent and no route is selected.

| Contract | Purpose |
| --- | --- |
| `RequestContext` | Carries organization and request identity established by the consumer. |
| `InferenceRequest` | Carries the logical model name and protocol-neutral messages. |
| `InferenceResponse` | Carries the caller-facing model name and output messages. |
| `Message` / `Role` | Demonstrates text message exchange without binding it to a client wire schema. |
| `RouteBinding` | Associates a logical model with a Core provider model, priority, and enabled state. |
| `ClientAdapter` | Decodes a client payload with context and encodes a unified response. |
| `ProviderAdapter` | Encodes a unified request for a Core provider model and decodes the provider result. |
| `RouterError` | Separates routing, translation, and upstream failure categories. |

`RouteBinding` is untrusted configuration. A future routing service must check its logical model identity, provider-model organization, enabled states, and capability compatibility before serving a request. Constructing it performs no validation or authorization. It contains no credentials, database handles, or health observations.

Adapter methods return `Result` and use associated request/response types. They do not issue network calls or decide retries. Unsupported translation must return an error rather than silently discard data. A future concrete provider client takes the encoded request and protected credentials separately. Responses retain the logical model name; upstream identity belongs to attempt attribution, whose integration remains planned.

## Compiling examples

`libs/router/examples/composition.rs` defines example-only client/provider payloads and adapter implementations. It demonstrates decoding a request for `general-chat`, translating it to a supplied upstream model name, decoding a synthetic result, and restoring the logical name in the client result. The consumer supplies the Core provider-model configuration. This is a translation demonstration, not routing or compatibility implementation.

`libs/router/examples/api_mount.rs` demonstrates how a consumer could nest an Axum inference transport beneath the organization prefix on its existing router. Its empty child router registers no inference handlers and starts no listener. Authentication and organization resolution remain future integration work.

Run the examples without starting the application or executing migrations:

```bash
cargo run -p compallm-router --example composition
cargo run -p compallm-router --example api_mount
```

Adding a provider protocol means implementing `ProviderAdapter` beside a future concrete client. The routing service can use the unified contracts without importing the provider's wire types. Endpoint coverage, tools, media, streaming, usage accounting, and production dispatch are deliberately separate work.
