# Scaling up and out: one box to several regions

Designs: a service that grows from one user to tens of millions on AWS, and a system that serves from several datacentres. Service names are AWS examples; each has an equivalent elsewhere.

## Design a system that scales to millions of users on AWS

The interviewer wants an *evolution driven by measurements*. At each step: load test, profile, find the limiting resource, fix that one, repeat. State the signal that triggers the step and what the step costs.

**Scope.** A web application with relational data: users read and write their content. Target: 10M users, high availability.

**Estimates.** 1 billion writes a month at 1 KB: 386/s, 1 TB a month, 36 TB in 3 years. 100 billion reads a month: 38,600/s. Peak at 3x: 1,200 writes/s and 116,000 reads/s. Read-heavy, so most steps are about reads.

**Data model and API.** Generic: `users`, `items(user_id, item_id, body, updated_at)`; `GET /items/{id}`, `GET /users/{id}/items?cursor=`, `PUT /items/{id}`.

**High-level design by stage.**

| Stage | Signal that forces it | Change | New cost or risk |
|---|---|---|---|
| 0. One instance, app plus database, Elastic IP, DNS | Launch | Backups and infrastructure as code from day one | Everything fails together |
| 1. Split the tiers | CPU and memory contention, disk filling with files | Managed database (RDS/Aurora) in a private subnet; files to S3 | Network hop; more to secure |
| 2. Redundancy | One instance saturates or its loss is an outage | Load balancer, 2+ stateless instances over 2-3 zones, database standby in another zone, CDN for static files | Sessions must leave the instance |
| 3. Read scaling | Database CPU high, dominated by reads | Fix queries and indexes, then cache (ElastiCache), then read replicas | Stale reads, invalidation |
| 4. Elasticity | Daily peaks, idle nights | Autoscaling groups or containers, deployment pipeline, central logs, metrics, traces | Slow scale-up; scaling into a database limit |
| 5. Decouple | Slow requests doing work the user need not wait for | Queue (SQS) and workers; events | Eventual results, duplicates, dead letters |
| 6. Write or size scaling | Primary near its write or storage limit | Bigger node, archive old data, split by function, then shard; DynamoDB for key-access tables | Cross-shard queries, resharding |
| 7. Regions | Users far away, or a region loss is unacceptable | See the next design | Conflicts, cost, operations |

How far do the early stages reach? Plenty of Fish served 1.2 billion page views a month from five servers in about 2008 (`estimation.md`). Expect to stay at stages 2-3 for longer than the diagrams suggest.

A diagram at stage 5:

```
DNS -> CDN -> load balancer -> web/API instances (3 zones, autoscaled)
                                  |-> cache cluster -> database primary -> replicas; standby in another zone
                                  |-> S3 for objects
                                  \-> queue -> workers -> database, S3, notifications;   change stream -> warehouse
```

**Deep dives.**

- *Order for a slow database*: missing index or N+1 queries, connection pooling, cache, replicas, vertical growth, functional split, shards. Each earlier step is 10 times cheaper than the next.
- *Cache arithmetic.* 116,000 reads/s at a 95% hit rate leaves 5,800/s for the database. If the cache dies, load is 20 times higher: replicate the cache, coalesce, and shed load.
- *Replica lag.* A user saves and then reads the old value. Route reads to the primary for some seconds after a write by that user, or carry the log position and wait for it.
- *Autoscaling.* Scale on a leading signal (requests per target, queue age) rather than CPU alone. New capacity takes minutes; keep headroom and use schedules for known peaks. Scaling in must drain connections. Cap the maximum so that 200 instances x 50 connections do not exhaust the database; use a pooler.
- *Two ways to use a queue* ([Larson, 2011](http://lethain.com/introduction-to-architecting-systems-for-scale/), from work at Yahoo and Digg). Either do nothing in the request except schedule the job, tell the user so, and let the page poll (creating a virtual machine); or do just enough that the user sees their own result, and finish the rest later (a post appears in your timeline at once, in your followers' timelines soon after). Choose per feature. Workers in a pool of their own also let you add capacity only where the bottleneck is.
- *Scheduled jobs.* Let the scheduler only publish a message and let workers do the job. The scheduler is then tiny, although still a single point of failure: use a managed one or a lease, and make jobs idempotent, since a tick can fire twice or not at all.
- *When to add a platform layer* (an internal service between web tier and database). Three reasons, also Larson's: the tiers need different hardware or scale at different rates; several products or clients repeat the same cache and database code; several teams need a stable interface. With one team and one client it is only an extra hop.
- *Internal load balancing.* Every tier needs it, not only the edge. A small proxy on each host (HAProxy then, a sidecar now), with one local port per service, gives health checks and balancing without a smart client in every language.
- *Zones.* With 3 zones, run each at no more than two thirds of its limit.
- *Private subnets and access.* Only the load balancer is public. Security groups refer to each other instead of address lists. Use Session Manager rather than open SSH, roles rather than stored keys. Filter outbound traffic too; a server usually needs *some* (package mirrors, APIs), so allow by list.

> Source corrections: the source calls 386 writes/s hard for one primary; it is not on current hardware. At 36 TB with 116k peak reads/s, size, restore time and read load push toward partitions long before write rate does. It also suggests tuning MySQL's own cache first: that should mean the InnoDB buffer pool, since the query cache was removed in MySQL 8.0.

**Bottlenecks and failures.** Kill a zone: the balancer stops sending there, the standby is promoted (typically 1-2 minutes; Aurora is often faster; check docs), clients retry with backoff. Practise it. Watch: p99 by endpoint, database CPU and connections, replica lag, cache hit rate, queue age, cost per 1,000 requests.

**Follow-ups.** "Do it cheaper" (reserved and spot capacity, storage tiers, cross-zone traffic), "make it serverless" (good for spiky or small loads; watch cold starts and connection storms), "leave AWS" (what is portable: containers, PostgreSQL, S3-type API). Depth in `sd-cloud-devops`, `sd-data-scaling`, `sd-caching`.

## Design a system that serves data from several datacentres

**Scope.** Users on three continents; low latency for reads, survival of a whole region. Ask two numbers first: how much data may be lost (RPO) and how long may recovery take (RTO)? Then: which data *cannot* tolerate conflicting writes?

**Estimates.** Round trips: about 70 ms US east-west, 80 ms US east-Europe, 150-200 ms US-Asia. A synchronous majority commit over US east, US west and Europe waits for the nearest other region, so about 70 ms per write. Asynchronous replication with 1 s lag at 5,000 writes/s risks 5,000 writes in a sudden region loss. Running 3 regions so that any 2 carry the peak costs 1.5x the capacity of one.

| Pattern | Write latency | RPO | Conflicts | Fits |
|---|---|---|---|---|
| Backup and restore | Local | Hours | None | Internal tools |
| Active-passive, async | Local to the primary | Seconds | None | Most products |
| Active-active reads, one write region | Remote for some users | Seconds | None | Read-heavy sites |
| Home region per user | Local for most | Seconds | None if each key has one home | Social, mail, SaaS |
| Multi-leader | Local | Seconds | Yes, must merge | Carts, counters, documents with CRDTs |
| Consensus over regions (Spanner type) | 1 cross-region round trip | 0 | None | Money, inventory, configuration |

**Case: App Engine datastore, 2009.** Ryan Barrett of Google compared five ways to run one structured store in several datacentres ([talk notes](http://highscalability.com/blog/2009/8/24/how-google-serves-data-from-multiple-datacenters.html), [slides](http://snarfed.org/transactions_across_datacenters_io.html)):

| | Backups | Primary-replica | Multi-master | 2PC | Paxos |
|---|---|---|---|---|---|
| Consistency | Weak | Eventual | Eventual | Strong | Strong |
| Transactions | None | Full | Local only | Full | Full |
| Write latency | Low | Low | Low | High | High |
| Throughput | High | High | High | Low | Medium |
| Data lost with a site | A lot | Some | Some | None | None |
| During failover | Down | Read-only | Read and write | Read and write | Read and write |

They chose asynchronous primary-replica. The reasoning is the useful part. Goals: strong consistency for programmers, survival of a site, and writes not far behind a relational database. Multi-master broke the first goal. Paxos would have added about 150 ms to a write, against about 5 ms in a relational database, and 2PC writes were put near 200 ms with one coordinator as the bottleneck. Their own writes already took 30-40 ms, so little room was left. Paxos ran elsewhere, in lock servers and to coordinate *which* site owned an application's data: consensus for the small decision, cheap replication for the bulk. Transactions stayed inside an *entity group*, whose log was the unit of replication; one customer, BuddyPoke, had 40 million users with a group each.

When it does not transfer: the accepted cost was a window of lost writes when a site dies. If that is unacceptable, pay the round trip. From memory, Google itself moved App Engine to a Paxos-replicated datastore within about two years, so read this as a decision under 2009 constraints, not as a verdict on Paxos.

> Source corrections: both texts list Amazon S3 as eventually consistent; it has given strong reads after writes since December 2020. "Eventual" for primary-replica describes the *replicas*; reads at the primary are strong.

**Recommendation.** Do not choose one for everything. Classify the data: sessions and feeds by home region; catalogue by one writer and many readers; balances by consensus or a single home region with careful failover.

**Data model.** `directory(user_id -> home_region, epoch)`, replicated everywhere and cached; every business row carries `home_region`. IDs include region bits (`links-and-ids.md`). **API.** Same everywhere; the edge or the first server forwards writes to the home region. Responses can carry a version token for read-your-writes.

**High-level design.**

```
user -> anycast or latency DNS -> nearest region -> gateway
          reads: local replica            writes: local if home, else forward over the backbone
region A <== change streams ==> region B <==> region C
global: directory, configuration (consensus group in 3+ regions)
```

**Deep dives.**

- *Failover.* Detect from outside and from several places; decide by majority or by a human; *fence* the old region (raise the epoch, so late writes from it are rejected); promote; move traffic. DNS TTLs are not always obeyed, so anycast or an edge proxy moves users faster.
- *Failing back* is a second migration: resynchronise, compare, then move in small steps.
- *Unreplicated tail.* The writes that never left the dead region reappear when it returns. Keep them for reconciliation instead of replaying them blindly.
- *Caches.* Invalidate each region from its *own* replicated change stream; a direct invalidation can overtake the data and re-cache the old value.
- *Queues and jobs.* Decide which region runs a cron job (lease) and what happens to messages in flight.
- *Data residency.* Some countries require data at home, which turns the home-region model from an optimisation into a rule.

**Bottlenecks and failures.** Capacity (can the others really take the load, cold caches included?), a partition between healthy regions (majority side continues), a bad global configuration push (stage by region; nothing should be able to change all regions at once). Test with regular evacuations of a region under real traffic. Watch: replication lag in seconds and bytes, forward rate, share of traffic by region.

**Follow-ups.** Cost of cross-region traffic, moving a user's home, one region for analytics. Two nearby sites can commit synchronously: the 2009 notes give NASDAQ as an example, two datacentres close together with two-phase commit on every transaction. Reading: [Spanner](http://research.google.com/archive/spanner-osdi2012.pdf); depth in `sd-reliability`, `sd-consistency-transactions`.
