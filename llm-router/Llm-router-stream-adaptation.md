# Stream adaptation and replay

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → Stream adaptation and replay

## Adapter contracts

The `adapter` crate provides ECS-independent incremental translation and byte replay. `Text2TextRequestTranslator<S,T,D,E>` and the matching response translator store a reader, writer, decoder, and encoder. Each has `set_source_stream`, `set_target_stream`, `set_decoder`, `set_encoder`, `next`, `translate`, and `flush`. There is no full-forward helper or decoder factory. Source/target use futures_io AsyncRead/AsyncWrite. No blanket Send, Unpin, or static requirement is imposed; generic fields determine Send behavior. Reader/writer objects are pinned in boxes without copying payload buffers. Types remain fixed per translator; callers can explicitly choose boxed trait objects for heterogeneous provider codecs.

Request codecs use state-only machines with translator-owned payload storage. Request decoders receive `&mut &[u8]` plus caller-owned `RequestScratch`, advance the input suffix, and return an event, request input, or finish. A text event carries its decoded byte length, referring to the scratch prefix. `RequestEvent<T>` also permits explicitly owned or borrowed text representations for consumers; production decoding uses lengths, never owned text allocations. Request encoders accept event metadata and receive the pending text slice on every advance, consuming it through a suffix cursor. Neither codec retains request payload slices or allocates fragment/event buffers. Finishing requires validated EOF and rejection of trailing invalid data.

The translator owns input, decoded-text/deferral scratch, and output allocations. Decoder scratch requirements declare fragment and role-late capacities. Setting a decoder prepares reusable scratch outside processing; subsequent attempts may enlarge scratch during configuration, never while translating/flushing. Scratch partitions share one allocation. A pending text event prevents decoding or scratch reuse until the encoder requests another event and all text has been consumed. Encoder syntax/UTF-8/escape progress is constant-size state. Target model configuration is borrowed, not copied; its owner must outlive the encoder. Response contracts remain separate and unchanged; response protocol codecs remain pending.

`new(buffer_bytes, steps_before_yield)` uses 16 KiB/64 for zero arguments. `next().await` performs one read into input and returns its byte count; zero records EOF, which still requires translation/finalization. It is permitted initially or after NeedInput, not with unread data, encoder work awaiting translation, or unflushed output. Repeated next after EOF returns zero without reading again. `translate()` does no I/O: it drains encoder work and decodes within the iteration budget, returning OutputReady(length), NeedInput, Progress, or Finished. Progress requires another translate call; async callers should yield between progress-only steps. EOF validation precedes encoder finalization. Codecs/readers must bound work; the budget cannot preempt blocking calls.

Reader-internal storage remains external. [OpenAI request codecs](https://github.com/Midwess/compallm/wiki/Llm-router-openai-request-codecs) bound decoded fragments and role-late text in translator scratch, rejecting deferral overflow rather than spooling. Content before role still needs storage because MessageStarted requires a known role; changing event order would only move that need into encoding. Whole conversations, event collections, and large tool arguments must not be accumulated in RAM.

The driver and minimal events are foundation work. OpenAI Chat Completions/Responses request codecs support an explicit text-only subset. [Anthropic Messages request codecs](https://github.com/Midwess/compallm/wiki/Llm-router-anthropic-request-codecs) use the same bounded machinery and explicit target token-budget configuration. Response/SSE codecs, persistent backends, and HTTP fallback remain unimplemented. No general protocol-pair compatibility is promised. [Request replay](https://github.com/Midwess/compallm/wiki/Llm-router-request-replay) retains original bytes independently of translation.

## Processing and replay ownership

Both translators own input/output Vec allocations created in new. Neither transport allocation is resized, replaced, or transferred by configuration or processing. Request scratch is prepared when configuring a decoder and reused across processing, flushes, and compatible future attempts. Read cursors, scratch lengths, pending-event offsets, and output offsets track valid slices. JSON unescaping writes into decoded scratch; escaping writes into output. No whole-chunk input copy or event-payload allocation is introduced. A single allocation for all regions is unnecessary; codecs see slice windows, independent of backing allocation layout.

All four setters are required before processing and return mutable self on success. State errors preserve progress. Active attempts reject replacement. After Finished or I/O/codec failure, the first setter drops all old components and resets cursors; supply four fresh components. Finished reconfiguration waits for any pending flush. Dropping a step future keeps stored components/progress; resume the same I/O method. Abandon active attempts by dropping the translator. No method calls poll_close or performs async cleanup on Drop. Owned component values follow their own Drop behavior; pass a borrowed/pinned writer reference to retain caller ownership.

Translation processes live input without retention. Late validation can follow partial provider output. Callers own deadlines, limits, prevalidation, replay, writer closure, and partial-target disposal. Retries require fresh sources and codecs.

Independent `Replay::new(source, store)` incrementally retains/seals through `retain().await`; `open_reader().await` ensures retention and opens an owned reader at byte zero. Private synchronous `ReplayState::proceed(ReplayEvent)` returns `ReplayAction` or `ReplayStateError`, controlling Fresh → Retaining → Ready and Closing → Closed. Set before awaits, Retaining blocks incomplete reuse; Closing blocks readers but permits cleanup retries. Successful `close()` is idempotent. Reader failures preserve sealed storage. Unpolled operations change nothing. Retention self-wakes/yields every 64 chunks. No tasks are spawned; Drop cannot guarantee asynchronous cleanup.

ReplayStore is unchanged. Backends bound capacity, define live-reader cleanup, and report truncation/expiry; seal does not imply durability. ReplayError distinguishes input, storage, incomplete retention, and closed lifecycle. Configure each fresh replay reader as source after its AsyncRead bridge; opening the first requires full retention. Callers own retry eligibility, partial-target disposal, and cleanup. Tests use bounded fixture storage, not a production backend. Concurrent live retention is not implemented.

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

Consumers bypassing the translator allocate scratch from decoder requirements, retain the same scratch for the attempt, and fully drain each event before decoding again. `RequestScratch::reset()` prepares retained storage for a fresh attempt; never reset it while text is pending.

```rust
let (fragment, deferred) = decoder.scratch_requirements();
let mut scratch = RequestScratch::new(fragment, deferred)?;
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
