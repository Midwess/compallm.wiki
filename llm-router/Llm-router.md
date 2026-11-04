# LLM Router

[Home](https://github.com/Midwess/compallm/wiki/Home) → LLM Router

## Status

Decision: Initialize a Rust library with architectural contracts and compiling usage examples. Runtime routing, provider clients, and protocol compatibility remain future work. Implementation: Model and route persistence exist; the Router crate scaffold is planned.

## Responsibilities

`compallm-router` lives in `libs/router` and depends on Core for domain configuration. The API references the library. Core does not depend on Router, Axum, SeaORM, or PostgreSQL. PostgreSQL continues to own database models, queries, and persistence conversions. Router contracts contain no database connection or transaction.

Clients address a stable organization-facing model name. A `model_router` binding connects that logical model to a reusable provider model, whose upstream name and protocol can change independently of the caller's model name. The planned request flow is:

```text
Client transport → unified request → route selection
    → provider adapter → concrete provider client
    → provider adapter → unified response → client transport
```

The Gateway authenticates callers, establishes organization context, checks access and allowances, and attributes usage. Context passed to Router is not proof of authorization. Future route loading and selection must verify organization ownership and eligibility. The logical model, provider model, and binding must all be enabled; provider connections have no separate enabled flag. Priority records order without deciding the selection or fallback algorithm.

## Crate boundaries and contracts

- `request` and `response` define a small protocol-neutral message representation and organization/model context. These are Rust library types, not public wire schemas or a compatibility claim. The initial text-message shape demonstrates the boundary; tools, media, streaming, and accounting contracts require later decisions.
- `route` describes a binding and its Core provider-model configuration. Credentials are excluded. It is configuration, not an authorized or selected route.
- `adapter` defines separate client and provider translation contracts. Associated types keep provider and client wire payloads outside the unified representation. Adding an adapter does not introduce provider-specific payloads into route policy.
- `error` distinguishes unavailable routing, unsupported translation, and upstream failure categories. It does not assign HTTP statuses or retry eligibility.

Adapters translate data; concrete provider clients will own pooled HTTP access and bounded timeouts. Provider calls happen outside database transactions. Secrets stay outside public contracts, logs, and client-visible errors. The scaffold has no dispatcher, route selection implementation, provider HTTP client, or active inference endpoint.

The useful Bevy-inspired principle is explicit composition of independent capabilities. Consumer-owned adapters can be composed with future routing services. This does not require ECS, dynamic plugin discovery, a Bevy dependency, or a generic network abstraction.

## API integration

The eventual API mounts authenticated inference transports beneath `/organization/<user-organization-name>/*` on its existing listener. Other API and frontend requests retain their routing. The scaffold adds the library dependency and demonstrates Axum composition in an example; it does not reserve that prefix or register production handlers. Organization-name resolution and authorization must be defined before enabling routes.

OpenAI-compatible responses remain the intended client boundary. No endpoint, compatibility version, provider set, or capability matrix is selected here. Compiling examples demonstrate contract composition, not supported inference operations.

## Remaining decisions

Before runtime work, define selection order, capability matching, supported client/provider formats, credential access, and behavior when no eligible binding exists. Retry, fallback, timeouts, cancellation, partial streams, and charging need explicit policies; a partially delivered response must not be silently restarted.

See [crate contracts and examples](https://github.com/Midwess/compallm/wiki/Llm-router-contracts), [models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers), [custom model routing](https://github.com/Midwess/compallm/wiki/Llm-router-custom-model), and [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway).
