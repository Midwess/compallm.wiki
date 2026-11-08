# LLM Router

[Home](https://github.com/Midwess/compallm/wiki/Home) → LLM Router

## Decision and scope

Each caller-facing logical Model has a dedicated Router. `Router::new(model)` accepts the Core Model; the caller selects it and supplies established TCP streams. Router neither resolves models nor obtains sockets.

Router embeds SEC App. Plugins register stages and shared services. Admission creates a Connection with its own Execution and spawns Connection::run on Tokio. Resources, processor fields, Local state, and lazy stage instances remain connection-local. Model and explicitly shared services retain their Arc identity. Registration changes affect only future executions; no stage mutex serializes connections.

## Connection workflow

Read downward through processing moments and horizontally across processor responsibilities. Named processors are consumer-supplied examples. Only HeaderReceived and BodyStarted are currently driven; the orange continuation is planned.

```mermaid
sequenceDiagram
    participant Caller
    participant HTTP as Connection HTTP driver
    participant Auth as Authorization processors
    participant Select as Provider selection
    participant Map as Request mapping
    participant Provider as Provider I/O
    participant Response as Response mapping
    participant Store as Persistence / usage

    Caller->>HTTP: Router.on_connection(stream) starts a task
    rect rgb(240, 248, 242)
        Note over HTTP,Store: HeaderReceived / BodyStarted exist, named processors are consumer examples
        HTTP->>HTTP: Read header and insert RequestHeader
        HTTP->>Auth: Run HeaderReceived: AuthorizeApiKey
        Auth->>Auth: Queue Principal, apply it, then CheckMemberLimits
        Auth->>Store: StartUsageAttribution
        Store-->>HTTP: HeaderReceived succeeds
        HTTP->>Select: Run BodyStarted: SelectProvider
        Note over Select: Read shared cached availability, without a health probe
        Select->>Select: Queue SelectedProvider, then SEC applies insertion
        Select->>Map: InspectRoute reads SelectedProvider
        Map-->>HTTP: BodyStarted succeeds
        Note over HTTP,Store: Current scaffold ends here, body remains unconsumed
    end
    rect rgb(255, 246, 233)
        Note over HTTP,Store: PLANNED: illustrative future driver moments and processors
        loop One request event at a time
            HTTP->>HTTP: ParseRequestEvent: message, tool call, tool result, or end
            HTTP->>Map: MapRequestEvent / MapMessage / MapToolCall / MapEffort
            Map->>Provider: WriteProviderEvent using SelectedProvider
            HTTP->>Store: SaveUserMessage when applicable
        end
        Provider->>Response: ReadProviderHeader, then MapResponseHeader
        Response->>HTTP: WriteClientHeader
        loop One provider event at a time
            Provider->>Response: ParseProviderEvent, then MapProviderEvent
            Response->>HTTP: WriteClientEvent
            Response->>Store: SaveResponse
        end
        Provider->>Store: FinishAttempt: RecordUsageAndOutcome
    end
    HTTP-->>Caller: Connection result, collected with Router.join_next()
```

Parsing rejects malformed, incomplete, or oversized headers before processors run. Headers are bounded to 32 KiB and 64 fields. A 4 KiB reader may read ahead without collecting the body. BodyStarted runs after successful HeaderReceived, before body consumption, including for empty bodies. The scaffold then closes the stream.

Errors stop new work; running siblings may finish. Header rejection skips BodyStarted. Real authorization, provider protocols, body/response forwarding, persistence, usage hooks, and later moments remain consumer examples or future work. The sequence shows dependency order, not mandatory serialization of independent hooks. Streaming needs bounded flow control; buffering and retention policies remain unresolved.

## Example plugin workflow

The driver explicitly calls stages; registration does not trigger them. Provider selection reads shared cached availability and queues SelectedProvider through ContextWriter. SEC drains active workers before applying structural insertions; dependent processors then read that Resource. Availability refresh happens outside individual connections.

See [SEC execution](https://github.com/Midwess/compallm/wiki/Llm-router-sec#stage-execution-workflow) for typed parameters, concurrent branches, and connection ownership. The [runnable example](https://github.com/Midwess/compallm/wiki/Llm-router-contracts#runnable-ecs-router-example) uses synthetic authentication/providers and three loopback connections:

```bash
cargo run -p router --example ecs_router
```

## Fallback and replay (planned)

A consumer driver prepares attempt state and invokes the same stages against retained input. SEC has no rewind or automatic restoration.

```mermaid
flowchart TB
    subgraph Input["Planned input sources"]
        Live["Live request bytes"]
        Retain["Replay retains original request bytes<br/>Storage and capacity policy TBD"]
        Saved["Retained request bytes"]
        Live -.-> Retain
        Retain -.-> Saved
    end
    Live --> Decode["Fresh decoder per attempt"]
    Saved --> Decode
    Decode --> Stage["Same request-event stage<br/>Map event, then write to SelectedProvider"]
    Stage --> Failure["Upstream attempt fails<br/>Record outcome"]
    Failure --> Policy{"Fallback eligible?<br/>Error, provider, retained input,<br/>and delivered output policy"}
    Policy -->|No| Stop["Finish with an error<br/>Never silently restart delivered output"]
    Policy -->|Yes| Select["Driver calls BodyStarted again<br/>Select another provider and apply its Resource"]
    Select --> Replay["Driver opens a fresh byte reader"]
    Replay --> Decode
```

Repeated calls retain Resources, processor fields, and Local values. Consumers decide what to reset. Direct mutations, successful external effects, and already-running work are not rolled back. Define eligible errors, retry limits, timeouts, retention capacity/storage, backpressure, cancellation, duplicate persistence, and usage attribution before implementation. Never silently restart a partially delivered response.

## Responsibilities and constraints

Gateway owns authentication, allowances, and usage attribution. Core owns domain invariants; PostgreSQL owns persistence. Before dispatch, logical/provider models and bindings must be enabled and organization ownership must match. Provider calls use pooled clients and bounded timeouts outside database transactions. Secrets stay out of public responses and logs.

The caller owns socket acquisition, TLS termination, admission limits, timeouts, and shutdown. Router tracks tasks in JoinSet; long-lived callers must reap results through join_next. Dropping Router aborts tracked tasks. This scaffold handles one HTTP/1 header block per connection, not a general keep-alive request loop.

Model and route persistence exist. Inference, protocol translation, and fallback remain unimplemented; no OpenAI endpoint, provider set, or capability coverage is selected. Further stage names in the diagram are illustrative.

The independent `adapter` library exposes matching request/response translators. Both use `new(output_chunk_bytes, steps_before_yield)` and allocate reusable scratch storage; zero selects 16 KiB or 64 steps respectively. Each `forward(source, decoder_factory, target_sink, target_encoder).await` borrows scratch and copies output into sink-owned bytes. Scratch survives success/failure/cancellation; source/codec types can differ between calls. Even an unpolled future owns its source. Success closes the sink; failure/cancellation does not. Callers own HTTP, replay, and cleanup. Both share the incremental driver with pinned input, distinct events, bounded output, and cooperative polling. Neither requires Compallm, ECS, or HTTP. Production codecs/storage remain unimplemented. See [stream adaptation and replay](https://github.com/Midwess/compallm/wiki/Llm-router-stream-adaptation). The root `router` crate remains unchanged.

Translation events stay in the decode/encode path. [Request replay](https://github.com/Midwess/compallm/wiki/Llm-router-request-replay) retains original bytes, never events. Optional adapter [pipeline orchestration](https://github.com/Midwess/compallm/wiki/Llm-router-orchestration) uses SEC for concurrent storage and translator-input delivery through `pipeline.rs`, `resources.rs`, and `processors.rs`. Default builds remain ECS-independent. Root `router` remains unchanged.

## Standalone HTTP experiment

The independent `.dev/ai-api` workspace has a minimal Axum entry point planned: cargo run binds 127.0.0.1:3000 and GET / returns plain-text OK. Bind/serve errors propagate. It has no Router, provider, database, or migration integration and establishes no public inference contract.

See [Router contracts](https://github.com/Midwess/compallm/wiki/Llm-router-contracts), [models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers), and [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway).
