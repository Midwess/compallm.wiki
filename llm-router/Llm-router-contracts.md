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

`router.add_systems(HeaderReceived, system)` registers an asynchronous system during setup. Each system receives mutable `HeaderContext`: the Core Model, peer address, and parsed `RequestHeader` containing method, target, HTTP minor version, and header fields. Header values remain bytes; parsing does not normalize or collapse duplicate fields.

Systems run in registration order for each connection and may reject processing with an I/O error. Each connection captures the schedule when admitted; later registration applies to future connections. Shared captured system state must support concurrent calls across connections.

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
