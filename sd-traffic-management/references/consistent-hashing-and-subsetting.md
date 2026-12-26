# Consistent hashing, Maglev, bounded load and subsetting

Data partitioning with consistent hashing belongs to `sd-data-scaling`. This file covers choosing a *server for a request*.

## Why not modulo

`h(key) % N` remaps nearly everything when N changes. Going from 20 to 19 servers moved 95.0% of 100,000 keys in a test run for this skill; a ring moved 5.1%, close to the ideal 1/20. For a cache tier with a 95% hit rate, modulo means the origin suddenly sees almost every request, up to 20 times its normal load.

A good scheme has: **balance** (equal shares), **minimal disruption** (only the lost node's keys move), **agreement** (all balancers compute the same answer from the same list) and cheap lookup.

## Hash ring

Hash each server to many points (virtual nodes) on a circle; a key goes to the next point clockwise. Lookup is a binary search, `O(log(N x V))`.

More virtual nodes give better balance. Measured with 20 equal servers, 100,000 keys, five trials:

| Virtual nodes | Std dev / mean | Busiest / mean |
|---|---|---|
| 1 | 0.94 | 3.8x |
| 10 | 0.28 | 1.6x |
| 100 | 0.08 | 1.16x |
| 500 | 0.04 | 1.07x |
| 1,000 | 0.03 | 1.06x |

Rule of thumb: relative spread is about `1/sqrt(V)`. Memory is N x V points: 1,000 servers x 1,000 points x 16 bytes = 16 MB per balancer. Weights scale V per server. Nginx `hash ... consistent` uses ketama with 160 points per unit of weight, so expect a busiest node somewhat above 10% over the mean.

Background: [Michael Nielsen on consistent hashing](https://michaelnielsen.org/blog/consistent-hashing/).

## Alternatives to the ring

| Scheme | Lookup | Balance | Disruption | Constraint |
|---|---|---|---|---|
| Ring | O(log NV) | tunable by V | minimal | memory |
| Rendezvous (highest random weight) | O(N) | very good | minimal | slow for thousands of nodes; natural top-k replicas |
| Jump hash | O(log N) | near perfect | minimal | nodes numbered 0..N-1, only add or remove at the end |
| Maglev table | O(1) | near perfect | slightly above minimal | rebuild table on change; fixed table size; in Linux IPVS as `mh` since 4.18 |

**Rendezvous** is the simplest to get right: score `h(key, node)` for each node, take the maximum. Taking the top two gives a stable fallback.

## Maglev

Google's scheme for L4 balancers. Each backend gets a permutation of table slots from two hashes (`offset`, `skip`). Backends take turns claiming their next free preferred slot until the table is full. Lookup is `table[h(5-tuple) % M]`.

```python
def maglev(backends, M):                    # M prime
    off  = [h1(b) % M for b in backends]
    skip = [h2(b) % (M - 1) + 1 for b in backends]
    nxt, table, filled = [0]*len(backends), [-1]*M, 0
    while True:
        for i in range(len(backends)):
            while True:
                slot = (off[i] + nxt[i] * skip[i]) % M
                nxt[i] += 1
                if table[slot] < 0: break
            table[slot] = i; filled += 1
            if filled == M: return table
```

Turn-taking guarantees slot counts differ by at most one for equal weights. Disruption depends on M/N. With 100 backends and one removed (test run for this skill):

| M | Slots per backend | Slots that changed owner | Ideal |
|---|---|---|---|
| 1,021 | 10-11 | 5.4% | 1% |
| 65,537 | 655-656 | 1.5% | 1% |

Keep M at least 100 x N. The extra moves are why Maglev pairs with a connection table. Envoy's Maglev uses 65,537 entries by default and lets you raise it; that is right for L4 and fine for L7 caches.

## Bounded load

Plain consistent hashing ignores load: one popular key saturates its node. **Consistent hashing with bounded loads** (Mirrokni, Thorup, Zadimoghaddam, 2016) caps each node at `ceil(c x average in-flight)`; if the first node is full, walk to the next. With c = 1.25, no node exceeds 25% over average, and overflow goes to a deterministic neighbour, so its cache warms too.

- HAProxy: `hash-type consistent` with `hash-balance-factor 125`.
- Envoy: `consistent_hashing_lb_config.hash_balance_factor: 125`.
- Smaller c gives better balance, more spills and lower hit rate. 125-150 is a sensible start.

[Vimeo](https://medium.com/vimeo-engineering-blog/improving-load-balancing-with-a-new-consistent-hashing-algorithm-9f1bd75709ed) described applying this to video packager caches with HAProxy.

If a single key needs more than one node's full capacity, no hash fixes it. Replicate the key (`key#0..key#r`, pick at random), add a small cache in the proxy, or split the object into byte ranges.

## Subsetting

With C clients and B backends, full mesh is C x B connections. 1,000 clients and 1,000 backends make 1 million connections and 1,000 health checkers per backend. Subsetting connects each client to k backends.

Requirements, often in tension: equal connections per backend, little change when clients or backends change, spread of each subset over zones and racks, and all backends reachable even when clients are few.

### Random subsetting

Each client picks k at random. Easy, stable with rendezvous hash, but uneven. Clients per backend is about binomial: mean `C x k / B`, std dev about `sqrt(mean x (1 - k/B))`. In a run with 300 clients, 300 backends, k = 30, the mean was 30 and the range **15 to 46**, a threefold spread that no per-client algorithm can correct.

### Deterministic subsetting

From the Google SRE book. Clients are numbered; each group ("round") of `B / k` clients shares one shuffle of the backend list and takes consecutive slices, so each round covers every backend exactly once.

```python
def subset(backends, client_id, k):
    per_round = len(backends) // k
    rnd, pos = divmod(client_id, per_round)
    order = backends[:]
    random.Random(rnd).shuffle(order)      # same seed for the whole round
    return order[pos * k : pos * k + k]
```

The same 300/300/30 case gives exactly 30 each. Caveats: needs dense client numbering (StatefulSet ordinals work, random pod names do not); an incomplete final round leaves some backends one short; and a change in B reshuffles nearly everything, causing churn. If k does not divide B, the remainder is unused in that round but differs by round.

**Case: SoundCloud** ([source](https://developers.soundcloud.com/blog/how-soundcloud-uses-haproxy-with-kubernetes-for-user-facing-traffic)). On its own hardware, several dozen HAProxy edge servers sent traffic to Kubernetes through a NodePort on every node. Each edge server checked each port on each of hundreds of nodes: tens of thousands of health checks a second, even for services with little traffic. Choosing nodes at random would have rewritten the whole configuration on each run. Rendezvous hashing of service name and node address picks a fixed subset per service, different between services and stable while the node list is stable. Cost: only a limited number of nodes can be replaced per day, and load per pod is uneven, which they covered with some over-provisioning.

### Later schemes

- **Ring-based** (Google's "Rocksteadier", described in [Reinventing Backend Subsetting at Google](https://queue.acm.org/detail.cfm?id=3570937)) aims for balance and low churn together.
- **Deterministic aperture** ([Twitter](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2019/daperture-load-balancer.html)): clients and backends sit on the same ring; each client owns an equal arc and weights backends that only partly overlap it. Works with P2C inside the arc.

### Choosing k

- High enough to survive losses: with k = 20 and 10% of backends down, the chance that all are down is 0.1^20; the real risk is one zone holding most of the subset, so stratify by zone.
- High enough for the busiest client to have the capacity it needs: `k >= client peak load / backend capacity x headroom`.
- Low enough that connections are reused: at least one request in flight per connection on average, or a few requests per idle timeout.
- Typical values 20-100. Skip subsetting below about 50 backends.

If one client sends far more than the rest, equal connection counts still give unequal load. Give heavy clients larger k.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Two balancers send a key to different nodes | different lists, order, weights or hash seeds | hash on stable identity, version the list |
| Hit rate drops when health flaps | ejection moves keys, return moves them back | hysteresis; bounded load; second-choice lookup |
| One cache node saturated | hot key or few virtual nodes | bounded load, replication |
| Everything remaps on deploy | hash uses pod IP or name that changes | hash on a stable slot (ordinal) |
| A few backends idle or overloaded in a mesh | random subsetting, few clients | deterministic scheme, larger k |

## Monitoring

Max/mean keys and in-flight per node, spill rate from bounded load, keys moved per membership change, connections per backend (min and max), hit rate split by "first choice" and "spilled".

Primary papers: Karger et al. 1997 (ring), Thaler and Ravishankar 1998 (rendezvous), Lamping and Veach 2014 (jump), Eisenbud et al. NSDI 2016 (Maglev).
