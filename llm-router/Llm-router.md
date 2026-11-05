# LLM Router

[Home](https://github.com/Midwess/compallm/wiki/Home) → LLM Router

## Decision and scope

Each organization-facing logical model has a dedicated `Router` instance. Its model identity scopes shared configuration and future provider resources, plugins, and processing stages. Concurrent connections have independent stream state. Provider clients may eventually be shared across model Routers through reference-counted handles.

The root `router` crate accepts the Core `Model` entity in `Router::new(model)`. Router shares this fixed entity with connections through `Arc<Model>`; it does not detect models or obtain sockets.

During runtime, `on_connection(&mut self, stream)` creates a `Connection` and spawns its asynchronous `run` future on Tokio. A Router-owned `JoinSet` stores the task handles. `join_next()` lets the caller observe completion, I/O failure, or task failure and removes that completed task from tracking. Each connection owns its stream and reads incrementally. Router embeds sec::App and shares its immutable stage registration definitions; connection admission snapshots their Arc handle. Connection::run creates a lazy stage cache from that definition. Each registered stage and its processor instances are built only when first reached and reused on subsequent runs within that connection. Unreached stages are never constructed. Model remains shared through Arc<Model>. Dropping Router aborts its tracked tasks.

The first stage is `HeaderReceived`. `Connection::run` reads one HTTP/1 request header block, parses it, and explicitly runs the local HeaderReceived stage against connection-local Resources. Ordinary functions obtain typed parameters through Res, ResMut, and Local. Processors follow explicit dependencies and checked resource access. Compatible processors can run concurrently in bounded completion-driven execution; a failure prevents new processors and BodyStarted from starting; running siblings may finish. After HeaderReceived succeeds, BodyStarted runs before consuming body bytes. This transition occurs even for an empty body and does not wait for a first byte. BodyStarted processors can check consumer-supplied provider availability and insert the selected instance as a connection-local resource. Processing currently ends after this stage; body forwarding and provider dispatch remain future work. Header bytes are limited to 32 KiB and 64 fields. A 4 KiB buffered reader may read ahead but does not collect the body. TLS termination belongs outside Router. The caller owns stream acquisition, admission limits, and shutdown. A long-lived consumer must reap completed tasks rather than accumulate handles.

The runnable example obtains one connection outside Router, passes its stream to `on_connection`, registers HeaderReceived processors before admission, then waits for the task or Ctrl-C. TCP connections are not HTTP requests; parsing, shared-port organization/model resolution, API integration, and TLS remain separate work.

## Future composition boundaries

The intended flow is transport parsing, authorization, unified request mapping, provider selection, dispatch, and response mapping. Future plugins register processors at these processing moments. Model-scoped resources hold provider instances and route bindings; request-scoped resources hold the selected provider and attempt history. Fallback selects another eligible provider only under a defined policy, and cannot silently restart a response after client delivery begins.

Gateway owns authentication, access, allowances, and usage attribution. Core owns domain invariants; PostgreSQL owns persistence and queries. Logical models, provider models, and bindings must be enabled and organization ownership must match before dispatch. Provider calls happen outside database transactions with pooled clients and bounded timeouts. Secrets stay outside public responses and logs.

HeaderReceived and BodyStarted are the implemented moments. Further stages, protocol adapters, provider dispatch, fallback, and compatibility remain future work. No OpenAI endpoint, provider set, or capability coverage is selected. Stage execution is provided by the independent sec crate, inspired by Bevy's separation of labels, typed parameters, processors, and execution. SEC provides dependency ordering, typed conditions, Resources, plugin registration, and per-execution state without Bevy; one dedicated hecs entity per execution stores typed Resources. Its hecs-backed Resources support checked access, and its Tokio async executor runs bounded compatible processors concurrently according to dependencies. Tokio drives socket I/O and asynchronous stage execution after headers are ready. Stages, processor Local state, mutable captured state, and Resources are connection-local. No shared stage mutex serializes connections. SEC depends on hecs and Tokio, not Core, Router, HTTP, or PostgreSQL. Processor state persists only for repeated runs within its owning connection. Resource storage and borrow guards come from hecs. Missing resources return an I/O error; undeclared conflicting borrows panic. The executor serializes correctly declared conflicts.

## Status

The model-scoped TCP Router and runnable example are planned for this change. Model and route persistence already exist. Runtime inference and provider protocol translation remain unimplemented.

## Standalone HTTP experiment

The independent `.dev/ai-api` workspace has a minimal Axum entry point planned: `cargo run` binds `127.0.0.1:3000`, and `GET /` returns plain-text `OK`. Bind and serve errors propagate to the process. This local scaffold does not connect to the application Router, call providers, access a database, or run migrations; it does not establish a public inference API contract.

See [Router contracts and usage](https://github.com/Midwess/compallm/wiki/Llm-router-contracts), [models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers), and [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway).
