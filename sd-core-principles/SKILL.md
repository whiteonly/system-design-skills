---
name: sd-core-principles
description: "Scalability and performance fundamentals: scale up vs out, latency, p99, queueing, capacity estimates, statelessness, autoscaling, growth stages, trade-offs, profiling, GC, compression, page load, runtime choice. Use for 'will this handle 10x traffic', 'how many servers do we need', 'why is it slow under load', 'adding servers did not help', 'p99 spikes', 'should we rewrite in Go or Rust', 'are we over-engineering this'. For timeouts, retries and outages use sd-reliability; for interview practice use sd-interview; for one component's internals use its own skill."
---

# Core principles: scalability and performance

Use this skill to turn "make it scale" or "make it fast" into numbers, find the constraint, and choose the smallest change that removes it.

## How to work a problem here

1. **Pin the target.** Which operation, what load, what percentile, by when? "p99 under 200 ms at 5,000 rps, 3x that on sale days." If the user has no numbers, propose assumptions, mark them as assumptions, and go on.
2. **Classify it.** Slow for one user is a *performance* problem. Slow only under load is a *capacity or contention* problem. Slower month by month is *data growth*. The fixes hardly overlap.
3. **Estimate.** Rates, storage, bandwidth, concurrency (Little's law), cores. Ten lines of arithmetic remove most wrong designs.
4. **Find the one binding constraint.** Compare every resource with its limit: CPU, memory, disk, network, connections, locks, a downstream quota. Improving anything else changes nothing.
5. **Bound the gain.** If the part is 20% of the time, removing it yields at most 1.25x.
6. **Pick the cheapest sufficient move**, in this order: remove work → fix the algorithm, query or index → cache or precompute → batch or defer → scale up → scale out → partition → re-architect. Later items cost more, for ever.
7. **Say what moves next.** Each fix relocates the bottleneck, commonly to the database.
8. **State the trade-off, the unit cost and the flip condition.** "We accept 2 s stale reads at $0.02 per 1,000 requests; revisit if writes pass 5,000/s."
9. **Verify.** A load test, profile or canary, with the metric that will prove it.

For a live system, evidence comes first: ask for or gather a trace, a profile and saturation metrics before proposing architecture. For a greenfield system, step 3 leads.

## Decision guide

### What kind of slow is it?

| Evidence | Meaning | Go to |
|---|---|---|
| One request slow on an idle system | Too much work or serial waiting | `references/profiling-and-load-testing.md` |
| CPU near limit | Capacity, or waste | Profile, then `references/scaling-models.md` |
| CPU low, latency high under load | Lock, pool or downstream wait | Off-CPU profile, `references/latency-and-queueing.md` |
| p50 fine, p99 bad | Queueing, GC, throttling, fan-out, cache misses | `references/latency-and-queueing.md`, `references/garbage-collection.md`, `references/os-and-resource-tuning.md` |
| Added servers, no gain or worse | Shared bottleneck or coherence cost | USL in `references/scaling-models.md` |
| Server fast, users complain | Network, front end, media | `references/page-load-and-media.md` |

### How should it scale?

| Situation | Recommend | Flips when |
|---|---|---|
| Stateless web/API tier | Scale out, 2+ zones | Hardly ever; one node only for internal tools |
| Relational primary under pressure | Tune, scale up, cache, replicas | Writes or data size near the largest node within your migration lead time → partition |
| Session state | Shared store or short-lived signed token | Per-operation latency below a network round trip, or memory state would cut database writes 3-5x and some loss is acceptable → owned, partitioned in-memory state |
| Bursty load | Queue plus workers scaled on lag | User needs the result now → headroom, prewarm |
| Spike faster than scale-out lag | Prewarm, shed, static fallback | - |
| One hot key or tenant | Split, replicate or isolate it | More shards never fix this |
| Load beyond the plan, or nodes lost | Decide beforehand: refuse some queries (keep answers complete) or answer all with less data | See harvest and yield in `references/scaling-models.md` |

### Numbers to carry

- 1 million requests/day ≈ 12/s. Peak is typically 2-5x average.
- `in flight = rate × latency`. `cores = peak rps × CPU seconds ÷ target utilisation`.
- One worker at 80% utilisation: mean response ≈ 5x service time; at 90%, 10x. Sixteen workers sharing a queue at 90%: only ~1.4x.
- Fan-out to 100 leaves, each slow 1% of the time: 63% of requests are slow.
- Memory ~100 ns; same-zone round trip ~0.1-0.25 ms; cross-zone ~1 ms; ocean ~100 ms.
- Serial fraction 5% caps speedup at 20x.
- Survive one of three zones: run each at no more than 2/3 of its safe maximum. In general, losing k of n replicas loads the rest n/(n-k) times.
- Large hosted language model: ~1 s to the first token, ~3 s for a short answer (2026). It dwarfs every database call beside it.

### Is this over-engineered?

Ask for each component: which measured number needs it, what breaks without it, who operates it? If the answer is "in case we grow", record the trigger and leave it out. Exceptions worth doing on day one, as they are cheap now and painful later: tested backups, 64-bit IDs, object storage for files, stateless app tier, timeouts, clean data ownership.

## Reference map

| File | Read when |
|---|---|
| `references/scaling-models.md` | Scale up vs out and its real cost, Amdahl, USL fitting, skew, harvest/yield under failure, "more servers did not help" |
| `references/latency-and-queueing.md` | Percentiles, Little's law, utilisation targets, pool sizing, tail and fan-out, reducing latency |
| `references/estimation.md` | Sizing servers, storage, bandwidth, cost; latency numbers; a full worked example |
| `references/state-and-elasticity.md` | Sessions, sockets, stateful services, graceful shutdown, autoscaling |
| `references/staged-scaling.md` | What to do next as a product grows, triggers per stage, common problems and first answers |
| `references/tradeoffs-and-principles.md` | Comparing options, CAP/PACELC/BASE/SOLID, decision records, cost as a requirement, cloud design pitfalls, over-engineering |
| `references/tradeoff-catalogue.md` | Quick lookup of about 50 trade-off pairs with the deciding question and trap; checklist of core concepts and the skill that covers each |
| `references/profiling-and-load-testing.md` | Investigating a slow system, bottleneck checklist, flame graphs, load tests (also continuous), benchmarks, regression gates |
| `references/os-and-resource-tuning.md` | CPU throttling in containers, memory, disk, TCP, web server, symptom index by latency bump |
| `references/garbage-collection.md` | GC pauses, heap sizing, leaks: JVM, Go, Node, Python, Ruby, .NET |
| `references/compression.md` | gzip, Brotli, zstd, LZ4: HTTP, caches, storage; when it hurts |
| `references/page-load-and-media.md` | Core Web Vitals, rendering strategy, images, video |
| `references/languages-and-frameworks.md` | Choosing or rewriting a language, concurrency models, runtime traps |
| `references/sources.md` | Every collected link by theme: talks, papers, company case studies |

Read one or two files for a typical question, not all.

## Going deeper

| Level | Content | Where |
|---|---|---|
| 1 Concept | What it is, why it matters | First section of each reference |
| 2 Mechanism | Formulas, how it works inside | Body of each reference; start with scaling-models and latency-and-queueing |
| 3 Implementation | Config, code, sizing | Code blocks and worked examples |
| 4 Production | Failure modes, symptoms, monitoring | Tables near the end of each reference |
| 5 Frontier | Papers, source code, open problems | "Level 5" sections, then `references/sources.md` |

When the user wants more, go down one level at a time on the branch they care about, and finish by offering the next specific questions (for example: "fit USL to your load test", "size the pool", "read your GC log"). Beyond these files, open primary sources: kernel and runtime documentation, release notes, the papers named, or the case links. Then say which facts you checked and which you recall. Findings with a year and numbers beside the link come from reading that article. A link with only a title or theme was collected, not necessarily read, so open it before quoting it. Versions, defaults, instance limits and prices change, so check them when a decision rests on them.

If the user has data, use it: compute percentiles, fit the curve, run the sizing. A calculation on their numbers beats a deeper explanation.

## Common mistakes

1. Sizing for average load, or for the peak with every zone healthy.
2. Averaging percentiles over hosts; judging by the mean.
3. Load testing with a closed loop, uniform keys or a tiny dataset, and trusting the result.
4. Enlarging a connection pool when the database is slow. It adds load to the thing that is failing.
5. Autoscaling the app tier into the database's connection limit.
6. Expecting replicas to add write capacity, or a queue to add sustained capacity.
7. Reading a one-minute CPU average and missing saturation or cgroup throttling.
8. Applying "70% CPU" to single-threaded processes and 64-core servers alike.
9. Treating a cache as an optimisation when the system can no longer survive without it.
10. Optimising a 5% cost, or rewriting in a faster language when requests mostly wait on I/O.
11. Sharding or splitting into services to escape a missing index.
12. Presenting a trade-off without numbers, or without saying what would change the choice.
13. Copying kernel or GC flags from an article written for another version.
14. Sizing a cache from the number of requests instead of the number of distinct hot items.
15. Load testing with the right request rate but unrealistically small objects, lists and accounts.
16. Moving a chatty application to a network with slower round trips without counting calls per request.

## Related skills

- `sd-reliability`: timeouts, retries, circuit breakers, load shedding, redundancy, disaster recovery
- `sd-interview`: running a design interview, pacing, question practice
- `sd-traffic-management`: load balancing algorithms, CDN, rate limiting, gateways
- `sd-caching`, `sd-databases`, `sd-data-scaling`, `sd-storage`, `sd-messaging-events`: the component where the bottleneck landed
- `sd-consistency-transactions`: what you give up by replicating or partitioning
- `sd-architecture-microservices`: service boundaries and splitting a monolith
- `sd-observability`: metrics, traces and SLOs needed to measure any of this
- `sd-cloud-devops`: orchestration, autoscaler setup, cloud cost
- `sd-networking`: TCP, TLS, HTTP/2 and HTTP/3, DNS
- `sd-case-studies`: complete designs of named systems
- `system-design`: router for questions that span several areas
