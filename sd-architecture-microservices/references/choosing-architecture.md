# Choosing an architecture: monolith to microservices

Contents: the two axes · options compared · what a split costs · what changes when a call leaves the process · the scoring procedure · architectural styles catalogue · scaling the application layer · SOA vs microservices · workloads that should stay together · platform needed for microservices · practices that matter · failure signs · cases.

## Two separate axes

Most arguments confuse these:

- **Logical modularity**: are responsibilities separated, with narrow interfaces and private data?
- **Physical distribution**: do the parts run and deploy separately?

| | One deployable | Many deployables |
|---|---|---|
| Weak modularity | Big ball of mud | Distributed monolith (worst quadrant) |
| Strong modularity | Modular monolith | Microservices |

Distribution never creates modularity; it only makes missing modularity expensive. Going left-to-right along the bottom row is mechanical. Going from top-left straight to the right usually lands in the top-right. So fix modularity first, then distribute only where distribution pays.

## Monolith, modular monolith, service-based, microservices, serverless

| | Monolith | Modular monolith | Service-based (3-12 coarse services) | Microservices | Functions |
|---|---|---|---|---|---|
| Release unit | Whole app | Whole app | Domain | Capability | Handler or small app |
| Data | One schema | One database, schema per module | Often one database with split schemas, or one each | Private store per service | Managed stores, usually private |
| Cross-part transaction | ACID | ACID possible, best kept inside a module | Mostly local | Saga, outbox | Saga, workflow engine |
| Call cost | nanoseconds | nanoseconds | ~0.5-5 ms | ~0.5-5 ms | plus occasional cold start |
| Fault isolation | None by default: one leak or crash takes the process | Same | Per domain | Per service, only if callers tolerate absence | Per invocation |
| Independent scaling | Replicate everything; can still run role-specific fleets | Same | Per domain | Per service | Automatic, bounded by quotas |
| Refactor a boundary | IDE refactor | Refactor plus module API change | Versioned migration | Versioned migration plus data move | Same |
| Platform needed | CI, one pipeline | Same plus boundary checks | Modest | Heavy (see below) | Provider supplies most |
| Comfortable team size | up to ~2-3 teams | up to roughly 10 teams with good tooling | 3-15 teams | many teams | any, for suitable workloads |

Team sizes are rules of thumb, not measurements. Shopify and others run very large modular monoliths, but they fund serious build, test and merge tooling to do it.

**Monolith strengths often undersold**: one stack trace, atomic refactors, one transaction, trivial local setup, no version skew, cheapest compute. **Real limits**: merge and release queueing, a shared blast radius, one runtime for all, long builds, the heaviest module dictating instance size.

You can relieve several limits without splitting:
- Different scaling per workload: deploy the same artifact as separate fleets (`web`, `api`, `worker-heavy`) with routing by path or queue.
- Blast radius: bulkheads inside the process, per-role fleets, cells (copies of the entire stack, each serving a slice of customers).
- Release queueing: trunk-based development, merge queue, feature flags, many small deploys per day.
- Slow CI: build cache and affected-only test selection.

If those fix the pain, a split is not justified yet.

## What a split costs

### Availability
For synchronous dependencies that must all succeed, availability multiplies: `A = Π Aᵢ`.

- 1 service at 99.9%: about 43 min down per 30 days.
- 5 in series at 99.9%: 0.999⁵ = 99.50%, about 3.6 h per 30 days.
- 10 in series: 0.999¹⁰ = 99.00%, about 7.2 h.

A split improves availability only when a caller can still do something useful without the callee (cached value, queued command, hidden widget).

### Latency
In-process call: ~10 ns. Same-zone RPC including serialization, proxies and TLS on a warm connection: ~0.5-2 ms, so about 10⁵ times more. A chain of 6 sequential calls at 1.5 ms adds 9 ms at the median, and the tail grows faster: with fan-out to `n` backends each slower than its p99 1% of the time, the chance that a request sees at least one slow call is `1 - 0.99ⁿ`: 9.6% for n = 10, 63% for n = 100.

### Compute and operations
Each service carries a floor: ≥2-3 replicas for availability, a base memory footprint, sidecars, a pipeline, dashboards, alerts, on-call, dependency patching.

Worked floor: 60 services × 3 replicas × (512 MiB app + 128 MiB sidecar request) = 60 × 3 × 640 MiB = 115,200 MiB = 112.5 GiB reserved before any traffic. The same code as 8 replicas of a 4 GiB monolith reserves 32 GiB.

### People
Patching a library in 60 repositories, instead of 1, is the sort of cost that never shows in the design document. Budget a platform team before passing ~15-20 services; without one every product team builds a partial platform.

### Consistency
Every former join or transaction that crosses the cut becomes a contract, a copy with a staleness bound, or a saga. Count them before cutting (see [decomposition](migration.md)). This is usually the largest cost.

## What changes when a call leaves the process

Inside one process the parts share memory, a clock and their fate. Across machines all three are gone, and most of the extra machinery in a service architecture replaces one of them ([introduction, 2025](https://newsletter.systemdesign.one/p/distributed-systems)).

| Lost | Consequence | What replaces it | Depth |
|---|---|---|---|
| Shared memory | State moves only by messages, which can be lost, repeated, late or out of order | Deadlines, retries, idempotency keys | sd-reliability |
| Shared clock | Timestamps from two machines do not prove which event came first | Versions and sequence numbers from one owner; logical clocks | sd-consistency-transactions |
| Shared fate | A silent neighbour may be dead, slow or cut off, and you cannot tell which | Heartbeats with a time limit, leases with fencing | sd-consistency-transactions |

Failure detection is a choice between two mistakes. Checking every 1 s with a limit of 3 misses reacts in about 3 s but removes a healthy instance during a 4 s pause. Checking every 10 s with the same limit survives the pause and sends traffic to a dead instance for up to 30 s. So make a false alarm harmless first (another instance takes over safely), then shorten the interval.

Related words, often mixed up: **parallel** systems use many processors with shared memory or a very fast interconnect, for speed; **distributed** systems are separate machines that cooperate by messages; **decentralised** systems are distributed ones where no single party is in control (BitTorrent, Bitcoin). A company's microservices are distributed, not decentralised.

Source corrections to the introduction:
- It first says that a smaller Lamport timestamp means that the event happened earlier, and later shows that this is false for independent events. The later part is right: "a before b" implies a smaller number, never the reverse.
- It describes sequential consistency as nodes seeing different global orders. That is a weaker model. Under sequential consistency all nodes agree on **one** order that respects each process's own order; it just need not match real time. Local writes with asynchronous copying do not provide it.
- It lets a system be "CA". Partitions are not optional over a network, so the real choice is what to do during one.
- In Raft the winner needs a **majority** of all members, not simply the most votes. That is why two partitions cannot both elect a leader.
- TCP delivers bytes in order while a connection lives. It does not say whether the application handled the request: after a reset the caller still does not know, which is why idempotency is needed on top.

## Scoring procedure

1. **Name the pain, with a number.** "Lead time from merge to production is 9 days because six teams share a release train" is a reason. "The code is messy" is a reason to modularise, not distribute.
2. **Test each distribution driver** for the specific part you want out:

| Driver | Counts only if |
|---|---|
| Independent deployment | Teams are blocked by each other weekly, and the part's interface has been stable for months |
| Independent scaling | Its resource profile differs in kind (GPU, memory, burstiness) or by ≥5-10× in load |
| Fault isolation | Its failure can be tolerated by callers and it does in fact fail or leak |
| Security or compliance | Separating it shrinks audit scope (card data, health data, keys) |
| Different technology | A needed library or runtime cannot live in the main process |
| Different lifecycle | Vendor-owned, acquired, or about to be replaced |

3. **Subtract blockers**: strong transactional coupling with what stays, chatty interaction (more than a few calls per user action), no team to own it, no tracing or automated deployment.
4. **Recommend the least distributed option that removes the pain.** Default for a new product: modular monolith, plus managed services and queue workers. Extract when a driver scores and no blocker does.
   The evidence for this default is experience, not measurement. Fowler's [microservices guide](https://martinfowler.com/microservices/) (2019) says most situations are better served by a monolith, and recalls that the successes he knew of nearly all split a grown monolith while systems born as microservices nearly all ran into serious trouble. The same page carries Stefan Tilkov's 2015 rebuttal that starting with a monolith is usually wrong. Both can hold: the disputed point is whether *your* monolith will have real internal boundaries. If nobody will enforce them, "split later" is not an available option.
5. **Record it** as an ADR with the condition that would reopen it ([template](teams-and-decisions.md)).

Rules that flip the default:
- Greenfield but many teams on day one, with a known domain and an existing platform: begin with coarse services, one per team.
- Spiky or tiny workload and a team without operations staff: serverless ([details](serverless.md)).
- Microsecond latency budget: single process, possibly single thread.
- Domain poorly understood: monolith regardless of scale plans. Boundaries will move, and moving them across a network costs weeks instead of hours.

## Architectural styles catalogue

| Style | Shape | Best at | Pays with |
|---|---|---|---|
| Layered / n-tier | Horizontal layers, dependencies point down | Simple CRUD, familiar | Feature changes touch every layer; drifts to mud ([more](code-architecture.md)) |
| Client-server | Many clients, authoritative server | Central control of state | Server is bottleneck and failure point unless replicated ([thin or thick client](code-architecture.md)) |
| Peer-to-peer | Nodes are both client and server | Bandwidth scaling, no owner | Discovery, NAT traversal, churn, trust ([more](peer-to-peer.md)) |
| Pipeline (pipes and filters) | Stages, one-way flow | ETL, media, compilers | Poor for interaction; error handling across stages |
| Microkernel / plugin | Small core plus extensions via stable API | IDEs, browsers, per-customer variation | Core API is nearly frozen; plugins can harm the core unless sandboxed |
| Modular monolith | Domain modules in a process | Most products | Needs enforced boundaries |
| Service-based | A few coarse services | Mid-size organisations | Some shared data coupling |
| SOA (ESB era) | Shared enterprise services plus a bus | Integrating packaged systems | Logic and bottlenecks gather in the bus |
| Microservices | Fine capability services | Many autonomous teams | Everything above |
| Event-driven | Producers emit, consumers react | Extensibility, load levelling | Flow is invisible without tracing; eventual consistency |
| Space-based | Compute with replicated in-memory grid, async persistence | Extreme elastic peaks | Data collisions, complexity, loss window |
| Cell-based | Whole stack replicated per customer slice | Bounding blast radius | Routing layer, cross-cell operations ([more](cells.md)) |
| Serverless | Functions plus managed services | Spiky, event glue | Limits, cold start, lock-in |

Nubank (2017) chose cells over sharding each database, because batch jobs and queues were also at their limit and customers rarely interact. The cost: every external event must be routable before the first customer can move, so the benefit comes at the end ([talk](https://www.infoq.com/presentations/nubank-architecture); details in sd-payments-fintech, `architecture.md`).

These combine. A realistic answer: "cell-based deployment of a modular monolith, with an event-driven edge to three extracted services".

Source correction: one source lists fault tolerance as an inherent property of microservices. It is not. A split adds partial failure; tolerance comes only from timeouts, isolation and fallbacks.

## Scaling the application layer

Separating web-facing servers (TLS, static files, buffering slow clients) from application servers lets each scale on its own signal: connections for the first, CPU or concurrency for the second. Application servers scale out only if stateless: sessions in a shared store or signed token, files in object storage, no local cron, idempotent handlers.

Sizing with Little's law: `concurrency = arrival rate × latency`. At 2,000 rps and 120 ms: 240 in flight. With 32 worker threads per instance run at 60% occupancy: 240 / (32 × 0.6) = 12.5, so 13 instances, plus one zone's worth of spare (3 zones: 13 × 3/2 = 19.5, so 20, leaving 13 after losing the zone if spread 7/7/6).

Source correction: a widely linked [interview guide](http://www.puncsky.com/blog/2016-02-13-crack-the-system-design-interview) sizes a service as 33 M daily users × 60 requests / 86,400 s = 22,900 rps, divided by 10,000 rps per machine, × 3 for growth = 7 instances. The method (a spreadsheet with named assumptions) is good, two inputs are not. It uses the daily *average*, and it justifies 10,000 rps with the C10k problem, which concerns 10,000 concurrent *connections*. With a 3× peak and a load-tested 1,000 rps per instance, the same service needs 69 instances before growth. Always size from peak and from a measured per-instance rate.

Move slow or bursty work to workers behind a queue so the request path only validates, persists and enqueues. Scale workers on queue age, not CPU.

The usual next ceiling is database connections: 20 instances × 32 threads = 640 connections. PostgreSQL uses a process per connection, so put a pooler in front. See sd-databases.

## SOA vs microservices

| | SOA as commonly practised | Microservices |
|---|---|---|
| Aim | Reuse across an enterprise | Independent change per team |
| Integration | Smart bus: routing, transformation, orchestration | Plain transport; logic at the endpoints |
| Data | Frequently shared canonical model | Private store and local model |
| Contracts | SOAP/WSDL, central governance | HTTP/gRPC/events, owned by the provider with consumers' tests |
| Granularity | Business-wide services | Capability inside a bounded context |
| Failure mode | Bus and central team become the queue for all change | Sprawl and distributed monolith |

The 2014 definition by Lewis and Fowler, summarised in the [guide](https://martinfowler.com/microservices/), lists nine traits. Teams usually copy the technical ones (services as components, dumb pipes, automation) and skip the organisational ones: ownership as a long-lived product rather than a project, services shaped by business capability, and decentralised choice of tools and data. Without those the result is closer to SOA with containers.

Reuse and autonomy conflict: every reuse is a dependency. Microservices accept some duplication deliberately. Modern "enterprise platform teams" that force shared services and a canonical schema are recreating SOA with new tools.

## Is microservice architecture the silver bullet

No. Systems whose parts share hot mutable state under a tight deadline belong in one process:

- **Matching engines and low-latency trading**: tick-to-trade budgets are in microseconds; one same-zone network hop costs hundreds. Typical design is a single-threaded, in-memory state machine fed by a sequenced log, with replicas replaying the log for failover.
- **Real-time game simulation**: at 60 ticks per second a frame is 16.7 ms and all entity interactions must resolve inside it. A match lives in one process, clients stay pinned to it over UDP or WebSocket, and state is checkpointed out.
- **Tight iterative compute**: solvers, video pipelines passing large frames.

Source correction: the source frames this as the whole application avoiding microservices. In practice the hot loop is one process and the rest (accounts, matchmaking, inventory, settlement, reporting) is commonly split. Riot Games says that nearly all its features have backend parts running as microservices, mostly on Linux ([container series, part 1](https://engineering.riotgames.com/news/thinking-inside-container)); the post itself is about containerised build environments, not about the match servers. Decide per subsystem. "Stateless" is also not a defining feature of microservices: a service can own in-memory state if it is partitioned and recoverable.

## Typical production microservice architecture

Request path: client → DNS/CDN → load balancer → API gateway or backend-for-frontend → services (via discovery or mesh) → private stores and cache; asynchronous side through a broker.

| Component | Job | Minimum viable choice | Skill for depth |
|---|---|---|---|
| CDN, load balancer | Static content, spread traffic, health | Cloud managed | sd-traffic-management |
| Gateway | Routing, authn, quotas, no business logic | Managed gateway or Envoy/nginx | sd-api-design |
| Identity provider | Login, token issue; services still check authorization | Keycloak or hosted IdP | sd-security-identity |
| Registry and discovery | Name to healthy instances | Kubernetes Service DNS | [discovery-and-mesh.md](discovery-and-mesh.md) |
| Service runtime | Service template with health, config, telemetry | One paved-road template per language | [twelve-factor.md](twelve-factor.md) |
| Data store per service | Private persistence | Separate schema and credentials, then separate instance | sd-databases |
| Cache | Latency and load relief | Redis or Memcached | sd-caching |
| Broker | Events and work queues | Managed Kafka, RabbitMQ, SQS | sd-messaging-events |
| Metrics, logs, traces | Know what broke and where | OpenTelemetry to Prometheus/Grafana and a log store | sd-observability |
| Deployment | Independent pipeline, canary, rollback | GitOps or CI deploy | sd-cloud-devops |

Prerequisites before the third service: automated deploy and rollback per service, distributed tracing with propagated IDs, central logs, a service template, timeouts by default, named owners. Missing any of these, stop at two.

## Practices that matter

1. **Private data per service.** Separate credentials enforce it; convention does not.
2. **Model by business capability**, not by entity or technical layer ([boundaries](boundaries-and-ddd.md)).
3. **One team owns each service**; a team may own several.
4. **Independent build and release.** If release notes say "deploy A before B", there is a contract bug.
5. **Compatible changes only**: expand, migrate, contract.
6. **Deadline on every remote call**; retry only idempotent calls, at one layer, with a budget and jitter; circuit breaker or bulkhead where a slow dependency can exhaust threads. Depth: sd-reliability.
7. **Idempotent handlers** everywhere, since at-least-once is what you get.
8. **Prefer asynchronous propagation** for anything the user does not need to see at once.
9. **Authenticate service to service**; do not trust the network. Source correction: a [2016 starter guide](https://cloudncode.wordpress.com/2016/07/22/msa-getting-started/) puts all authentication *and* authorization in the gateway and leaves the services open inside a closed network. The gateway can verify the token once, but whether this user may touch this record belongs to the service that owns the record, and one compromised host must not open everything.
10. **Stateless processes, packaged as containers**, with state in owned stores.
11. **Consistent maturity**: hold services on a shared request path to the same engineering bar (tests, telemetry, SLO), as the weakest sets the path's reliability.
12. **Micro frontends** only when multiple teams must release parts of one UI independently. Costs: duplicated bundles, inconsistent UX, shared-dependency version skew. For most products a modular frontend with route-level ownership is enough. Composition methods, shell and contracts: [micro-frontends.md](micro-frontends.md).
13. **Containers do not require Kubernetes**; a managed container service is enough for a handful of services.

## Production symptoms and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| Lead time unchanged after the split | Services still released together | Contract tests, drop shared libraries with domain logic, merge what always changes together |
| p99 far above any single service's p99 | Deep sync chains or fan-out | Critical path from traces, parallelise, local read copies, merge |
| One slow service takes down unrelated ones | Shared thread pools, no deadlines | Deadlines, bulkheads, load shedding |
| "Which service owns this?" is frequent | Too many, too small | Catalogue with owners; consolidate by domain |
| Cost rises faster than traffic | Per-service floors, cross-zone chatter | Consolidate, right-size, zone-aware routing |
| Nobody can run the system locally | Implicit runtime dependencies | Stubs from contracts, shared dev environment with per-developer routing |

Monitor the architecture itself: deploy frequency, lead time, change-failure rate, recovery time per service; share of changes touching >1 service; sync call depth per user request; services per team.

## Cases

- Uber's domain-oriented approach groups many services into domains behind gateways: [article](https://eng.uber.com/microservice-architecture/). As I recall it, roughly 2,200 services were classed into about 70 domains; the page did not load when this file was written, so confirm before quoting. A related [talk](https://www.youtube.com/watch?v=kb-m2fasdDY) is listed under "nanoservices antipattern".
- Contrast: BBC describes choosing very small services on purpose: [Powering BBC Online with nanoservices](https://medium.com/bbc-design-engineering/powering-bbc-online-with-nanoservices-727840ba015b). Granularity follows platform: functions make small units cheap to run, though not cheap to reason about.
- **Medium, 2018: extraction with a filter** ([article](https://medium.engineering/microservice-architecture-at-medium-9c33805eb74f)). A Node.js monolith from 2012 was slow at heavy compute and I/O, one bad commit held up everybody's release, and running the same code as separate processes per request type had stopped helping. Rules they set:
  - Ask "why *now*?", not only "why?". It brings opportunity cost into the discussion.
  - A new service must show product value or engineering value. Otherwise the code stays in the monolith, and they accept that a monolith may still exist in ten years.
  - Extract existing code when language and quality are fine; rewrite only when Node.js is wrong for the job.
  - Splitting was feasible because the monolith already had one module per data type with storage details hidden, and no shared stores between modules.
  Reported result: changes reach production within an hour. The authors call it an early stage, and give no before-and-after figures. Their advice to small teams is still a modular monolith first. Their list of "microservice syndromes" adds one that is easy to miss: starting a new service to avoid fixing an existing one.
- **Shopify: staying in one deployable** ([retelling, December 2024](https://newsletter.systemdesign.one/p/modular-monolith), free part only; its author warns that details may differ from reality). A Ruby on Rails monolith had grown hard to understand. Microservices were rejected because of a pipeline per service, discovery and gateway infrastructure, network failures, and security patches repeated in every service. What they did instead:
  - One directory per business domain, a public interface per module, and an error when code reaches past it.
  - A database schema per module and no transactions across modules.
  - **Merge modules that depend heavily on each other.** Many mutual dependencies show that the domain line was drawn wrongly.
  - Everything runs in one process. Modules *could* run separately for fault isolation, but that would add serialization and network cost.
  The "30 TB per minute" in the title is not explained in the part that can be read, so do not present it as a result of modularity. Does not transfer without someone who pays for boundary checks and fast builds. Enforcement tools: [boundaries-and-ddd.md](boundaries-and-ddd.md).
- **Snap, 2018-2020: leaving a platform as well as a monolith** ([article](https://eng.snap.com/monolith-to-multicloud-microservices-snap-service-mesh)). It moved from one App Engine monolith to 300+ services on Kubernetes in two clouds and reports 65% lower compute cost. Do not quote that as a saving from microservices: hosting model, cloud contracts and proxy layer changed at the same time. The stated drivers were ownership, blast radius, private data models and freedom to use AWS. How it was run: [discovery-and-mesh.md](discovery-and-mesh.md).
- Not re-read here: Skyscanner's [Monoliths and microservices](https://medium.com/@SkyscannerEng/monoliths-and-microservices-8c65708c3dbf) and [Nubank's overview](https://medium.com/building-nubank/microservices-at-nubank-an-overview-2ebcb336c64d).
- Moves in reverse are widely reported (recalled, not re-read for this file): Segment merged per-destination services back into one, and a Prime Video monitoring team moved a step-function pipeline into a single process. Both had parts that changed together or passed heavy data between steps, which is the lesson.
- Uber's [CRISP](https://eng.uber.com/crisp-critical-path-analysis-for-microservice-architectures/) applies critical path analysis to traces: only spans on the critical path are worth optimising.
