# Cascading and metastable failure

## Cascading failure

One failure raises the chance of the next: a loop, not a line. Large incidents typically start small.

| Path | Mechanism | Break it with |
|---|---|---|
| Load redistribution | 1 of 4 nodes dies, the others get 33% more, the next dies | headroom, shedding |
| Resource exhaustion | slow dependency holds threads or connections | timeouts, bulkheads |
| Retry | failure creates load | budgets |
| Latency climbs the stack | each caller waits for its callee | deadlines |
| Health checks | overload read as death, node removed | fail open, ceiling on ejection |
| Cold caches | restart loses the hit rate, database is hit | warm-up, coalescing |
| Shared component | everything uses one auth, DNS, config | cache, static stability |
| Control loop | autoscaler, orchestrator or rebalancer reacts badly | rate limits on automation |

**Dominoes worked.** Four nodes, each able to do 1,000 rps, total load 3,000 (75%). One fails: 1,000 each, 100%. Queues grow, a second is judged unhealthy: 1,500 on each of two. Done. At 2,400 total (60%) the first loss gives 800 each, 80%: slower but alive.

**Crash-loop trap.** The first node to restart gets the whole load and dies. Bring back several together behind admission control, or block traffic until enough are up.

## Metastable failure

The trigger is gone and yet the system stays down, because the overload feeds itself. Named by Bronson et al. (HotOS 2021), with a study of real incidents by Huang et al. (OSDI 2022).

- **Stable**: any disturbance heals itself.
- **Vulnerable**: works well, but a large enough push starts a self-sustaining loop. Efficient systems live here.
- **Metastable**: down, held by the *sustaining effect*. Removing the trigger does nothing.

The root cause is the sustaining loop, not the trigger. A postmortem that blames "a brief network blip" for a 4-hour outage has stopped too early.

| Sustaining effect | Loop | Vulnerable when |
|---|---|---|
| Retries | timeouts, more load, more timeouts | load × max attempts > capacity |
| Expired work | queue longer than client patience, all output wasted | unbounded queue |
| Cache loss | low hit rate, slow database, fills time out, cache stays empty | load × cold miss rate > database capacity |
| Slow error path | failures cost more than successes (stack traces, logging) | failure cost > success cost |
| Connection churn | timeouts close connections, new TLS handshakes eat CPU | expensive handshakes |
| GC or memory | more in flight, more heap, more GC, slower | near the heap limit |
| Leader churn | elections under load slow heartbeats | tight timeouts |
| Replica rebuild | rebuild traffic overloads others, more declared dead | no throttle |

### See it happen

This simulation has one FIFO service at 1,000 rps, load of 700, callers that give up after 1 s, and a 10-second dip to 30% capacity from t = 20.

```python
import heapq, random
from collections import deque

def sim(load, attempts, budget=None, drop_expired=False, cap=1000, T=120, dt=0.01, timeout=1.0):
    q, retry, good = deque(), [], [0] * T
    tokens, credit, arr, rnd = 100, 0, 0, random.Random(1)
    for i in range(int(T / dt)):
        t = i * dt
        arr += load * dt
        while arr >= 1:                                   # new requests
            arr -= 1
            q.append((t, 1))
            if budget is not None: tokens = min(100, tokens + budget)
        while retry and retry[0][0] <= t:                 # due retries
            q.append((t, heapq.heappop(retry)[1]))
        c = cap * (0.3 if 20 <= t < 30 else 1)            # the trigger
        credit = min(credit + c * dt, c * dt + 1)
        while credit >= 1 and q:
            t0, n = q.popleft()
            late = t - t0 > timeout
            if not (late and drop_expired): credit -= 1   # work is spent even if nobody waits
            if not late: good[int(t)] += 1
            elif n < attempts:
                if budget is not None:
                    if tokens < 1: continue
                    tokens -= 1
                heapq.heappush(retry, (max(t, t0 + timeout) + rnd.random() * 0.2, n + 1))
    return [sum(good[k:k + 10]) // 10 for k in range(0, T, 10)]
```

Goodput per second, averaged over 10 s blocks starting at:

| Setup | 0 | 10 | 20 | 30 | 40 | 50 | 60 to 110 |
|---|---|---|---|---|---|---|---|
| `sim(700, 1)` no retries | 700 | 700 | 52 | 0 | 701 | 700 | 700 |
| `sim(700, 3)` 3 attempts | 700 | 700 | 52 | 0 | 0 | 0 | **0 to the end** |
| `sim(700, 3, 0.1)` with 10% budget | 700 | 700 | 52 | 0 | 293 | 700 | 700 |
| `sim(700, 3, None, True)` drop expired | 700 | 700 | 300 | 830 | 700 | 700 | 700 |

The trigger lasted 10 s. Three attempts turn it into a permanent outage, since `700 × 3 = 2,100 > 1,000`. At 300 rps (900 with retries) the same trigger does no harm. Dropping expired work gives the best result: useful output continues even during the dip. The model simplifies: it notices timeouts when the entry is dequeued, which delays retries compared with real clients, and it assumes expired work costs nothing to drop.

### Is my system vulnerable?

1. List every loop in which failure or slowness makes work: use the table above.
2. For each, compute worst-case load against capacity. Example: 10,000 rps at a 90% hit rate puts 1,000 on a database that can do 3,000. Healthy at 33%. Cold, it gets 10,000. It can sustain only a 30% miss rate, so losing the cache takes it down and keeps it down. The *hidden capacity* is 3,000, not 10,000.
3. Test it: at realistic peak, impose a trigger for 60 s, remove it, and see whether the system returns unaided. Ordinary load tests omit this.
4. Track the margin to the vulnerable line over time. Growth and efficiency gains move you across it silently.

## Recovering

Waiting does not help, and adding capacity helps only if enough comes at once. Break the loop:

1. **Recognise**: trigger gone or unknown, offered load far above normal user demand, goodput near zero, resources pinned.
2. **Cut load hard**, below hidden capacity, not just to normal. Often that means dropping 80-90% at the edge, by user rather than at random.
3. **Kill the sustainer**: switch off retries by flag, purge queues of expired work, disable optional features and batch jobs.
4. **Restart if state is poisoned** (queues, pools), in groups, behind the closed gate.
5. **Warm** caches from a snapshot or with a limited share of traffic.
6. **Ramp** 10%, 25%, 50%, 100%. Hold at each step until queue wait and hit rate are normal.
7. Hold scaling-in and deploys until stable.

Prepare the levers now: an edge switch for "admit X%", a flag for retries, one for optional features, a purge command that keeps a copy of anything durable. They must work while the main system is down, so check their dependencies.

Do not raise timeouts, enlarge queues, or increase pool sizes mid-incident. They feel right and usually deepen the overload.

## Prevention, in order of value

1. Deadline checks after queueing, and bounded queues.
2. Retry budgets, one retry layer.
3. Shedding with admission control ([overload-control.md](overload-control.md)).
4. Make failure cheaper than success: sampled logs, no stack traces in hot error paths, constant work. A config system that always pushes the full state each period costs the same in a crisis as on a quiet day.
5. Cache protections: request coalescing, stale-while-revalidate, jittered TTLs, a limit on database fills (sd-caching).
6. Limits on automation: at most x% of nodes restarted, evicted or rebuilt at once.
7. Cells, so the loop closes in only one.

## Reading the evidence

| Observation | Suspect |
|---|---|
| Requests per user action jumped | retries |
| Throughput high, success low | expired work |
| Database reads up, hit rate down, no traffic change | cache loop |
| New connections/s far above normal | churn |
| Problem moves from node to node | poison request or load redistribution |
| Recovers when traffic falls at night | metastable, will return |

## Postmortem questions

What was the trigger, and *what kept it going*? How long would it have lasted if nobody acted? Which lever ended it, and how long did it take to find? What would have made the same trigger a 10-second blip? Where else does this loop exist?

## Design so that isolating beats repairing

- **Isolate first, repair later.** Baidu's approach ([talk abstract, 2017](https://www.usenix.org/conference/srecon17asia/program/presentation/wang_daxin); the talk itself was not read): keep N+1 data centres, avoid modules shared by all of them, let automated operations touch one data centre at a time, and answer a partial failure by moving users away. Diagnosis can then wait.
- **Self-healing in proportion.** [Azure's guidance (updated 2025)](https://docs.microsoft.com/en-us/azure/architecture/guide/design-principles/self-healing) stresses short local faults as much as regional ones. Give long jobs checkpoints so that a restart does not repeat everything, use compensating steps for half-finished workflows, and take leader election from an existing product. It also warns against healing logic where nothing needs it: each automatic reaction is one more loop from the table above.
- **People are part of recovery.** The [Cook talk summary (2012)](http://highscalability.com/blog/2012/12/31/designing-for-resiliency-will-be-so-2013.html) separates the system as imagined from the system as found, and asks for controls that operators can reach and safe places to intervene. In practice: levers, not only dashboards.

Not opened here: [Resilience Engineering: Learning to Embrace Failure](https://queue.acm.org/detail.cfm?id=2371297), [Designing a Microservices Architecture for Failure](https://blog.risingstack.com/designing-microservices-architecture-for-failure/).

## What to monitor

Ratio of attempts to user intents; goodput next to throughput; work finished after its deadline; queue wait; cache hit rate against the minimum the database can survive; peak load as a share of hidden capacity; connection creation rate.
