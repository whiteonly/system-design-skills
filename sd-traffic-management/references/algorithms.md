# Load balancing algorithms

## The question behind the choice

Three facts decide the algorithm, more than any product feature:

1. **How much does request cost vary?** Uniform cost makes counting requests good enough. High variance needs live load.
2. **How many independent balancers are there, and what share of traffic does each see?** A lone proxy knows every request in flight. One of 200 sidecars knows 0.5%.
3. **Does it matter *which* backend serves a key?** Caches, sessions and shards need hashing, which gives up some balance.

## Static algorithms

| Algorithm | Rule | Use when | Breaks when |
|---|---|---|---|
| Round robin | next in the list | equal servers, similar request cost | cost varies; many balancers start in step |
| Smooth weighted RR | rotation in proportion to weight, interleaved | mixed machine sizes, canary | weights go stale |
| Sticky round robin | first request rotates, then pinned | in-process sessions | skew grows over time |
| Random | uniform pick | many balancers, no coordination | uneven at low counts |
| Hash (IP, URL, header) | `h(key)` picks | cache locality, affinity | hot keys, NAT, membership changes |

**Smooth weighted round robin** (Nginx and others) avoids bursts to the heavy node. Each step: add each peer's weight to its running score, choose the highest, subtract the total weight from the winner.

```python
def pick(peers):                      # peers: name -> [weight, current]
    total = sum(w for w, _ in peers.values())
    for p in peers.values(): p[1] += p[0]
    best = max(peers, key=lambda k: peers[k][1])
    peers[best][1] -= total
    return best
# weights a=5 b=1 c=1 gives a a b a c a a, not a a a a a b c
```

Weights are not only about machine size. A lower weight also shields an equal server that has another important job. If two equal servers still drift apart, the cause is often connection *lifetime*: clients on one stay longer and pile up, which weights cannot fix and least connections can ([JSCAPE's comparison](https://www.jscape.com/blog/load-balancing-algorithms)). The rotation in that article, five in a row to the big node and then one to the small, is the bursty form that the smooth version avoids.

**Synchronised round robin**: if 100 clients all start at index 0 after a config push, backend 0 gets 100 requests in the same instant. Randomise the starting offset and shuffle the list per client.

### Sample code: what to check before copying it

Tutorials usually show each algorithm as a small class. A widely shared set, explained in [this 2024 post](https://blog.algomaster.io/p/load-balancing-algorithms-explained-with-code), exists in [Java](https://github.com/ashishps1/awesome-system-design-resources/tree/main/implementations/java/load_balancing_algorithms) and [Python](https://github.com/ashishps1/awesome-system-design-resources/tree/main/implementations/python/load_balancing_algorithms). It is good for seeing the idea and unsafe to deploy. Findings from reading the code (December 2026):

| Class | Problem | Effect |
|---|---|---|
| Java `LeastConnections` | choosing a server never increases its count, though the post says it does | all counts stay 0 and **every request goes to the same server** |
| Java `RoundRobin` | the atomic counter overflows and Java's `%` keeps the sign | after 2^31 calls (2.5 days at 10,000/s) the index turns negative and most calls throw, until a restart. Use `Math.floorMod` |
| Java `IPHash` | `Math.abs(Integer.MIN_VALUE)` is still negative | a rare client address whose hash is that value can always fail. `floorMod` again |
| Both `WeightedRoundRobin` | not smooth, and weights are not reduced by their common divisor | 5/1/1 gives five in a row; 500/100/100, the same ratio, gives 401 in a row |
| Both `LeastResponseTime` | keeps only the last sample, and a server is re-measured only when chosen | one slow reply shuts a server out until all others look slower. In our simulation one 5 s sample among 0.1-0.3 s replies left it with 1 of 10,000 requests. It also ignores requests in flight, so a burst all goes to one server |
| Python `LeastConnections` | the demo releases each connection at once | counts are always 0, so the output shows random choice, not the algorithm. `release` stops at 0, which hides double releases |
| All that keep state, except Java `RoundRobin` | no lock around read, choose, update | wrong counts under threads; Python's GIL does not make those steps one action |
| All | no health, no removal, no empty-pool case | an empty list fails with a division or lookup error (Java `LeastConnections` returns null) |

A version that survives threads, exceptions, retries and draining:

```python
import random, threading
from contextlib import contextmanager

class LeastRequests:
    def __init__(self, weights):                 # {"a": 4, "b": 1}
        self._lock = threading.Lock()
        self.weight = dict(weights)
        self.active = dict.fromkeys(weights, 0)

    @contextmanager
    def lease(self, exclude=()):                 # exclude = already tried
        with self._lock:
            cost = {s: (self.active[s] + 1) / w
                    for s, w in self.weight.items() if w > 0 and s not in exclude}
            if not cost:
                raise LookupError("no backend available")
            low = min(cost.values())
            s = random.choice([k for k, c in cost.items() if c == low])
            self.active[s] += 1
        try:
            yield s
        finally:                                 # also on error or cancellation
            with self._lock:
                self.active[s] -= 1
```

- **The lease returns itself.** A missed release makes a server look busy for ever, which is the usual bug in hand-written least-connections.
- **`+ 1` matters with weights.** Plain `active / weight` scores all idle servers 0, so a small machine is as likely as a big one to get the first request of a burst.
- **Drain** by setting the weight to 0, and delete the entry when `active` reaches 0.
- Still missing: health and outlier ejection, without which a fast-failing server wins every time.

> Source correction: the [design lesson](load-balancer-layers.md#worked-design-1-million-requestss) says many production balancers default to weighted least connections. The common defaults (Nginx, HAProxy, ALB) are round robin; you have to ask for the better one.

## Dynamic algorithms

| Algorithm | Signal | Notes |
|---|---|---|
| Least connections | open connections | poor proxy for load with HTTP/2 or idle keepalive |
| Least requests (outstanding) | requests in flight | the best simple signal; combines rate and latency |
| Least response time | latency, usually x in-flight | reacts to slow nodes; needs smoothing. Ask *whose* latency: see below |
| Least bandwidth | Mbit/s per server | streaming and downloads only |
| Peak EWMA | decaying latency peak x (in-flight + 1) | jumps up on a spike, decays slowly |
| Power of two choices | in-flight of 2 random hosts | near-least-loaded, no global scan or herd |
| Weighted by reported load | server-sent CPU or utilisation | works with many balancers; has feedback delay |

> Source correction: round robin is often called static and "even". It evens out *request counts*, not load. And "least connections" in most products does not consider capacity unless you set weights.

**Same name, different signal.** NetScaler's [overview](https://www.netscaler.com/articles/what-is-load-balancing) bases "least response time" on how fast a server answers the *health probe*. That is cheap and works without traffic, but a trivial probe stays fast while real requests queue behind a slow database. Other products time real responses. The same page lists "custom load", where the balancer polls CPU or memory over SNMP: useful for appliances, and too slow and indirect to follow bursts.

> Source correction: F5's [load balancer glossary](https://www.f5.com/glossary/load-balancer) describes round robin as a DNS technique and says least connections allows for server capacity. Round robin is any rotation, inside a proxy or in DNS, and capacity counts only in the *weighted* form.

Why in-flight works: by Little's law, in-flight = arrival rate x latency. A backend that slows down holds requests longer, its count rises, and it receives less, with no latency measurement needed.

### Power of two choices (P2C)

Pick two backends at random, send to the one with fewer requests in flight. Putting n balls in n bins, random gives a maximum of about `ln n / ln ln n`, and two choices about `ln ln n / ln 2`. A second choice gives an exponential improvement; a third adds only a constant factor.

P2C also avoids **herding**. With stale data, every balancer sees the same "least loaded" host and stampedes it. Two random candidates spread them.

### What this looks like under load

Simulation run for this skill: 50 single-worker servers, Poisson arrivals, 90% utilisation, mean service time 1. Latency in units of service time, mean / p99.

| Policy | 1 balancer, exponential cost | 1 balancer, 5% of requests 21x heavier | 20 balancers (local view), exponential | 20 balancers, heavy tail |
|---|---|---|---|---|
| Random | 9.9 / 45 | 27.9 / 144 | 9.7 / 42 | 26.6 / 139 |
| Round robin | 5.3 / 24 | 23.5 / 122 | 5.9 / 23 | 23.8 / 122 |
| P2C on in-flight | 2.7 / 9 | 4.9 / 23 | 5.0 / 16 | 9.4 / 38 |
| Least requests, full scan | 1.2 / 5 | 1.4 / 11 | 4.6 / 15 | 7.2 / 32 |

Reading it:
- Round robin barely beats random once cost varies.
- One balancer with a full view should use true least requests. P2C exists for scale and for stale or partial views.
- Splitting traffic over 20 balancers erases most of the gap between P2C and a full scan, because each sees 5% of the load. The fix is fewer balancers, subsetting, or load reported by servers, not a cleverer picker.
- Real servers handle many requests at once, so the gaps shrink at lower utilisation. Rerun with your own numbers before promising gains.

**Why round robin fails with slow hosts (Dropbox Bandaid, [2018](https://dropbox.tech/infrastructure/meet-bandaid-the-dropbox-service-proxy)).** With a fixed worker pool, the share of workers stuck on slow hosts is `V = K*R / (1 + K*(R - 1))`, where `K` is the fraction of slow hosts and `R` how many times slower they are. With 5% of hosts 50 times slower, 72% of the workers wait on them. Least connections of two random choices and pinning workers to hosts both shift load to fast hosts by themselves. Two cautions from the same post:
- A host that fails *instantly* has the fewest connections and attracts traffic. Combine least-connections with error-based ejection.
- Exclude hosts already tried when retrying. With 20% of hosts failing and up to four retries, exclusion lowered the error rate for every method except pinned workers, which always retry the same host.

## Many balancers with partial views

When `requests per balancer / backends` falls below about 1 in flight per host, local counts are mostly zero and P2C degrades to random. Options:

- **Subsetting or aperture** so each client's few backends have meaningful counts (see `consistent-hashing-and-subsetting.md`).
- **Server-reported load**: attach utilisation to responses. Envoy's client-side weighted round robin computes weights from ORCA reports (request rate, errors, utilisation); gRPC has `weighted_round_robin` with the same reports. Weight roughly = QPS / utilisation.
- **Combine signals**: Netflix wrote about moving its edge from round robin toward two choices with server-reported utilisation in [Edge Load Balancing](https://medium.com/netflix-techblog/netflix-edge-load-balancing-695308b5548c).
- **Lookaside balancer**: a central service hands out assignments; more moving parts, best view.
- **Probing** (Google's Prequal, NSDI 2024): sample a few servers for requests-in-flight and latency in the background, choose from a small pool of recent probes. It aims at tail latency instead of equal CPU.

Balancing CPU is not the goal. A machine sharing hardware with a noisy neighbour may be slow at 50% CPU. Latency and in-flight show that; CPU does not.

## Weights

Envoy's least request changes behaviour with weights: equal weights use P2C (2 samples by default); unequal weights use weighted round robin with effective weight `w / (active + 1)^bias`, bias 1.0 by default. So at weight 4 with 7 active, 4/8 = 0.5, against weight 1 with 0 active, 1.0: the smaller idle host wins.

Derive weights from measured capacity (load test to a latency target), not from core counts, and recheck after instance type changes.

## Locality, priority and spill

- **Priority levels**: use level 0 until its healthy capacity is short, then overflow to level 1. Envoy's overprovisioning factor of 1.4 starts spilling when health drops below about 71% (1/1.4).
- **Locality weights**: split by zone capacity, then balance inside the zone.
- **Spill on load, not only on health**: a full zone that still passes checks is the common case.

## Choosing

| Situation | Choose | Reconsider if |
|---|---|---|
| One or two proxies, uniform cheap requests | round robin | p99/p50 of request cost above ~5 |
| One or two proxies, variable cost | least requests | instances fail fast (add outlier detection) |
| Mesh or client-side, 20+ balancers | P2C with least request, plus subsetting | under 1 in flight per host: use reported load |
| Mixed hardware | weights with either of the above | autoscaler mixes types: reported load |
| Long-lived connections | least connections, max age | multiplexed: go L7 |
| Cache servers, shards | consistent hash, bounded load | one key exceeds a node: replicate or split it |
| LLM or GPU inference | outstanding work in tokens, queue depth, prefix affinity | cost is known up front: schedule centrally |

### Matching by workload: which stories hold up

A [popular introduction](https://newsletter.systemdesign.one/p/load-balancing-algorithms) (2025) assigns one algorithm to each part of a photo and video app. The pairs are easy to remember, but some of them teach the wrong reason:

| Workload | Article's pick | Verdict |
|---|---|---|
| Logins | round robin | fine: short and uniform. Password hashing is CPU-heavy, so watch in-flight if hardware differs |
| Feed, some servers paused by garbage collection | least response time, ties to fewest connections | right idea; in-flight counts react sooner than a latency average, which only learns from *finished* requests |
| Photo processing | weighted round robin | **wrong tool**: weights describe servers, not jobs. A costly photo still lands behind another one |
| Video transcoding | adaptive, an agent reports CPU and memory | works, but a queue is simpler: free workers *pull* the next job, so nobody has to predict load |
| Watching video | least connections | right for long-lived connections |
| Chat sessions | hash of client IP | **weak**: offices and carriers share one address, and phones change theirs. Hash the room or user ID, or keep the session in a store |

Rule behind the photo and video rows: if a job takes seconds and its cost is unknown, do not push it through a balancer at all. Queue it.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Broken host gets most traffic | fast errors, low in-flight | outlier detection; count errors as latency |
| New host falls over | zero in flight attracts a burst | slow start |
| Load oscillates between hosts | delayed load reports, large steps | smooth, cap weight change per interval, P2C |
| First host in list always busiest | synchronised RR or tie-break by order | random offset; random ties |
| One host slow, others idle | static algorithm | in-flight based |

## Monitoring

In-flight per backend as max/mean, p99 per backend against the pool median, requests per backend by balancer, weight changes per minute, ejections. Plot latency against utilisation: a good balancer moves the knee to the right.

Primary reading: Mitzenmacher, "The Power of Two Choices in Randomized Load Balancing"; Google SRE book, chapter "Load Balancing in the Datacenter"; [Deterministic Aperture at Twitter](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2019/daperture-load-balancer.html). Open problems: heterogeneous request cost known only after the fact, balancing on tail latency without oscillation, and cache affinity against load.
