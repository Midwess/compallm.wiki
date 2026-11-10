# Stream adaptation and replay

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Stream adaptation and replay

## Adapter contracts

The ECS-independent adapter exposes Text2TextRequestTranslator<S,T,D,E> and a matching response translator with four component setters and next/translate/flush. Source/target use futures_io AsyncRead/AsyncWrite, pinned in boxes without copying payload buffers. Component types remain fixed; explicit trait objects support heterogeneous codecs. No blanket Send, Unpin, or static bound is imposed. There is no full-forward helper or decoder factory.

Request decoders advance an input suffix with caller-owned RequestScratch and return events, input requests, progress, or completion. Production text events carry lengths into scratch; RequestEvent<T> also supports consumer-owned/borrowed representations. Encoders accept metadata and consume pending text through borrowed suffix cursors. Neither codec retains payload slices or allocates fragment/event buffers. Finishing requires validated EOF and rejection of trailing invalid data.

The translator owns input, decoded-text/deferral scratch, and output allocations, allocated at construction and reused until drop. Its resolved buffer_bytes sizes each transport buffer and each scratch window; zero selects 16 KiB per window. Scratch partitions share one allocation. Request decoders use supplied scratch capacities rather than constructor limits or scratch-requirement declarations. Encoders incrementally consume supplied text without a separate fragment limit. A pending text event prevents decoding or scratch reuse until encoding consumes all text and requests another event. Target model configuration remains borrowed. Response contracts are unchanged; response protocol codecs remain pending.

`new(buffer_bytes, steps_before_yield)` uses 16 KiB/64 for zeros. next().await reads once; zero records EOF requiring translation/finalization. It requires initial state or NeedInput, with no unread data, encoder work, or pending output. Repeated next after EOF returns zero. translate() does no I/O, returning OutputReady(length), NeedInput, Progress, or Finished within the iteration budget. Yield between progress-only steps. EOF validation precedes finalization. Codecs/readers must bound work; the budget cannot preempt blocking calls.

Reader-internal storage remains external. [OpenAI request codecs](https://github.com/Midwess/compallm/wiki/Llm-router-openai-request-codecs) bound decoded fragments and role-late text in translator scratch, rejecting deferral overflow rather than spooling. Content before role still needs storage because MessageStarted requires a known role; changing event order would only move that need into encoding. Whole conversations, event collections, and large tool arguments must not be accumulated in RAM.

OpenAI Chat/Responses and [Anthropic Messages](https://github.com/Midwess/compallm/wiki/Llm-router-anthropic-request-codecs) cover text-only request subsets, not full compatibility. Response/SSE codecs, persistent backends, and HTTP fallback remain unimplemented. [Request replay](https://github.com/Midwess/compallm/wiki/Llm-router-request-replay) retains original bytes independently.

## Processing and replay ownership

Transport buffers and request scratch never resize or transfer. Cursors track input, scratch, pending text, and output. Unescaping writes into scratch; escaping writes into output, without whole-chunk copies or payload allocations.

All four setters are required before processing and return mutable self on success. State errors preserve progress. Active attempts reject replacement. After Finished or I/O/codec failure, the first setter drops all old components and resets cursors; supply four fresh components. Finished reconfiguration waits for any pending flush. Dropping a step future keeps stored components/progress; resume the same I/O method. Abandon active attempts by dropping the translator. No method calls poll_close or performs async cleanup on Drop. Owned component values follow their own Drop behavior; pass a borrowed/pinned writer reference to retain caller ownership.

Translation processes live input without retention. Late validation can follow partial provider output. Callers own deadlines, limits, prevalidation, replay, writer closure, and partial-target disposal. Retries require fresh sources and codecs.

Independent `Replay::new(source, store)` incrementally retains/seals through `retain().await`; `open_reader().await` ensures retention and opens an owned reader at byte zero. Private synchronous `ReplayState::proceed(ReplayEvent)` returns `ReplayAction` or `ReplayStateError`, controlling Fresh → Retaining → Ready and Closing → Closed. Set before awaits, Retaining blocks incomplete reuse; Closing blocks readers but permits cleanup retries. Successful `close()` is idempotent. Reader failures preserve sealed storage. Unpolled operations change nothing. Retention self-wakes/yields every 64 chunks. No tasks are spawned; Drop cannot guarantee asynchronous cleanup.

ReplayStore backends bound capacity and define cleanup/truncation/expiry; seal does not imply durability. ReplayError distinguishes input, storage, incomplete retention, and closed lifecycle. Opening the first reader requires full retention. Callers own retry eligibility and cleanup. Production backends and concurrent live retention are unimplemented.

Shared `TranslationError` distinguishes input/codec failures, target io errors, missing components, and invalid operation order. I/O/codec errors make an attempt failed until reconfiguration. `flush().await` writes only the unflushed suffix and calls poll_flush; it never calls poll_close, including after Finished. Persist offsets as each partial write succeeds; cancellation during write/flush can resume without duplicate bytes. Pending output blocks next/translate until flush succeeds. WriteZero and invalid lengths fail explicitly. Cooperative yielding bounds ready partial writes. No tasks are spawned.

Client protocol stays fixed; request encoder and response decoder follow the provider. Both directions use identical stepping conventions but distinct codec/event contracts. Only one operation may mutably borrow a translator at a time. Concurrent responses require separate instances. No response replay or transfer of failed decoder state is provided. HTTP output must support borrowed writes rather than assume owned chunks.

The supervisor owns response commitment, status, headers, pooled HTTP clients, credentials, deadlines, retry eligibility, and attempt-local ECS executions. It must cancel/join provider I/O before fallback: completing or canceling forwarding does not prove HTTP completion. Never silently restart after committing a response. Canceled SEC executions are discarded. Replay does not guarantee exactly-once provider processing or billing.

Any future [application-local SEC integration](https://github.com/Midwess/compallm/wiki/Llm-router-orchestration) must retain original bytes separately from decoding using bounded shared handles, not payload copies. Its storage failure must disable fallback without stopping live forwarding. Raw chunks do not imply JSON boundaries; ECS guards must not cross awaits. Backends, bounds, retry policy, and durability remain consumer requirements. Root `router` is unchanged.

## HTTP integration

Inputs already implementing `futures_io::AsyncRead` fill translator-owned storage directly. Axum body streams and byte-replay readers require a Stream-to-AsyncRead bridge such as `TryStreamExt::into_async_read()` after mapping errors to `io::Error`; that bridge may copy owned source chunks into the input slice. Tokio I/O can use tokio-util compatibility adapters. An owned-chunk output such as `reqwest::Body::wrap_stream` cannot directly borrow output scratch. Bridge buffering/copies, HTTP framing, headers, cancellation, and commitment remain outside translation. No inference handler is provided.

## Caller loop

A Tokio caller configures concrete components and drives the progress states explicitly:

```rust
use adapter::codec::TranslateStep;

translator.set_source_stream(reader)?
    .set_target_stream(writer)?
    .set_decoder(decoder)?
    .set_encoder(encoder)?;

loop {
    match translator.translate()? {
        TranslateStep::NeedInput => { translator.next().await?; }
        TranslateStep::OutputReady(_) => translator.flush().await?,
        TranslateStep::Progress => tokio::task::yield_now().await,
        TranslateStep::Finished => {
            translator.flush().await?;
            break;
        }
    }
}
```

Closure of the target remains the caller's responsibility. All-ready readers/writers can keep the outer loop runnable even without Progress; async consumers should also bound ready batches and yield between them.

## Direct request codecs

Consumers bypassing the translator choose positive fragment capacity and nonnegative deferred capacity for RequestScratch, retain it for the attempt, and fully drain each event before decoding again. Zero deferred capacity allows only empty content before role. `RequestScratch::reset()` prepares storage for a fresh attempt; never reset it while text is pending. Production decoders are constructed with new() and also implement Default.

```rust
let mut scratch = RequestScratch::new(16 * 1024, 16 * 1024)?;
// After decoder.advance(&mut input, eof, &mut scratch) returns Event(event):
let mut text = match &event {
    RequestEvent::TextFragment(len) => &scratch.text()[..*len],
    _ => &[],
};
encoder.accept(event)?;
// Repeat encoder.advance(&mut text, &mut output) until NeedEvent,
// flushing each reported output prefix before reusing output storage.
```

`cargo test -p adapter --test request_scratch` verifies zero allocations during configured production translation, scratch-address reuse across attempts, pending fragments across canceled partial flushes, split escapes/Unicode, and rejection of invalid scratch sizes or text suffix contracts.
