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

`Connection::run` owns the stream and currently echoes bytes with a 4 KiB buffer and awaited writes. Each connection runs independently. `join_next()` reaps one task and exposes its join result and I/O result. Dropping Router aborts tracked tasks. Consumers own admission limits and must reap completed tasks during long-lived operation.

## Example

`router/examples/intercept_tcp.rs` constructs a Core Model, obtains a stream outside Router, and submits it. It waits for connection completion or Ctrl-C. No application startup or database migration runs.

```bash
cargo run -p router --example intercept_tcp
```

From another terminal:

```bash
printf 'hello router' | nc 127.0.0.1 7000
```

An optional bind address argument supports `127.0.0.1:0`. Model resolution, schedules, plugins, authorization, HTTP parsing, provider dispatch, and fallback remain separate work.
