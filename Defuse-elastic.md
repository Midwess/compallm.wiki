# Elastic durability

[Defuse architecture](https://github.com/Midwess/compallm/wiki/Defuse)

## Native 9P mounts

On Linux, `elastic-cli mount` runs 9P over FUSE 3. Start with a fresh broker
volume and client cache. Use the same cache and mounting identity to reopen a
local draft after restart.

```sh
elastic-cli config init --broker wss://files.example.com
mkdir -p ~/mnt/elastic
elastic-cli mount ~/mnt/elastic
elastic-cli stats ~/mnt/elastic --no-stream --json
elastic-cli flush ~/mnt/elastic
elastic-cli publish ~/mnt/elastic
elastic-cli unmount ~/mnt/elastic
```

The CLI reads `~/.elastic/config.toml`. Use `--config PATH` to choose a different
file. Set the parent of the cache with `config set --cache-dir PATH` and the
periodic local checkpoint interval with `config set --flush-interval SECONDS`.
The default interval is 30 seconds. `stats` reports local cache occupancy, cloud
traffic, pending work, and the last flush error. `--read-only` serves published data.

A clean unmount or Ctrl+C checkpoints without publishing by default. Pass
`unmount --publish` to publish on this unmount, or set `--publish-on-unmount true`
for future mounts. Use `--keep-draft` to override that setting for one unmount.

## macOS NFS mounts

On macOS, the same CLI runs a loopback NFSv3 server and mounts the volume root
with `mount_nfs` through `sudo`. Pass `mount --nfs-serve-only MOUNTPOINT` to
start the server and print the mount command. Stable `WRITE` and NFS `COMMIT`
checkpoint locally. Aligned writes can use mapped buffers. The mount uses
`locallocks`: macOS coordinates advisory byte-range locks between processes
on that mount. Separate mounts can still lock, edit, and publish the same file.

## Local reads on native clients

For a locally staged file, Elastic remembers which byte ranges lie together in
each cache block. A read can copy its requested bytes from a read-only file
mapping. The OS manages the resident pages. If the mapping is unavailable, the
client reads the same range from the block file.

For mapped reads of 512 KiB through 1 MiB, the native client copies the data
into a reusable reply buffer. The buffer becomes available when the last reader
releases its bytes. Each process keeps up to four idle buffers, 4 MiB in total.
Concurrent replies can use additional memory while their readers hold them.

The range index evicts individual entries. A resident extent record can still
locate the data while its block reader remains open. Overwrites, hole punches
and truncation invalidate affected ranges. Reopening the draft rebuilds this
index on demand from the staging database. Published reads continue to use the
broker’s read plan.

## Browser clients

The browser recovers its local draft from the same exclusive OPFS namespace.
No caller-managed broker lease is required. Use `write()` to record local
edits. Elastic assigns stable operation IDs. `syncAll()` and `syncData()` checkpoint the draft.
`draftStatus()` reports pending and privately flushed counts. `flush()` submits;
`commit()` flushes and publishes. Directory cookies and advisory locks belong
to the local client. Writable embedded 9P shares the same draft and lock table.

OPFS can be evicted by the browser. Await `close()` to checkpoint edits and
release the namespace. A different namespace opens a separate client view.

## Persistence flow

| Operation | Durable boundary |
| --- | --- |
| Ordinary I/O | Updates the local view. No broker submission. |
| Local checkpoint, NFS COMMIT, 9P sync | Syncs local frame and metadata records. |
| Elastic Flush | Checkpoints a fixed prefix and submits it privately. |
| Elastic Commit | Flushes its selected prefix and publishes it. |

For a new draft, Elastic records the cutoff, frame clock and draft token
and removes the old upload indexes in one durable redb transaction. It
truncates the spool after the transaction succeeds. An interrupted reset
runs again before binding the draft. A resumed upload keeps its saved
projection and encoded frame index.

During Flush, up to two verification workers each reserve one plaintext
extent and one encoded frame buffer. Elastic zero-pads short inputs, encodes
each candidate with LZ4 acceleration 2 and stages the length-prefixed bytes in
`candidates.tmp`. Each worker checks the four-byte little-endian length and
compares the incoming bytes. On a mismatch it skips to the next frame in the
range or drops the response if the frame is last.

Once the broker resolves the page, Elastic drops matching entries and copies
the requested encoded bytes into the upload spool. Part checksums cover those
bytes in upload order. Retries read the same spool. FinishFlush, abort, failure
and reopen clear temporary candidates. An interrupted comparison can restart
from local frames.

When commit follows a finished flush, Elastic drains buffered writes and
syncs staged frames. It reuses the checkpoint if both the edit cutoff and
the trusted frame clock match. Elastic rebinds the draft and checks broker
status. For a matching finished prefix, it stores the lease, manifest and
commit attempt together before sending the request. A retry uses the saved
attempt ID. After adopting rebuilt frames, Elastic confirms publication,
retires the submitted journal entries and removes the upload indexes in
one transaction before truncating the spool.

A failed submission keeps its local edits. Retry an ambiguous commit through
Commit so the client can resolve its receipt before publishing again. Reclaim
keeps blocks needed by the local view, retained drafts, and in-flight reads.
The host filesystem or browser enforces its own capacity limits.

The wire protocol is version 68. Use a fresh cache for the local draft format.
Native and browser adapters both use the caller-driven filesystem.
