# Defuse local benchmarks

[Defuse architecture](https://github.com/Midwess/compallm/wiki/Defuse)

## Versioned inode publication

The versioned broker missed the latency and completion targets. Of 1,500 connected clients, 751 completed the first publication and 673 completed both. The baseline completed both publications for 1,298 clients. Each build ran on a fresh volume. Different completion rates limit comparisons of successful calls.

The runner timed Elastic Flush and the subsequent Commit separately. Each percentile uses rank `ceil(p * n)` over successful samples pooled across processes. The Commit RPC is part of the end-to-end Commit time. Times are in milliseconds, with p50 followed by p99.

| Publication | Operation | Baseline calls | Baseline p50 / p99 | Versioned calls | Versioned p50 / p99 | Required p50 / p99 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| First | Flush | 1,299 | 55,115 / 97,917 | 751 | 31,633 / 50,912 | <500 / <1,000 |
| First | Commit | 1,299 | 1,543 / 16,581 | 751 | 5,032 / 8,504 | <800 / <3,000 |
| First | Commit RPC | 1,299 | 6 / 184 | 751 | 4,496 / 8,115 | |
| Churn | Flush | 1,298 | 26,484 / 72,778 | 673 | 14,922 / 23,152 | <500 / <1,000 |
| Churn | Commit | 1,298 | 1,521 / 15,610 | 673 | 1,763 / 5,138 | <800 / <3,000 |
| Churn | Commit RPC | 1,298 | 18 / 646 | 673 | 1,215 / 2,755 | |

Both runs used the same release runner, seed 1, 15 processes of 100 clients, staggered by 250 ms. Each client used 4 MiB of cache, concurrency 2 and a precreated directory. The workload created ten small files and a 1 MiB file, then changed the tree and published again. The write budget was 300 seconds. Two ten-second graph stages followed peer verification.

The broker, clients and native SeaweedFS 4.58 shared a 12-core Mac with 48 GiB of RAM and the internal disk. The broker used a 32–128 MiB metadata cache and limits of 2,048 HTTP connections and WebSocket sessions. The client proxy added 20 ms and allowed 16 writes and 32 reads in flight with a 28-second queue timeout. Broker traffic went directly to SeaweedFS.

| Measurement | Baseline 88e449c | Versioned |
| --- | ---: | ---: |
| First Flush attempts / Commit attempts | 1,500 / 1,299 | 1,500 / 751 |
| Churn Flush attempts / Commit attempts | 1,299 / 1,298 | 751 / 673 |
| Clients skipping churn | 201 | 749 |
| Verification lookups returning Busy | 200 | 456 |
| Completed large / small file reads | 1,300 / 13,005 | 1,044 / 10,390 |
| Approximate large / small read p99, ms | 774 / 597 | 14,733 / 548 |
| Content mismatches | 0 | 0 |
| Peak broker / combined client RSS, MiB | 549 / 5,181 | 635 / 5,567 |
| SST GETs through writes / full run | 620 / 852 | 838 / 1,106 |
| SST response bytes through writes / full run | 43,127,275 / 53,555,619 | 37,450,847 / 53,025,600 |
| Maximum sampled writer queue depth | 1 | 256 |
| Highest window mean writer wait, ms | 2.4 | 26,234 |

The baseline lost 147 first uploads to HTTP 503 and recorded 54 first Flush cancellations and one churn cancellation. On the versioned broker, first Flush reported 745 storage transport errors, three Busy responses and one cancellation. Churn Flush reported 78 Busy responses. Every client that reached Commit succeeded. Read p99 uses the runner's histogram. Only completed reads contribute to the mismatch count.

The candidate proxy recorded 1,424 successful PUTs and 11,434 successful GETs. The 745 client transport errors have no matching failed HTTP response in that log. Broker logs recorded 680 writer queue admissions that timed out and 457 request deadlines, including retries. The slowest measured writer batch spent 7,811 ms in admission and checks before building its SlateDB batch. The traces leave the cause of that wait unresolved.

Across 2,251 manifest batches including setup, the versioned broker averaged 232 mutation keys and 47,602 key and value bytes. The 1,425 publication batches averaged 206 keys and 27,708 bytes. These counts precede SlateDB encoding and exclude separate upload and finish calls. Commit reused 17,287 prepared inode references and wrote zero inode version or tree node payloads. The broker stores no edit stream to replay.

## What flush and commit store

| Step | Work |
| --- | --- |
| Local checkpoint | Elastic drains pending writes, syncs staged frames and commits the edit cutoff to its local redb database. |
| Bind and status | Elastic saves its submission, binds a private draft and reads the broker's progress. |
| BeginFlush | Elastic hashes frames and sends a compressed manifest. The broker checks the draft header, decodes the page, identifies reusable frames and persists prepared versions, guards, frame deltas and the upload plan in one batch. |
| Upload and finish | Elastic encodes missing frames and sends them directly to object storage. EndFlush records the layout and ETags. FinishFlush marks the prefix complete. |
| Commit preparation | Elastic pulls the graph, checks the cutoff again, rebinds the draft and reads its status. A matching finished prefix skips the manifest and upload. Elastic saves the commit attempt locally. |
| Commit RPC | The broker loads typed prepared changes, guards and dependency groups, compares original, prepared and current states, accounts for frame deltas, verifies storage and conditionally publishes the accepted changes. |
| Acknowledgement | The broker records the receipt with the accepted changes. Elastic confirms the publication locally and clears upload state. |

The following profiles cover earlier broker builds. Their replay timings refer to the earlier publication path.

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

Timed client-side persistence and cleanup accounted for 26.04 seconds of first flush (71%) and 20.34 seconds of first commit (97%). The remaining flush time includes the upload, the local projection of edits and other work outside these timers. Across the two checkpoints in the first publication, metadata took 8.31 seconds and staged frame sync took 78 ms. Elastic requests durable writes when saving the cutoff, submission, upload index and confirmation. These timers include waiting for pending changes to drain and for local work to run. Across the run, 52,458 individual durable redb commits had a median of 24 ms, a p95 of 304 ms and a maximum of 16.15 seconds.

### Broker WAL

Foreground mutations enqueue WAL records and update the SlateDB memtable. The background worker appends and syncs locally. Metadata checkpoints depend on its durable sequence. The development settings request a sync after 20 batches or three seconds. WAL append, sync and collection have 30-second deadlines.

| Background operation, ms | Samples | Median | p95 | Maximum |
| --- | ---: | ---: | ---: | ---: |
| Wait for append worker | 1,407 | 0.04 | 0.61 | 4.34 |
| Append | 1,407 | 7.55 | 33.93 | 402 |
| Wait for sync worker | 1,065 | 0.04 | 0.67 | 6.27 |
| Sync, including file and directory work | 1,065 | 52.73 | 128.41 | 14,348 |
| WAL file `sync_all()` inside sync | 1,065 | 16.78 | 52.61 | 13,336 |

The slowest sync waited 35 microseconds for its worker. File sync alone took 13.34 seconds. The broker and all temporary client databases used the same Mac.

Another 15-process trial stopped during writes. The durable sequence stayed at 111 while the applied sequence reached 4,691. Health reported 50.55 MB queued, 171,643 unsynced entries and 26.78 seconds without progress. All 754 observed PUTs succeeded. A metadata flush returned `WalUnavailable(Cancelled)` and the broker retired the database. That trial lacked per-operation WAL timers, so the exact timed-out operation remains unknown.

The faster completed split run logged the same cancellation in WAL garbage collection and recovered. Lag peaked at 8,324 sequences and 113 MB queued. Check which task reported a cancellation and whether the durable sequence advances. The completed comparisons showed no SlateDB backpressure warnings or client `Busy` errors. Two separate tests at a 256 MiB threshold logged 292 and 129 backpressure warnings. Broker S3 counters still recorded unanswered requests, including dropped requests, with zero unanswered writes.

### Isolating the broker WAL

Two trials used the same instrumented build, 15 processes of 100 clients and the 16-write, 32-read proxy. Elastic kept all 1,500 temporary databases on the internal disk. The broker wrote its active WAL to the internal disk in one trial and to a separate USB disk in the other. The runner checked the filesystem device IDs and observed WAL file growth. Each layout ran once. The comparison includes differences in disk speed, scheduling and load.

| Metric | Shared internal disk | External WAL |
| --- | ---: | ---: |
| First / second publications | 1,500 / 1,461 | 1,500 / 1,500 |
| First flush / commit, mean seconds | 10.65 / 6.71 | 8.05 / 4.41 |
| Second flush / commit, mean seconds | 7.31 / 2.76 | 3.31 / 1.15 |
| First commit RPC, mean ms | 8.36 | 95.67 |
| Write phase / verification, seconds | 174.10 / 80.01 | 173.57 / 138.72 |
| Failed large / small reads | 0 / 0 | 298 / 480 |
| Peak broker / client RSS, MiB | 553 / 5,451 | 611 / 5,847 |
| WAL sync median / p95, ms | 4.47 / 107.59 | 146.45 / 867.73 |
| Maximum WAL file sync, seconds | 17.11 | 2.73 |
| Peak WAL lag, sequences | 9,405 | 16,685 |
| Peak queued WAL data, MB | 130 | 223 |
| WAL garbage collection cancellations | 2 | 5 |

Every successful publication made seven durable redb commits during flush and five during commit. That gives 71,532 calls across the 5,961 successful publications. These counts cover the measured publication path. The 52,458 calls above included other client operations in a separate trial.

| Mean time inside redb transaction commit, ms | Shared first | External first | Shared second | External second |
| --- | ---: | ---: | ---: | ---: |
| Flush checkpoint cutoff and clock | 751 | 502 | 608 | 231 |
| Clear previous upload state | 810 | 563 | 563 | 248 |
| Save selected cutoff | 747 | 432 | 625 | 280 |
| Save bound draft progress | 711 | 491 | 593 | 265 |
| Save projected edits | 633 | 506 | 577 | 233 |
| Checkpoint upload index | 643 | 566 | 404 | 285 |
| Save finished submission | 712 | 479 | 422 | 199 |
| **Flush subtotal** | **5,007** | **3,539** | **3,793** | **1,742** |
| Commit checkpoint of the same cutoff | 2,448 | 1,591 | 498 | 208 |
| Save checked prefix | 589 | 435 | 484 | 199 |
| Save commit attempt | 676 | 417 | 445 | 229 |
| Confirm publication | 593 | 574 | 398 | 163 |
| Clear upload state | 634 | 739 | 468 | 232 |
| **Commit subtotal** | **4,941** | **3,756** | **2,294** | **1,032** |

The two redb subtotals account for 9.95 of 17.35 seconds on the first shared-disk publication and 7.30 of 12.46 seconds with the external WAL. These are wall times inside `transaction.commit()` with immediate durability. They include redb work, filesystem waits and any time the OS descheduled that thread. Dispatch and resumption around the 12 staging jobs together averaged under 0.1 ms in each trial. Waiting for pending metadata writes to drain took 7.75 and 16.42 ms respectively. Draining staged writes and syncing frames at the first checkpoint took another 3.80 and 2.55 seconds.

Both trials completed every attempted PUT and shut down cleanly after the final metadata checkpoint. The shared trial lost 27 clients during unlink and 12 during rename. In the external trial, 3,267 GET attempts expired in the proxy queue and 448 connections closed early. Retries reduced the number of failures visible to clients. Successful reads had zero content mismatches. The longer external WAL queue and nearly identical write-phase duration limit the case for moving the WAL as a throughput improvement.

### Consolidated Elastic transactions

Elastic made five durable redb writes during flush and two during commit for every successful publication in the 15-process repeat. The benchmark calls `flush()` followed by `commit()` with no intervening edits. A direct commit, a new write, a rebuilt frame or a retry can change the count. [Elastic durability](https://github.com/Midwess/compallm/wiki/Defuse-elastic#persistence-flow)

Both comparisons used the internal disk for Elastic and the broker WAL. Each column represents one instrumented run with 1,500 clients, a 16-write and 32-read proxy and the same file workload. The baseline included additional broker WAL timers. Scheduling and host load varied between runs.

| Measurement | 12 transactions | 7 transactions |
| --- | ---: | ---: |
| Clients completing both publications | 1,461 | 1,496 |
| First flush mean / p95, seconds | 10.65 / 38.64 | 6.05 / 18.34 |
| First commit mean / p95, seconds | 6.71 / 26.60 | 2.54 / 9.62 |
| Second flush mean / p95, seconds | 7.31 / 22.37 | 4.21 / 12.32 |
| Second commit mean / p95, seconds | 2.76 / 11.88 | 1.77 / 8.17 |
| First / second publication mean, seconds | 17.35 / 10.07 | 8.58 / 5.98 |
| First / second time inside redb commits, seconds | 9.95 / 6.09 | 4.21 / 2.02 |
| First / second Commit RPC mean, ms | 8 / 299 | 4 / 946 |
| Write phase / verification, seconds | 174.10 / 80.01 | 158.30 / 70.12 |
| Failed large / small reads | 0 / 0 | 5 / 63 |
| Peak broker / aggregate client RSS, MiB | 553 / 5,451 | 649 / 6,555 |
| Graph requests/s at 1,500 / 6,000 in flight | 32,948 / 41,206 | 38,945 / 44,259 |

All 1,500 clients completed their first publication. Two clients cancelled during rename and two during unlink. The proxy completed all 2,996 PUTs. It recorded 726 GET queue expirations and 67 early disconnects across attempts. Clients reported 68 cancelled reads and zero mismatches among completed reads. Both graph stages finished without errors.

The broker logged one WAL garbage collection cancellation and four metadata flush waits over 30 seconds. The writer queue peaked at one in health samples. The final metadata checkpoint reached sequence 21,606 and the broker exited cleanly.

Recovery checks covered a lost commit reply, a buffered write between flush and commit, failed spool truncation followed by reopen, replay after losing the broker WAL, auto-commit on disconnect and a fragmented frame rebuilt across a restart.

### SlateDB cache experiments

A temporary build tested each policy independently against the same baseline. Each run used 15 processes of 100 clients on the shared internal disk. The baseline preloads data blocks for `meta`, `root`, `draft` and `stage` keys on memtable flush. It preloads indexes and filters on both flush and compaction. The three experiments each changed one setting.

- **Flush** preloaded data blocks for every key range when writing an SST from a memtable.
- **Compaction** preloaded data blocks for every key range when writing compaction output.
- **Scan** enabled cache insertion for dense frame accounting scans with the existing 64 KiB read-ahead.

Each client started its second publication after finishing its first. The broker sampled counters before clients started, after all runners finished writing and after readback and graph pressure. The write sample includes root setup, both publications and concurrent background work. SST GETs count HTTP GETs for `.sst` paths that received a response. The standard `s3_sst_requests_total` counter also includes other HTTP methods. The hit rate uses SlateDB data block hits and misses during the write phase.

| Measurement | Baseline | Flush | Compaction | Scan |
| --- | ---: | ---: | ---: | ---: |
| SST GETs through writes | 433 | 2 | 800 | 275 |
| SST response MiB through writes | 2.24 | 0.01 | 10.02 | 2.67 |
| Data block hit rate | 99.241% | 99.997% | 99.388% | 99.678% |
| Data block misses | 434 | 2 | 656 | 237 |
| Compacted SSTs through writes | 0 | 0 | 14 | 4 |
| Block cache MiB at end of writes | 55.0 | 128.0 | 74.1 | 55.7 |
| Peak broker RSS, MiB | 726 | 661 | 592 | 779 |
| Peak aggregate client RSS, MiB | 4,693 | 5,006 | 4,998 | 5,474 |
| Mean first flush / commit, s | 9.34 / 4.30 | 12.40 / 6.32 | 12.00 / 5.72 | 11.54 / 5.53 |
| Mean second flush / commit, s | 3.71 / 1.79 | 3.68 / 1.74 | 4.25 / 1.81 | 3.02 / 1.21 |
| Second Commit RPC mean / p95, ms | 235 / 1,671 | 55 / 225 | 144 / 264 | 34 / 91 |
| Second Commit RPCs over one second | 85 | 4 | 56 | 2 |
| Clients completing both publications | 1,499 | 1,499 | 1,497 | 1,500 |
| Write phase, s | 142.1 | 136.1 | 144.9 | 136.3 |
| Large / small file read errors | 0 / 1 | 209 / 203 | 30 / 67 | 88 / 45 |
| SST GETs through graph pressure | 9,119 | 5,305 | 3,300 | 10,325 |
| Compacted SSTs through graph pressure | 78 | 78 | 79 | 79 |

Caching every flushed block used the full cache budget and cut write-phase SST GETs by 99.5%. Frame scan caching had the lowest second Commit RPC p95. Caching compaction output had the lowest total SST GET count. Each experiment had slower first flush and first commit means than the baseline.

Each policy has one completed trial. Compaction started at different times, and the baseline had already completed writes before its first compaction output. The runs also differed in completed peer reads. These differences limit conclusions about latency and total GET counts. All four runs reported zero mismatches on completed reads and zero graph errors. Each broker logged one or two WAL garbage collection cancellations and shut down cleanly. Four additional attempts stopped early. One baseline and two scan attempts returned OS error 22 during startup, and a scan attempt retired the database after a WAL stall.

### Combined SlateDB cache policies

The combined trial enabled data block insertion on memtable flush, compaction output and dense frame accounting scans. A fresh baseline used the same temporary binary with the production defaults. Both runs used the shared internal disk, a 128 MiB block cache limit and 15 processes of 100 clients.

| Measurement | Fresh baseline | All three enabled |
| --- | ---: | ---: |
| Clients completing both publications | 1,497 | 1,498 |
| SST GETs through writes | 552 | 0 |
| Data block hit rate through writes | 99.423% | 100% |
| Block cache MiB at end of writes | 54.1 | 127.5 |
| Compacted SSTs through writes / full run | 9 / 80 | 0 / 78 |
| SST GETs through graph pressure | 12,642 | 1,177 |
| First flush / commit mean, s | 9.78 / 4.49 | 10.03 / 4.40 |
| Second flush / commit mean, s | 3.58 / 1.54 | 3.28 / 1.50 |
| First Commit RPC mean / p95, ms | 35 / 98 | 139 / 1,153 |
| Second Commit RPC mean / p95, ms | 77 / 85 | 33 / 77 |
| First / second Commit RPCs over one second | 1 / 23 | 97 / 7 |
| Write phase / verification, s | 160.0 / 87.3 | 136.2 / 77.9 |
| Peak broker / aggregate client RSS, MiB | 574 / 5,159 | 821 / 5,699 |
| Large / small cancelled reads | 8 / 32 | 65 / 90 |

The combined run made 90.7% fewer SST GETs overall. Its first publication still had 97 Commit RPCs over one second despite zero SST GETs through writes. The baseline produced nine compacted SSTs by that point. Compaction timing, host scheduling and the number of completed reads varied across these two runs. One trial per policy leaves the cause of the latency and memory differences unresolved.

All attempted PUTs succeeded. The proxy recorded 747 GET queue expirations in the baseline and 732 with all three settings enabled, including retries. Both runs had zero mismatches on completed reads and zero graph errors. The baseline logged two WAL garbage collection cancellations and the combined run logged one. Both brokers shut down cleanly. Two earlier baseline attempts and one combined attempt stopped during startup with OS error 22.

### Commit latency and peak memory

Two 1,500-client runs matched Elastic and broker events by commit attempt. The runner buffered trace output in RAM and issued a separate bucket HEAD once per second through the forwarded S3 endpoint. The broker sampled memory about every 250 ms. Times cover successful publications. The Commit RPC spans client submission through receipt of the report. Object verification runs concurrently with frame accounting.

| Measurement | Baseline | All three cache settings |
| --- | ---: | ---: |
| Clients completing both publications | 1,500 | 1,494 |
| First flush / commit mean, s | 12.32 / 5.11 | 15.81 / 8.72 |
| Second flush / commit mean, s | 7.87 / 3.96 | 9.09 / 5.12 |
| First Commit RPC mean / p95, ms | 42 / 128 | 60 / 183 |
| Second Commit RPC mean / p95, ms | 60 / 129 | 57 / 204 |
| Mean broker handler, ms | 37.7 | 53.3 |
| Mean replay / verification HEAD / publication apply, ms | 2.6 / 31.2 / 2.9 | 5.6 / 40.4 / 4.9 |
| Commit RPCs over one second | 24 | 21 |
| Of those, majority spent verifying the object | 16 | 20 |
| SST GETs through writes / full run | 70 / 12,024 | 0 / 1,122 |
| Peak broker RSS during writes / verification, MiB | 608 / 822 | 603 / 620 |

The broker checks the uploaded object's size and ETag with HEAD before publishing. This accounted for over half of 36 of the 45 slow RPCs. In the combined run all 20 verification-dominated calls overlapped one independent bucket check that took 1.16 seconds. The slowest combined RPC spent 2.14 of 2.16 seconds verifying the object. These timings include scheduling and the local forwarding path. They cannot isolate SeaweedFS processing time.

The longest baseline RPC took 16.58 seconds. Its handler ran for 33 ms. Another 16.55 seconds elapsed between handler completion and Elastic processing the response. The external RSS sampler also missed 17.82 seconds around that request. The broker sampler and a separate heartbeat kept running. The trace leaves broker response queuing, socket delivery and client scheduling inside the same interval. No matched publication retried a conflict.

Peak memory varied more with the overlap of pending writes and verification than the cache size alone would explain. At the 822 MiB baseline peak, 1,493 requests were active, the block cache held 51 MiB and the WAL queue held 186 MiB. At the 620 MiB combined peak, those figures were 955 requests, 123 MiB and 10 MiB. About ten seconds into baseline verification, the WAL queue had drained and allocated heap had fallen from 935 to 409 MiB while the block cache grew. Queue bytes, allocator statistics and RSS measure different things and cannot be added. The earlier 821 MiB combined peak also occurred during verification.

Both runs shut down cleanly. The baseline returned Busy on 208 verification lookups. The combined run lost six clients during unlink or rename and recorded 566 file read errors. Completed reads had zero mismatches. Two additional combined attempts retired the database after WAL cancellations and two baseline attempts stopped at startup with OS error 22. The longest observed local WAL file sync in the completed runs took 19.35 seconds. Separate trials writing traces directly to disk showed sampling gaps of several seconds. The table uses the buffered runs only.

### Starting HEAD verification at EndFlush

A temporary broker started verification after successfully staging the layout and ETag for a single PUT. It returned the EndFlush response while the HEAD request ran. Commit waited for an in-flight check or reused a successful result for the same lease, segment, size, frame count, inventory and ETag. The prototype retained one task per draft and used a 30-second age limit measured from the start of verification. Missing, expired, failed or mismatched checks used the regular commit path.

Each 1,500-client trial assigned individual drafts to early or regular verification using a random bit of the draft ID. Both groups shared the broker and proxy. The two trials used production cache defaults and the three experimental cache settings respectively. Means and percentiles pool successful first and second publications within each group. Verification wait measures time spent at the verification call during commit, which overlaps frame accounting.

| Measurement | Default, regular | Default, early | Combined, regular | Combined, early |
| --- | ---: | ---: | ---: | ---: |
| Publications | 1,547 | 1,446 | 1,493 | 1,490 |
| Mean verification wait, ms | 26.01 | 8.03 | 13.95 | 1.13 |
| Commit RPC mean / p95, ms | 75.35 / 101.93 | 57.45 / 33.99 | 22.23 / 54.80 | 7.64 / 15.59 |
| First flush / commit mean, s | 13.41 / 8.07 | 12.89 / 7.43 | 16.95 / 8.99 | 16.50 / 8.89 |
| Second flush / commit mean, s | 8.86 / 4.95 | 7.97 / 4.70 | 8.31 / 4.44 | 8.21 / 4.17 |
| Mean total publish, s | 17.70 | 16.46 | 19.33 | 18.97 |

Of 2,936 early checks, 2,757 were ready when needed, 38 were still running and 141 had expired. The 141 repeat HEAD calls added 4.8% to the early group's verification request count. The median time from layout acceptance to the verification step was 763 ms with the default cache and 581 ms with combined caching. The slowest default-cache early RPC took 11.79 seconds, including 11.69 seconds of replay and 17 ms of verification.

Early verification reduced RPC p95 in both runs. The effect on total publish time remains uncertain. Approximate 95% intervals for the mean difference, early minus regular, were -2.57 to +0.08 seconds with default caching and -2.14 to +1.42 seconds with combined caching. These use client-clustered standard errors within one run per setting. The runs did not reproduce sustained multi-second HEAD delays.

The default trial completed both publications for 1,493 clients and had zero read errors. The combined trial completed both for 1,483 clients and had 325 cancelled file reads. All attempted PUTs succeeded, and completed reads had zero mismatches. Both brokers logged WAL garbage collection cancellations and shut down cleanly. Three other attempts stopped during startup with OS error 22.

Reusing a completed check assumes the object stays available and immutable until publication. The conditional PUT and broker reclamation pin protect against overwrites through Defuse and normal reclamation. External deletion after an early HEAD could still go undetected. The experiment leaves that storage guarantee open. A production implementation would need to release pending work when a draft ends, verify again on a new lease or restart, and bound speculative work for drafts that never commit. Multipart uploads require completion before checking the final object.

### Storage and forwarding

With a different proxy allowing 128 writes and 256 reads, two single-process runs completed 1,497 and 1,270 double publications. First flush and commit averaged 33.01 / 17.56 seconds and 25.19 / 14.20 seconds. Second flush and commit averaged 20.52 / 7.08 and 21.77 / 9.52 seconds. Broker RSS peaked at 828 and 531 MiB. Large-file verification returned HTTP 500 for 706 and 812 clients. SeaweedFS logged missing volumes. A separate high-concurrency forwarding test lost transport after 770 successful PUTs.

Check operation errors alongside content mismatches. The benchmark counts small-file read errors separately and continues checking other files. Graph listing throughput measures broker metadata reads. File verification also needs object storage and the forwarding path.
