# Failure detection

## The core problem

In an asynchronous network a dead node and a slow one look the same: silence. No detector can both notice every crash and never be wrong. So every detector is a suspicion with a tunable trade between speed and false alarms, and the design question is what a *wrong* suspicion costs.

| Action on suspicion | Cost if wrong | Tune for |
|---|---|---|
| Send traffic elsewhere | small | speed (1-3 s) |
| Hedge or retry a read | small | speed |
| Restart the process | medium, lost warm state | middle (30 s) |
| Promote a new primary | high, possible split brain | accuracy plus quorum plus fencing |
| Re-replicate its data | high, terabytes moved | long delay (10-30 min) |

Different actions should have different thresholds even for one node. Google's storage cells (2010) show why the last row waits: under 10% of node outages lasted beyond 15 minutes, so its file system held off re-replication for that long ([figures](availability-and-slos.md)).

**Thresholds must fit the service.** LinkedIn's client library stopped using a slow host only when calls took 10 s. For a service that normally answers in under 10 ms at thousands of requests a second, that protects nobody, and single bad hosts reached users. It now derives the settings for each service from its own history ([2017](https://engineering.linkedin.com/blog/2017/11/resilience-engineering-at-linkedin-with-project-waterbear)).

## Heartbeat designs

| Design | How | Note |
|---|---|---|
| Push | node sends "alive" every interval | simple; works through NAT; silence is ambiguous |
| Pull | monitor asks each node | monitor paces the load; also proves the inbound path |
| With health data | carries queue depth, disk, version | allows weighting, not only alive/dead |
| With timestamp or sequence | receiver sees delay and loss | compare intervals on the receiver's clock; never subtract two machines' clocks |
| Acknowledged | receiver replies | both directions proven; the sender can step down when it hears nothing |
| Quorum | a majority must hear it | needed before any exclusive role changes hands |

Source correction: pull is sometimes said to cut network traffic. Each check costs a request and a response, so per check it is not cheaper than push; the gain is that the monitor chooses the pace.

Source correction: a [short introduction to heartbeats (2024)](https://blog.algomaster.io/p/heartbeats-in-distributed-systems) says Elasticsearch nodes form a gossip network. They do not (recalled; check the docs for your version): an elected master checks the other nodes and they check the master, and the master publishes cluster state. The difference matters when you debug, because the master's view is the one that counts. The article also calls split brain rare. Plan for it wherever a missed heartbeat promotes something.

**Timing.** With interval T and k misses allowed, worst-case detection is about `(k + 1) × T` plus the timeout. T = 1 s, k = 3 gives around 4 s. Keep k·T well above the longest expected pause (GC, live migration, disk stall), or handle pauses explicitly.

Send heartbeats from the path that does the work. A dedicated heartbeat thread stays cheerful while the worker pool is deadlocked. But a heartbeat queued behind user traffic is lost under overload, turning load into "death". The usual answer is a separate high-priority channel whose content comes from checking worker progress.

## Phi accrual detector

Instead of alive/dead it outputs a suspicion level that adapts to the network. Keep a window of heartbeat gaps, fit a distribution, then

`φ(t) = -log10( P(next heartbeat arrives later than t since the last) )`

φ = 1 means a 10% chance the suspicion is wrong, φ = 8 about 1e-8, if the distribution fits. Consumers pick their own threshold: route away at 3, evict at 8. Cassandra's `phi_convict_threshold` defaults to 8 and is often raised on noisy cloud networks (check your version). Weakness: a sudden regime change, such as the first long GC pause, is outside the learnt window, so set a minimum standard deviation or acceptable pause.

## SWIM and gossip

All-to-all heartbeats cost n² messages: 1,000 nodes at 1/s is about a million a second. SWIM keeps per-node load constant:

1. Each period, ping one random member.
2. No answer: ask k others (often 3) to ping it for you. That separates "it is dead" from "my path to it is bad".
3. Still nothing: mark it *suspect* and gossip that. The node can refute with a higher incarnation number.
4. After a suspicion timeout: dead.

Expected time until some member probes a dead node is about `e/(e-1)` = 1.58 periods regardless of cluster size; the news spreads in O(log n) rounds. HashiCorp memberlist (Consul, Serf) implements it, with the Lifeguard additions that slow a node's accusations when it is itself overloaded. Gossip membership is eventually consistent: fine for routing, wrong for electing a unique leader.

### Gossip: choosing and sizing it

A shared registry such as ZooKeeper gives every node one consistent view, but all liveness traffic goes through it. Gossip gives up the single view so that no node carries more than a fixed load. The [gossip overview](https://systemdesign.one/gossip-protocol/) (2023, [reposted here](http://highscalability.com/blog/2023/7/16/gossip-protocol-explained.html)) sorts the variants usefully:

| Choice | Option | Behaviour | Use for |
|---|---|---|---|
| What is sent | Anti-entropy | compares whole state and patches differences; never stops | repairing replicas; send checksums or Merkle trees, not the data |
| | Rumour-mongering | only recent updates, dropped after some rounds | fast spread of changes; a small chance that some node misses one |
| | Aggregation | combines samples into a cluster-wide value | average load, node count |
| Direction | Push | holder tells random peers | early on, when few nodes know |
| | Pull | each node asks random peers | late, when most know and stragglers must find out |
| | Push-pull | both in one exchange | default |

Rumours for speed plus a slow anti-entropy pass for completeness is the normal pair.

**Sizing.** Rounds grow with the logarithm of cluster size: about 15 for 26,000 nodes (log₂ 26,000 = 14.7). Time is rounds × interval, so 200 ms gives 3 s. The interval, not the network, sets the delay. Cost stays small: a 128-node system is cited at under 2% CPU and under 60 KB/s. The hidden limit is **message size**. Once there is more news per round than fits in a message, updates queue and spread slows without any error, so keep large application state out of gossip.

**Making it correct:**
- Order updates by (generation, version). The generation rises on each restart; without it, a restarted node counting from 1 is ignored in favour of its own old state.
- Configure a few stable **seed nodes** that everyone contacts, or a cluster can form as two separate islands.
- Deletions need tombstones, otherwise a peer brings the entry back.
- During a partition each side keeps gossiping and nobody is told. Detect partitions some other way.
- A faulty or hostile member can spread false state. Authenticate and encrypt the channel.
- Watch the spread itself: time until the last node has an update, nodes still without it, messages per update.

Source corrections to that article: a 10 ms interval would finish 15 rounds in 150 ms, not 3 s. Agreement among gossiping peers raises confidence that a node is dead but never makes it certain. And gossip does not provide consensus or a safe leader: Consul, listed there for leader election, gossips membership and elects through Raft (recalled).

## Leases and fencing

A lease is permission that expires. The holder must renew; if it cannot, it must stop by itself before expiry. That gives exclusive roles without contacting the failed node.

Safety needs margin. The holder stops at: time it *sent* the request (its own monotonic clock) + duration − max drift − time needed to stop. The granter waits the full duration from its own receipt.

A lease alone is not enough: the holder may pause for 20 s after checking it, wake up, and write. Hence fencing tokens:

```
grant:  lock service returns token = 34 (increases with every grant)
write:  client sends token 34 with each write
check:  storage keeps the highest token seen and rejects anything lower
```

```sql
UPDATE shard_state
   SET data = :data, epoch = :epoch
 WHERE shard_id = :id AND epoch <= :epoch;   -- 0 rows: you were deposed, stop
```

If the resource cannot check tokens (an email API, an old NAS), exclusivity is best effort; make the operation idempotent instead. Theory and Raft terms: sd-consistency-transactions.

## Health checks

| Probe | Asks | On failure | Must not |
|---|---|---|---|
| Startup | finished booting? | wait, then restart | be replaced by a long liveness delay |
| Liveness | is the process beyond saving? | restart | check any dependency |
| Readiness | should I get traffic now? | leave the pool | fail for a dependency all replicas share |
| Deep/synthetic | does the user journey work? | page a human | drive automation |

**The deep health check trap.** Every replica's readiness checks the shared database; the database blips for 10 s; all replicas leave the pool; the site goes from "some features broken" to fully down. With liveness wired the same way it also restarts with cold caches. Rules: liveness is local only; readiness covers what is *unique* to this instance; balancers should fail open when most targets look unhealthy (Envoy calls this the panic threshold, 50% by default).

A real design to copy only in part: [GoSquared (undated)](https://engineering.gosquared.com/use-elb-automatic-failover) lets load balancer health checks tell the autoscaling group which machines to replace, even for queue workers, which run a tiny HTTP server just for this. That is neat: detection and replacement for free. But its endpoint also checks every essential dependency, so a blip in a shared database would mark *all* machines for replacement. Keep the mechanism and check only local state.

Source correction: [Azure's guidance](https://docs.microsoft.com/en-us/azure/architecture/guide/design-principles/self-healing) says a health endpoint should report the state of critical dependencies and that balancers act on it. Report them, but on a separate diagnostic endpoint that no automation uses for removal or restart.

```yaml
startupProbe:   { httpGet: {path: /livez,  port: 8080}, periodSeconds: 5, failureThreshold: 30 }  # up to 150 s
livenessProbe:  { httpGet: {path: /livez,  port: 8080}, periodSeconds: 10, timeoutSeconds: 2, failureThreshold: 6 }
readinessProbe: { httpGet: {path: /readyz, port: 8080}, periodSeconds: 5,  timeoutSeconds: 2, failureThreshold: 2 }
```

Kubernetes defaults are period 10 s, timeout 1 s, failure threshold 3. The 1 s timeout causes restarts under CPU throttling, removing capacity in the middle of a load spike.

Passive detection (watching real responses, as Envoy outlier detection does) catches what probes miss. Use both: passive reacts within a few requests, active tells when a host is well again.

## Defaults worth knowing

Long-standing values; check your version.

| System | Setting | Default |
|---|---|---|
| Kubernetes | node-monitor-grace-period | 50 s (docs read December 2026; 40 s in older releases) |
| Kubernetes | eviction of pods from an unreachable node | 300 s toleration on top |
| Redis Sentinel | down-after-milliseconds | 30,000 |
| etcd | heartbeat / election timeout | 100 ms / 1,000 ms |
| Kafka consumer | session.timeout.ms / heartbeat | 45 s (3.0+) / 3 s |
| Linux TCP keepalive | first probe | 7,200 s |
| Linux established TCP, unacked data | tcp_retries2 = 15 | about 924 s |

The Kubernetes rows matter: a pod on a dead node is replaced after roughly 50 + 300 = 350 s by default. Lower the tolerations where that is too long. The TCP rows mean the kernel will not find a dead peer in time; set application timeouts, and `TCP_USER_TIMEOUT` for long-lived connections.

For consensus, set election timeout to about 10 times the round trip between members and well below MTBF. etcd's defaults assume one region; stretched across 80 ms they cause election churn.

## Gray failure

The dangerous case: the node passes its checks while users suffer. Slow disk, 2% packet loss, one bad core, one full partition. Defined by *differential observability*: the monitor and the application see different things.

Symptoms: fleet averages fine but p99 bad; one shard or host dominates errors; a restart "fixes" it. Fixes:

- Compare each host with its peers (latency or error rate 2-3 deviations from the median) and eject, with a cap of 10-20% of the fleet. If more look bad, the problem is shared.
- Have clients report what they see and feed it to the balancer.
- Watch for the black hole: a host that fails *fast* looks least loaded and attracts traffic under least-connections. Count errors as high latency.
- Test hardware before it joins and before it returns. Dropbox's Pirlo ([2019](https://dropbox.tech/infrastructure/automating-datacenter-operations-at-dropbox)) runs inventory, firmware, stress and benchmark checks against a baseline, because marginal parts fail only under stress. First-pass success rose from 84.4% to 96.5% in 2018, and the fleet grew 15% with the same repair staff. In a cloud, the cheap version is a short benchmark at boot and replacing the slow instance.
- Give operators a one-click "drain this zone", because partial zone failures often need a human decision. It requires the spare capacity in [redundancy-and-failover.md](redundancy-and-failover.md).

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Leader changes every few minutes | timeout below GC or disk fsync pauses | raise timeout, faster disk, fix pauses |
| Half the cluster evicted at once | the monitor's own network failed | several observers; stop evicting when over X% look dead |
| Node flaps in and out | same threshold in both directions | hysteresis: 2 fails out, 5 passes in; growing ejection time |
| Mass re-replication after a rack reboot | dead timer too short | delay rebuild 10-30 min; throttle it |
| Two primaries | no fencing | epochs checked at storage |

Mass eviction deserves its own rule: any automation that removes capacity needs a ceiling and a stop.

## What to monitor

Detection time in real incidents; false suspicion rate; leadership changes per hour; heartbeat gap distribution against the timeout; hosts ejected now; disagreement between active probes and client-seen errors; longest stop-the-world pause.
