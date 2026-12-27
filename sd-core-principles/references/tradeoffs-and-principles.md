# Trade-offs and design principles

## What system design is

System design is choosing components, interfaces and data ownership so that stated requirements hold under stated load, failure and change, at acceptable cost. The hard-to-reverse parts deserve the thought: data model and ownership, public API, consistency guarantees, partition key, region strategy, identity. Most of the rest (cache product, framework, instance type) can be replaced later.

## Four qualities to pin down first

| Quality | Question | Make it measurable |
|---|---|---|
| Scalability | What happens at 10x of which axis? | rps per node, unit cost at 1x and 10x |
| Availability | How often may it refuse to answer? | Fraction of good requests per month |
| Reliability | Does it give correct results over time, without losing data? | Error rate, recovery point, reconciliation mismatches |
| Performance | How fast at the expected peak? | p95 and p99 at N rps |

They interact. A system can be available and wrong (serving corrupt data), or reliable and slow. Availability multiplies along a synchronous chain: five dependencies at 99.9% give 99.5%.

## How to reason about a trade-off

1. **Name both sides in units.** "Faster but less consistent" means little. "p99 from 90 ms to 12 ms, reads up to 2 s stale" can be decided.
2. **Say who feels it.** Two seconds of staleness is invisible on a like count and unacceptable on a stock reservation. Decide per operation, not per system.
3. **Check you are on the frontier.** Many designs can improve on both sides: a missing index is not a trade-off.
4. **Ask what flips it.** Record the condition: "revisit when writes pass 5,000/s".
5. **Weigh reversibility.** Easy to undo: decide today. Hard to undo: prototype and measure.
6. **Write a short decision record**: context, options, decision, consequences, flip condition.

Sentence form: *We choose A over B because R matters most; we accept C; we would switch if D.*

## Trade-offs you will meet repeatedly

| Choice | Lean to the first when | Lean to the second when | Skill |
|---|---|---|---|
| Scale up vs scale out | Stateful, fits one box | Stateless, or needs redundancy | [scaling-models.md](scaling-models.md) |
| SQL vs NoSQL | Relations, transactions, evolving queries | Known access paths, extreme write scale, wide or nested data | sd-databases |
| Batch vs stream | Results needed hourly or daily; easy reprocessing | Decisions within seconds; unbounded input | sd-search-geo-bigdata |
| Normalised vs denormalised | Writes and correctness dominate | Reads dominate and joins are costly | sd-databases |
| Consistency vs availability | Wrong answer is worse than none (money, stock, locks) | Stale beats an error (feeds, catalogues) | sd-consistency-transactions |
| Strong vs eventual consistency | Invariants span the read | Reader tolerates lag; convergence is defined | sd-consistency-transactions |
| REST vs GraphQL | Cacheable resources, public API | Many clients needing different shapes | sd-api-design |
| Stateful vs stateless | Per-operation latency under a round trip | Almost everything else | [state-and-elasticity.md](state-and-elasticity.md) |
| Read-through vs write-through cache | Read-heavy, cold data common | Written data is read soon | sd-caching |
| Sync vs async | Caller needs the result to continue | Work is slow, bursty or retryable | sd-messaging-events |
| Push vs pull (fan-out on write or read) | Few followers, frequent reads | Celebrities, inactive readers | sd-case-studies |
| Latency vs throughput | Interactive | Bulk: batch it | [latency-and-queueing.md](latency-and-queueing.md) |

### Worked case: paying for cross-shard transactions

Dropbox's metadata store placed related items on one shard and promised transactions only there; developers had to patch over the rest in application code. In 2018 it added two-phase commit across shards, at 10 million requests/s over thousands of MySQL nodes ([article](https://dropbox.tech/infrastructure/cross-shard-transactions-at-10-million-requests-per-second)). Why a famously costly protocol was the right choice there:
- **The expensive path is rare.** Only 5-10% of transactions touch several shards, since data was already co-located.
- **Reads are shielded.** Reads must check for unfinished transactions, but a strongly consistent cache absorbs over 95% of them.
- **The design attacks the known costs.** A separate transaction record gives one place to look up the outcome, so a reader contacts at most two nodes, and anyone may abort a transaction whose leader died. Staging only the change, not a full copy, cut extra writes by up to 95% against the simple design.
- **The alternative was not free.** It often replaced slower protocols that applications had built themselves.
- **Proof came first.** A fault-injecting test checked histories for ordering cycles, and a shadow version of the protocol ran on live traffic to measure load before anyone relied on it.

Does not transfer when most transactions cross shards or there is no such cache; the authors say so themselves. The general lesson: measure how often you would pay before you reject, or accept, a guarantee. Protocol detail is in `sd-consistency-transactions`.

About fifty more pairs, each with the question that decides it and the usual trap, are in [tradeoff-catalogue.md](tradeoff-catalogue.md).

Broader pairs:

- **Cost vs performance.** Find the knee. Halving p99 from 100 to 50 ms may cost little; from 10 to 5 may need a rewrite. Tie each step to a user or revenue effect.
- **Reliability vs scalability.** Each replica, zone and retry adds coordination. Quorum writes lower the ceiling on write rate; asynchronous replication raises it and risks losing recent writes.
- **Performance vs consistency.** Even with no partition, waiting for replicas costs latency. PACELC states this: on Partition choose A or C, Else choose Latency or Consistency.
- **Security vs flexibility.** Narrow permissions and approval steps slow change. Automate the safe path so the secure route is also the quick one.
- **Delivery speed vs quality.** Shortcuts are fine inside a reversible boundary, and expensive in data models and public interfaces.

## Acronyms, used correctly

- **CAP**: when a network partition separates replicas, a node must either refuse some requests (consistency, meaning linearizability) or answer possibly stale (availability). Since partitions happen, "pick two of three" misleads: the choice exists only during a partition. Labels such as "CP database" are too coarse, since behaviour depends on configuration and operation.
- **BASE**: basically available, soft state, eventual consistency. A design attitude, not a property of non-relational stores; several offer transactions, and relational systems with async replicas serve stale reads. The "C" in ACID (application invariants) is not the "C" in CAP. **Source correction:** [introductions](https://newsletter.systemdesign.one/p/11-system-design-concepts-explained) still list "CA" systems such as a single Postgres server, and "BASE transactions" as a second kind of transaction. One server has no replicas to partition, so CAP says nothing about it, and if it dies it is simply unavailable. BASE names no unit of work that commits or rolls back.
- **SOLID** at service scale: one reason to change per service; extend through events and plugins; new versions honour old contracts; small, client-specific interfaces; depend on contracts rather than on another team's tables.
- **KISS**: count the moving parts that can page someone at night. Each needs a reason with a number attached.
- **YAGNI and DRY**: build for the next 10x, not 1,000x. Duplicated code across services is often cheaper than a shared library that couples releases.

**Source correction.** One source describes synchronous processing as "one task after another". Synchronous means the caller waits for the result; concurrency is a separate axis. A server can run thousands of synchronous requests at once. See the I/O model table in [languages-and-frameworks.md](languages-and-frameworks.md).

## Principles that hold up

1. **Keep it simple, and put unavoidable complexity where it belongs.** Prefer boring, well-understood components where failure is expensive. Spend novelty on what differentiates the product ([Instagram's rules](https://medium.com/@DataStax/instagram-engineerings-3-rules-to-a-scalable-cloud-application-architecture-c44afed31406), article not opened). [Zalando (2018)](https://engineering.zalando.com/posts/2018/01/simplicity-by-distributing-complexity.html) shows the second half. Each entity service published its own Kafka stream, so one aggregator had to rebuild the order between streams, fetching missing parents over REST. Every new stream made it slower and harder to change. The redesign had each service consume the streams of its dependent entities and re-emit everything in parent-first order, partitioned by root product. The aggregator then needed no lookups. Lessons: do not throw away a property (here, ordering) that you must later rebuild; and special cases in one place multiply, while the same rules spread over their natural owners only add up. The cost is a few more moving parts per service.
2. **Design for roughly 10x, plan to rewrite before 100x.** Jeff Dean's [Stanford slides](https://static.googleusercontent.com/media/research.google.com/en//people/jeff/stanford-295-talk.pdf) say a design should survive growth of 10 to 20 times, and that the best answer at one size is often not the best at 100 times that.
3. **Avoid coordination.** Partition work so that participants need not agree. Consistency only where an invariant needs it.
4. **Bound everything.** Queues, retries, page sizes, payloads, concurrency, retention, cardinality.
5. **Do work once and early**, or not at all: precompute, batch, coalesce, deduplicate.
6. **Design for failure and for evolution.** At scale failure is routine: Dean's slides list for a new Google cluster's first year about 1,000 machine failures, 20 rack failures and thousands of dead disks. For change: versioned contracts, expand-contract changes, feature flags. [Azure's guidance](https://docs.microsoft.com/en-us/azure/architecture/guide/design-principles/design-for-evolution) (updated 2026) adds a good coupling test, whether one service can change without a coordinated release of another, and three habits: keep business rules out of the API gateway, test each service against contracts instead of starting all its dependencies, and choose libraries that let you replace cryptographic algorithms.
7. **Automate the repeated.** If the fleet doubles, human work must not. ([Facebook lessons](https://architecht.io/lessons-from-facebook-on-engineering-for-scale-f5716f0afc7a))
8. **Constant work beats adaptive work** in control planes: pushing the full config every 10 s behaves the same on a bad day.
9. **Performance is a feature** with an owner, a budget and a regression gate. Make it visible to the people who write the code; see [Atwood's example](profiling-and-load-testing.md#keeping-it-fast).

## Cost as a design requirement

Treat money like latency: a target, a measurement and an owner. Amazon's "frugal architecture" idea, [retold as a start-up story (2024)](https://newsletter.systemdesign.one/p/frugal-architecture), comes down to the habits in the left column. The actions are ours.

| Habit | Do this | Sign that it is missing |
|---|---|---|
| Cost is a requirement | Put cost per order or per active user in the design document beside p99 | First cost talk happens after the invoice |
| Cost follows revenue | Choose the unit customers pay for, and check that spend grows with it, not faster | Profit per user falls as users join |
| Measure it | Tag by owner, show it next to the service's latency | Nobody can say which feature is expensive |
| Rank the parts | Tier services: critical, useful, optional. Only the first gets full redundancy | Everything runs at the highest tier |
| Build dials | Limits, quality levels and features that can be turned down per tier | The only lever is "off" |
| Improve in small steps | Review the top items regularly; archive cold data, expire logs | One big savings project a year |
| Question habits | Prototype and profile the alternative before keeping the default | "We always use this" |

**Source correction.** The story ends with a rewrite from Ruby to Rust for 50x better performance, on the strength of a language ranking. That study timed small CPU-bound programs. A request that spends 50 of 60 ms waiting for a database gets at most 1.2x faster ([languages-and-frameworks.md](languages-and-frameworks.md)); the saving is in servers. Autoscaling likewise cuts cost only between peaks, and with no maximum it can raise it.

Techniques and prices are in `sd-cloud-devops`.

## Design habits that fail in the cloud

From the free part of [15 cloud pitfalls (2025)](https://newsletter.systemdesign.one/p/cloud-system-design), regrouped by the wrong assumption behind each.

| Assumption | What follows | Better default |
|---|---|---|
| "Moving data is free, as in our own building" | A team copied large datasets between regions daily, and in the first month the network cost more than the compute | Draw data flows with GB/day and price on each arrow before building |
| "Move it as it is, improve later" | Fixed-size machines and manual patching at rental prices; "later" never comes | Move in steps, and give each system a dated decision: keep, adapt, replace or retire |
| "The private network protects us" | Private subnets, but a leaked pipeline credential with broad rights read the data through the provider's API | Narrow, short-lived identities first, network rules as a second layer |
| "We will clean up" | Forgotten machines, addresses and snapshots cost money *and* hold credentials, firewall exceptions and customer data | Owner and expiry date at creation, refused without them; automatic removal |
| "Names and tags can wait" | One company found half its bill in unowned resources and took weeks to trace them | Enforce by policy on day one |
| "One template for all" | One wrong setting reaches every account in minutes | Review, policy checks, staged rollout for configuration as for code |
| "One tool for everything" | It lacked container support, so scripts grew around it and environments diverged | Few tools, chosen per purpose, each with an owner |
| "The other team knows" | A routing change for compliance broke data pipelines next day | Named owner and consumers per shared resource; notice before change |
| "Traffic will look like today" | Fixed clusters fail in the season's peak | Elastic within limits, tested before the season |
| "Development must equal production" | Development cost almost half as much as production | See below |

**Source correction** on the last row. The article says the two should not look alike. Make them differ in *size*, retention, data and who has access. Keep the same versions, topology and configuration path, or faults appear first in production. Run load tests in a production-sized environment that exists only for the test.

## Over-engineering and worst practices

| Smell | Why it hurts | Instead |
|---|---|---|
| Microservices with one team | All the cost, no team autonomy | Modular monolith |
| Sharding before indexing | Permanent complexity for a one-line fix | Read the query plan |
| Generic platform before the second user | Abstraction fits nobody ([over-reuse](http://tech.transferwise.com/why-over-reusing-is-bad/)) | Extract after three real uses |
| Shared infrastructure that says yes to every client | Of eight demands, six are easy, a seventh takes real thought, and all eight usually make a worse system for everyone (Dean's slides) | Refuse the last demands; be your own first user |
| Shared database between services | Hidden coupling, no safe schema change | Owned data behind an API or events |
| Distributed transaction across services by default | Availability product, lock time | Local transaction with outbox, saga |
| Polyglot storage for each feature | Each needs backup, upgrade, on-call | Stretch the existing store first: Reddit used Postgres as a fast key-value store for years. The opposite error is the "golden hammer", paying for joins, locks and schemas on a load that needs none. Add a store when a measured limit appears |
| Remote calls dressed as local ones | Developers forget they can hang or fail; no timeout is set | Make the network visible in the interface; require a deadline |
| Dependencies installed on hosts, outside the bundle | New machines differ, rollback is partial | Ship the application with everything it needs |
| Cache hiding a slow query | Outage when the cache empties | Make the miss survivable |
| Scaling by hero | Knowledge does not replicate; nor does [UI design work](https://medium.com/@hellostanley/design-doesnt-scale-4d81e12cbc3e) | Automation, guidelines, and rotating people between teams; compulsory holidays, as banks use, expose jobs that run from one person's machine |

Under-engineering is just as real: no timeouts, no backups tested, unbounded lists, 32-bit keys, no way to turn a feature off.

Reading: [10 modern software over-engineering mistakes](https://medium.com/@rdsubhas/10-modern-software-engineering-mistakes-bc67fbef4fc8), [Scalability Worst Practices](https://www.infoq.com/articles/scalability-worst-practices) (2008, by a former Orbitz architect; source of the golden hammer, hidden remote call, host dependency and hero rows).

## Checking a principle in production

A trade-off is only real if you can see it. For every accepted downside, add a metric and a limit: replica lag for staleness, duplicates for at-least-once, reconciliation differences for eventual consistency, unit cost for over-provisioning, change lead time for coupling. If the metric never comes near its limit, the trade may have been too conservative.

Turn the qualities you care about into **fitness functions**: automated checks that score the architecture and run in CI or production. Examples: page load under budget, no import from another service's internals, a killed instance causes no failed requests, no service reads a foreign table. A principle without such a check erodes with each release.

## Level 5

Abadi, "Consistency Tradeoffs in Modern Distributed Database System Design" (PACELC); Kleppmann, "A Critique of the CAP Theorem"; Hellerstein and Alvaro, "Keeping CALM"; Helland, "Life beyond Distributed Transactions"; Lampson, "Hints for Computer System Design"; Hamilton, "On Designing and Deploying Internet-Scale Services" ([his papers](http://mvdirona.com/jrh/work/)).
