# From one server to millions of users

Move to the next stage because a **measured trigger** fired, not because of a user count. The user counts below only give a feel; a chat app and a tax form with equal users differ 1,000x in load. For a first explanation to somebody new, this [step-by-step lesson (2026)](https://algomaster.io/learn/system-design/scalability) walks one social app through the same order; it gives no triggers or numbers, which are below.

## The strategy set

Eight moves cover most scaling work. Each one shifts the bottleneck somewhere specific:

| Move | Relieves | Moves the pressure to |
|---|---|---|
| Stateless services | Blocks to adding instances | Shared session or state store |
| Horizontal scaling | App CPU and memory | Database connections and queries |
| Load balancing | Uneven load, dead nodes | The balancer (needs its own redundancy) |
| Autoscaling | Cost of idle capacity | Lag, thrash, downstream limits |
| Caching | Repeated reads | Invalidation, stampedes, cold start |
| Replication | Read load, availability | Replica lag, failover correctness |
| Sharding | Write load, data size | Cross-shard queries, rebalancing, hot keys |
| Async processing | User-visible latency, bursts | Queue lag, duplicates, eventual results |

## Stages

### Stage 0: one machine
App, database and files on one box, or a managed platform. Do now, since it is cheap now and dear later: automated backups **with a tested restore**, schema migrations in version control, metrics, IDs that do not leak counts, files in object storage.
Trigger to leave: app and database compete for CPU or memory, or deploys cause unacceptable downtime.

### Stage 1: split app and database
Managed database with a standby. Now they are sized separately and the app is disposable. New failure: network between them, so add timeouts and pooling.
Trigger: one app server passes ~60% CPU at peak, or you need zero-downtime deploys.

### Stage 2: several app servers behind a load balancer
Two or more in different zones. Requires statelessness ([state-and-elasticity.md](state-and-elasticity.md)). Put static assets on a CDN here; it is a day of work and removes most bytes.

**Split anonymous from signed-in traffic** at the same time. Visitors without a login can share one cached page, and they are often most of the load: about 80% of Reddit's traffic at first and nearer 50% later ([2013](http://highscalability.com/blog/2013/8/26/reddit-lessons-learned-from-mistakes-made-scaling-to-1-billi.html)), 90% of Stack Exchange's visitors ([Atwood](https://blog.codinghorror.com/performance-is-a-feature/)). Reddit served them only from the CDN, which also kept the site readable for them when the origin was down. Never let a personalised response into that cache.

Trigger: database CPU or IOPS over ~60% at peak, or read latency rising.

### Stage 3: relieve database reads
In order:
1. Fix the top queries by *total* time (`pg_stat_statements`: calls × mean). Often this alone buys a year.
2. Scale the database up.
3. Cache hot, tolerant reads. Prefer caching the assembled *object* (product page data, profile) under its ID over caching query results under a hash of the SQL: when one row changes you know which key to delete, and workers can rebuild it ahead of demand ([Scalability for Dummies, part 3](https://web.archive.org/web/20230126233752/https://www.lecloud.net/post/9246290032/scalability-for-dummies-part-3-cache)).
4. Add read replicas for reads that accept lag. Route a user's reads to the primary for a few seconds after their write, or wait for the replica to reach the write's log position.

Moving reads away leaves the primary more room for writes, but each replica still replays **every** write.

**Source corrections** to a [pattern overview (2026)](https://newsletter.systemdesign.one/p/system-design-patterns) that recommends the same order (tune, cache, replicas, then shards):
- It says every uncached read touches the disk and locks tables. In databases with row versions (Postgres, MySQL InnoDB) plain reads do not block writes, and hot pages come from memory. A cache saves CPU, connections and repeated computation.
- "Memory is 100x faster than disk" is not what the user gets. Memory against NVMe is nearer 1,000x per access, yet a cache call of 0.2-1 ms replaces an indexed read of 0.3-2 ms. The large wins come from caching *expensive* results.
- Moving data between shards does not have to mean downtime: copy, follow the changes, verify, switch.

Trigger: primary busy with *writes* or storage growth after the above.

### Stage 4: take work out of the request
Two different moves share the name "async" ([part 4 of the same series](https://web.archive.org/web/20220926171507/https://www.lecloud.net/post/9699762917/scalability-for-dummies-part-4-asynchronism)):
- **Before the request**: compute what many users will ask for and serve it as a static file or cached object. The user waits for nothing. Costs freshness and wasted work on items nobody opens.
- **After the request**: accept a job, reply at once, let a worker finish, and tell the user by polling, push or email. Use it when the work is specific to one user and cannot be predicted.

For the second: queue email, thumbnails, search indexing, webhooks, exports. Workers scale on lag. Requires idempotent consumers, a dead-letter path, and the transactional outbox when a database write and a message must both happen.
Trigger: writes still saturate the primary, or tables too large for maintenance (vacuum, schema change, restore time).

### Stage 5: split the data
1. **Functional split**: move a self-contained domain (inventory, users, events) to its own database. Joins across become API calls or replicated read models.
2. **Table partitioning** by time or tenant inside one database: cheap deletion, smaller indexes.
3. **Sharding** by the key most queries carry (tenant, user). Allocate many logical shards (for example 1,024) on few nodes so you later move shards, not rows.

Or adopt a distributed SQL or wide-column store, if its query limits fit. Moving stores is a project of its own: dual write or change capture, backfill, verify, shift reads, shift writes, retire.

### Stage 6: split the organisation's code
Services pay off when teams block each other, or parts need different scaling, isolation or runtimes. A modular monolith with enforced boundaries usually comes first. Cost arrives immediately: network calls, distributed traces, versioned contracts, on-call per service. See `sd-architecture-microservices`.

### Stage 7: many regions, cells
Order: CDN, then read replicas abroad, then active-passive, then active-active by home region. Cross-region synchronous commit costs at least one round trip, 60-150 ms. Cells (complete copies each serving a slice of users) cap blast radius and make capacity repeatable: test one cell to its limit, then add cells.

## Rough feel for each stage

| Peak rps (typical CRUD product) | Usually enough |
|---|---|
| under 100 | Stage 0-1 |
| 100-1,000 | Stage 2, tuned queries |
| 1,000-10,000 | Stage 3-4: cache, replicas, queues |
| 10,000-100,000 | Stage 4-5: functional split, some sharding |
| above 100,000 | Stages 5-7, dedicated platform teams |

These are the author's rules of thumb, not measurements. Validate with [estimation.md](estimation.md).

**Source corrections.** One source describes moving reads to replicas as greatly raising write throughput. Replicas only free capacity on the primary; they add no write capacity. The same source calls adding CPU and RAM to a database "vertical partitioning". That is vertical *scaling*. Vertical partitioning divides columns or tables by function.

Two older sources give stronger advice than the evidence supports. [Scalability for Dummies, part 2](https://web.archive.org/web/20220602114024/https://www.lecloud.net/post/7994751381/scalability-for-dummies-part-2-database) recommends giving up joins from the first day, since migrating later is painful. For most products that pays the full cost early (duplicated data, joins written by hand) for a limit never reached. Keep the normalised schema, and denormalise the few read paths that prove hot. [Bonér's slides](http://www.slideshare.net/jboner/scalability-availability-stability-patterns/) call scaling relational writes impossible. It is hard, not impossible: Dropbox reported 10 million requests/s over thousands of MySQL nodes, with transactions, in [2018](https://dropbox.tech/infrastructure/cross-shard-transactions-at-10-million-requests-per-second).

## Common problems and first answers

| Problem | First answer | Then | Watch for |
|---|---|---|---|
| Read-heavy load | Index and query fixes, cache | Replicas, precomputed views, CDN | Stampede on expiry, stale reads |
| Write-heavy load | Batch, drop needless indexes | Queue to flatten bursts, LSM store, shard | A queue only delays work: sustained input above drain rate still fails |
| Single point of failure | Redundant pair in separate zones | Automatic failover with regular drills | Shared causes: config, DNS, certificates, one deploy |
| Availability target | Health-checked balancing, replicas | Multi-region, cells | Failover never tested |
| Distant users | CDN, edge TLS | Regional reads, regional homes | Cache keys that leak user data |
| Large files | Object storage, multipart direct upload, range reads | Lifecycle tiers | Proxying bytes through app servers |
| Blind operations | Metrics, central logs, traces | SLO burn alerts | Log cost outgrowing the service |
| Slow queries | Read the plan, add the right index | Rewrite, denormalise, partition, only then shard | Sharding a missing index problem |

Object storage, not block storage, is the usual home for large files. Block volumes are for databases and file systems that need low-latency random writes.

## Doing a stage change safely

1. State the trigger metric, target and rollback in writing.
2. Build beside the old path; mirror traffic and compare.
3. Shift by percentage behind a flag, by tenant if possible.
4. Hold at 50% through one full peak.
5. Remove the old path. Half-finished migrations are a large part of long-term complexity.

Start before the limit: `lead time = design + build + backfill + soak`. If a disk grows 5% a month from 60%, it reaches 80% in ln(80/60)/ln(1.05) ≈ 6 months. A sharding project often takes longer than that.

## Growth-related failure modes

| Symptom | Cause | Response |
|---|---|---|
| Cache restart takes the site down | Database can no longer carry uncached load | Warm gradually, coalesce requests, limit misses |
| Users "lose" what they just saved | Replica lag | Read-your-writes routing |
| Nightly job now overlaps the morning | Full scans grow with data | Incremental processing |
| `ALTER TABLE` locks for minutes | Table size | Online schema change, expand then contract |
| ID column nearing 2^31 | 32-bit key | Alert at 50%; migrate to 64-bit early |

## Case: Reddit to a billion page views a month

Notes on a [2013 talk by Jeremy Edberg](http://highscalability.com/blog/2013/8/26/reddit-lessons-learned-from-mistakes-made-scaling-to-1-billi.html), its first paid employee. Scale: traffic doubling about every 15 months; 2 billion monthly page views on 240 servers in 2012; 4.7 billion and 28 staff by mid-2013. The architecture stayed plain: proxy, Python application, memcached, Postgres, Cassandra, RabbitMQ.

| Step | What happened | Lesson |
|---|---|---|
| Hardware first | Moving the database from disks to SSD cut 12 servers to 1 with room to spare, at 4x the price for 16x the speed | Check for a better machine before a cleverer design |
| Functional split | Separate primaries for links, accounts, comments, votes; 12 replicas for comments, 1 for votes | Split by domain, then size replicas per domain |
| Right store per question | Votes went to Cassandra: "did this user vote on this?" is nearly always no, and its Bloom filters answer that cheaply | Look at the commonest answer, not only the query |
| Queues everywhere | Votes, comments, thumbnails, precomputed listings | Queue length became an early alarm |
| Data never expired | Old threads stayed open to votes, so the hot set kept growing. Fix: lock old threads and store them fully rendered | A small product rule can remove a scaling problem |
| Cache keys by modulo | Adding a cache node moved almost all keys | Use consistent hashing from the first cache |
| Cloud move | Cache round trips became 10x slower; high-traffic data later left network volumes for local disks | Measure latency in the new place first |
| Early monitoring | Tool could not follow instances that come and go | Fix monitoring before growth, not after |

He gives two rules that seem to conflict: do not build for scale at the start, and assume there will be three of everything. Together they mean: delay the machinery (services, shards), but never write code that assumes a *single* server, cache or database. Services came with too much overhead for a tiny team in his view, though his later employer Netflix gained from them.

Limits: the workload is read-heavy and forgives late votes. Money stayed in the relational store.

## Other cases

[Four architecture issues when scaling](http://highscalability.com/blog/2014/5/12/4-architecture-issues-when-scaling-web-applications-bottlene.html) (2014) is a short overview; its figure of 20,000 concurrent connections per nginx or HAProxy box is low for current hardware. The [20 bottlenecks list](http://highscalability.com/blog/2012/5/16/big-list-of-20-common-bottlenecks.html) is condensed into a checklist in [profiling-and-load-testing.md](profiling-and-load-testing.md). The appendix of real architectures in the source primer is explored in `sd-case-studies`.
