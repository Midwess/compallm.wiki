# Elastic durability

[Defuse architecture](https://github.com/Midwess/compallm/wiki/Defuse)

## Native 9P mounts

`elastic-cli mount` runs in the foreground. The CLI connects to the broker with the mounting user’s numeric IDs. FUSE mounts use a private Unix socket to issue 9P2000.L requests to Elastic. Linux uses FUSE 3. On macOS, the FUSE backend uses macFUSE.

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

The content cache lives under the system temporary directory by default. It
grows as writes and reads add frames. The CLI keeps draft recovery proofs in
`~/.elastic/mounts` so the next writable mount can reopen the same draft.

The mount prints its broker identity, flush interval, and publication setting.
Automatic flush waits 30 seconds after changes first become pending. Change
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

## macOS NFS mounts

`elastic-cli mount --backend nfs MOUNTPOINT` runs a localhost NFSv3 server using
`nfsserve`. The CLI invokes macOS’s `mount_nfs` through `sudo`. The NFS adapter
calls Elastic directly and uses the same draft, cache,
flush, and publication commands as a FUSE mount. Each NFS export serves the
volume root.

Build with `cargo build --locked --release -p elastic-cli --no-default-features`
to use NFS without the macFUSE library. Pass `--backend nfs --nfs-serve-only` to
run the export in the foreground and run the printed mount command in a
different terminal.

The listener binds to loopback and accepts one mount handshake per export.
The mount is interruptible. macOS can detach it after the server remains
unresponsive for 30 seconds once macOS has reported the outage.
File handles are scoped to that export. All requests use the mount’s configured
broker identity. Successful NFS `WRITE` replies report `FILE_SYNC` after
buffering the data. That reply does not guarantee that the write survives a
crash, and clients may omit `COMMIT`. An explicit NFS `COMMIT` still syncs the
affected file's cached bytes and records pending edits in the recovery journal.
Elastic reuses the admitted NFS record buffer for the write payload. The local
cache on macOS and Linux appends a batch of interleaved frame descriptors and
payload slices in one vectored write. The cache indexes the batch once and
releases the receive buffer when the write completes. The batch footer and
checksum let recovery skip incomplete appends.
For a warm, aligned 1 MiB WRITE in one RPC fragment, macOS can receive the
payload directly into its frame positions in a preallocated cache segment.
The frame headers and checksum footer are written after the payload arrives.
Mapped segments use a separate filename prefix and the same batch records and
`COMMIT` behavior. A client that predates mapped segments cannot recover
locally pending edits from them.
Elastic assigns `mtime` and `ctime` when it accepts a buffered write and reports
them with the pending file size. The write carries its timestamp through journal
recovery and broker submission, so draining the buffer does not change its
reported `mtime`. Explicit `mtime` updates run after earlier buffered writes to
that file.
Elastic hashes, compresses, and encrypts frames during upload preparation,
after local staging. The CLI uploads draft content on its background schedule.
`elastic-cli flush` waits for uploads and broker persistence, and
`elastic-cli publish` publishes the draft.

The adapter reuses up to 64 cached write handles and expires them after five
seconds of inactivity. For `SETATTR`, it uses the broker's before-and-after
attributes to keep the write handle when ownership stays the same and no write
permission bits were removed. Unlink, rename replacement, and draft publication
invalidate affected handles. NFS uses the shared Elastic metadata cache.

The NFS adapter uses the public [Midwess nfsserve fork](https://github.com/Midwess/nfsserve)
at a pinned Git revision. Metadata operations use at most one foreground broker
request in the ordinary path. `SETATTR` checks its change-time guard under the
inode lock and returns the original and resulting attributes. Create, remove,
rename, and link replies carry the directory snapshots from the mutation. A
cached read can avoid a broker call. Draining pending writes, reopening content
handles, and retrying a failed request may still require separate exchanges.

Run `elastic-cli reclaim MOUNTPOINT` to free space used by finished cache
frames. The web client exposes `reclaimCache()` and a **Reclaim cache space**
toolbar action. Reclaim keeps frames needed by drafts and their recovery
journals. Published content can be downloaded again when read. The host
filesystem or browser applies its own storage limits.

## Metadata reads

Fresh metadata is served from Elastic's in-memory cache. A stale entry retains
its revision so the next read can revalidate it in one broker request. Local
mutation replies mark the affected entries stale without starting a refresh.
Cache entries are scoped to the broker connection and the active draft view.
`read_revision_capacity` bounds the cache entry count and `read_cache_ttl_ms`
sets the freshness window.

## Persistence flow

Native and browser clients buffer ordinary writes in their local cache. Reads
can observe staged edits immediately. Elastic batches native positional I/O
and uses OPFS access handles in the browser. The host handles routine cache
writeback. Draft resume can replay existing single-record and grouped write
journals from earlier clients.

1. A file sync or draft persistence request settles admitted edits and submits the staged changes it covers.
2. Elastic syncs dirty staging files once per batch, then uploads the required content to object storage. The active draft retains its local frame cache until publication finalizes the uploaded objects.
3. The broker persists metadata and checks the relevant restart-history obligation before acknowledging success.

Run `Elastic::run` continuously to drive the writer and uploads. The CLI
schedules draft persistence based on its configured mount interval.

The web app flushes a file import after 62 MiB of staged data, or after six
seconds once at least 32 MiB is staged. It syncs the file at the end of the import.

After staging, Elastic can encode upload frames in the background and keep a
bounded cache of the results. The uploader checks the cache for each frame in
the broker’s upload plan. Encoded frames rebuilt on a cache miss go directly
into the upload part, where the uploader can reuse them for retries. Elastic
validates the encoded sizes and checksums before sending a part. The broker
prepares descriptor updates in parallel and stages the flush report together.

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

A cancelled explicit sync can be retried. The CLI reports background flush
failures in the mount log and stats. A graceful CLI unmount persists or
publishes the draft according to its settings. `Elastic::close` settles
admitted edits and releases the broker session. Clients can call
`Elastic::persist` or publish the draft before closing.

Broker and Elastic binaries must match protocol version 42. Frame authentication is DFR6 and independent of file identity. Metadata uses DFV18. Local draft recovery requires the same cache and the draft’s resume token. Elastic reads journal entries written before version 41; for those entries, the broker assigns the write timestamp when applying the write.
