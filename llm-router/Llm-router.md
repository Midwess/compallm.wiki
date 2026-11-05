# LLM Router

[Home](https://github.com/Midwess/compallm/wiki/Home) → LLM Router

## Decision and scope

Each organization-facing logical model has a dedicated `Router` instance. Its model identity scopes shared configuration and future provider resources, plugins, and processing stages. Concurrent connections have independent stream state. Provider clients may eventually be shared across model Routers through reference-counted handles.

The root `router` crate accepts the Core `Model` entity in `Router::new(model)`. Router shares this fixed entity with connections through `Arc<Model>`; it does not detect models or obtain sockets.

Router embeds `sec::App`. Registration defines plugins, shared services, and processors before connection admission. `on_connection(&mut self, stream)` snapshots the definitions into a separate `Execution`, creates a `Connection`, and spawns its `run` future on Tokio. Each connection owns its stream, typed Resources, processor fields, Local state, and lazy stage cache. A stage is built only when first reached and reused within that connection. Model and explicitly shared services retain their Arc identity; no stage mutex serializes connections.

## Connection workflow

The caller supplies an established TCP stream and selects the model before admission. The HTTP driver inside `Connection::run` triggers stages explicitly; registering a label does not determine when it runs.

```mermaid
sequenceDiagram
    participant Caller
    participant Router
    participant Connection as Connection task
    participant Execution as Local SEC Execution
    Caller->>Router: new(model), then register plugins/processors
    Caller->>Router: on_connection(stream)
    Router->>Execution: app.execution(): snapshot definitions
    Router->>Connection: spawn run(stream, Arc Model, Execution)
    Router-->>Caller: Return and accept further streams
    Note over Connection,Execution: Each stream has independent state and lazy stages
    Connection->>Execution: Insert RouterModel and PeerAddress
    Connection->>Connection: Read and parse one HTTP/1 header
    Connection->>Execution: Insert RequestHeader
    Connection->>Execution: await run_stage_async(HeaderReceived)
    alt HeaderReceived succeeds
        Connection->>Execution: await run_stage_async(BodyStarted)
    else HeaderReceived fails
        Note over Connection,Execution: BodyStarted is skipped
    end
    Connection-->>Router: Finish with result retained in JoinSet
    Caller->>Router: join_next().await
    Router-->>Caller: Task result and connection I/O result
```

Malformed, incomplete, or oversized headers fail before stage execution. Headers are limited to 32 KiB and 64 fields. The 4 KiB reader may read ahead but does not collect the body. `BodyStarted` runs after HeaderReceived succeeds, before body consumption, even for an empty body. Processing currently ends after BodyStarted and closes the stream; provider dispatch and response forwarding remain unimplemented.

The Router-owned JoinSet tracks active and completed tasks. Long-lived callers must reap results with `join_next()` to avoid accumulating handles. Dropping Router aborts tracked tasks. Callers own admission limits, network timeouts, shutdown, socket acquisition, TLS termination, and organization/model resolution. A TCP connection is not a general HTTP request loop; this scaffold parses one header block per connection.

## Example plugin workflow

These processors are consumer-supplied examples, not built-in authorization or provider policy. A shared provider pool can retain validated availability across connections; each connection stores only its selected provider handle. Cross-request health and validation policy remain consumer responsibilities.

```rust
router.add_processors(HeaderReceived, (authorize, inspect_header).chain());
router.add_processors(BodyStarted, (select_provider, inspect_provider).chain());
router.on_connection(stream)?;
```

Solid arrows show execution order; dotted arrows show typed resource access. The HTTP driver advances between stages. Within BodyStarted, the dependency makes the selected resource visible before its consumer runs.

```mermaid
flowchart TD
    Header["Connection Resource: RequestHeader"] -. "Res&lt;RequestHeader&gt;" .-> Authorize
    subgraph Headers["HeaderReceived"]
        Authorize["authorize"] -->|"chain(): success"| InspectHeader["inspect_header"]
    end
    Authorize -->|Error| Stop["Fail connection; skip BodyStarted"]
    InspectHeader -->|"Driver awaits stage success"| Select
    Pool["Shared Arc ProviderPool"] -. "Shared&lt;ProviderPool&gt;" .-> Select
    subgraph Body["BodyStarted"]
        Select["select_provider"] --> Barrier["Dependency waits for deferred insert<br/>Drain workers; apply SelectedProvider"]
        Barrier --> InspectProvider["inspect_provider"]
    end
    Select -. "ContextWriter queues insertion" .-> Selected["Connection Resource: SelectedProvider"]
    Selected -. "Res&lt;SelectedProvider&gt;, after barrier" .-> InspectProvider
```

Typed parameters supply resource access metadata; compatible processors can overlap within a stage's parallelism limit. `chain`, `before`, and `after` establish explicit dependencies. A false `run_if` skips only its processor, so authorization rejection must return an error or explicitly guard downstream work. Errors stop new work; running siblings may finish. Deferred insertion becomes visible after successful processing and a worker-draining barrier. Direct resource mutations and external effects are not rolled back.

SEC owns generic composition, storage, scheduling, and Tokio execution. Router owns the Model, streams, HTTP driver, and HeaderReceived/BodyStarted labels. Custom labels require an explicit driver invocation. Repeating a stage uses current Resources and cached processor state; a future replay driver must prepare retained input and invoke the required stages itself. SEC has no automatic rewind. See [SEC execution](https://github.com/Midwess/compallm/wiki/Llm-router-sec) for ownership, access, and cancellation contracts.

## Future composition boundaries

The intended flow is transport parsing, authorization, unified request mapping, provider selection, dispatch, and response mapping. Future plugins register processors at these processing moments. Model-scoped resources hold provider instances and route bindings; request-scoped resources hold the selected provider and attempt history. Fallback selects another eligible provider only under a defined policy, and cannot silently restart a response after client delivery begins.

Gateway owns authentication, access, allowances, and usage attribution. Core owns domain invariants; PostgreSQL owns persistence and queries. Logical models, provider models, and bindings must be enabled and organization ownership must match before dispatch. Provider calls happen outside database transactions with pooled clients and bounded timeouts. Secrets stay outside public responses and logs.

Further stages, protocol adapters, provider dispatch, fallback, and compatibility remain future work. No OpenAI endpoint, provider set, or capability coverage is selected. HeaderReceived and BodyStarted are the scaffold's only driven moments.

## Status

The scaffold implements model-scoped connection admission, bounded header parsing, and the two manually driven stages. Model and route persistence already exist. Runtime inference and provider protocol translation remain unimplemented.

## Standalone HTTP experiment

The independent `.dev/ai-api` workspace has a minimal Axum entry point planned: `cargo run` binds `127.0.0.1:3000`, and `GET /` returns plain-text `OK`. Bind and serve errors propagate to the process. This local scaffold does not connect to the application Router, call providers, access a database, or run migrations; it does not establish a public inference API contract.

See [Router contracts and usage](https://github.com/Midwess/compallm/wiki/Llm-router-contracts), [models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers), and [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway).
