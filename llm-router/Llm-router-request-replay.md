# Request replay

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Request replay

## Scope and contracts

Replay retains the original request body as bytes. It does not retain decoded messages, translation events, or provider-encoded output, and it defines no event serialization format. Translation and storage are independent. Production provider codecs, persistent backends, concurrent live retention/forwarding, and HTTP fallback remain unimplemented.

`adapter::replay::Replay::new(source, store)` owns the original byte stream and its storage backend. `retain().await` incrementally appends source bytes in order, then seals storage. `open_reader().await` ensures retention and returns an owned reader starting at byte zero. Whole requests and conversations must not be collected in RAM; backends enforce capacity and bounded buffering.

The `ReplayStore` trait exposes `append(Bytes)`, `seal`, `open_reader`, and `abort`. Readers yield `Result<Bytes, E>` without borrowing the store. The adapter does not add headers, record tags, event lengths, or completion markers to the request body. Storage details belong to the backend; a production backend is not supplied by this scaffold.

## Lifecycle and failure handling

The private state machine controls Fresh → Retaining → Ready and Closing → Closed. Retaining is set before awaiting writes; failure or cancellation never makes partial retention ready. Only successful source EOF and storage sealing permit readers. `ReplayError` distinguishes input failure, backend failure, incomplete retention, and a closed lifecycle.

Reader-open/read failures do not change sealed storage. Backends must report truncation or expiry as errors, not clean EOF. `close().await` releases the source and calls backend cleanup; successful cleanup is idempotent and failed/canceled cleanup is retryable. Drop cannot guarantee asynchronous cleanup. Source EOF does not imply valid provider JSON: the decoder validates syntax and semantics when translating a reader.

The current API completes retention before opening the first reader and propagates retention errors. It does not offer a concurrent live-forwarding path. For any future such path, storage failure must disable fallback while independent live forwarding continues; that policy is not implemented by the current byte-retention API.

## Translation and fallback

Each attempt passes a fresh byte reader, decoder factory, sink, and encoder to `Text2TextRequestTranslator::forward`. The decoder reconstructs translation events from original input each time. The encoder receives the selected provider/model configuration for that attempt; replay does not select providers or rewrite the stored request model field.

`RequestEvent` values are transient translation data. `decode` exposes them for semantic processing, not replay or serialization. Only byte-based `forward` drives provider encoding and sink output; no standalone event-forwarding or event-storage path exists. Unsupported provider features fail explicitly until their codec contracts exist.

The supervisor owns retry eligibility, response commitment, HTTP cancellation/joining, deadlines, and attempt limits. Complete retention is necessary but not sufficient for fallback. Never silently restart a committed response. Retries must not repeat once-per-request persistence or billing side effects.

## Verification

`cargo test -p adapter --test replay` covers original-byte retention, readers, forwarding composition, failures, cancellation, and cleanup. `cargo test -p adapter --test request_events` covers translation events independently of storage. Neither requires migrations or application startup.

`cargo run -p adapter --example replay_request` demonstrates a fixed-capacity fixture store and fresh byte readers/codecs. It is not a persistent production store.
