# Elastic durability

[Defuse architecture](https://github.com/Midwess/compallm/wiki/Defuse)

## Native 9P mounts

`elastic-cli mount` runs in the foreground. The CLI connects to the broker with the mounting user’s numeric IDs. A local FUSE filesystem uses a private Unix socket to issue 9P2000.L requests to Elastic. Linux needs FUSE 3, and macOS needs macFUSE.

```sh
mkdir -p ~/mnt/elastic
elastic-cli mount --broker wss://files.example.com ~/mnt/elastic
elastic-cli stats ~/mnt/elastic
elastic-cli flush ~/mnt/elastic
elastic-cli publish ~/mnt/elastic
elastic-cli unmount ~/mnt/elastic
```

Run `elastic-cli config init --broker wss://files.example.com` to create
`~/.elastic/config.toml`. The file holds the broker, identity, cache budget,
controller settings, timeouts and mount defaults. Use `config set` for common
settings, edit the TOML for other fields, and use `config show` to see the
effective configuration. `--config PATH` selects a different file. Mount flags
override those settings for one run.

On macOS 15.4 or later, use `elastic-cli mount --fuse-backend fskit MOUNTPOINT`
to mount without a kernel extension. FSKit support requires macFUSE 5.3.3 or
later. Use macFUSE 5.5 or later on macOS 27 for its FSKit read fixes. Enable
macFUSE under **System Settings → General → Login Items & Extensions → File
System Extensions** and run the mount as your logged-in user.
[macFUSE backends](https://github.com/macfuse/macfuse/wiki/FUSE-Backends)

Run the mount in its own terminal. The mount directory must be empty. `--read-only` serves published data. `stats --no-stream` takes one sample, and `--json` emits structured output. Stats include process CPU and RSS, local cache occupancy, cloud transfer totals and flush status.

The content cache lives under the system temporary directory by default. The default disk budget is 1 GB. The CLI keeps draft recovery proofs in `~/.elastic/mounts` so the next writable mount can reopen the same draft. Keep temporary cache files until outstanding writes have flushed if you need to recover local content after a crash.

The mount prints its broker identity, flush interval, and publication setting.
Automatic flush runs every six seconds when there are pending writes. Change
the interval with `elastic-cli config set --flush-interval SECONDS` before
mounting. A flush uploads new content and persists the draft.

`elastic-cli publish MOUNTPOINT` publishes the active draft and opens a fresh
draft on the same mount. Omit the mount point to publish every writable mount
started by the current user. The mount pauses filesystem requests while the
broker publishes and reports success or an error in the foreground log.

A clean unmount or Ctrl+C publishes by default. Use `elastic-cli unmount
--keep-draft MOUNTPOINT` to save the draft for the next mount, or set
`elastic-cli config set --publish-on-unmount false` before mounting to make draft
retention the default.

## Configuration

```toml
[elastic]
sync_writes = false
ignore_fsync = false
flush_interval_secs = 10
```

`sync_writes = false` acknowledges writes without a forced local cache flush or a durability wait at every broker content transition. Encoded bytes and descriptors still pass through the local I/O adapter; Elastic does not retain an unbounded RAM write queue. Reads can observe accepted edits before persistence.

`sync_writes = true` delays successful mutation acknowledgements until local data is flushed, pending segment uploads are drained and broker metadata is persisted. The owner can combine completed concurrent writes behind a persistence fence. Per-writer ordering and the configured concurrency/memory limits remain in effect.

`ignore_fsync = false` honors `Elastic::flush`, `sync_all` and `sync_data`. When true, those client calls skip persistence. Cancellation, handle validation and previously recorded fatal flush errors still apply. It does not disable automatic persistence, commit or graceful shutdown. Combining it with synchronous writes is rejected.

`flush_interval_secs` is configurable, defaults to ten seconds and must be at least five seconds when loaded from TOML. Run `Elastic::run` continuously to drive the writer, uploads and automatic flushes.

## Persistence flow

1. The writer stops starting new edits at a durability fence and settles admitted edits.
2. Local cache flush waits for pending reservations and syncs file/directory generations not covered by a completed flush. Concurrent callers can share that flush; newer writes remain dirty.
3. Upload draining finalizes available content and completes required transfers.
4. The broker persists metadata and checks the relevant restart-history obligation before acknowledging success.

File sync retains file-scoped history checks even when the underlying metadata persistence is global. Global flush covers the client’s pending history obligations. Neither operation commits or publishes the draft.

The broker persistence request used by Elastic is independent of `broker.ignore_fsync`, so the Elastic writer’s automatic persistence cycle cannot become a no-op because that broker option is enabled. Ordinary broker Flush/Fsync requests retain their broker-level configuration semantics.

## Reads, writes and upload plans

Each read obtains a broker plan, including when the content is cached locally. The plan identifies the current file view, authorized source frames and ordered byte slices. Elastic stores no file-tree cache. It decodes each distinct frame once per plan and assembles the requested bytes. Continuation plans handle highly fragmented ranges and must retain the captured content revision.

`BeginWrite` admits a positional range and reserves output frame IDs and bounded completion capacity. Tree nodes use content hashes and need no ID reservation. Optional hashes start dedup checks in the broker without delaying admission; final candidates arrive with EndWrite. Existing alignment and shifted full-frame matching use rolling checksums and BLAKE3 confirmation. New bytes are padded to 32 KiB, encoded and cached locally before EndWrite is sent.

Write admission keeps its queued, sent and cancelled states under a short mutex; reactivation cannot turn a sent write back into queued work. Cancellation stops unsent work while dispatched writes retain their completion rules. State changes do not allocate replacement Arc payloads.

Frame hashes are stored in a vector indexed by aligned input position. Matching uses bounded exact-lookup hash maps with at most four source candidates per rolling checksum. A window digest is calculated at most once per matching step, and aligned windows reuse admission hashes. The whole-write retry fingerprint remains separate from frame-content hashes. Full 32 KiB chunks retain shared input bytes through compression; shorter chunks alone require padding allocation. BeginWrite uses borrowed encoding on initial submission and retries.

Writes of at least 512 KiB calculate hashes on the existing bounded CPU backend. Matching also uses that backend when a smaller input can trigger a shifted-frame scan. CPU work shares execution memory and concurrency limits with frame encoding; cancellation does not release its permits before dispatched work stops. Local frame synchronization still precedes EndWrite.

Failed writes use a separate cleanup deadline. Unsubmitted frames become disposable through slot metadata without reopening files. If EndWrite may have reached the broker, cleanup cancels and checks its operation status before releasing cached bytes; ambiguous or completed operations keep their payload protection.

The broker applies EndWrite through tracked workers while continuing request intake. Overlapping edits preserve order, and dependent reads and flushes wait for the operations they cover. Missing dedup results are retained without a flush-time requery. Existing verified frames can be reused across files in the same volume/key domain. Flush aliases let the local cache serve matching content without copying or redownloading its payload.

Each commit first calls PrepareCommit to seal the draft and merge logical edits. Final flush work uses the merged view. If another publication changes preparation preconditions, Elastic prepares and flushes again, up to eight attempts. Other drafts remain usable. Logical provenance is separate from physical compaction, allowing independent edits through unambiguous length changes while competing same-gap insertions remain conflicts.

`BeginFlush` returns the authoritative work plan. It may require nearby frame slices to be combined into new frames. Elastic prepares exactly those outputs, reports their encoded sizes and checksums, then obtains upload authorization through the same response model. It cannot omit required cleanup or substitute another layout. A failed or cancelled plan remains retryable. The broker supersedes cleanup if newer edits changed its sources.

Compaction processes bounded regions within the existing cache and execution budgets. GC reclaims obsolete storage after the broker publishes replacement references and old protections expire. Files without an active client may retain fragmentation.

## Failure and shutdown

A cancelled explicit sync can be retried. A local persistence failure is retained and later writes and syncs report failure. An automatic or synchronous-acknowledgement flush failure terminates the writer; callers do not receive successful synchronous acknowledgements for that failed cycle.

Graceful runtime shutdown settles accepted edits and persists dirty work before background services stop. `Elastic::close` also persists before releasing its uploader and broker session. Keep the host executor and I/O adapters alive until shutdown completes. Process termination or dropping the runtime future is not a graceful durability boundary.

Broker protocol version 25 carries optional early hashes, pre-commit preparation, tree-slice reads, cache aliases and unified preparation/upload plans. Frame authentication is DFR6 and independent of file identity; metadata requires DFV13 and a fresh volume. Broker and Elastic binaries must match. Elastic stores no operation journal; reconnect remains supported, but unflushed process-crash recovery is not promised.
