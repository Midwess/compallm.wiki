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

See [SEC execution](https://github.com/Midwess/compallm/wiki/Llm-router-sec#stage-execution-workflow) and the [synthetic-provider example](https://github.com/Midwess/compallm/wiki/Llm-router-contracts#runnable-ecs-router-example):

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

Router registers a database handle with the worker world, so the schedule can reach the catalog when it verifies the key and later resolves the model. The API hands its own connection to the listener, which passes it to every router worker.

Model and route persistence exist. Inference, protocol translation, and fallback remain unimplemented; no provider set or capability coverage is selected. The LLM handler recognizes the provider endpoints, keeps the detected protocol with the connection, and verifies the credential against the database, but it does not read the request body yet. Further stage names in the diagram are illustrative.

The independent adapter provides incremental request/response translators with reusable storage and resumable I/O. [Standard OpenAI](https://github.com/Midwess/compallm/wiki/Llm-router-openai-request-codecs) and Anthropic requests are text-only. [Compatible Chat tools/reasoning](https://github.com/Midwess/compallm/wiki/Llm-router-compatible-openai-requests) live in the sibling copenai protocol. Response/SSE and production stores remain unimplemented. See [stream contracts](https://github.com/Midwess/compallm/wiki/Llm-router-stream-adaptation). The root router reads the request decoder of that crate from the detected protocol.

Translation events remain transient. [Request replay](https://github.com/Midwess/compallm/wiki/Llm-router-request-replay) retains original bytes, never events. [Application-local orchestration](https://github.com/Midwess/compallm/wiki/Llm-router-orchestration) can invoke SEC directly without a Pipeline class; consumer wiring remains planned. The adapter remains ECS-independent; the root router depends on it only to select a request decoder.

## HTTP integration

[State-only request codecs](https://github.com/Midwess/compallm/wiki/Llm-router-stream-adaptation#adapter-contracts) use translator-owned scratch allocated at construction from buffer_bytes. Codec constructors take no buffer limits. Scratch stays stable across pending events and canceled flushes. [Request streaming configuration](https://github.com/Midwess/compallm/wiki/Llm-router-request-streaming) maps stream/usage options independently of token limits; response/SSE processing remains unimplemented.

The [Anthropic Messages request codecs](https://github.com/Midwess/compallm/wiki/Llm-router-anthropic-request-codecs) share bounded JSON machinery and require leading-only system text. Shared [output-token configuration](https://github.com/Midwess/compallm/wiki/Llm-router-openai-request-codecs#output-token-configuration) defaults to 32768; explicit source limits override it. Encoders finalize the mapped token field after messages without buffering conversations. Target model remains explicitly configured.

The LLM handler reads the request target and recognizes the provider endpoints: `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, `/api/chat`, and the Gemini model actions `/v1beta/models/{model}:generateContent` and `:streamGenerateContent`, which also appear under `/v1/models/`. The target may be an origin-form path or an absolute URI, and its query string does not change the endpoint. The recognized endpoint names the protocol, and the connection keeps it, so the request decoder of that protocol is one step from the connection.

The header frame reads the credential of the detected protocol. The Chat Completions and Responses paths accept a bearer token, the Anthropic Messages path accepts its API key or a bearer token, and the Gemini path accepts its API key or a bearer token. A request that carries the credential of another protocol, or more than one credential, is rejected.

The credential is a gateway key, and the router looks it up in the database. The lookup joins the key with its member, the organization, and the user, and it accepts the key only when the key is not revoked, not expired, and all three are active. The organization and the user of the key stay untrusted until the row and those checks agree.

The handler answers 404 for a target that names no endpoint, 405 for a known endpoint that arrives with another method, 401 for a missing or unusable credential, 503 for a failed lookup, and 501 for a request that passes all of them, because it does not read the body yet.

HTTP integrations must supply a borrowed-write target compatible with AsyncWrite and own network cancellation and response commitment. No inference endpoint is provided by the adapter.

Schema settings use [native output-format wrappers](https://github.com/Midwess/compallm/wiki/Llm-router-structured-output) without buffering schemas.

See [Router contracts](https://github.com/Midwess/compallm/wiki/Llm-router-contracts), [models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers), and [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway).
