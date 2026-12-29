# Statelessness, stateful scaling and elasticity

## Stateless vs stateful

A tier is stateless when **any instance can serve any request and losing an instance loses nothing the user cares about**. The state still exists; it moved to a store that is built to hold it.

What that buys: free load balancing, rolling deploys, spot instances, scale to demand, trivial failover. What it costs: a network read per request, and a harder job for the shared store. Statelessness does not remove the scaling problem, it moves it to the database, which is the hardest part to scale. Check that the database can take every state change you now send it ([when it cannot](#when-the-state-must-stay-with-the-compute)).

**Ask it per tier, not per product.** A [comparison of the two styles (2025)](https://blog.algomaster.io/p/stateful-vs-stateless-architecture) files shopping carts, video watch history and chat under "stateful architecture", and at the same time calls a shared Redis session store a stateful pattern. Users of those products do have state, yet the application tier can still be stateless: with the cart in a shared store, any server can answer. The useful test is what is lost when you kill one instance. The article also names idempotent APIs as a stateless pattern; they are separate properties. A stateless handler can still charge a card twice.

Hidden state that breaks the property:

| Hidden state | Symptom | Fix |
|---|---|---|
| Session in process memory | Random logouts on deploy or scale-in | Shared store or signed token |
| Uploads on local disk | File found on one node only | Object storage, direct upload |
| In-memory rate limit counters | Effective limit multiplies by instance count | Central counter, or limit/N with accepted error |
| In-process scheduler | Job runs N times | One scheduler with a lease, or a job queue |
| Local cache with no expiry | Users see values flip between refreshes | Short TTL, invalidation bus, versioned keys |
| In-memory work queue after returning 200 | Work lost at shutdown | Durable queue before the acknowledgement |
| Migrations at startup | N instances race | Separate deploy step with a lock |
| Encryption or cookie-signing key generated per machine | Sessions valid on one node only, so someone turns on stickiness ([Azure guidance](https://docs.microsoft.com/en-us/azure/architecture/guide/design-principles/scale-out)) | Shared key from a secret store, with rotation |

## Where to put session state

| Option | Good when | Weak point |
|---|---|---|
| Server-side session, opaque ID in cookie, Redis or DB | Default for web apps; instant revocation | Lookup per request; the store must be highly available |
| Signed token (JWT) | Many services verify; short lives | Revocation needs a denylist or short expiry plus refresh; size in every request |
| Encrypted cookie | Small state, no store | ~4 KB limit, replay of old values |
| Sticky sessions with local state | Legacy app, or an optimisation over a real store | Uneven load, lost on failure, blocks draining |

Sizing: 5 million live sessions × 1 KB × 2 copies = 10 GB. At 14,000 rps with a 0.3 ms read, Little's law gives about 4 lookups in flight. This is rarely the bottleneck; its availability is. Security details are in `sd-security-identity`.

## When the state must stay with the compute

Games, collaborative editing, trading engines, stream processors, WebSocket gateways and caches keep state in memory since a remote round trip per operation is too slow or serialisation would dominate. The other reason is **database write load**, and it is often the larger one.

[Scaling Stateful Objects](http://ithare.com/scaling-stateful-objects/) (2017, from an architect of multiplayer game and stock exchange systems) works it through. Write to the database at the end of a *business event*, not on every state change:

| Workload | Stateless: write each change | Stateful: write per event | Saving |
|---|---|---|---|
| Virtual world, 20 state changes/s per player | 1,200 writes/min per player | ~1/min, when a fight ends | ~1,200x |
| Poker | ~20 per hand | 1 per hand | ~20x |
| Farming game | Dozens of clicks/min | One per artificial event (milestone or timeout) | up to ~10x |

The price is that a crash rolls back to the last event. For a game round that may be what you want. For money, never.

| Model | Database load | Latency | Lost in a crash | Balance by | Use when |
|---|---|---|---|---|---|
| Stateless app + database | Highest | Database round trip | Nothing | Request | Default |
| Stateful app, saves at event end | Far lower | Memory | Work since last event | Placing objects on nodes | Fast interaction, loss tolerable |
| Stateless app + write-back cache | Far lower | Cache round trip | Same as above, if the cache dies | Request | Medium pace; you want to keep the app simple |
| Stateful app as read cache, each change committed | Same as stateless | Memory reads, database writes | Nothing | Request | Exchange-like: durable *and* quick reads |

His starting rule: if some loss is acceptable and memory state cuts database load at least 3-5x, do it; a 20% saving does not justify a different architecture. The same idea fits telemetry such as vehicle positions, while the completed trip is saved at once.

**Source correction.** The article says most NoSQL stores lack multi-object ACID transactions. Several have added them since (MongoDB, DynamoDB; from memory), so check the current product. Its scaling limits describe 2017 single-primary databases, not distributed SQL.

Patterns:

1. **Partition and own.** Each key has one owner at a time. Route by consistent hashing or a directory (actor systems, shard managers). Single ownership removes locks.
2. **Lease with a fencing token.** An owner that paused (GC, VM migration) may wake up believing it still owns the key. The storage layer must reject writes carrying an older token.
3. **Log then apply.** Append to a replicated log, update memory, snapshot regularly. Recovery time = snapshot load + log replay. At 50,000 events/s replayed at 500,000/s, a snapshot every 10 minutes means at most 30 million events, 60 s of replay.
4. **Hot standby** applies the same log, so takeover takes seconds.
5. **Split connection from logic.** A thin gateway holds sockets; workers hold no socket. Deploying workers then does not disconnect users. A presence map records user to gateway.

Reconnect storms: a gateway with 200,000 sockets dies, all clients reconnect. Spread them with jitter: over 60 s that is 3,300 handshakes/s for the remaining fleet; without jitter it is all at once. Test this case.

## Making scale-out actually work

- **Immutable image + config from the environment**, no manual step on a new node. Bake the released code into the image. The older recipe of a base image plus a deploy of the latest code at boot ([Scalability for Dummies, part 1](https://web.archive.org/web/20220530193911/https://www.lecloud.net/post/7295452622/scalability-for-dummies-part-1-clones)) lengthens scale-out, fails when the deploy server is down, and can start a node on a newer version than its neighbours.
- **Readiness differs from liveness.** Ready = warmed and able to serve. If liveness checks a shared database, one database blip restarts the whole fleet.
- **Graceful shutdown**: fail readiness, keep serving a few seconds while the balancer notices, stop accepting, finish in-flight work, close pools, exit before the kill timeout. Work longer than the grace period needs checkpoints, or must go back on a queue for another instance. Callers need retries, since some removals come without warning.
- **Warm up**: JIT compile, open connections, load caches before reporting ready; use slow start at the balancer.
- **Cap connection age** (for example 5-10 minutes with jitter) for HTTP/2, gRPC and database connections, or new instances receive no traffic.

```yaml
# Kubernetes: values to reason about, not defaults to copy
spec:
  terminationGracePeriodSeconds: 45      # > preStop + longest request
  containers:
  - name: api
    lifecycle:
      preStop: { exec: { command: ["sleep", "10"] } }   # endpoint removal propagates
    readinessProbe: { httpGet: { path: /ready, port: 8080 }, periodSeconds: 5 }
    startupProbe:   { httpGet: { path: /ready, port: 8080 }, periodSeconds: 2, failureThreshold: 60 }
```

## Autoscaling

Proportional rule used by Kubernetes HPA: `desired = ceil(current × metric / target)`. 20 pods at 90% CPU with a 60% target gives 30.

Choose the signal by what saturates:

| Workload | Signal | Avoid |
|---|---|---|
| CPU-bound API | CPU utilisation of request | Memory: rarely falls after load drops |
| I/O-bound API | In-flight requests per instance | CPU: stays low while threads block |
| Queue workers | Backlog ÷ drain rate per worker = seconds of lag | Raw queue length, which ignores job cost |
| Sockets | Connections per instance | Request rate |
| Known schedule | Scheduled or predictive scaling | Purely reactive |

Reaction lag = metric window + decision + node provisioning + start + warm-up. That is commonly 1-5 minutes, longer if nodes must be added. Headroom must cover growth within the lag: if traffic can rise 10% per minute and lag is 4 minutes, you need 1.1^4 = 1.46x, so a target near 65%, lower if you must also absorb a zone loss.

Rules: scale out fast, in slowly (stabilisation 5-10 minutes). Set a maximum that protects the database (max pods × pool size ≤ connection budget) and a minimum that survives a zone loss. Alert at the maximum. Never let an unhealthy signal, such as low CPU because everything is failing, scale you in during an incident.

Autoscaling does not fix: a saturated database, a hot key, a memory leak, a spike shorter than the lag. For those use a queue, admission control or prewarming.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Error burst at each deploy | No draining, or exit before the balancer updates | preStop delay, longer grace |
| Scaled out and the database fell over | Pools multiplied | Proxy pooler, max replicas, smaller pools |
| Replica count oscillates | Metric lag plus aggressive scale-in | Stabilisation window, slower scale-in |
| New pods slow, get killed, repeat | Cold start counted as load or liveness failure | Startup probe, warm-up, exclude from metric |
| Scale-in drops connections | Long-lived sockets | Drain with "reconnect" message and jitter |

Monitor: instances vs minimum and maximum, time from trigger to ready, per-instance load spread, connection count at shared stores, in-flight at shutdown.

## Level 5

Orleans and "virtual actors" (Microsoft Research); Slicer (OSDI 2016) and Meta's Shard Manager (SOSP 2021) on sharded ownership; Google Autopilot (EuroSys 2020); Kleppmann on fencing tokens. Deeper data partitioning is in `sd-data-scaling`; balancing algorithms in `sd-traffic-management`.
