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

`ScheduleLabel` is a local marker trait. Custom label types implement it without a derive macro; labels are distinguished by Rust type. Both `add_systems(label, systems)` and `configure_schedule(label, configure)` accept any label. Router stores definitions by TypeId and builds independent schedules for each connection. Only HeaderReceived is invoked at this stage; registering other labels does not run them.

`Resources` stores typed values for one connection. RouterModel and PeerAddress are inserted before reading; RequestHeader is inserted after parsing. `Res<T>` reads a resource, `ResMut<T>` mutates one, and `Local<T>` holds default-initialized system state. Resources use checked RefCell borrowing without unsafe code. Missing resources or conflicting borrows produce errors rather than aliased mutable references. Resource types must be Send + Sync + 'static; no Resource derive is required.

`IntoSystem` converts normal functions into stateful System instances; SystemParam fetches their declared parameters. Systems accept up to four parameters and return either unit or io::Result<()>. No boxed async closure is needed. Systems must not block on network I/O or hold resource borrows across awaits.

```rust
fn inspect(header: Res<RequestHeader>, model: Res<RouterModel>) {
    println!("{} {}", model.0.name, header.method);
}
router.add_systems(HeaderReceived, inspect);
```

Registration accepts cloneable functions, captured closures, or tuples. Independent system instances are created for each connection, preserving connection-local closure and Local state. Explicitly captured Arc values may share consumer state. Systems execute sequentially in registration order; tuple chain syntax also declares that sequence. An I/O error stops execution and returns through the connection task. There is no dependency graph, before/after configuration, condition engine, parallel executor, or ECS World.

The implementation separates resources.rs, system.rs, schedule.rs, router.rs, connection.rs, and header.rs. lib.rs contains declarations and exports. Only HeaderReceived runs; parsing ends after that schedule without body processing or provider dispatch.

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
