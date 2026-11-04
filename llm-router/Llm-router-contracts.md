# Router contracts and usage

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Contracts

## Runtime connection admission

The root `router` crate provides a model-scoped Router. Connection acquisition belongs to the caller.

```rust
let mut router = Router::new("general-chat");
router.on_connection(stream)?;
router.on_connection(another_stream)?;
```

`on_connection(&mut self, stream) -> io::Result<()>` is a runtime method. It creates and tracks a `Connection` containing the fixed model identity, peer address, and stream. It does not register a handler, consume Router, or return `&mut Self`.

`connections()` returns the tracked connection slice; `connections_mut()` permits the initial example to process a tracked stream. Admission consumes no payload. Dropping Router closes its owned streams. This scaffold has no scheduler, run loop, automatic completed-connection removal, or background task. Consumers must bound admitted connections until lifecycle management is added.

## Example

`router/examples/intercept_tcp.rs` obtains a connection outside Router, admits it through `on_connection`, and echoes bytes through the tracked stream using a 4 KiB buffer and awaited writes. It handles one stream and exits at EOF or Ctrl-C.

```bash
cargo run -p router --example intercept_tcp
```

From another terminal:

```bash
printf 'hello router' | nc 127.0.0.1 7000
```

An optional bind address argument supports `127.0.0.1:0`. This demonstrates owned stream tracking, not inference, protocol parsing, or provider dispatch.
