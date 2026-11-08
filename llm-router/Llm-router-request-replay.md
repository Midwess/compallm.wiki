# Request replay

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Request replay

## Scope and contracts

Replay retains the original request body as bytes, never decoded messages, translation events, or provider output. No event serialization format exists. `Replay` owns source consumption and uses the `ReplayStore` contract independently of ECS. Production codecs, persistent backends, concurrent live retention/forwarding, and HTTP fallback remain unimplemented.

`adapter::replay::Replay::new(source, store)` owns the original byte stream and its storage backend. `retain().await` incrementally appends source bytes in order, then seals storage. `open_reader().await` ensures retention and returns an owned reader starting at byte zero. Whole requests and conversations must not be collected in RAM; backends enforce capacity and bounded buffering.

The `ReplayStore` trait exposes `append(Bytes)`, `seal`, `open_reader`, and `abort`. Readers yield `Result<Bytes, E>` without borrowing the store. The adapter does not add headers, record tags, event lengths, or completion markers to the request body. Storage details belong to the backend; a production backend is not supplied by this scaffold.

## Lifecycle and failure handling

The private state machine controls Fresh → Retaining → Ready and Closing → Closed. Retaining is set before awaiting writes; failure or cancellation never makes partial retention ready. Only successful source EOF and storage sealing permit readers. `ReplayError` distinguishes input failure, backend failure, incomplete retention, and a closed lifecycle.

Reader-open/read failures do not change sealed storage. Backends must report truncation or expiry as errors, not clean EOF. `close().await` releases the source and calls backend cleanup; successful cleanup is idempotent and failed/canceled cleanup is retryable. Drop cannot guarantee asynchronous cleanup. Source EOF does not imply valid provider JSON: the decoder validates syntax and semantics when translating a reader.

`Replay` completes retention before opening its first reader and propagates retention errors. It does not provide a concurrent live-forwarding path. A future [application-local SEC loop](https://github.com/Midwess/compallm/wiki/Llm-router-orchestration) must keep live forwarding running with fallback disabled when storage fails; that behavior is not implemented by this source-owning API. Readers require complete source EOF and successful sealing. Cleanup remains explicit and retryable.

## Translation and fallback

Each attempt passes a fresh `futures_io::AsyncRead` reader, decoder factory, `AsyncWrite` target, and encoder to `Text2TextRequestTranslator::forward`. ReplayStore readers remain byte streams; map their errors to `io::Error` and bridge them with `TryStreamExt::into_async_read()`. Such a bridge can copy source chunks into the persistent input buffer. The decoder reconstructs translation events each time. Provider/model selection belongs to the attempt's encoder; replay never rewrites stored bytes.

`RequestEvent` values are transient translation data inside forwarding. `RequestDecoder` defines the decoder contract; no standalone decoder-stream implementation or event-storage path exists. Byte-based `forward` drives decoding, provider encoding, and borrowed output writes. Unsupported provider features fail explicitly until their codec contracts exist.

The supervisor owns retry eligibility, response commitment, HTTP cancellation/joining, deadlines, and attempt limits. Complete retention is necessary but not sufficient for fallback. Never silently restart a committed response. Retries must not repeat once-per-request persistence or billing side effects.

## Verification

`cargo test -p adapter --test replay` covers original-byte retention, readers, forwarding composition, failures, cancellation, and cleanup. `cargo test -p adapter --test request_events` covers translation events independently of storage. Neither requires migrations or application startup.

The tests use fixed-capacity fixture storage and fresh byte readers/codecs, not a persistent production store.
