# LLM Router

[Home](https://github.com/Midwess/compallm/wiki/Home) → LLM Router

## Decision and scope

Each organization-facing logical model has a dedicated `Router` instance. Its model identity scopes shared configuration and future provider resources, plugins, and processing schedules. Concurrent connections have independent stream state. Provider clients may eventually be shared across model Routers through reference-counted handles.

The first implementation lives in the root `router` Rust crate. It accepts TCP connections and invokes an asynchronous interceptor for each connection. The interceptor owns the stream and reads or writes incrementally; Router does not read ahead or buffer request bodies. This is a standalone transport demonstration. A TCP connection is not an HTTP request: HTTP parsing, shared-port organization/model resolution, API integration, and TLS remain separate work.

`Router::new(model).on_connection(handler)` establishes the instance and its single connection interception point. `serve(listener)` accepts concurrent connections up to a configured limit. Once the limit is reached, acceptance waits for a running handler to finish. Completed handlers are reaped; errors from one connection do not terminate unrelated connections. Dropping the serving future aborts its active handlers and drops their streams. The consumer owns listener binding and shutdown.

The example uses a fixed-size buffer to echo received bytes. It awaits writes before reading more, allowing TCP backpressure instead of collecting the whole stream. Router's connection limit bounds handler count; each handler remains responsible for its own buffering and timeouts.

## Future composition boundaries

The intended flow is transport parsing, authorization, unified request mapping, provider selection, dispatch, and response mapping. Future plugins register systems at these processing moments. Model-scoped resources hold provider instances and route bindings; request-scoped resources hold the selected provider and attempt history. Fallback selects another eligible provider only under a defined policy, and cannot silently restart a response after client delivery begins.

Gateway owns authentication, access, allowances, and usage attribution. Core owns domain invariants; PostgreSQL owns persistence and queries. Logical models, provider models, and bindings must be enabled and organization ownership must match before dispatch. Provider calls happen outside database transactions with pooled clients and bounded timeouts. Secrets stay outside public responses and logs.

Schedules, typed resource injection, protocol adapters, provider dispatch, fallback, and compatibility are not part of the first TCP interception example. No OpenAI endpoint, provider set, or capability coverage is selected. No Bevy dependency or ECS is required for this first step.

## Status

The model-scoped TCP Router and runnable example are planned for this change. Model and route persistence already exist. Runtime inference and provider protocol translation remain unimplemented.

See [Router contracts and usage](https://github.com/Midwess/compallm/wiki/Llm-router-contracts), [models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers), and [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway).
