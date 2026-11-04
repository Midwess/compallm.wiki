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

`Connection::run` owns the stream, parses one HTTP/1 request header block, and executes the HeaderReceived schedule. It then ends and closes the stream without processing the body. Each connection runs independently. `join_next()` reaps one task and exposes its join result and I/O result. Dropping Router aborts tracked tasks. Consumers own admission limits and must reap completed tasks during long-lived operation.

## HeaderReceived

`HeaderReceived` derives Bevy's ScheduleLabel. Both `add_systems(label, systems)` and `configure_schedule(label, configure)` accept any ScheduleLabel. Router stores definitions by interned label; admission builds a fresh Schedules registry by applying the registered configuration functions. A connection-local World owns that registry. After asynchronous parsing, Connection inserts RequestHeader, RouterModel, and PeerAddress resources and calls world.run_schedule(HeaderReceived).

Systems are ordinary synchronous functions converted by IntoSystem. They declare dependencies with typed parameters such as Res<RequestHeader>, Res<RouterModel>, ResMut<RequestHeader>, and Local<T>. Bevy initializes and caches parameter access and system state in the connection's Schedule. World data and executable system state are not shared across connections; explicitly captured Arc values can still be shared by the consumer.

```rust
fn inspect(header: Res<RequestHeader>, model: Res<RouterModel>) {
    println!("{} {}", model.0.name, header.method);
}
router.add_systems(HeaderReceived, inspect);
```

`add_systems` accepts cloneable functions or tuples, allowing new system instances for every connection. Bevy's configured graphs are not Clone. Use `configure_schedule(HeaderReceived, |schedule| { schedule.add_systems((first, second).chain()); })` to build chain, before/after, sets, and run conditions independently per connection. Registration order is not a sequencing guarantee; use explicit chain or ordering constraints. Configuration changes affect future connections only.

This replaces the async callback list. Standard Bevy system error handling applies; returning an error does not imply middleware-style short-circuiting. Authorization and rejection policy are not implemented. Panics surface through Tokio task join errors. Systems must not block on socket I/O or retain World borrows across awaits; Tokio remains responsible for stream reads and future network operations. Only HeaderReceived runs in this first implementation. Additional labels can be registered, but registration alone never executes a schedule; a future processing stage must explicitly call run_schedule with its label.

Header parsing accepts at most 32 KiB and 64 fields and uses a 4 KiB buffered reader. Incomplete, malformed, or oversized headers fail before systems run. No headers are logged by the library. There is no header timeout yet; the caller controls cancellation. No request-body processing, provider dispatch, or additional schedules are included.

## Example

`router/examples/intercept_tcp.rs` constructs a Core Model, obtains a stream outside Router, and submits it. It waits for connection completion or Ctrl-C. No application startup or database migration runs.

```bash
cargo run -p router --example intercept_tcp
```

From another terminal:

```bash
printf 'GET / HTTP/1.1\r\nHost: localhost\r\n\r\n' | nc 127.0.0.1 7000
```

An optional bind address argument supports `127.0.0.1:0`. Model resolution, other schedules, plugins, authorization policy, body processing, provider dispatch, and fallback remain separate work.
