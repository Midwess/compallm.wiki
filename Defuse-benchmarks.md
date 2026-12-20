# Defuse local benchmarks

[Defuse architecture](https://github.com/Midwess/compallm/wiki/Defuse)

At 1,500 clients, the first flush averaged 25.98 seconds in one process. Two completed trials with 15 processes averaged 8.76 and 36.93 seconds. A third stopped when the broker's WAL stalled. Client scheduling, local checkpoints and the upload queue all affected latency. These trials leave sustained capacity and headroom for 2,000 clients open.

## What flush and commit store

| Step | Work |
| --- | --- |
| Local checkpoint | Elastic drains pending writes, syncs staged frames and commits the edit cutoff to its local redb database. |
| Bind and status | Elastic saves its submission, binds a private draft and reads the broker's progress. |
| BeginFlush | Elastic hashes frames and sends a compressed manifest. The broker checks the draft header, decodes the page, looks up existing frames and stages the ordered edits and deduplication results in SlateDB. |
| Upload and finish | Elastic encodes missing frames and sends them directly to object storage. EndFlush records the layout and ETags. FinishFlush marks the prefix complete. |
| Commit preparation | Elastic pulls the graph, checks the cutoff again, rebinds the draft and reads its status. A matching finished prefix skips the manifest and upload. Elastic saves the commit attempt locally. |
| Commit RPC | The broker reads the stored pages, replays edits in memory and compares base, local and current states. It resolves conflicts by group, accounts for frames, verifies storage and conditionally publishes the changes. |
| Acknowledgement | The broker retains the receipt and removes applied pages. Elastic confirms the publication locally and clears upload state. |

The draft store uses the same SlateDB as the published namespace. Flush persists the edit description. Commit builds the resulting inode and directory changes in memory and writes the accepted state. A concurrent publication can force another replay. For these small pages, each upload used a single signed PUT and commit checked the object with HEAD. Multipart reservation cache hits cannot explain these timings.

## Comparing client processes

The broker and native Elastic clients shared a 12-core Mac with 48 GiB RAM. SeaweedFS 4.58 ran on a separate Docker host with 4 CPUs and 4 GiB. The broker used a 512 MiB SlateDB unflushed memory threshold and limits of 2,048 HTTP connections and 2,048 WebSocket sessions. Its metadata traffic went directly to the forwarded S3 port.

Each client used a separate temporary directory and a cache setting of `--memory-mib 4`. It created ten small files and one 1 MiB file, published, changed the tree and published again. The write budget was 300 seconds. A temporary runner created roots once, synchronized processes and used all completed trees for peer verification. It then ran two ten-second graph listing stages. The client proxy buffered request bodies, added 20 ms, allowed 16 writes and 32 reads in flight and expired queued requests after 28 seconds.

Times below are means in seconds for successful calls. The write phase includes connection and file operations and ends with the last runner. RSS is sampled once per second, with all client processes summed at each sample.

| Measurement | 1 × 1,500 | 15 × 100 | 1 × 1,500, larger compute budget |
| --- | ---: | ---: | ---: |
| Completed first / both | 1,442 / 1,440 | 1,500 / 1,500 | 1,409 / 1,358 |
| First flush / commit | 25.98 / 10.70 | 8.76 / 3.77 | 24.83 / 9.88 |
| Second flush / commit | 26.46 / 6.18 | 4.00 / 2.11 | 17.34 / 6.59 |
| First flush p95 / commit p95 | 48.09 / 36.75 | 26.67 / 12.79 | 48.45 / 31.00 |
| Second flush p95 / commit p95 | 54.94 / 21.30 | 13.16 / 8.99 | 39.55 / 19.91 |
| Connect | 21.27 | 31.80 | 23.93 |
| Write phase / peer verification | 154.44 / 80.70 | 182.71 / 83.84 | 147.87 / 88.84 |
| Failed large / small reads | 0 / 2 | 0 / 0 | 67 / 86 |
| Graph requests/s at 1,500 in flight | 35,113 | 23,187 | 40,275 |
| Graph requests/s at 6,000 in flight | 44,426 | 24,664 | 39,946 |
| Peak broker / client RSS, MiB | 467 / 5,552 | 578 / 4,031 | 509 / 5,981 |
| Maximum sampled writer queue depth | 1 | 1 | 3 |
| Highest health-window mean writer wait, ms | 7.99 | 1.07 | 4.61 |

The split column shows the faster of two runs that verified all trees. Other split trials below show how far the results vary. All three runs connected 1,500 clients, reported zero mismatches on completed reads and finished both graph stages without errors. The default single process lost 58 clients at first flush, one during unlink and one at second flush. The larger budget lost 142 clients, including 109 flush cancellations and two commit cancellations.

### Where the client waited

Elastic shares 8 MiB of working memory, two CPU permits and two native compute threads per process. A batch of 32 frames can reserve 3 MiB. The larger-budget experiment gave one process 120 MiB and 30 permits while keeping two compute threads. Multiple processes also change scheduling, thread pools and when PUTs arrive.

These measurements use successful publications only, including the p95 figures above. A job can finish well before the async caller resumes. Substeps can overlap.

| First publication, mean seconds | 1 process | 15 processes | 1 process, larger budget |
| --- | ---: | ---: | ---: |
| Waiting for memory and CPU permits | 6.804 | 0.003 | 1.717 |
| Actual hash and encode work | 0.0036 | 0.0016 | 0.0019 |
| Waiting to resume after hash and encode | 1.98 | 0.066 | 5.36 |
| Checksum and upload | 10.62 | 0.35 | 8.52 |
| Graph pull | 6.28 | 0.20 | 5.47 |
| Recheck finished prefix | 2.35 | 1.87 | 2.38 |
| Commit RPC | 1.63 | 0.018 | 1.61 |

The larger budget removed nearly all memory wait. Time waiting for the client task to resume grew by 3.38 seconds. During the second publication, waiting for memory and CPU permits fell from 9.38 seconds to under 1 ms. Completion still fell from 96.0% to 90.5%.

In a separate preparation trace, encoding took 1.73 ms after a 2.91-second memory wait. Per-client pacing and admission each averaged under 0.01 ms. All 1,500 uploads failed on that forwarding path, so the trace only describes preparation.

### Upload traffic

| Proxy measurement | 1 process | 15 processes | 1 process, larger budget |
| --- | ---: | ---: | ---: |
| Successful PUTs | 2,913 | 3,000 | 2,777 |
| Span of successful PUT starts | 102 s | 179 s | 100 s |
| Mean time before forwarding | 7.92 s | 0.28 s | 4.50 s |
| Mean time upstream | 405 ms | 197 ms | 258 ms |
| PUT queue expirations / client disconnects | 26 / 9 | 0 / 0 | 38 / 75 |
| GET queue expirations | 1,242 | 0 | 1,294 |

Before-forwarding time includes receiving the body and waiting for a slot, excluding the configured delay. Upstream time includes the forwarded connection to SeaweedFS. Proxy counts include retries. The split run spread requests over a longer interval, reducing queue pressure. The proxy generated the queue-expiry 503 responses. Broker traffic counters recorded zero S3 throttling responses in these runs.

## Broker detail

A separate single-process profile matched 1,249 initial and 612 second publications across client and server. The profile recorded 888 transport failures. All peer verification attempts failed. These means describe successful publications only. The server rows are inside the corresponding client RPC. Storage verification overlaps frame accounting.

| Mean elapsed time | First | Second |
| --- | ---: | ---: |
| Client flush | 50.35 s | 31.24 s |
| Local checkpoint | 1.60 s | 0.70 s |
| Bind and status | 3.46 s | 1.53 s |
| Manifest preparation | 10.17 s | 4.88 s |
| BeginFlush round trip | 17 ms | 703 ms |
| Broker BeginFlush handler | 2.59 ms | 155 ms |
| Header / decode / deduplication | 0.88 / 0.08 / 0.19 ms | 44.63 / 0.04 / 14.79 ms |
| Save page / plan upload | 0.85 / 0.59 ms | 30.87 / 64.79 ms |
| Prepare encoded payload, including waits | 29.94 s | 16.85 s |
| Checksum and upload | 2.33 s | 2.41 s |
| Upload checkpoint | 24 ms | 26 ms |
| EndFlush / FinishFlush round trips | 2.02 / 0.49 s | 2.80 / 0.92 s |
| Client commit | 7.83 s | 8.66 s |
| Graph pull / prefix check | 4.30 / 1.54 s | 2.63 / 1.25 s |
| Save attempt / finish locally | 10 / 39 ms | 12 / 34 ms |
| Commit round trip | 1.79 s | 4.59 s |
| Broker commit handler | 823 ms | 3,780 ms |
| Replay total | 227 ms | 2,649 ms |
| Read during replay / apply edits | 163 / 5 ms | 825 / 1,714 ms |
| Load commit state | 18 ms | 30 ms |
| Rebase / compare / validate | 1.46 / 0.02 / 0.04 ms | 1.11 / 0.02 / 0.03 ms |
| Frame accounting and storage | 479 ms | 968 ms |
| Storage verification inside that step | 55 ms | 64 ms |
| Build / apply publication | 5 / 38 ms | 5 / 73 ms |

No matched commit retried a publication conflict. Second-publication replay had a median of 183 ms and a p95 of 14.34 s. The slow tail was in reading and replaying edits. Rebase averaged 1.11 ms.

## Local storage and failure analysis

### Local durability and scheduling

A second completed 15-process run added timers around local operations and WAL work. All 1,500 clients published twice and verified their peers. The write phase took 198.01 seconds and verification took 90.24 seconds. Broker and aggregate client RSS peaked at 577 and 6,064 MiB. Graph throughput reached 17,966 and 35,872 requests/s. All 3,000 PUTs and 16,480 range GETs succeeded at the client proxy. The extra tracing and changing host load limit direct comparisons.

| Client operation, mean seconds | First | Second |
| --- | ---: | ---: |
| **Flush** | **36.93** | **38.33** |
| Checkpoint staged data | 5.08 | 5.98 |
| Clear previous upload state | 4.57 | 5.43 |
| Save submission progress, combined | 12.27 | 15.94 |
| Checksum and upload | 6.72 | 0.11 |
| Checkpoint upload state | 4.13 | 5.18 |
| BeginFlush / EndFlush / FinishFlush, ms | 2.72 / 3.44 / 2.48 | 34.99 / 46.22 / 15.85 |
| **Commit** | **20.95** | **19.93** |
| Pull graph | 0.56 | 0.11 |
| Checkpoint prefix again | 3.47 | 4.54 |
| Save checked prefix | 3.62 | 4.19 |
| Save publication attempt | 3.78 | 3.83 |
| Commit RPC | 0.044 | 0.495 |
| Confirm publication and clear local state | 9.46 | 6.76 |

Timed client-side persistence and cleanup accounted for 26.04 seconds of first flush (71%) and 20.34 seconds of first commit (97%). The remaining flush time includes the upload, the local projection of edits and other work outside these timers. Across the two checkpoints in the first publication, metadata took 8.31 seconds and staged frame sync took 78 ms. Elastic requests durable writes when saving the cutoff, submission, upload index and confirmation. These timers include waiting for pending changes to drain and for local work to run. Across the run, 52,458 individual durable redb commits had a median of 24 ms, a p95 of 304 ms and a maximum of 16.15 seconds. The exact share of client time spent waiting to run versus performing I/O remains open.

### Broker WAL

Foreground mutations enqueue WAL records and update the SlateDB memtable. The background worker appends and syncs locally. Metadata checkpoints depend on its durable sequence. The development settings request a sync after 20 batches or three seconds. WAL append, sync and collection have 30-second deadlines.

| Background operation, ms | Samples | Median | p95 | Maximum |
| --- | ---: | ---: | ---: | ---: |
| Wait for append worker | 1,407 | 0.04 | 0.61 | 4.34 |
| Append | 1,407 | 7.55 | 33.93 | 402 |
| Wait for sync worker | 1,065 | 0.04 | 0.67 | 6.27 |
| Sync, including file and directory work | 1,065 | 52.73 | 128.41 | 14,348 |
| WAL file `sync_all()` inside sync | 1,065 | 16.78 | 52.61 | 13,336 |

The slowest sync waited 35 microseconds for its worker. File sync alone took 13.34 seconds. The broker and all temporary client databases used the same Mac. Separating their physical storage would isolate the effect of competing local I/O.

Another 15-process trial stopped during writes. The durable sequence stayed at 111 while the applied sequence reached 4,691. Health reported 50.55 MB queued, 171,643 unsynced entries and 26.78 seconds without progress. All 754 observed PUTs succeeded. A metadata flush returned `WalUnavailable(Cancelled)` and the broker retired the database. That trial lacked per-operation WAL timers, so the exact timed-out operation remains unknown.

The faster completed split run logged the same cancellation in WAL garbage collection and recovered. Lag peaked at 8,324 sequences and 113 MB queued. Check which task reported a cancellation and whether the durable sequence advances. The completed comparisons showed no SlateDB backpressure warnings or client `Busy` errors. Two separate tests at a 256 MiB threshold logged 292 and 129 backpressure warnings. Broker S3 counters still recorded unanswered requests, including dropped requests, with zero unanswered writes.

### Storage and forwarding

With a different proxy allowing 128 writes and 256 reads, two single-process runs completed 1,497 and 1,270 double publications. First flush and commit averaged 33.01 / 17.56 seconds and 25.19 / 14.20 seconds. Second flush and commit averaged 20.52 / 7.08 and 21.77 / 9.52 seconds. Broker RSS peaked at 828 and 531 MiB. Large-file verification returned HTTP 500 for 706 and 812 clients. SeaweedFS logged missing volumes. A separate high-concurrency forwarding test lost transport after 770 successful PUTs.

Check operation errors alongside content mismatches. The benchmark counts small-file read errors separately and continues checking other files. Graph listing throughput measures broker metadata reads. File verification also needs object storage and the forwarding path.
