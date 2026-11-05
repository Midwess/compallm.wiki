# Router contracts and usage

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Contracts

## Runtime connection admission

`Router::new(model)` accepts the Core `Model` entity. It shares that entity with connections through `Arc<Model>`.

```rust
let mut router = Router::new(model);
router.on_connection(stream)?;
router.on_connection(another_stream)?;
while let Some(result) = router.join_next().await {
    result??;
}
```

`on_connection(&mut self, stream) -> io::Result<()>` creates a Connection and spawns `Connection::run` using Tokio. It requires an active Tokio runtime. Router stores the task handles in a `JoinSet`; it neither binds nor connects sockets. `pending_connections()` counts tracked tasks, including completed tasks not yet reaped.

`Connection::run` owns the stream, parses one HTTP/1 request header block, and executes HeaderReceived followed by BodyStarted after successful header processing. Router awaits both stages through run_stage_async, then closes the stream without processing the body. Each connection runs independently. `join_next()` reaps one task and exposes its join result and I/O result. Dropping Router aborts tracked tasks. Consumers own admission limits and must reap completed tasks during long-lived operation.

## HeaderReceived

`StageLabel` is a local marker trait. Custom label types implement it without a derive macro; labels are distinguished by Rust type. Both `add_processors(label, processors)` and `configure_stage(label, configure)` accept any label. SEC App stores immutable registration definitions indexed by TypeId. on_connection snapshots an Arc handle without constructing processors; Connection::run creates an empty stage cache referencing the definitions. Each stage is built on its first execution and retained with its processor state; subsequent runs reuse it. Unreached stages are never built. Registration uses copy-on-write definitions, so later changes apply only to newly admitted connections. Model remains shared through Arc<Model>. HeaderReceived and BodyStarted are invoked at this stage; registering other labels does not run them.

`Resources` stores typed values for one connection. RouterModel and PeerAddress are inserted before reading; RequestHeader is inserted after parsing. `Res<T>` reads a resource, `ResMut<T>` mutates one, and `Local<T>` holds default-initialized processor state that persists within its owning connection, not across connections. Resources directly use hecs component storage and borrow guards without SEC unsafe code or duplicate borrow counters. Missing resources return errors; simultaneous conflicting borrows panic. Scheduler access declarations prevent ordinary parallel conflicts. Resource types must be Send + Sync + 'static; no Resource derive is required.

`IntoProcessor` accepts struct instances implementing Processor directly and converts normal functions into stateful Processor instances; ProcessorParam fetches their declared parameters. Processors accept up to four parameters and return either unit or io::Result<()>. No boxed async closure is needed. Processors must not block on network I/O or hold resource borrows across awaits.

```rust
fn inspect(header: Res<RequestHeader>, model: Res<RouterModel>) {
    println!("{} {}", model.0.name, header.method);
}
router.add_processors(HeaderReceived, inspect);
```

Direct registration accepts Clone + Send + Sync functions, captured closures, struct prototypes, or tuples, cloning them to create independent processor instances per connection. Fields containing Arc handles intentionally remain shared; request-specific state should be owned by the processor or Resources. configure_stage accepts a reusable Send + Sync factory and constructs non-Clone processor structs when that stage is first reached within a connection. Header parsing failure constructs no stages; HeaderReceived rejection skips constructing BodyStarted. Stages are not shared or locked across connections. Local state and mutable closure fields persist only for repeated runs in the same connection; a panic fails that connection task without poisoning another connection's stage. The synchronous runner uses dependency order; the async runner executes compatible processors in bounded completion-driven execution. chain creates success dependencies. An I/O error prevents new work; already-running siblings may finish. SEC provides before/after dependency ordering and typed run conditions. run_stage is sequential; run_stage_async supports bounded compatible parallel work over private hecs storage.

Router owns connection/ stream handling and header parsing, plus router/ model resources and stage labels. SEC owns generic processors, resources, stages, plugins, and execution. Router embeds SEC App, creates an Execution for each stream, and preserves existing generic public imports through re-exports. This organization does not change execution or consumer imports. Execution enters BodyStarted after HeaderReceived succeeds and ends after BodyStarted, without body consumption or provider dispatch.

Header parsing accepts at most 32 KiB and 64 fields and uses a 4 KiB buffered reader. Incomplete, malformed, or oversized headers fail before processors run. No headers are logged by the library. There is no header timeout yet; the caller controls cancellation. No request-body consumption, provider dispatch, or further stages are included.

## BodyStarted and selected provider resources

BodyStarted marks the transition into the body-processing stage. It runs once after successful HeaderReceived processors, before the reader consumes any body bytes. It also runs for requests with no body and never waits for payload arrival. The same Resources store is shared across both stages, so header changes and resources remain visible. Header rejection skips BodyStarted.

Processors can request `ContextWriter` to queue `insert_resource(value)`. Inserts are applied after that processor succeeds and all parameter borrows have ended, before the next processor runs. A failed processor discards its pending inserts and stops processing. This is a small deferred insertion facility, not a transaction: ordinary ResMut changes are not rolled back on failure.

A consumer-supplied selection processor can inspect its available provider instances and insert a selected instance or Arc handle. The next processor reads that exact resource through Res<T>. Selection failures propagate as I/O errors. No built-in provider ordering, health, credential, protocol, or fallback rules are selected here; concrete provider clients remain unimplemented. The executable example uses an explicitly synthetic provider instance to demonstrate resource insertion without contacting an upstream.

## Struct processors

A struct implements the safe `Processor::run(&mut self, &Resources) -> io::Result<()>` method and can be passed directly to add_processors, alone or alongside functions in a tuple. Direct registration clones the prototype for each connection; configure_stage can instead construct fresh non-Clone instances. Owned fields persist within a connection; resource lookup failures propagate through the stage. No unsafe method is required. Custom structs default to exclusive access; access declarations can enable compatible parallel work while actual borrows remain checked.

The ECS Router example uses function processors with a Local counter. A consumer can also implement Processor on a struct and register a cloneable prototype or use configure_stage to construct independent instances.

## Runnable ECS Router example

`router/examples/ecs_router.rs` demonstrates the current HeaderReceived and BodyStarted flow using consumer-supplied plugins. It creates a Core Model and three loopback connections outside Router, then supplies their streams through on_connection. Two demo credentials resolve to different Principals; an invalid credential returns an authorization error and never enters BodyStarted.

The authorization plugin wraps an async function with async_processor. It uses Owned<RequestHeader>, a shared synthetic auth service, and ContextWriter to insert Principal. Model-access checking and header inspection depend on authorization and may overlap. A Local counter starts at one for each connection. The routing plugin reads an immutable, shared provider-availability snapshot, queues a synthetic SelectedProvider handle, and chains a processor that reads it after insertion. Availability is configured once; no health probe runs per connection.

```bash
cargo run -p router --example ecs_router
```

The example completes automatically and prints accepted users, per-connection counters, selected provider/model, and the expected rejected connection. Output order may vary because connections and compatible processors run concurrently. It reaps every task through join_next and propagates unexpected failures. It uses no database, application startup, real authentication client, upstream request, response forwarding, or replay implementation. The Router still stops before consuming the body.

## SEC execution boundary

See [SEC execution](https://github.com/Midwess/compallm/wiki/Llm-router-sec) for the generic App, Plugin, Execution, shared resources, and ordering contracts. HTTP driver code manually invokes HeaderReceived and BodyStarted. SEC defines no lifecycle, rewind, networking, provider behavior, or replay storage. Repeating run_stage invokes the same cached stage against current Resources; caller-owned input and state preparation determine replay behavior.

SEC async usage: wrap an async function with async_processor, use owned snapshots or Shared handles, and await Execution::run_stage_async. Existing synchronous struct processors remain supported. See the SEC execution page for access declarations, deferred-work barriers, failure, and cancellation contracts. Router still invokes stages manually; replay is not a scheduler primitive.
