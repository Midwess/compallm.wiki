# LLM Router

[Home](https://github.com/Midwess/compallm/wiki/Home) → LLM Router

## Decision and scope

Each organization-facing logical model has a dedicated `Router` instance. Its model identity scopes shared configuration and future provider resources, plugins, and processing schedules. Concurrent connections have independent stream state. Provider clients may eventually be shared across model Routers through reference-counted handles.

The first implementation lives in the root `router` Rust crate. The caller selects a model through `Router::new(model)` and obtains established Tokio TCP streams outside Router. During use, `on_connection(&mut self, stream)` creates a `Connection` and stores it in Router. It returns an I/O result, not a builder or handler registration. Router never binds, accepts, connects, or detects models.

Each tracked connection contains the constructor-supplied model identity, peer address, and owned stream. `connections()` and `connections_mut()` expose tracked connection state for inspection and the first usage example. Admission reads no payload, spawns no task, and performs no protocol parsing. Streams remain owned until Router is dropped; lifecycle scheduling and completed-connection removal are future work. The caller controls admission and must not admit unlimited connections.

The example obtains one stream outside Router, calls `on_connection`, and demonstrates incremental I/O through the tracked connection using a 4 KiB buffer. This echo loop belongs to the example, not Router. Runtime schedules, processing systems, and a run loop are not yet implemented. TCP connections are not HTTP requests; parsing, shared-port organization/model resolution, API integration, and TLS remain separate work.

## Future composition boundaries

The intended flow is transport parsing, authorization, unified request mapping, provider selection, dispatch, and response mapping. Future plugins register systems at these processing moments. Model-scoped resources hold provider instances and route bindings; request-scoped resources hold the selected provider and attempt history. Fallback selects another eligible provider only under a defined policy, and cannot silently restart a response after client delivery begins.

Gateway owns authentication, access, allowances, and usage attribution. Core owns domain invariants; PostgreSQL owns persistence and queries. Logical models, provider models, and bindings must be enabled and organization ownership must match before dispatch. Provider calls happen outside database transactions with pooled clients and bounded timeouts. Secrets stay outside public responses and logs.

Schedules, typed resource injection, protocol adapters, provider dispatch, fallback, and compatibility are not part of the first TCP interception example. No OpenAI endpoint, provider set, or capability coverage is selected. No Bevy dependency or ECS is required for this first step.

## Status

The model-scoped TCP Router and runnable example are planned for this change. Model and route persistence already exist. Runtime inference and provider protocol translation remain unimplemented.

See [Router contracts and usage](https://github.com/Midwess/compallm/wiki/Llm-router-contracts), [models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers), and [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway).
