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
edits. Elastic assigns their broker replay IDs. `syncAll()` and `syncData()` checkpoint the draft.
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

A failed submission keeps its local edits. Retry an ambiguous commit through
Commit so the client can resolve its receipt before publishing again. Reclaim
keeps blocks needed by the local view, retained drafts, and in-flight reads.
The host filesystem or browser enforces its own capacity limits.

The wire protocol is version 54. Use a fresh cache for the local draft format.
Native and browser adapters both use the caller-driven filesystem.
