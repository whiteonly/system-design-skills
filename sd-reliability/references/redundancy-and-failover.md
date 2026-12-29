# Redundancy, single points of failure and failover

## Finding single points of failure

Draw one request end to end, then ask of every box, arrow and human: what happens if this is gone, slow, or wrong? Compute is the easy part. Start from one user operation, such as checkout, and repeat the walk for the tools you need to *deploy and recover* ([walkthrough, 2026](https://algomaster.io/learn/system-design/single-point-of-failure-spof)); in Facebook's October 2021 outage those depended on the same broken network. The usual hidden ones:

| Layer | Hidden single point | Fix |
|---|---|---|
| Naming | one DNS provider, one registrar account, expired domain | two providers with synced zones; registrar lock and renewal alerts |
| Certificates | one expiry date shared by all nodes | automated renewal, alerts at 30 and 7 days, staggered expiry |
| Entry | one load balancer, NAT gateway or anycast prefix | pair or managed multi-zone; NAT per zone |
| Config and flags | one push reaches everywhere in seconds | staged rollout, last known good on disk |
| Identity | token issuer or KMS needed on every request | verify locally with cached keys |
| Data | primary database, lock service, sequence generator | replicas with tested promotion; id ranges allocated ahead |
| Deploy | registry, CI or secrets store needed to *recover* | mirrored images, tested break-glass path |
| Shared fate | "independent" replicas on one host, rack, zone or version | anti-affinity, spread constraints, staggered versions |
| Quota | one cloud account limit shared by all services | separate accounts, quota alerts |
| People | one person knows the procedure | runbook executed by someone else |
| Observability | monitoring runs on what it monitors | external probe, separate account |

Duplicates do not cure every class. Shared-address clustering survives hardware and process failure but not a corrupted database, because the nodes share the data; replicas with their own storage may survive it (a distinction from an old [Sun directory server guide](https://docs.oracle.com/cd/E19693-01/819-0992/fjdch/index.html)). A bad write that replicates needs a backup.

Also look for **circular dependencies** that show only on cold start: DNS that needs auth, auth that needs the database, the database that is found by DNS. Test starting everything from nothing.

**DNS failover has a floor.** Resolvers and clients cache past the TTL, so removing a dead address is never immediate, however good the health check.
- The classic argument is [Tenereillo, 2004](http://www.tenereillo.com/GSLBPageOfShame.htm): browsers of the time held addresses for 15 to 30 minutes, so users already on a site stayed stuck. The remedy is to return several addresses and let the client try the next. The catch: resolvers reorder the list, so it cannot also express "prefer site A". A compromise is several addresses inside one region.
- A low TTL costs lookups. [Shopify (2020)](https://shopify.engineering/introduction-dns-traffic-management) works it out: at 1 s per resolution, a 15 s TTL means 5,760 s of waiting a day against 1,440 s at 60 s. Negative answers are cached too, so a name queried before it exists stays missing for a while. Shopify uses DNS steering for failover, splitting traffic between vendors, gradual rollout and geography.
- Source correction: the 2004 piece dismisses BGP-based failover as slow and unreliable. Anycast is now routine for DNS, CDNs and large sites, and browser DNS caches are much shorter.

Mechanics live in sd-traffic-management.

Sharding is not redundancy. Ten shards with one copy each fail ten times as often as one machine, though each failure hits a tenth of the data. Shards need replicas.

Not every single point must go. Ranking by `probability × blast radius × time to recover` and accepting some in writing is legitimate. A control-plane component that can be down for an hour unnoticed may be fine alone.

## Redundancy models

| Model | Standing cost | Failover time | Good for | Trap |
|---|---|---|---|---|
| Cold standby | low | minutes to hours | internal tools | image or config drifted; never booted |
| Warm standby | medium | tens of seconds to minutes | databases | lag at the moment of failure = lost writes |
| Hot standby | 2x | seconds | critical stateful | untested promotion path |
| N+1 / N+2 | `1/N`, `2/N` | near zero | stateless fleets | survivors overloaded |
| Active-active | spare on all sides | near zero | stateless, partitioned data | write conflicts; both sides over 50% busy |
| Quorum (Raft, Paxos) | 3 or 5 copies | one election | metadata, strong consistency | majority latency; no writes without a majority |

N+2 matters: one node is in maintenance when another dies. Load balancing is what makes redundant copies useful, and monitoring is what tells you that you have silently dropped to N.

**Decide what you want to survive**, per service, before choosing a model. Each step contains the ones above it ([survival goals, Cockroach Labs](https://www.cockroachlabs.com/blog/what-is-fault-tolerance/)):

| Survive loss of | Needs | Still kills you |
|---|---|---|
| A node | Copies on different hosts | Zone power, network |
| A zone | Copies in 3 zones, spare capacity | Regional control plane, bad deploy |
| A region | Second region with data, tested traffic switch | Account closure, global config push, provider-wide identity |
| A provider | Second provider or own site, only portable services | Your own bugs, copied to both |

The last column is ours. Most services need the second row. For the fourth, weigh the loss of managed services and the doubled skills against a rare event; an independent *backup* elsewhere gives much of the benefit.

Two cautions about that source. It is a database vendor's page, and its story of a customer saving millions by migrating names no company and shows no calculation. Its other point is sound: tolerating faults does not make you available if upgrades and schema changes still need downtime.

**Capacity per zone.** To lose one zone of n and stay up without scaling, run at most `(n-1)/n` busy:

| Zones | Max utilisation | Provisioned vs. need |
|---|---|---|
| 2 | 50% | 200% |
| 3 | 66.7% | 150% |
| 4 | 75% | 133% |

Three zones is cheaper than two and allows a majority quorum. Leave margin under those caps, because latency climbs before saturation.

### Static stability

Keep working with what you already have when the control plane is down. Autoscaling *in response* to a zone loss needs the cloud API, spare capacity others are also grabbing, image pulls and warm-up, all at the worst time. Pre-provision instead. The data path should read cached config, not call the control plane. The cost is real (that 150%), so apply it to tier-1 services and let tier-2 scale up late.

## Active-passive and active-active

**Active-passive.** One serves; the standby receives replicated state and health signals. On failure the standby takes over a virtual IP, DNS name or registry entry. The [vendor glossary (Druva)](https://www.druva.com/glossary/what-is-a-failover-definition-and-related-faqs) covers the vocabulary.

**Active-active.** All serve, balanced by a load balancer or DNS. For stateless services this is the default. For writable data it needs one of: partitioned ownership (each key has one writer), a consensus group, or conflict resolution (last write wins loses data; CRDTs fit few data types). "Two primaries, either can write anything" is the version to avoid.

Active-active has a quiet advantage: both paths are exercised constantly, so failover is a routing change to something known to work. A passive side that never takes traffic is a hypothesis. If you must have one, send it a slice of reads or swap roles on a schedule.

Source correction: that glossary says high-availability clusters recover without data loss, and that a passive node saves cost since it is mostly idle. Neither follows. With asynchronous replication the unreplicated writes are lost, whatever the cluster is called. And an idle node is still paid for: two active nodes capped at 50% and one active plus one standby buy the same usable capacity. Active-active outage is not zero either: requests in flight on the dead node fail until it is ejected.

Source correction: a source says a backup must be promoted by hand. That is one policy. Automatic promotion is normal, provided a quorum decides and the old primary is fenced. Manual makes sense across regions, where false alarms are costly.

## The failover sequence

```
detect -> confirm -> fence old -> choose new -> catch up -> promote -> redirect -> verify
```

1. **Detect** with several observers; details in [failure-detection.md](failure-detection.md).
2. **Confirm** by majority, so one partitioned observer cannot act.
3. **Fence** the old primary *before* promoting: power off, revoke storage access, cut routes, or have storage reject its epoch. Skipping this causes split brain.
4. **Choose** the replica with the most data, excluding deliberately delayed ones and those in a failing zone.
5. **Catch up**: apply the received log. Decide in advance how much loss you accept when it is behind.
6. **Promote** and raise the epoch.
7. **Redirect** clients. Existing connections do not move by themselves; close them. DNS caching in the JVM or pool is a common cause of "failover finished but the app is still broken".
8. **Verify** with a write and read through the client path, then rebuild redundancy: you are now at N.

### Budget, worked

| Step | Naive | Tuned |
|---|---|---|
| Detect | 30 s | 5 s |
| Confirm and elect | 5 s | 2 s |
| Replay and promote | 10 s | 3 s |
| Clients find it | 60 s DNS TTL | 2 s via proxy |
| **Total** | **105 s** | **12 s** |

For reference, [GitHub's 2018 MySQL design](https://github.blog/2018-06-20-mysql-high-availability-at-github/) reports 10-13 s of outage in most cases, up to about 25 s at worst. How the parts map to the steps:
- *Decide*: orchestrator nodes with Raft across data centres, none of which holds a majority alone. The previous design (virtual IP plus DNS) needed the dead primary's cooperation.
- *Publish*: each data centre's own Consul store, not one global store. Proxies keep the last known primary if Consul is down.
- *Redirect*: HAProxy behind anycast, with a hard stop that kills old connections. Clients need no change.
- *Loss*: semi-synchronous replication to local replicas, with a 500 ms timeout before falling back.
- *Order*: the new primary is promoted and announced first; the rest of the replication tree is repaired afterwards.

It also states what stays unsolved: an isolated primary can accept writes until it is fenced, and the proxy hides client identity from the database.

### Split brain

Two nodes both believe they are primary and accept writes, and merging is manual. Causes: two-node clusters without a tiebreaker, a long GC pause, a partition, fencing that failed silently.

- Majority or nothing: 3 voters, or 2 plus a witness in a third location. A witness in the same zone as one node hands that zone the vote. eBay's MongoDB minimum for surviving any one data centre is 3 + 2 + 2 members over three sites ([2017](https://www.ebayinc.com/stories/blogs/tech/practical-nosql-resilience-design-pattern-for-the-enterprise/)): 7 votes, so any single loss leaves at least 4.
- Acknowledge only from a majority. In the same article's example, 5 documents are written and 3 replicated before the crash; the other 2 are rolled back when the old primary rejoins.
- Epoch or fencing token on every write, checked by the *resource*.
- The primary steps down itself when it loses its lease, before others may act.
- Semi-synchronous replication that times out falls back to asynchronous, so "no loss" quietly becomes "some loss". Alert on the fallback.

### Accepting writes for an absent node

Leaderless stores avoid failover for short outages: another node takes the write with a note for its owner and delivers it on return ([hinted handoff, 2023](https://systemdesign.one/hinted-handoff/)). It buys write availability during restarts and brief partitions, and pays with stale reads and extra load on the survivors. It covers hours, not lost nodes, which need repair or replacement. Sizing, replay storms and quorum effects are in sd-consistency-transactions, `quorums.md`.

### Failback

Do not fail back automatically: flapping between sides is worse than either. Rebuild the old node as a fresh replica (it may hold writes nobody else has, so keep them for reconciliation), then switch in a planned window, or simply do not.

### Failover makes things worse when

- The new node's caches are cold and it falls over too. Warm it, or ramp traffic.
- The cause follows the workload: a poison query kills each replica in turn. Cap automatic failovers (say one per hour per cluster), then stop and page.
- Overload was read as death, and the survivor now has more load.
- Lag was large and nobody defined acceptable loss.

## Shrinking the blast radius

**Cells.** Run k complete, independent copies of the stack and pin each customer to one. A bad deploy, poison tenant or overload stops at 1/k of users. This needs a very thin, very stable router, a way to move tenants, and discipline never to call across cells. Deploy cell by cell. Keeping each unit a small standard size also makes routine maintenance safe, which is why eBay (2017, above) shards in the application over many database clusters instead of growing one. Placement, router design, cell size against cost, release waves and moving a tenant are worked out in `sd-architecture-microservices`, `cells.md`.

**Splitting by function** is the cousin that needs no customer directory. LinkedIn's main API, one codebase with 400+ engineers, 3 deploys a day and about 300 downstream services, let one bad endpoint hurt all. They deployed the *same* artifact as separate clusters per product area and routed by endpoint ([2017](https://engineering.linkedin.com/blog/2017/11/improving-resiliency-and-stability-of-a-large-scale-api)). One cluster later went down and the site stayed up. Two cautions: a failed area fails for *everybody*, unlike a cell; and real per-host capacity was 30% to 300% of the estimate, so measure it by removing hosts under real traffic. They sized each cluster for its peak during a data centre failover plus 20%.

**Shuffle sharding.** Give each tenant a random subset of workers. With 8 workers and 2 each there are `C(8,2)` = 28 pairs, so another tenant shares both of a poisoner's workers with probability 1/28 (3.6%), against 1/4 with four fixed pairs. With 100 workers and 5 each there are 75,287,520 combinations. It requires clients to retry on their other worker.

**Fail open or closed?** Decide per dependency before the incident. Rate limiter, recommendations, feature flags: open. Authorisation, payment, fraud limits: closed, or a small capped allowance.

**Let it crash.** Erlang's approach: an unexpected state is safer to discard than to repair in place. Keep processes small, restart from a known good state under a supervisor, and escalate when restarts exceed a rate (say 5 in 60 s). It requires durable state to live elsewhere and startup to be fast. Unlimited restarts produce crash loops that load dependencies.

**Steady state.** Anything that accumulates eventually fails the node: logs, temp files, sessions, dead tuples. Rotate and cap it, and keep application logs on a separate volume so a full log disk cannot stop the database.

Source correction: [Microsoft's rule for SQL Server](https://docs.microsoft.com/en-us/sql/relational-databases/policy-based-management/place-data-and-log-files-on-separate-drives) is often listed for this, but it concerns something else: *transaction* log and data files on one device compete for I/O. Moving them needs the database offline, so decide at creation.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| All replicas down together | same version, zone or config | stagger, spread |
| Failover done, errors continue | clients hold old connections or DNS | proxy, close connections, short cache |
| Survivors saturate | over the `(n-1)/n` cap | capacity, shedding |
| Diverged data | no fencing | epochs at storage |
| Standby will not start | drift | same pipeline, regular role swaps |

## Real cases to open

- **A small company, honestly measured**: [FreeAgent (2017)](http://engineering.freeagent.com/2017/02/06/ha-infrastructure-without-breaking-the-bank/) went from 99.933% (2011) to 99.996% (2013) with two co-located sites, for about £80,000 of servers plus £1,500 a month. 2016 fell to 99.984%, mostly from the attack on its single DNS provider. An audit had shown recovery would take days, a level below its aim, and the first real production failover drill came only in 2015.
- **Database across three Kubernetes clusters**: [Airbnb (undated)](https://airbnb.tech/infrastructure/achieving-high-availability-with-distributed-database-on-kubernetes-at-airbnb/) runs one logical database with one cluster per zone, so a bad cluster-level change reaches a third of it. An admission hook refuses pod evictions so that an operator can do node replacements one at a time. A config error once killed every VM of one type in a staging cluster, and two thirds of the query nodes carried on. Largest database: 3M queries/s, 150 storage nodes, 300+ TB, 99.95%.
- **Planned against crash failover**: [Vinted (2015)](http://engineering.vinted.com/2015/09/03/failover-with-redis-sentinel/) measured Redis Sentinel at 0.8 s for a manual failover and 5.8 s after a crash with its own tuned timer; the default detection alone is 30 s. Sentinel rewrites its config file, so configuration management must not overwrite it.
- **Remove the dependency**: [American Express (2017)](http://americanexpress.io/eliminate-the-database-for-higher-availability/) moved a currency-rate API from a replicated database to rates held in each instance's memory. A dependency you remove cannot fail. It fits small, read-mostly data produced elsewhere; instances may briefly disagree, and a restart needs the source to be up.
- Not opened here: [Netflix active-active multi-region](https://netflixtechblog.com/active-active-for-multi-regional-resiliency-c47719f6685b), [Eventbrite MySQL HA](https://www.eventbrite.com/engineering/mysql-high-availability-at-eventbrite/).

## What to monitor

Healthy replicas against required per shard; replication lag in seconds and bytes; time since the last successful failover drill; peak utilisation against the `(n-1)/n` cap; failover count and duration by phase; version and config skew between copies; days to certificate and domain expiry; writers per shard (must be 1).
