# Garbage collection and memory management

## The three-way trade

Every collector balances **pause time**, **throughput** (CPU not spent collecting) and **footprint** (extra heap). You can usually buy two. The cheapest tuning is almost always fewer allocations, the second is more heap.

Useful sums:

- `GC frequency ≈ allocation rate ÷ free young space`. Allocating 1 GB/s into a 2 GB young area collects every 2 s.
- Tracing cost follows **live** objects, not garbage. A big live set in a cache makes each full trace expensive even at low traffic.
- For a non-moving or full tracing collector, `GC CPU per second ≈ allocation rate × trace cost of live set ÷ free headroom`. Doubling headroom roughly halves the work.
- Tail effect: 50 ms pauses every 2 s touch at least 2.5% of requests, which ruins p99 while the mean moves barely.

## How collectors work

- **Generational**: most objects die young, so collect a small region often. Survivors get promoted. *Premature promotion* fills the old generation with soon-dead objects and forces expensive collections.
- **Stop-the-world vs concurrent**: concurrent collectors trace while the app runs, using write or load barriers. They cost CPU throughout, and if allocation outruns them they stall or fall back.
- **Copying/compacting** avoids fragmentation but moves objects; non-moving (Go) relies on size classes.
- **Reference counting** (CPython, Swift): immediate and predictable, but needs a cycle collector and dirties memory on every read of a reference.

## JVM

| Collector | Choose when | Expect |
|---|---|---|
| G1 (default on server-class machines) | General services, heaps ~4-32+ GB | Pauses of tens to 200 ms toward a goal |
| ZGC, generational | p99 matters, medium to very large heaps | Pauses typically below 1 ms; costs CPU and needs headroom |
| Shenandoah | As ZGC, where the distribution ships it | Similar aims |
| Parallel | Batch jobs measured by total time | Best throughput, long pauses |
| Serial | Tiny heaps, under 2 CPUs | Lowest overhead. The JVM may select it by itself in small containers, so check |

Versions, from memory, check release notes: generational ZGC arrived in JDK 21, became the default mode in 23 and the only one in 24. JDK 25 made generational Shenandoah and compact object headers (`-XX:+UseCompactObjectHeaders`) product features.

```bash
# latency-sensitive service, 8 GB container, JDK 21
java -XX:+UseZGC -XX:+ZGenerational \
     -Xms5g -Xmx5g -XX:SoftMaxHeapSize=4g -XX:+AlwaysPreTouch \
     -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps \
     -Xlog:gc*,safepoint:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=50m \
     -jar app.jar
# JDK 24+: drop -XX:+ZGenerational (non-generational mode is gone)
```

Why these: equal Xms/Xmx avoids resize work; 5 of 8 GB leaves room for metaspace, code cache, stacks, direct buffers; pretouch moves page faults to startup.

G1 procedure:
1. Turn on logs. Find live set after an old collection. Heap ≈ 3-4x live set to start.
2. Set only `-XX:MaxGCPauseMillis` (default 200). Do not fix the young size as well; it disables the adaptation.
3. Read the log:

| Log sign | Meaning | Fix |
|---|---|---|
| `Evacuation Failure` / to-space exhausted | No free regions | More heap; lower `InitiatingHeapOccupancyPercent`; fewer humongous objects |
| `Humongous Allocation` | Object ≥ half a region | Larger `G1HeapRegionSize`, or chunk the buffer |
| `Pause Full` | Lost the race | Leak or undersized heap |
| `Metadata GC Threshold` | Class loading growth | Classloader leak, set MetaspaceSize |
| Long pause, small GC time | Time to safepoint | Counted loops, huge array copies, swapped pages |
| Pauses fine, CPU high, long concurrent phases | Big long-lived set keeps marking active | Move that data off-heap, or raise the marking threshold with more heap |
| `user` low, `sys` high, `real` high | Kernel is reclaiming or faulting JVM pages | `AlwaysPreTouch`, low `vm.swappiness`, more free RAM |
| `user` and `sys` low, `real` high | GC threads blocked on disk writes | GC log on another disk or tmpfs; check background I/O |

Stay under ~32 GB heap, or go well over: beyond that ordinary object pointers grow from 4 to 8 bytes with G1, so a 34 GB heap may hold less than a 31 GB one. ZGC never uses compressed oops.

**Leak hunt**: heap after old collections rises day by day → two `jcmd <pid> GC.class_histogram` outputs hours apart → heap dump → dominator tree → path to GC root. Usual suspects: unbounded maps used as caches, listeners never removed, `ThreadLocal` in pooled threads, per-request metric labels. If heap is flat but RSS grows, use Native Memory Tracking and check direct buffers.

### Sizing from the log

[Atlassian's guide](https://confluence.atlassian.com/enterprise/garbage-collection-gc-tuning-guide-461504616.html) (written for Java 6, last edited 2019; it now points readers to G1) gives a method that outlives its flags:

1. Write down targets first: mean young pause, worst full pause, minimum share of time for the application.
2. Load the system to a steady state, caches included, and sample only that window.
3. Live set = mean old-generation occupancy *after* full collections. Maximum heap 3-4x that, old generation at least 1.5x, young generation at least 10% of the heap if you set it by hand.
4. Change, re-measure, repeat. Redo it when the data, load, hardware or JDK changes.

Trap: if a cache sizes itself from the heap, the "live set" grows each time you raise the heap. Cap the cache in bytes first.

A pause goal has a price. In their Parallel collector example, setting pause goals and relaxing the throughput goal took the mean young pause from 0.13 s to 0.06 s, while application time fell from 88.3% to 80.2% and the worst full pause rose from 3.6 s to 5.3 s. A goal steers heap sizing; it does not cap a pause.

### Two worked cases

**Tuning in place: [LinkedIn feed platform (2014)](https://engineering.linkedin.com/garbage-collection/garbage-collection-optimization-high-throughput-and-low-latency-java-applications)**, Java 7, ParNew/CMS, a large long-lived object cache, thousands of reads/s. Replaying production queries on a prototype:

| Step | Young pause | p99.9 |
|---|---|---|
| Start: 32 GB heap, 6 GB young | 80 ms every 3 s | 100 ms |
| Tenuring threshold 8 → 2 (few objects died at ages 3-8, so copying them was waste); heap 40 GB; old collection starts at 80% full | 70 ms | 80 ms |
| Larger card-scanning chunks per GC thread | 50 ms | 60 ms |

What transfers: young pause follows *surviving* objects, not young size; it also grew as the old generation filled. A larger young area was tried and reverted because p99.9 got worse. An old-collection trigger below the size of the permanent cache means endless old cycles. What does not: CMS was removed in JDK 14, and their finding that G1 used more CPU and was less predictable describes Java 7, not today's G1.

**Moving the data out: [Flipkart recommendations (2021)](https://blog.flipkart.tech/memory-tuning-a-high-throughput-microservice-ed57b3e60997)**, Java 8, G1. Merging two services to save a network hop gave a peak 30% *lower* than expected. Pause times looked acceptable, but thread dumps showed GC threads on top: machine-learning feature maps filled up to 60% of the heap, above G1's default 45% marking threshold, so marking hardly ever stopped.
- They moved about 150 million long-lived objects to an off-heap map (Chronicle Map). 10,000 sequential lookups went from 7 ms to 21 ms, which they accepted because GC CPU fell by more.
- Concurrent GC time dropped 98%, pause time 25%; throughput rose about 40% and latency deviation went from 300 ms to 10 ms.
- A soak test then killed every server after some days: a JVM bug leaked interned strings into native memory at a rate that followed traffic. Native Memory Tracking baselines located it, and a newer JVM build fixed it. Soak for days and stay on current patch releases.
- Decision rule: go off-heap when the data is long-lived, mostly read, and a lookup may cost about 3x. For short-lived garbage it only adds serialisation. A concurrent generational collector on a modern JDK is the cheaper first try.

More cases (not opened here): [Uber JVM tuning](https://eng.uber.com/jvm-tuning-garbage-collection/), [Adobe ML services](https://medium.com/adobetech/engineering-high-throughput-low-latency-machine-learning-services-7d45edac0271), [Walmart Solr](https://medium.com/walmartglobaltech/solr-performance-tuning-beb7d0d0f8d9), [Allegro leaks](https://allegro.tech/2018/05/a-comedy-of-errors-debugging-java-memory-leaks.html), [Alibaba JVM](https://www.youtube.com/watch?v=X4tmr3nhZRg).

## Go

Concurrent, non-moving, non-generational. Pauses are usually well under 1 ms; the latency risk is **assist**: goroutines that allocate fast are made to help mark.

- `GOGC=100` (default): collect when the heap reaches 2x live. `GOGC=200`: 3x live, about half the GC CPU.
- `GOMEMLIMIT` (1.19+): soft limit; collects harder near it. Set about 90% of the container limit. If the live set approaches the limit, GC runs constantly (the runtime caps GC at ~50% CPU), so alert before that.
- `GOGC=off` with `GOMEMLIMIT` collects only near the limit: good for a dedicated container with a well-known live set, risky otherwise.
- The memory ballast trick ([Twitch](https://blog.twitch.tv/go-memory-ballast-how-i-learnt-to-stop-worrying-and-love-the-heap-26c2462549a2)) predates `GOMEMLIMIT`, which now does the job more directly. (Recalled: that link now lands on Twitch's blog front page, so the article could not be read.)
- Go 1.26 enables the "Green Tea" collector by default (an experiment in 1.25). Release notes expect 10-40% less GC overhead for GC-heavy programs. (Checked in the Go 1.26 notes.)

Reduce work: `go build -gcflags=-m` shows escapes; preallocate slices; `sync.Pool` for buffers; keep large caches pointer-free (`map[uint64]uint32` index into a byte slab), as the collector skips pointer-free memory. Discord's move of a service [from Go to Rust](https://blog.discord.com/why-discord-is-switching-from-go-to-rust-a190bbca2b1f) is about exactly this case: a very large, long-lived LRU cache rescanned at the forced two-minute collection.

## Node.js (V8)

- Young "scavenges" are quick; the old space uses mostly concurrent mark-sweep-compact.
- Heap limit depends on version and memory; set `--max-old-space-size` to ~75% of the container. Too low shows as constant mark-compact then "heap out of memory".
- Raising `--max-semi-space-size` (for example 64 MB) often lowers promotion and CPU for SSR and API servers, for a little memory.
- GC and long JavaScript both block the event loop. Track `perf_hooks.monitorEventLoopDelay()` p99 and `--trace-gc`.
- Closures, module-level maps and unbounded promise arrays are the common leaks. In browsers, detached DOM nodes and stores that never evict.
- [Alibaba's Node.js performance team (2016)](https://www.linux.com/blog/can-nodejs-scale-ask-team-alibaba), supporting thousands of machines, names the causes it kept finding: poor caching strategies, excessive deep clones, certain closures, and template engine bugs. Heap snapshots did not show the whole picture; a few minutes of GC log, before and after the change, did.

**Evicting from a global store.** A store that holds a reference to everything is a cache without eviction, so the runtime can free nothing. [SoundCloud's Xbox app (undated)](https://developers.soundcloud.com/blog/garbage-collection-in-redux-applications) had to stay under 128 MB in the background, shared with the browser process, while its normalised Redux store grew all session. Their fix treats mounted components as the roots: each selector also returns the entity IDs it depends on, and a sweep action copies only those entities into a fresh store. Object identity is kept, so nothing re-renders. The authors think 99% of Redux apps do not need this. Consider it for long sessions or hard memory caps, and first try a page reload at a quiet moment or a data library with expiry.

## Python

Reference counting frees most objects; a cyclic collector handles loops.

- Forking servers: call `gc.collect(); gc.freeze()` in the parent just before fork, so the collector stops touching inherited pages. `gc.freeze` (3.7) came out of [Instagram's copy-on-write work](https://instagram-engineering.com/copy-on-write-friendly-python-garbage-collection-ad6ed5233ddf). Immortal objects (3.12) also help.
- Raising `gc.set_threshold` (for example first value 50,000) reduces collections in allocation-heavy apps. Disabling it fully is only safe if you prove there are no cycles, or recycle workers.
- Version trap: 3.14.0-3.14.4 shipped an incremental collector, and 3.14.5 went back to the 3.13 generational one after reports of memory pressure. (Checked in "What's New in Python 3.14".)
- RSS that never falls is usually fragmentation; recycle workers after N requests with jitter.

## Ruby, .NET

- **Ruby**: tune heap slots only with `GC.stat` evidence; jemalloc or `MALLOC_ARENA_MAX=2` for RSS; `Process.warmup` (3.3) before fork. Running GC between requests was an old workaround for long pauses; incremental and generational GC removed the need ([GitHub removing OOBGC](https://githubengineering.com/removing-oobgc/)).
- **.NET**: Server GC for services (heap per core, large footprint), workstation for small containers. DATAS adapts heap count, default for Server GC from .NET 9. Avoid Large Object Heap churn (≥ 85,000 bytes) with `ArrayPool<T>`; use `Span<T>` for parsing.

## No collector

Rust and C++ remove pauses, not allocation cost. Allocator contention, fragmentation and deep destructor chains (dropping a million-node structure on the request thread) still hurt. Free big structures on a background thread.

## Architectural escapes

Move large caches off-heap or to a separate process; run more, smaller instances; drain an instance before a planned full collection; use hedged requests to cover pauses. Watch leases: a pause longer than a lease causes a false failover, so use fencing tokens.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| CPU high, throughput collapsing, heap near limit | GC death spiral | Shed load, restart, raise heap, find the leak |
| Exit 137, heap looks fine | Native memory over the cgroup limit | Lower heap share, track native memory |
| p99 spikes after each deploy | Cold JIT and heap growth | Warm up, equal min/max heap |
| Pauses rise with data, not traffic | Live set growing | Off-heap, smaller cache, concurrent collector |

## Monitor

Pause histogram, GC CPU share including concurrent phases (investigate above ~10%; pauses alone hid the problem at Flipkart), allocation rate, live set after collection, promotion rate, allocation stalls, heap and RSS against the limit.

## Level 5

Jones, Hosking and Moss, *The Garbage Collection Handbook*; the official Go GC guide (go.dev/doc/gc-guide); the ZGC and G1 pages in the OpenJDK wiki; Bacon et al., "A Unified Theory of Garbage Collection"; Cai et al., "Distilling the Real Cost of Production Garbage Collectors".
