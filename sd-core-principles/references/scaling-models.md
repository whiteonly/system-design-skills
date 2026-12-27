# Scaling models: up, out, and where it stops

Contents: performance vs scalability · scale up vs out · what limits scaling · Amdahl and Gustafson · Universal Scalability Law · fitting USL to your data · harvest, yield and DQ · failure modes · monitoring

## Performance vs scalability

- **Performance**: how well the system does one unit of work, or a fixed load (latency, CPU per request).
- **Scalability**: how output changes as you add load, data or machines. Always name the axis: requests, tenants, data size, connections, regions, or engineers.

Werner Vogels' [2006 definition](http://www.allthingsdistributed.com/2006/03/a_word_on_scalability.html) sets two tests that are easy to forget:
- **Redundancy must be free of slowdown.** Machines added only for fault tolerance should not reduce performance. A synchronous third replica that raises write latency fails this test; that may be acceptable, but price it.
- **Growth brings unequal machines.** New hardware generations and distant sites end up beside old ones. An algorithm that assumes identical nodes either breaks or leaves the new nodes half idle. Use weights, capacity-proportional partitions, or load-based routing instead of plain round robin.

Quick diagnosis:

| Observation | Problem | First move |
|---|---|---|
| Slow with one user on an idle box | Performance | Profile a single request; trace its waits |
| Fast alone, slow under load, a resource is near 100% | Capacity | Cut cost per request, or add that resource |
| Fast alone, slow under load, **no** hardware resource is busy | Contention: lock, pool, serial queue, downstream limit | Off-CPU profile, pool wait times. More machines will not help and may hurt |
| Got slower over months at constant traffic | Data growth: a query, index or in-memory structure is not O(1) | Query plans, working set vs RAM |

CPU-bound or I/O-bound? Ask whether a faster CPU would shorten the response. If yes, profile, cache computed values, or move the calculation to a background job. If no, the limit is a system you call, so tuning your own code gains little. Most CRUD services are the second kind ([High Scalability guest post, 2014](http://highscalability.com/blog/2014/5/12/4-architecture-issues-when-scaling-web-applications-bottlene.html)). **Source correction:** that post lists asynchronous applications such as Node.js as CPU-bound because they do not wait. Non-blocking I/O frees the *thread*; the request still waits for its database, so such a service is usually I/O-bound too.

Two useful efficiency figures: `speedup S(N) = X(N)/X(1)` and `efficiency E(N) = S(N)/N`. A tier at E = 0.6 wastes 40% of what you spend on it. That can still be right when engineering time costs more.

Scaling is also about cost: if unit cost (dollars per 1,000 requests) rises as you grow, the business stops the scaling before physics does.

## Scale up vs scale out

| | Scale up (bigger machine) | Scale out (more machines) |
|---|---|---|
| Change needed | Usually a restart or failover | State must be externalised or partitioned |
| Limit | Largest machine on sale; NUMA and lock contention earlier | Coordination cost, shared dependencies |
| Failure | One big blast radius unless paired with a standby | One of N is lost; survivors need N/(N-1) headroom |
| Consistency | Single-node transactions stay simple | Cross-node work needs consensus, sagas or acceptance of staleness |
| Latency | Local memory calls, ~100 ns | Network calls, ~50-500 us each, plus a wider tail |
| Cost shape | Roughly linear within a cloud family; premium for the very largest and for per-core licences | Linear, plus load balancing, cross-zone traffic, operations |

Modern single machines are very large: hundreds of vCPUs, multiple TB of RAM, millions of NVMe IOPS (check the provider's current catalogue). Many systems that people shard would fit on one primary with a standby.

**Default**: scale stateless tiers out (you need at least two for availability anyway), and scale the primary database up until a concrete limit is in sight. Start the sharding design when you project the limit within roughly 2x your lead time for the migration.

Flip to scaling out earlier when: writes grow over 2x a year from a high base; restore time of one node exceeds the recovery objective; one tenant can hurt all; or data must live in several regions.

Flip to scaling up when: work needs shared memory (joins, graph traversal, in-memory analytics), licences are per node, or the team cannot operate a distributed store.

**Diagonal scaling** is what most teams do: choose a good node size, then replicate it. Node size guidance:
- Too small: agents and runtime base memory dominate, burst absorption is poor (pooling, see [latency-and-queueing.md](latency-and-queueing.md)).
- Too large: losing one removes a big share, GC heaps grow, NUMA effects appear.
- Aim for the loss of one node to remove no more than ~10-20% of capacity.

### Compare total cost, not hardware price

Jeff Atwood's [Hidden Costs](https://blog.codinghorror.com/scaling-up-vs-scaling-out-hidden-costs/) took the database server that plentyoffish.com had just bought (from 8 CPUs and 64 GB to 32 CPUs and 512 GB) and asked what the same estimated $100,000 buys as 83 small servers. Prices are from the Windows Server 2008 era and the licence figures are his guesses, so keep the shape, not the numbers:

| | One big server | 83 small servers |
|---|---|---|
| Cores / RAM / disk | 32 / 512 GB / 4 TB | 332 / 664 GB / 40.5 TB |
| OS + database licences | $10,628 | $83,000 |
| Peak power, cost per year | 1.2 kW, $1,577 | 16.6 kW, $21,815 |

Our sum over three years: about $115,000 against $248,000. Scaling out is still nearly 5x cheaper **per core** but about 1.7x dearer **per GB of RAM**. So a memory-bound database and a CPU-bound web tier get opposite answers from one price list. Without licence fees the gap falls by more than half, to about $61,000. In a cloud, replace the licence and power rows with per-node agents, cross-zone traffic and per-core database licences.

## What stops a system from scaling

| Limiter | Examples | Way out |
|---|---|---|
| Centralised component | Single primary, global lock, one sequence generator, one config service on the request path | Partition it, batch it (allocate ID ranges), or take it off the hot path |
| Slow component in a synchronous path | Third-party call, large report query | Queue it, cache it, set a deadline, precompute |
| Tight coupling | Shared schema, lockstep deploys, chatty calls | Explicit interface, async events, coarser calls |
| Coherence traffic | Distributed locks, cache invalidation to all nodes, full-mesh gossip or connections | Reduce who must agree; cells; hierarchical fan-out |
| Skew | Celebrity user, one hot tenant, today's partition | Split the hot key, replicate it, isolate the tenant |

The first two rows fail differently: a centralised component caps *throughput*, a slow one sets a floor under *response time*. Adding web servers fixes neither. Microsoft's [scale-out guidance](https://docs.microsoft.com/en-us/azure/architecture/guide/design-principles/scale-out) (2024) adds two moves: split workloads whose load curves differ (a spiky public site and a steady admin site should not share a scaling unit), and let consumers control their own intake through a queue so only the overloaded part grows.

**What nodes share decides how far they scale.** In a [shared-nothing design](https://newsletter.systemdesign.one/p/scalability-patterns-system-design) each node has its own compute, memory and storage. The general picture (the table is ours):

| Nodes share | Example | Adding a node | Weak point |
|---|---|---|---|
| Memory | Threads in one machine | Bigger machine only | Locks, memory bandwidth |
| Storage | Several database heads over one volume; cloud warehouses over object storage | Quick, no data to move | The storage layer, and caches that must agree |
| Nothing | Sharded database, Kafka, Cassandra | Data must move first | Skew, cross-node queries, rebalancing |

Check for hidden sharing: ten "independent" shards with one configuration service, one NAT gateway or one deploy pipeline still fail together. Modules in one process are the same case: clear boundaries help people change code separately, but do not give separate scaling or failure isolation.

Skew deserves a formula. With N shards and one key taking share `h` of traffic, cluster throughput cannot exceed `capacity_of_one_shard / h`. If one key is 5% of traffic, more than 20 shards gives nothing more for that workload.

Full mesh: N app instances each holding P connections to M shards gives N·P·M connections. 200 × 10 × 16 = 32,000 connections in total, 2,000 per shard. This is why a proxy or pooler appears at scale. Each pool looks sensible on its own host, so the total goes unnoticed; a former Orbitz architect listed exactly this among his [scalability worst practices](https://www.infoq.com/articles/scalability-worst-practices) (2008). Whenever you add instances, recompute `instances × pool size` against the server's limit, and shrink the pools if needed.

## Amdahl's law and Gustafson's law

Amdahl, fixed problem size, serial fraction `s`: `S(N) = 1 / (s + (1-s)/N)`, with ceiling `1/s`.

| s | N=4 | N=16 | N=64 | N=256 | ceiling |
|---|---|---|---|---|---|
| 1% | 3.9 | 13.9 | 39.3 | 72.1 | 100 |
| 5% | 3.5 | 9.1 | 15.4 | 18.6 | 20 |
| 10% | 3.1 | 6.4 | 8.8 | 9.7 | 10 |

It has a second use: the most you can gain from optimising a part. If JSON encoding is 12% of request CPU, removing it entirely yields 1/(1-0.12) = 1.14x. Do this sum before any optimisation project.

Gustafson, problem grows with N: `S(N) = N - s(N-1)`. At s = 5%, N = 64 this is 60.9. Web traffic is closer to this case (more users bring more independent work), which is why web tiers scale well while a single big job does not. Serial work per *request* is harmless; serial work *shared between* requests is what bites.

## Universal Scalability Law

Amdahl never predicts getting slower. Real systems do. Gunther's USL adds a coherence term:

`X(N) = λN / (1 + α(N-1) + βN(N-1))`

- `λ`: throughput of one unit.
- `α`: contention, waiting for a shared thing. Causes flattening.
- `β`: coherence, pairwise agreement between participants. Causes **retrograde** scaling.
- Peak at `N* = sqrt((1-α)/β)`.

Example with λ = 1000/s, α = 0.03, β = 0.0001 gives N* ≈ 98:

| N | 1 | 8 | 16 | 32 | 64 | 98 | 128 | 200 |
|---|---|---|---|---|---|---|---|---|
| X(N) | 1,000 | 6,581 | 10,855 | 15,770 | 19,434 | 20,162 | 19,889 | 18,265 |

Going from 64 to 98 units costs 53% more and yields 3.7% more. The economic limit arrives far before the peak.

N can be threads, nodes, or concurrent clients. With clients on fixed hardware, the same curve tells you the right connection pool or concurrency limit.

Reading the terms:

| Large term | Typical cause | Fix |
|---|---|---|
| α | Lock, single writer, serial log flush, one hot partition | Shrink the critical section, stripe, batch, partition |
| β | Cache-line bouncing, distributed locking, all-to-all invalidation, consensus with many voters | Fewer participants, cells, single-writer ownership, relaxed consistency |

Real example of negative scaling: [eBay's Quartz cluster (2016)](https://www.ebayinc.com/stories/blogs/tech/performance-tuning-on-quartz-scheduler/) coordinated through one database row lock. Once triggers misfired, *removing* instances made it recover, because each instance added a slow lock holder. Batching per lock hold cut a 500-job run from about 270 to 36 minutes. Details: [os-and-resource-tuning.md](os-and-resource-tuning.md).

## Fitting USL to measured data

Rewrite as `N/X = 1/λ + (α/λ)(N-1) + (β/λ)N(N-1)`, which is linear, so ordinary least squares works.

```python
import numpy as np

def fit_usl(n, x):
    n, x = np.asarray(n, float), np.asarray(x, float)
    A = np.column_stack([np.ones_like(n), n - 1, n * (n - 1)])
    c0, c1, c2 = np.linalg.lstsq(A, n / x, rcond=None)[0]
    lam, alpha, beta = 1 / c0, c1 / c0, c2 / c0
    peak = ((1 - alpha) / beta) ** 0.5 if beta > 0 else float("inf")
    return lam, alpha, beta, peak

# throughput at 1..96 workers from a load test
fit_usl([1, 2, 4, 8, 16, 32, 64, 96],
        [995, 1955, 3650, 6620, 10750, 15900, 19300, 20200])
# -> about 1002/s, alpha 0.030, beta 0.000096, peak near 101
```

Rules for trusting it:
- Take 6 or more points, at steady state, with only N changing. Drive each point at saturation.
- Include points where the curve visibly bends. Fits using only the early, near-linear part give an arbitrary, sometimes negative, β.
- A negative α or β means noise, warm caches at higher N (superlinear speedup from more total RAM), or a changed bottleneck. Do not extrapolate from it.
- Do not extrapolate past about 2x the highest measured N, and never past a different resource's limit.

## Harvest, yield and the DQ principle

Amdahl and USL describe growth. Eric Brewer's [Lessons from Giant-Scale Services](https://people.eecs.berkeley.edu/~brewer/papers/GiantScale-IEEE.pdf) (2001, from Inktomi's search engine and other very large sites) describes what capacity turns into when nodes fail or load exceeds the plan.

- **Yield** = queries completed ÷ queries offered. Better than uptime, since a lost second at peak costs far more than one at night.
- **Harvest** = data reflected in the answer ÷ complete data. A search over 95 of 100 shards has harvest 95%.
- **DQ**: data moved per query × queries per second ≈ constant for a given cluster, because one physical limit (usually bandwidth) binds. Losing nodes lowers DQ in proportion at best. You choose which factor pays.

| Two-node cluster loses one node | Harvest | Yield at full load | DQ |
|---|---|---|---|
| Replicated | 100% | 50% | 50% |
| Partitioned | 50% | 100% | 50% |

So a replica is not free safety: copying data costs disk, serving the redirected traffic costs DQ. With `n` replicas and `k` lost, each survivor carries `n/(n-k)` times its normal load: 2 of 5 lost means 1.67x. If replicas normally run above 60%, that failure overloads the rest.

Using it:
1. **Decide in advance what saturation does.** Keep D and reject queries (admission control, best by query cost: refusing one expensive query admits several cheap ones), or cut D and answer everyone (search fewer shards, serve older cached data). Halving the data searched roughly doubles capacity.
2. **Choose which data may vanish.** Replicate the important partition only, and spread the rest randomly so a lost node removes an average slice, not the best one.
3. **Measure relative DQ on a small cluster** with a load generator before each hardware or software change. Inktomi predicted gains on 100 nodes from a 4-node cluster.
4. **Budget upgrades.** Total loss = whole-cluster DQ × upgrade time per node, whatever the method. Only its shape differs:

| Upgrade | Loss at any moment | Old and new must coexist |
|---|---|---|
| Fast reboot of all nodes | 100%, briefly, off-peak | No |
| Rolling | One node, for long | Yes: schema, protocol and namespace compatible |
| Big flip, half at a time | 50%, twice | No |

Limits: the principle is for data-heavy, read-mostly services. It does not fit CPU-bound work or sessions that wait on people, and heavy writes make replication cost more DQ than partitioning. **Source correction:** for three sites with one lost, the paper prints "reduce D by 2/3" to get 3/2 the query rate. The arithmetic requires reducing D *to* 2/3.

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Added app servers; total throughput fell | More connections or lock waiters at the database | Cap total connections, pool in front, then fix the shared limit |
| CPU at 40%, throughput flat | Serial section or a small pool | Off-CPU profile; measure pool wait |
| One node hot, others idle | Skewed key, sticky sessions, long-lived connections after scale-out | Rebalance, split key, cap connection age |
| Bigger instance gave little | Single-threaded process, NUMA, runtime not seeing the cores | Run more processes; pin per NUMA node; check runtime core count |
| Fine for years, then sudden cliff | Working set outgrew RAM: hit rate drops slightly, disk reads multiply | More RAM or a smaller index; alert on miss *count* |

The last row in numbers: at 10,000 reads/s, a hit rate falling from 99% to 97% triples disk reads, 100/s to 300/s.

## What to monitor

Throughput per node and per core; cost per 1,000 requests; ratio of hottest to median shard; pool wait time; lock wait time; working set against RAM; and distance to each hard limit (connections, IOPS, file descriptors, disk) as "weeks left at current growth".

## Level 5

Neil Gunther's *Guerrilla Capacity Planning* (USL); Hill and Marty, "Amdahl's Law in the Multicore Era"; McSherry et al., "Scalability! But at what COST?" (how many cores a cluster needs to beat one thread); Brewer's paper above for load management and disaster planning; Jonas Bonér's [pattern overview slides](http://www.slideshare.net/jboner/scalability-availability-stability-patterns/) as a checklist of terms (about 2010 by its product list; only slides 1-100 of 196 were readable here).
