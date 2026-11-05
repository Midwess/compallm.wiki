# LLM Router

[Home](https://github.com/Midwess/compallm/wiki/Home) → LLM Router

## Decision and scope

Each caller-facing logical Model has a dedicated Router. Connections share its Model and configured services while keeping their own stream state. Provider clients may eventually be shared across Routers through Arc handles.

`Router::new(model)` accepts the Core Model. The caller selects it and supplies established TCP streams; Router neither detects models nor obtains sockets.

Router embeds `sec::App` for plugins and processor registrations. `on_connection(&mut self, stream)` snapshots those registrations into an independent Execution, creates a Connection, and spawns its `run` future on Tokio. Each connection owns its stream, Resources, processor fields, Local state, and lazy stages. Stages are built when first reached and reused in that connection. Model and shared services retain their Arc identity; no stage mutex serializes connections.

## Connection workflow

Read this from top to bottom for one connection. The caller has already selected the Model and configured Router before supplying the stream. Other connections can run the same flow independently.

```mermaid
flowchart TB
    Admit["Caller: on_connection(stream)"] --> Task["Router starts a Connection task"]
    Task --> Parse["Connection reads and parses headers"]
    Parse --> Header["Run HeaderReceived processors"]
    Header -->|Success| Body["Run BodyStarted processors"]
    Body --> End["Connection ends<br/>Caller collects its result with join_next()"]
```

If parsing or a stage fails, the connection ends with an error. HeaderReceived failure skips BodyStarted. The code in `Connection::run` decides this order by explicitly awaiting each stage.

Malformed, incomplete, or oversized headers fail before stage execution. Headers are limited to 32 KiB and 64 fields. The 4 KiB reader may read ahead but does not collect the body. `BodyStarted` runs after HeaderReceived succeeds, before body consumption, even for an empty body. Processing currently ends after BodyStarted and closes the stream; provider dispatch and response forwarding remain unimplemented.

The Router-owned JoinSet tracks active and completed tasks. Long-lived callers must reap results with `join_next()` to avoid accumulating handles. Dropping Router aborts tracked tasks. Callers own admission limits, network timeouts, shutdown, socket acquisition, TLS termination, and organization/model resolution. A TCP connection is not a general HTTP request loop; this scaffold parses one header block per connection.

## Example plugin workflow

These processors are consumer-supplied examples, not built-in authorization or provider policy. A shared provider pool can retain validated availability across connections; each connection stores only its selected provider handle. Cross-request health and validation policy remain consumer responsibilities.

```rust
router.add_processors(HeaderReceived, (authorize, inspect_header).chain());
router.add_processors(BodyStarted, (select_provider, inspect_provider).chain());
router.on_connection(stream)?;
```

Follow the arrows in order. The insertion box is SEC work between the two BodyStarted processors, after active work finishes.

```mermaid
flowchart TB
    subgraph Headers["1. HeaderReceived"]
        Authorize["authorize<br/>Read RequestHeader and check access"] --> Inspect["inspect_header<br/>Runs after authorization"]
    end
    subgraph Body["2. BodyStarted"]
        Select["select_provider<br/>Choose from the shared ProviderPool"] --> Save["SEC applies the queued insertion<br/>SelectedProvider becomes a Resource"]
        Save --> Use["inspect_provider<br/>Read SelectedProvider"]
    end
    Inspect -->|"Header stage succeeds"| Select
```

`authorize` reads `Res<RequestHeader>`. `select_provider` reads `Shared<ProviderPool>` and queues a SelectedProvider through ContextWriter. `inspect_provider` receives `Res<SelectedProvider>` after the insertion is applied. Both stages use the same connection Resources.

Typed parameters supply resource access metadata; compatible processors can overlap within a stage's parallelism limit. `chain`, `before`, and `after` establish explicit dependencies. A false `run_if` skips only its processor, so authorization rejection must return an error or explicitly guard downstream work. Errors stop new work; running siblings may finish. Deferred insertion becomes visible after successful processing and a worker-draining barrier. Direct resource mutations and external effects are not rolled back.

SEC owns generic composition, storage, scheduling, and Tokio execution. Router owns the Model, streams, HTTP driver, and HeaderReceived/BodyStarted labels. Custom labels require an explicit driver invocation. Repeating a stage uses current Resources and cached processor state; a future replay driver must prepare retained input and invoke the required stages itself. SEC has no automatic rewind. See [SEC execution](https://github.com/Midwess/compallm/wiki/Llm-router-sec) for ownership, access, and cancellation contracts.

## Future composition boundaries

The intended flow is transport parsing, authorization, unified request mapping, provider selection, dispatch, and response mapping. Future plugins register processors at these processing moments. Model-scoped resources hold provider instances and route bindings; request-scoped resources hold the selected provider and attempt history. Fallback selects another eligible provider only under a defined policy, and cannot silently restart a response after client delivery begins.

Gateway owns authentication, access, allowances, and usage attribution. Core owns domain invariants; PostgreSQL owns persistence and queries. Logical models, provider models, and bindings must be enabled and organization ownership must match before dispatch. Provider calls happen outside database transactions with pooled clients and bounded timeouts. Secrets stay outside public responses and logs.

Only HeaderReceived and BodyStarted run today. Further stages, OpenAI endpoints, provider protocols, and capability coverage remain unspecified.

## Status

The scaffold implements model-scoped connection admission, bounded header parsing, and the two manually driven stages. Model and route persistence already exist. Runtime inference and provider protocol translation remain unimplemented.

## Standalone HTTP experiment

The independent `.dev/ai-api` workspace has a minimal Axum entry point planned: `cargo run` binds `127.0.0.1:3000`, and `GET /` returns plain-text `OK`. Bind and serve errors propagate to the process. This local scaffold does not connect to the application Router, call providers, access a database, or run migrations; it does not establish a public inference API contract.

See [Router contracts and usage](https://github.com/Midwess/compallm/wiki/Llm-router-contracts), [models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers), and [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway).
