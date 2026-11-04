# LLM Router

[Home](https://github.com/Midwess/compallm/wiki/Home) → LLM Router

## Decision and scope

Each organization-facing logical model has a dedicated `Router` instance. Its model identity scopes shared configuration and future provider resources, plugins, and processing schedules. Concurrent connections have independent stream state. Provider clients may eventually be shared across model Routers through reference-counted handles.

The first implementation lives in the root `router` Rust crate. The caller obtains an established Tokio `TcpStream` and passes it to `handle(stream)`. Router never binds, accepts, or connects sockets. Its asynchronous interceptor owns that stream and processes it incrementally without Router reading ahead or buffering payloads.

`Router::new(model)` establishes the caller-selected model identity. `on_connection(&mut self, handler)` appends an interceptor and returns `&mut Self`; registration may be repeated. Interceptors borrow the same connection mutably, run sequentially in registration order, and return boxed asynchronous I/O results. The first error stops the chain. Each call to `handle` creates an independent connection context containing the model name, peer address, and stream. The same Router may be shared across calls; the caller owns concurrency, admission limits, task spawning, timeouts, and shutdown. Handler errors return directly to the caller. Dropping a handle future drops the stream unless the interceptor has transferred ownership elsewhere.

The standalone example obtains a stream outside Router, then hands that stream to Router. Its echo interceptor uses a fixed 4 KiB buffer and awaits each write before reading again. TCP connections are not HTTP requests; parsing, shared-port organization/model resolution, API integration, and TLS remain separate work.

## Future composition boundaries

The intended flow is transport parsing, authorization, unified request mapping, provider selection, dispatch, and response mapping. Future plugins register systems at these processing moments. Model-scoped resources hold provider instances and route bindings; request-scoped resources hold the selected provider and attempt history. Fallback selects another eligible provider only under a defined policy, and cannot silently restart a response after client delivery begins.

Gateway owns authentication, access, allowances, and usage attribution. Core owns domain invariants; PostgreSQL owns persistence and queries. Logical models, provider models, and bindings must be enabled and organization ownership must match before dispatch. Provider calls happen outside database transactions with pooled clients and bounded timeouts. Secrets stay outside public responses and logs.

Schedules, typed resource injection, protocol adapters, provider dispatch, fallback, and compatibility are not part of the first TCP interception example. No OpenAI endpoint, provider set, or capability coverage is selected. No Bevy dependency or ECS is required for this first step.

## Status

The model-scoped TCP Router and runnable example are planned for this change. Model and route persistence already exist. Runtime inference and provider protocol translation remain unimplemented.

See [Router contracts and usage](https://github.com/Midwess/compallm/wiki/Llm-router-contracts), [models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers), and [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway).
