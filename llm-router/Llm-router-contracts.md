# Router contracts and usage

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Contracts

## TCP interception

The root `router` crate provides a model-scoped `Router`. A `Connection` carries the model name, peer address, and owned Tokio TCP stream. `on_connection` installs one asynchronous handler. It does not parse HTTP or infer an organization from raw TCP data.

`serve` takes an already-bound Tokio listener, accepts streams, and runs handlers concurrently. The default connection limit is 128; `with_max_connections` accepts a nonzero limit. At capacity, Router waits for a handler to finish before accepting another stream. Handler failures are reported without stopping acceptance. Listener errors end serving. Dropping the serving future aborts outstanding handlers.

The executable example echoes bytes using a 4 KiB buffer. It binds only to loopback by default, prints its address, and stops on Ctrl-C. It does not start the application or access a database.

```bash
cargo run -p router --example intercept_tcp
```

From another terminal:

```bash
printf 'hello router' | nc 127.0.0.1 7000
```

An optional address argument changes the bind address; `127.0.0.1:0` selects a free port. Consumers own per-connection parsing, timeouts, and buffering. The example's fixed buffer and awaited writes demonstrate bounded stream processing without claiming provider protocol compatibility.
