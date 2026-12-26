# Performance method: measure, profile, load test, keep it fast

## The loop

1. **Goal**: a user-visible number with load and percentile ("search p99 under 300 ms at 2,000 rps").
2. **Reproduce** with production-like data volume and key distribution. A 1,000-row staging table proves nothing.
3. **Locate** the time: trace, then resource check, then profile.
4. **Bound** the gain (Amdahl): what is the best case if this cost went to zero?
5. **Change one thing**, compare against a baseline repeated several times.
6. **Lock in** the win with a regression test or alert.

Skipping step 3 is the most common failure. Skipping step 4 is the second.

## Which tool answers which question

| Question | Tool |
|---|---|
| Which service or call is slow? | Distributed trace; look for serial chains and gaps |
| Which endpoint costs the most overall? | rate × CPU per request, not the slowest one |
| Is a machine resource saturated? | USE check below |
| Where does CPU go? | On-CPU flame graph |
| Where do threads wait? | Off-CPU or wall-clock profile, lock profile |
| What allocates? | Allocation profile |
| What is retained? | Heap dump, dominator tree |
| What did the kernel do? | eBPF tools (bcc, bpftrace), `perf trace` |
| Is it the CPU's memory system? | `perf stat`: instructions per cycle, cache misses |

**USE**, for each resource (CPU, memory, disk, network, locks, pools): Utilisation, Saturation, Errors. **RED**, for each service: Rate, Errors, Duration. Saturation is the figure people forget: run queue, disk queue depth, pool waiters, dropped packets.

## First minute on a Linux host

| Command | Look for |
|---|---|
| `uptime` | Load against core count; rising or falling. Includes uninterruptible I/O waits |
| `dmesg -T \| tail` | OOM kills, NIC or disk errors, dropped connections |
| `vmstat 1` | `r` above cores = CPU queue; `si/so` = swapping; `wa` = I/O wait; `st` = stolen |
| `mpstat -P ALL 1` | One core at 100% = single-threaded limit or interrupt imbalance (check `%soft`: network interrupts can fill a core) |
| `pidstat 1` | Which process |
| `iostat -xz 1` | `await`, queue size. `%util` misleads on SSDs, which serve many requests in parallel |
| `free -m` | `available`, not `free` |
| `sar -n DEV 1` | Throughput against NIC limit |
| `sar -n TCP,ETCP 1` | Connection rate, retransmits |
| `top` | Anything that contradicts the above |

In a container add `cat /sys/fs/cgroup/cpu.stat` (`nr_throttled`), `memory.events`, and `/proc/pressure/{cpu,io,memory}`.

Origin of this checklist: [Netflix, Linux performance in 60 seconds](https://medium.com/netflix-techblog/linux-performance-analysis-in-60-000-milliseconds-accc10403c55); wider tool map: [Brendan Gregg's Linux performance page](http://www.brendangregg.com/linuxperf.html), an index with tool diagrams, checklists and talks (page last updated March 2024; for a first talk he recommends his 40-minute LISA 2019 overview). Two warnings from its entries: `%CPU` counts cycles stalled on memory as busy, so check instructions per cycle before buying cores; and Linux load averages include uninterruptible waits, so high load is not proof of CPU demand.

### Checklist when the first minute shows nothing

Condensed from a [2012 community list](http://highscalability.com/blog/2012/5/16/big-list-of-20-common-bottlenecks.html), keeping what still applies:
- **Database**: working set larger than RAM; short and long queries sharing one pool; write-write conflicts; joins that exhaust memory.
- **Hidden blocking**: DNS lookups, log writes, a shared SAN or network disk, a slow dependent service.
- **Limits**: file descriptors, TCP buffers, NIC bandwidth or one core busy with its interrupts, SSDs slowing once nearly full.
- **Virtual hosts**: neighbours on the same disk or network.
- **Memory**: swap, fragmentation, GC, allocator contention.
- **CPU**: too many runnable threads per core, too many system calls, cores fighting over the same cache line.
- **Design**: one component that cannot be replicated; an algorithm that was fine for a hundred users.

## Flame graphs

Width = share of samples; height = stack depth; left-to-right order means nothing. Look for wide plateaus at the top (the function itself) and wide towers under one of *your* functions (its callees).

```bash
# system-wide CPU, 99 Hz, 30 s (99 avoids lockstep with timers)
perf record -F 99 -a -g -- sleep 30
perf script | stackcollapse-perf.pl | flamegraph.pl > cpu.svg
```

| Runtime | Profilers suitable for production |
|---|---|
| JVM | async-profiler (CPU, wall, alloc, lock), JDK Flight Recorder |
| Go | `net/http/pprof`: cpu, heap, mutex, block, goroutine; execution tracer |
| Python | py-spy, Austin, memray for allocation |
| Node.js | `--cpu-prof`, clinic, 0x; event loop delay histogram |
| .NET | dotnet-trace, dotnet-counters, PerfView |
| C++/Rust | perf, heaptrack, Tracy for frames |
| Any | eBPF continuous profilers (Parca, Pyroscope, vendor tools) |

Traps:
- Broken stacks: need frame pointers or DWARF unwinding. Major Linux distributions began building with frame pointers again around 2024, so an upgrade may fix system libraries. Inlining hides callers.
- Safepoint bias in older JVM profilers blames the wrong code.
- CPU profiles show nothing for a service that waits. If CPU is 20% and latency is bad, go off-CPU.
- Averages over 30 s hide a 200 ms spike. Keep continuous profiles and compare the slow window with a normal one (differential flame graph).
- Profile **by endpoint or tenant label** to find who burns the CPU.

**Profile a saturated system.** A consumer that keeps up spends its time blocked on input, so its profile shows only waiting. [Yelp's MySQLStreamer (2018)](https://engineeringblog.yelp.com/2018/02/making-30x-performance-improvements-on-yelps-mysqlstreamer.html), a Python process copying MySQL changes to Kafka, solved this with a canary that reads production tables and writes to separate topics. They stop it for 30 minutes to build a backlog, restart it, and profile only while it catches up. That gives true peak behaviour on production data with no risk to consumers.

Cases by title: [flame graphs at MindGeek](https://medium.com/mindgeek-engineering-blog/ad-delivery-network-performance-optimization-with-flame-graphs-bc550cf59cf7), [API profiling at Pinterest](https://medium.com/@Pinterest_Engineering/api-profiling-at-pinterest-6fa9333b4961), [React SSR at HomeAway](https://medium.com/homeaway-tech-blog/profiling-react-server-side-rendering-to-free-the-node-js-event-loop-7f0fe455a901), [BPF and Go at Bumble](https://medium.com/bumble-tech/bpf-and-go-modern-forms-of-introspection-in-linux-6b9802682223).

## Where wins usually are

| Finding | Typical fix |
|---|---|
| Many small queries per request | Join, `IN` batch, dataloader |
| Serialisation high in the profile | Fewer fields, binary or streaming codec, cached bytes |
| Allocation high | Reuse buffers, avoid boxing and intermediate collections |
| Lock wait | Shorter critical section, sharded lock, copy-on-write |
| Regex, logging, date parsing | Precompile, sample, cache |
| TLS or connect time | Keep-alive, pooling, session resumption |
| Row-by-row processing | Batch size 100-1,000, vectorise |
| Batch jobs | Combiner before shuffle, columnar format, prune input, fix skew |

**Stream consumer: [Yelp MySQLStreamer (2018)](https://engineeringblog.yelp.com/2018/02/making-30x-performance-improvements-on-yelps-mysqlstreamer.html).** The first version managed under 100 messages/s; the title claims a 30x gain. What helped:
- Log arguments built for debug lines that were never written. In their micro-test, 1,000 suppressed calls cost 147 ms with eager formatting and 1.1 ms behind a level check.
- Kafka batch size from 500 to 3,000. Larger batches add delay, so stop where the latency goal is reached.
- PyPy instead of CPython: 2-3x for this pure-Python, serialisation-heavy loop. Check C extension support first.

**Batch job: [eBay log reports on MapReduce (2018)](https://www.ebayinc.com/stories/blogs/tech/optimization-of-cal-report-hadoop-mapreduce-job/).** Input grew 70% a year, and jobs over one hour were killed. Job time is the slowest map task plus the slowest reduce task, so skew matters more than the average.

| Problem | Fix |
|---|---|
| Uneven map inputs, many small files | Combine files to at most 256 MB per mapper; about half as many mappers |
| One reducer overloaded | Partition by report *and* metric name, not report alone |
| Out of memory while waiting for child records | Discard state outside a 5-minute window; success 93% → 97% |
| 20 MB input took 90 min, 100 MB far less | The same SQL text was parsed at every reference. Caching the parsed form brought it to 4 min |

Overall: cluster share 50% → 19%, success 92.5% → 99.9%, most jobs at about 40 minutes instead of 90. The same skew and repeated-work checks apply to Spark and SQL engines.

**CPU-bound code: [Riot Games, C++ optimisation, part 2 (undated)](https://engineering.riotgames.com/news/profiling-optimisation).** A sample scene update went from 17.5 ms to 10.15 ms per frame only by placing objects of one type next to each other in access order, then to about 7 ms with alignment that allowed SIMD. Removing virtual calls changed nothing (6.961 against 6.963 ms), although the profile suggested it would. So time the whole frame as well as profiling it, fix data layout before instructions, and drop a change that stays within noise.

Elsewhere: scheduler limited by one row lock ([os-and-resource-tuning.md](os-and-resource-tuning.md)); parallel page parts ([page-load-and-media.md](page-load-and-media.md)); request consolidation, by title only ([Netflix API](https://medium.com/netflix-techblog/optimizing-the-netflix-api-5c9ac715cf19)).

## Load testing

| Type | Shape | Answers |
|---|---|---|
| Baseline | Fixed normal load | Did this build regress? |
| Stress / step | Rise until the SLO fails | Where is the knee, what breaks first? |
| Spike | Sudden 5-10x | Do queues, autoscaling and shedding behave? |
| Soak | Hours to days at 70-80% | Leaks, fragmentation, log or disk growth |
| Failure under load | Kill a node or zone at peak | Is N-1 capacity real? |

**Open or closed model.** Internet users arrive regardless of your speed: use an open model with fixed arrival rate. Closed models (fixed number of users who wait) suit internal tools with few users, and hide queueing otherwise (coordinated omission, see [latency-and-queueing.md](latency-and-queueing.md)).

```javascript
// k6: open model, step up, fail the run on SLO breach
import http from 'k6/http';
export const options = {
  scenarios: { steps: {
    executor: 'ramping-arrival-rate', timeUnit: '1s', startRate: 200,
    preAllocatedVUs: 500, maxVUs: 5000,
    stages: [ { target: 500, duration: '2m' }, { target: 500, duration: '5m' },
              { target: 1000, duration: '2m' }, { target: 1000, duration: '5m' } ],
  }},
  thresholds: { http_req_duration: ['p(99)<300'], http_req_failed: ['rate<0.001'],
                dropped_iterations: ['count==0'] },   // else the generator was the limit
};
export default () => http.get(`https://staging.example.com/items/${1 + Math.floor(Math.random()*1e6)}`);
```

That example uses uniform keys to stay short; real keys are skewed (Zipf-like). Uniform keys understate cache hits and hide hot partitions. Replay sampled production keys when you can.

Checklist: generator on separate machines with spare CPU; discard warm-up; realistic think time, payloads, auth and TLS; connection reuse as real clients do; watch the database as well as the target; repeat runs and compare distributions; cap side effects (email, payments). Only test systems you are authorised to load, and warn shared dependencies.

Testing in production is the most truthful: shadow traffic, or shift load to fewer nodes and find the per-node knee.

### Continuous load testing

Instead of a project before each big event, keep synthetic load running all the time. [Slack (2022)](https://slack.engineering/continuous-load-testing/) runs simulated clients around the clock against a test organisation four times the size of its largest customer, on infrastructure partly shared with production. Client behaviour follows a configuration derived from real average usage.

What made it safe:
- **Automatic stop** driven by metrics: for example, API success under 95% for five minutes ends the test. Global health triggers it too, so tests never add to a real incident.
- **Partial stop**, to remove a percentage of synthetic traffic while looking for a cause, and an **emergency stop** that any engineer may use for every test.
- **Slow rollout**: 5,000 to 500,000 clients, with a week of watching at each step. Dependent teams reviewed the plan before work began, and cost was projected first.
- **Durable test state.** Keeping it in memory lost the run whenever a pod restarted.

Result: a large-scale test that took a day of setup took minutes, regressions in builds and experiments showed early, and the team had no off-hours page in the first six months.

What it missed: a post in a company-wide channel degraded service although a similar case had been tested at 4x the traffic. The test data lacked the many *reactions* on earlier posts, which every client fetched. So copy the shape of the data (long lists, heavy objects, old accounts), not only the request rate. With clients already running, they reproduced it in about an hour instead of a week.

Not worth it for a small service: a nightly baseline run gives most of the benefit.

**Result to record**: "8-core node: knee at 1,150 rps, p99 180 ms, limited by DB pool wait." That number drives [capacity planning](estimation.md).

## Benchmarks that mislead

Microbenchmarks with dead code eliminated; warm caches only; laptop turbo and thermal throttling; noisy shared cloud hosts (interleave A and B runs on the same host); comparing means of skewed data; vendor defaults that skip fsync; reporting a percentage without the base. Use JMH, `go test -bench` with `benchstat`, or criterion for micro work.

## Keeping it fast

- **Budgets per journey**: server p99, JS bytes, query count. A test failing on "query count 7, expected 3" catches N+1 cheaply and without noise.
- **CI gate** on stable proxies (instructions, allocations, queries); trend and change-point detection for noisy wall time.
- **Canary compare**: CPU per request and p99 of the new version beside the old.
- **Weekly look** at the top 5 consumers of CPU and database time.
- **Ownership**: each budget has a team.
- **Show the number to developers.** Stack Overflow put server render time in the corner of every page for its own staff, with a click through to each SQL query and its duration. Most slow spots proved trivial to fix once seen ([Atwood](https://blog.codinghorror.com/performance-is-a-feature/)). It is cheap to copy with a debug toolbar or a `Server-Timing` header.
- **Keep examples, not only aggregates.** Google's RPC layer stored sample requests per latency band (over 50 ms, 100 ms, 500 ms, 1 s) and all errors ([Dean's slides](https://static.googleusercontent.com/media/research.google.com/en//people/jeff/stanford-295-talk.pdf)), so there was always a slow request to inspect. Tail-based trace sampling does this today.
- **Watch sessions over time, not only requests.** A [Zynga web game (2017)](https://www.zynga.com/blogs/engineering/live-games-have-evolving-performance) ran well for its developers and badly for players. An inefficient sale page was never freed from memory after closing, and it was shown first in each session, so every sale slowed the whole session. The old average looked reasonable and nobody was watching it. The new dashboard adds a rolling 30-second frame rate, percentiles, change within a session, a split by game section, and A/B comparison per release. The same applies to single-page apps and mobile clients: plot latency or memory against session age.

Treat any performance metric without an alert as already degrading.

More cases, collected by title: [Make performance part of your workflow, Etsy](https://codeascraft.com/2014/12/11/make-performance-part-of-your-workflow/), [Pinterest: performance and user growth](https://medium.com/@Pinterest_Engineering/driving-user-growth-with-performance-improvements-cfc50dafadd7), [Walmart Riemann monitoring](https://medium.com/walmartlabs/performance-monitoring-with-riemann-and-clojure-eafc07fcd375).

## Level 5

Gregg, *Systems Performance* (2nd ed.) and *BPF Performance Tools*; Curtsinger and Berger, "Coz: Finding Code that Counts with Causal Profiling"; Ren et al., "Google-Wide Profiling"; Mytkowicz et al., "Producing Wrong Data Without Doing Anything Obviously Wrong!"; Hunter (MongoDB) and Netflix work on change-point detection.
