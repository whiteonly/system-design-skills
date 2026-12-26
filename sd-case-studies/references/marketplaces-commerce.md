# Marketplaces, commerce and payments companies

Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled.

Contents: Uber (dispatch, 1,000 services, API layer, domains, stack), Airbnb, Shopify, McDonald's, Amazon, Zerodha, Integration platforms, Others

Salesforce, TripAdvisor, Playfish, PlentyOfFish and eBay are in [web-scale-classics.md](web-scale-classics.md).

## Uber: dispatch

Source: [High Scalability, September 2015](http://highscalability.com/blog/2015/9/14/how-uber-scales-their-real-time-market-platform.html) [V], a write-up of a talk by Matt Ranney. Facts below are from it unless marked.

**Trigger for the rewrite.** The first dispatcher assumed one rider per car and people as the only cargo, which blocked shared rides and deliveries. It was sharded by city, which became hard to manage as cities differed in size and spikes. Most of dispatch was rewritten; other systems stayed.

- **Model**: separate supply and demand services, each with attributes (seats, child seat, partly full car), and a matcher between them.
- **Index**: drivers reported location every 4 seconds. The design *goal* was a million writes a second, not a measurement. Calculated: that equals 4 million active drivers.
- The earth is divided into S2 cells at one fixed level (3.3 to 6.4 km² each); the cell ID is the shard key. A rider search covers a circle with cells and asks their owners. Writes scale by adding nodes, reads by adding replicas. Smaller cells would mean more fan-out per search. Uber later published H3, its own hexagonal grid [R].
- **Harder than the old index**: it had tracked only free cars. The new one tracks every car and its planned route, because a driver about to finish nearby may beat an idle one far away.
- Candidates are filtered by cell, then ranked by road travel time, not straight-line distance.
- **Ringpop**, a hash ring kept by gossip inside each Node.js process, decided ownership and forwarded requests. It favoured availability over consistency.

**Availability rules**: every request retryable, so idempotent; any process killable at any time; no graceful shutdown path, only crash and restart; many small pieces, because losing one of a pair halves capacity. Being killable drove technology choices: Riak instead of MySQL, Ringpop instead of Redis. Load balancing moved into clients so that no balancer was a single point of failure.

**Failover without replicating trips**: dispatch periodically gave each driver's phone an encrypted digest of trip state. After a data centre switch, the new site saw an unknown trip and asked the phone for it. Clients can be a recovery store when they are online by definition, the payload is small, and it is encrypted.

**Cost they named**: forwarding and fan-out raise tail latency. The remedy was a backup request: send to a second server after a short delay, and let whichever finishes first cancel the other.

Has it aged? The Node.js, TChannel and Ringpop stack was later replaced [R]. Cell-based sharding remains standard. See sd-search-geo-bigdata.

## Uber: 1,000 services in 2016

Source: [High Scalability, October 2016](http://highscalability.com/blog/2016/10/12/lessons-learned-from-scaling-uber-to-2000-engineers-1000-ser.html) [V], a write-up of Matt Ranney's talk "What I Wish I Had Known Before Scaling Uber to 1000 Services". Read it beside the 2020 domains post below: this is the pain, that is the response.

**April 2016**: 2,000 engineers, up from 200 eighteen months earlier; about 1,000 services; over 8,000 Git repositories, up from 7,000 a month before; 400 cities. Half the engineers had been there under six months.

The write-up is explicit that traffic did not require so many services. They let new teams start work without coordinating.

| Cost he described | What he wished for |
|---|---|
| Teams wrote a new service rather than fix an old one or hold a hard conversation | Make trade-offs deliberately; put company before team before self |
| Four main languages split people into camps and made code and staff harder to move | Count the culture cost, not only the tooling cost |
| HTTP and untyped JSON between services: disputes over status codes, empty string against null, breaking two hops away | Typed interfaces; treat an internal call as a function call, not a browser request |
| Fan-out: if 1% of calls take a second, a request touching 100 services is slow 63% of the time (1 - 0.99^100) | Tracing; Uber sampled about 1% of requests |
| Every service fast, the whole slow: one caller looped over IDs, another issued a database call per list item | Batch calls; look at call *count* in the trace, not only duration |
| Heavy logging made incidents worse | Drop logs under load; charge teams for log volume |
| No test environment as large as production, so load tests ran there and polluted metrics | A "test traffic" flag carried across all calls |
| Failure testing was unpopular when added late | Make it a normal condition of production from day one |
| Migrations ordered from above | Offer something clearly better. Compulsion only for security and compliance |

Several rows need one thing: **request context passed through every service and language** (user, trace ID, test flag), even by services that do not understand it. It is cheap at 10 services and painful at 1,000.

He also noted that Uber was most reliable at weekends, its busiest time, because engineers were not making changes. Change was a bigger risk than load.

**Does not transfer**: the growth. A tenfold hiring rise in 18 months in a winner-takes-all market justified disorder that a 30-person company would only suffer from. Recording: [talk](https://www.youtube.com/watch?v=nuiLcWE8sPA) (listed as "Scaling Backend at Uber"; not watched, may be a different session).

## Uber: evolution of the API layer

Sources: guide [S]; [gateway architecture post](https://www.uber.com/blog/architecture-api-gateway/) [V].

| Generation | Shape | Problem that ended it |
|---|---|---|
| 1, about 2014 | Two services: dispatch (real time) and an API monolith for users and trips [S] | One codebase, every team in it |
| 2 | One gateway for all products over many microservices [S] | A central team became the queue for every endpoint; new business lines did not fit |
| 3 | Self-service, layered and decentralised [S] | - |

From the gateway post: moved from Node.js to Go; more than 1,500 APIs migrated; up to 500,000 requests per second; endpoints are described in configuration and the handler code is generated [V]. Generating everything caused its own trouble: the binary grew until the Go linker hit limits [V].

Lesson: a gateway starts as plumbing and becomes an organisational bottleneck. Let teams own their endpoints through reviewed configuration, keep business logic out, and shard the gateway by product before the build gets slow.

> Source note: the guide places the second generation "by 2019" and the third "as of early 2018". The dates overlap; do not present them as a clean timeline.

## Uber: domains

Source: [Domain-Oriented Microservice Architecture, July 2020](https://www.uber.com/blog/microservice-architecture/) [V].

About 2,200 critical services were grouped into 70 domains, each entered through a gateway, in five layers (infrastructure, business, product, presentation, edge). A layer may only depend downward. Extensions let another team add logic without changing the domain. Reported: onboarding time down 25-50%, and platform rewrites hidden behind gateways. About half of all services were replaced every 1.5 years, so the stable interface mattered more than any implementation. The post advises small companies to consider waiting.

## Uber tech stack

From a guide compiled out of Uber blogs, with mixed dates [S]; treat it as vocabulary for searching.

| Area | Names |
|---|---|
| Clients | Fusion.js (React), RIBs mobile architecture |
| Edge and RPC | NGINX-based gateway, gRPC, QUIC, Thrift |
| Service support | Flipr configuration (later UCDP), Cadence workflows, H3 |
| Data | Docstore, Schemaless; Hudi, Parquet, Alluxio; Pinot, AresDB; Hive, Spark, Marmaray |
| Streaming | Kafka, Flink |
| Operations | M3 metrics, uMonitor |

> Source correction: the guide says Docstore uses MySQL and PostgreSQL. Uber describes Docstore as a distributed database built on MySQL [S, search excerpt of Uber's posts].

**Docstore with integrated cache** [S, excerpts]: the query layer reads Redis first; a change stream from the MySQL binlog invalidates entries, with a 5-minute TTL as backstop; caching is opt-in per table or request because the store is otherwise strongly consistent. Posts report over 40 million cached reads/s in [February 2024](https://www.uber.com/us/en/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache) and over 150 million in [August 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/). Lesson: put cache logic in the data layer once, not in every service.

The Postgres-to-MySQL story is in [incidents-reversals.md](incidents-reversals.md); CI/CD in [developer-platforms.md](developer-platforms.md).

## Airbnb: monolith to services to blocks

Source: [The Human Side of Airbnb's Microservice Architecture, QCon Plus, page dated November 2021](https://www.infoq.com/presentations/airbnb-culture-soa/) [V].

| Phase | Shape | Pain |
|---|---|---|
| 2008-2017 Monolith | Ruby on Rails, the "Monorail" | Hundreds of engineers, unclear ownership; deploys went from 20-30 minutes to hours, at worst over a day |
| 2017-2020 Services | Hundreds of services, one owning team each | Dependency graph too large to understand; 3-4 weeks to stand up an early service |
| 2020- Micro and macro | GraphQL layer over "service blocks" that present one facade per domain | The aggregation layer could become the new monolith |

The trigger was *deploys and ownership*, not request volume.

## Airbnb: service types

The four kinds of service, from both guides and the talk:

- **Data service**: the only entry to an entity's storage, for reads and writes.
- **Derived or business-logic service**: combines data services, applies rules.
- **Middle tier or workflow service**: coordinates a write across several services.
- **Presentation service**: assembles a page.

Rule that makes it work: calls go downward only. Without it, layers turn into a cycle. The cost is latency per hop: with four sequential layers, each of which is fast 99% of the time, 1 - 0.99^4 = 3.9% of requests meet at least one slow layer.

Migration practice [V]: a small central team (about four engineers) built tooling and coached, then disbanded after two years; request context and caller identity were standardised early, because unknown callers block every later clean-up; schema annotations recorded owners and personal data.

> Source correction: one guide says the monolith was eliminated after the migration. The talk describes deprecation still in its third year. No primary confirmation of removal was found, so say "being retired as of 2021". The guide's 1.5 billion guests is a cumulative count.

Also listed: [Building Services at Airbnb, part 4](https://medium.com/airbnb-engineering/building-services-at-airbnb-part-4-23c95e428064).

## Shopify: modular monolith and pods

Source: [E-Commerce at Scale, August 2018](https://shopify.engineering/e-commerce-at-scale-inside-shopifys-tech-stack) [V].

All figures are from August 2018, and the article was first published on StackShare [V].

- **One core, many apps.** The core stayed one Rails application, begun in 2004 and never rewritten. Around it ran many separate Rails apps for whole domains such as shipping and single sign-on, which the author says are not microservices. (The article gives their number both as hundreds and as nearly one hundred.) Later work enforced component boundaries inside the core [R].
- **2014: sharding.** MySQL no longer fitted on one machine, even with better hardware. Splitting by merchant was easy because merchants do not share data. The author says shared customer data would have made it harder.
- **Then the part they missed.** Every shard still used one Redis. When it failed, all of Shopify went down.
- **Pods.** The answer was 100+ isolated copies of the platform, each with its own MySQL, Redis and memcached, able to run in any region. As of the article, no major outage had hit all shops since. A failure now affects one pod or region.
- **Load**: 80,000 requests/s at peak, 600,000 merchants. The hard case is a celebrity flash sale, because its size cannot be predicted.
- **Delivery**: about 100,000 tests on hundreds of parallel workers, 15 to 20 minutes per build. No staging or canary; feature flags and quick rollback instead. A merge queue releases 5 to 10 commits at a time, so that a bad one is easy to find.
- **ServicesDB** records owner, on-call rota, uptime, logs and library versions for each app, and opens an issue for the owner when something is missing. It answers "which apps still use version X?".
- **Reversal in the front end**: from templates and jQuery to an in-house single-page framework (2013), back to server HTML, then to React and TypeScript with GraphQL (from 2017).

Do not copy "no staging or canary" alone. It rests on small batches, flags, fast rollback and pods that limit the damage.

By Black Friday 2025 Shopify reported peaks of 489 million requests/min at the edge (8.2 million/s) and 117 million/min at application servers (1.95 million/s) [S, press release excerpt]. The gap between those figures is what the edge absorbs. Do not compare one company's edge number with another's application number.

Lessons: isolate *every* shared dependency, not only the database; a monolith and extreme scale are compatible when tenants divide cleanly; large single tenants remain the hard case. Talks: [80K RPS celebrity sales](https://www.youtube.com/watch?v=N8NWDHgWA28), [multi-data-centre multitenancy](https://www.youtube.com/watch?v=F-f0-k46WVk).

## Shopify: ten rules for resilient payments

Source: [Building Resilient Payment Systems, July 2022](https://shopify.engineering/building-resilient-payment-systems) [V]. Design detail belongs to sd-payments-fintech.

| Rule | Detail | Note |
|---|---|---|
| Short timeouts | Ruby defaults are 60 s; start with 1 s to open, 5 s to read, 5 s to write | Tune from p99.9 of the real dependency |
| Circuit breakers | Semian; the breaker name includes the country, so one country's outage stays contained | Choose the breaker's scope with care |
| Know capacity | Little's law: 50 in progress at 100 ms = 500/s | More arrivals only add waiting |
| Monitor and alert | Latency, traffic, errors, saturation | - |
| Structured logs | Central, searchable, with a correlation ID | - |
| Idempotency keys | ULID: 48-bit time + 80 random bits | One system saw INSERT time fall 50% against random UUIDs |
| Reconcile | Compare own records with partners; store each mismatch as a typed anomaly | The safety net for everything above |
| Load test | Rehearse flash sales | - |
| Incident roles | Incident manager, support response manager, service owners | - |
| Retrospectives | What happened, what we assumed wrongly, how to prevent it | - |

> Source correction: the guide gives a 1 s write timeout. The post says 5 s for writes and 1 s for opening a connection.

A timeout on a payment is an *unknown* result, not a failure. Retry with the same key or query status; never create a new charge.

## McDonald's: event platform

Sources: guide [S]; McDonald's posts of August 2022, [part 1](https://medium.com/mcdonalds-technical-blog/behind-the-scenes-mcdonalds-event-driven-architecture-51a6542c0d86) (refused loading) and [part 2](https://medium.com/mcdonalds-technical-blog/mcdonalds-event-driven-architecture-the-data-journey-and-how-it-works-4591d108821f); search excerpts used.

- Broker: Amazon MSK (managed Kafka), one cluster per business domain in a region, autoscaled on metrics such as CPU by a workflow that also reassigns partitions.
- **Schema registry**: producers and consumers validate against it, and compatibility is checked between versions.
- **Language SDKs** carry validation, errors and retries, so teams cannot each get it wrong.
- **Event gateway**: outside producers call HTTP with authentication; the gateway publishes for them.
- **Standby store**: if the broker is unavailable, events go to a database and are replayed later. A secondary source names DynamoDB.
- Tools to fix bad events and run the clusters.

What to take: the platform is the contract (schema, SDK, gateway), not the broker. Two cautions. The standby path loses ordering, so consumers must tolerate old events arriving after new ones. And a write to the business database plus a publish is still two writes; use an outbox if they must agree (see sd-messaging-events). Autoscaling Kafka means moving partitions, which adds load just when load is high, so scale on a forecast.

## Amazon

Source: [High Scalability](http://highscalability.com/amazon-architecture) [V], undated and compiled from interviews with the CTO and an early engineer's blog, so it is second-hand and mixes periods. The storage side is in the [Dynamo paper](http://www.read.seas.harvard.edu/~kohler/class/cs239-w08/decandia07dynamo.pdf); see [classic-papers.md](classic-papers.md).

**Before**: one C++ application over large shared databases. For years the effort went into making the databases bigger. **Trigger, 2001**: the front end could no longer scale, and shared databases held back every team that touched them. **Change**: split the data into small parts, each behind a service that is the only way in. **Result at the time of the post**: hundreds of services, 100-150 of them called to build one page, over 55 million active customer accounts.

- **Teams match services**: at most 8-10 people, free to choose their tools, and they run what they build. Common ground is limited to a uniform way of calling services and incentives to use shared monitoring.
- **No direct database access by other teams.** This rule is what made independent change possible.
- **Consistency chosen per step.** Adding to a basket must always succeed, so it favours availability and repairs errors later. Submitting an order favours consistency, because payment, shipping and reporting read it at once.
- **Built rather than bought** messaging and other middleware: products worked up to some scale and then failed, and frameworks imposed their own patterns.
- **Measure, do not argue**: A/B tests settle design disputes. New work starts from a draft press release and goes backwards to the smallest design.
- Of outside web-service users, 70% chose REST and 30% SOAP.

Calculated: at 100 calls per page, if each is slow 1% of the time and all are needed, 63% of pages meet a slow one. That is why such a design needs timeouts, fallbacks and optional page parts.

**Does not transfer**: 100 services per page is a result of hundreds of services and teams. What transfers at any size is data with one owner behind an interface, and choosing consistency per operation. "Build it yourself" rested on gaps in products of that time; check whether they still exist.

## Zerodha: small team, own servers

Source: [Hello, World!, April 2020](https://zerodha.tech/blog/hello-world/) [V], written by the CTO. It is an overview and a statement of principles, not a design document.

A technology team of 30, started in mid-2013, inside a company of about 1,200. The broker carried 15-20% of India's daily retail trading, had about 1 million daily users, executed over 1 billion trades in the year to March 2020, and passed 7 million in a day that March.

| Part | Choice in 2020 |
|---|---|
| High-throughput services | Go |
| Back office | Python, and ERPNext for business processes |
| Data | Self-managed Postgres with hundreds of billions of rows, some MySQL, Redis on hot paths |
| Events | Kafka, also as the company-wide bus |
| Clients | Vue after leaving Angular; Flutter after native Android, Swift and React Native |
| Hosting | Own racks where the exchange lines end, plus AWS; Kubernetes only being tried |
| Logs | Elasticsearch stack; regulation requires several years of searchable logs |

Check the shape before being impressed by the total: 7 million trades over a 6.25-hour session is 311 per second on average. The hard parts are the market-open spike, hundreds of thousands of requests per second at peak, and fan-out (about 16 million ticks/s broadcast). Bandwidth stayed cheap because messages were trimmed byte by byte. Precompute, cache and broadcast; keep the ledger small and correct [R].

**How 30 people manage it** [V]: products belong to groups of two to four developers; there are no separate project managers; tools are open source and mostly self-hosted; most of the stack, including the trading platforms, has been scrapped and rewritten several times; feature freezes to rebuild are accepted. The CTO also credits luck.

**When it does not transfer**: the company was profitable, had no outside investors, and its management stayed out of technical decisions. Self-hosting almost everything needs people who can repair it, and physical lines bring physical faults: road works in Mumbai sometimes cut them. Outages are mentioned but not described, so this is weak evidence about reliability.

## Integration platforms (API of APIs)

Zapier and IFTTT let users connect services: a *trigger* in one app starts *actions* in others. The guide has only a diagram, credited to a paper comparing the two; the design notes here are [R].

```text
trigger (webhook or poll) → dedupe by event ID → load workflow version → map fields
   → action 1 → action 2 → ...   each step: stored input and output, retry, rate limit
```

- **Triggers**: prefer webhooks. Polling cost is accounts x frequency: 1 million accounts every 5 minutes = 3,333 calls/s, mostly empty.
- **Connector contract**: auth scheme, trigger, action, field schema, rate limits, versions. The connector catalogue is the product.
- **Credentials**: encrypted OAuth tokens with central refresh. Two workers refreshing one token at once can invalidate it, so take a lock.
- **Execution**: durable per-step state, at-least-once, idempotency key per run and step. Resume from the failed step.
- **Isolation**: one user's loop (A triggers B triggers A) or 100,000-row import must not delay others. Use per-tenant queues, loop detection and quotas.
- **Failure**: partner API changes and expired consent dominate. Alert the user, pause after N failures, allow replay.

## Others

Titles only unless noted.

| Company | Link | Why look |
|---|---|---|
| Tinder | [API gateway](https://medium.com/tinder/how-we-built-the-tinder-api-gateway-831c6ca5ceca), [testing platform](https://medium.com/tinder-engineering/phoenix-tinders-testing-platform-part-iii-520728b9537) | Gateway and experiments |
| Walmart | [transaction history](https://medium.com/walmartlabs/member-transaction-history-architecture-8b6e34b87c21) | Read model over orders |
| Agoda | [PriceAggregator](https://medium.com/agoda-engineering/priceaggregator-an-intelligent-system-for-hotel-price-fetching-part-3-52acfc705081) | Calling rate-limited suppliers |
| Grubhub | [cloud infrastructure](https://bytes.grubhub.com/cloud-infrastructure-at-grubhub-94db998a898a) | - |
| Alibaba | [real-time infrastructure](https://atscaleconference.com/videos/scaling-alibabas-real-time-infrastructure-for-global-shopping-holiday/) | Annual peak event |
| WeWork | [API specification workflow](https://engineering.wework.com/our-api-specification-workflow-9337448d6ee6) | Spec-first APIs |
| Zendesk | [infrastructure history](https://medium.com/zendesk-engineering/the-history-of-infrastructure-at-zendesk-part-3-foundation-team-forming-and-evolving-9859e40f5390) | Platform team growth |
