# Router contracts and usage

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Contracts

## Dedicated stream interception

The root `router` crate provides a model-scoped `Router`. The caller obtains an established Tokio TCP stream; Router does not own a listener or open outgoing connections.

```rust
let mut router = Router::new("general-chat");
router.on_connection(|connection| Box::pin(intercept(connection)));
router.handle(stream).await?;
```

`on_connection` mutably borrows Router and appends a handler; it does not consume Router. Handlers borrow the same `Connection` and run in registration order. The first error stops processing. `handle` borrows Router and transfers the supplied stream into `Connection`, alongside the model name and peer address. Its final I/O result returns directly to the caller. Router does not spawn tasks, queue work, or buffer payloads. Multiple handle calls can run concurrently under consumer control. Cancellation drops the handling future and its owned stream unless the interceptor transferred it elsewhere.

## Example

`router/examples/intercept_tcp.rs` owns the listener outside Router, accepts one connection, and passes only the resulting stream to `handle`. Its echo interceptor uses a 4 KiB buffer and awaited writes. The executable handles one stream and exits when it closes or Ctrl-C is pressed.

```bash
cargo run -p router --example intercept_tcp
```

From another terminal:

```bash
printf 'hello router' | nc 127.0.0.1 7000
```

An optional bind address argument supports `127.0.0.1:0` for a free port. This is a transport demonstration, not an inference server or provider integration. Consumers own connection acquisition, concurrency, limits, parsing, timeouts, and shutdown.
