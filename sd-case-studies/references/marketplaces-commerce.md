# Marketplaces, commerce and payments companies

Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled.

Contents: Uber (dispatch, 1,000 services, API layer, domains, stack), Lyft, Apple AirTag, Airbnb (phases, service types, page streaming), Shopify (pods, payment rules, flash sales), SeatGeek waiting room, McDonald's, Amazon, PayPal, Zerodha, Tinder, Integration platforms (Zapier), Others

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

## Lyft: nearby drivers, shared rides, map data

Source: [newsletter summary, April 2024](https://newsletter.systemdesign.one/p/lyft-engineering) [S], free part only. It compiles Lyft posts without dating them. The title gives 21 million users.

**Nearby drivers.** Positions live in a Redis cluster, split by small map cells.

| Option | Verdict |
|---|---|
| One shard per region | Big cities overload their shard |
| In-memory time buckets of active drivers, replaced every 30 s | Constant allocating and freeing |
| One sorted set per cell, scored by last report time | Chosen: silent drivers are trimmed by score and memory is reused |

```text
ZADD drivers:<cell> <now> <driver>                    # each report refreshes the score
ZREMRANGEBYSCORE drivers:<cell> -inf <now - 30s>      # drop the silent ones
HSET driver:<id> cell <cell>                          # which cell is current?
```

(Key names are illustrative.) The hash covers an awkward case: a moving driver stays in the old cell's set until that entry ages out, so check the hash before offering a car.

**Shared rides.** Riders match only if routes overlap, and the possible stop orders multiply with each rider. Requests are pooled for about 30 seconds, and until pickup a rider can still be *swapped* to a better route. The transferable idea: keep an assignment tentative until it becomes physical, which widens the matching window.

**Map data on the phone.** Road segments from OpenStreetMap are grouped by S2 cell, serialised in DynamoDB and served through a CDN. The app downloads the cells around the user, builds the road graph itself and keeps cells in SQLite to avoid repeat downloads. Weeks of driver GPS traces reveal roads missing from the map. Wi-Fi signals help where tall buildings reflect GPS.

> Source correction: the article says S2 is based on Geohash, and that Geohash level 5 is about a square kilometre. They are separate systems: S2 projects the sphere onto a cube and numbers cells along a Hilbert curve, while Geohash interleaves latitude and longitude bits. A 5-character Geohash is about 4.9 by 4.9 km (24 km²) at the equator, 6 characters about 0.7 km², and an S2 level 13 cell about 1.3 km² [R]. Check the cell size in the library before choosing a shard key. See sd-search-geo-bigdata.

Compare Uber above: also cells as the shard key, but indexing every car with its planned route, not only free ones.

## Apple AirTag: strangers' phones as the network

Source: [newsletter summary, January 2025](https://newsletter.systemdesign.one/p/how-do-airtags-work) [S], free part only. Its author says it may differ from the real implementation.

**Constraint**: a tag with a tiny processor and battery cannot afford GPS, Wi-Fi or a cellular radio. **Mechanism**: pairing creates an elliptic-curve key pair. The tag broadcasts only a public key over Bluetooth Low Energy, about every 2 seconds. A passing iPhone encrypts *its own* position and the time with that key and uploads the result. The owner's account holds the private key and decrypts.

So the tag never knows its location, and the server stores reports it cannot read. Ultra Wideband is for precise finding at short range.

**Transfer**: put the expensive work on devices that already pay for it, and use end-to-end encryption so that untrusted helpers are acceptable. **Does not transfer** without a huge installed base, because coverage *is* the product. A fixed broadcast key would let anyone follow the tag, so the real system rotates keys, and phones warn about unknown tags travelling with them [R]. Practice design: sd-interview, `location.md`.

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

## Airbnb: send the page head before the page is ready

Source: [newsletter retelling, September 2023](https://newsletter.systemdesign.one/p/what-is-critical-rendering-path) [S] of Airbnb's 2023 post.

**Problem**: the server built the complete HTML before sending any of it. The browser sat idle, and only then discovered the fonts, styles and scripts it had to fetch.

**Change**: send the page in three pieces over one response.

1. The `<head>`, at once. The browser starts downloading styles and scripts while the server is still working.
2. The visible body, with a loading state where data is not ready.
3. The data, last. Script in the page notices its arrival through a `MutationObserver` and puts it in the client's data store. This removes the extra request the loading state would have needed.

**Result**: first contentful paint improved by about 100 ms on every page.

**What it took**: page rendering split into three React parts in Node.js; response buffering switched off in nginx; Nagle's algorithm switched off in HAProxy. Any proxy or CDN that buffers undoes the gain silently, so test with the full production path and not only against the application server.

**Watch** [R]: the status code and headers go out with the first piece. An error or redirect found later can no longer change them, so do authentication, redirects and not-found checks before the flush.

**Does not help** when the whole page waits on one slow query and there is no useful head to send early.

> Source correction: the title's "$84 million saved in costs" was neither saved nor a cost. It multiplies Airbnb's $8.4 billion revenue by a 2007 Amazon finding that 100 ms costs 1% of sales. The measured result is the 100 ms.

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

## Shopify: what is specific to flash sales

A [2023 newsletter summary](https://newsletter.systemdesign.one/p/shopify-flash-sale) [S] presents most of the ten rules above as flash-sale tactics, at a stated 32 million requests a minute (533,000/s). It adds three things:

- **Refuse early**: rate limits and load shedding at capacity, with back pressure so that accepted work still finishes.
- **Fair queueing**: under overload, buyers who came first go first. Without it, aggressive retries win [R].
- **Isolate data, share compute**: shop data is split over shards that fail separately, while stateless workers are shared by all shards. One shop's sale can then borrow the common fleet.

> Source note: 32 million/min has no date or layer in the article. Beside this file's other figures (80,000/s in 2018; 8.2 million/s at the edge and 1.95 million/s at application servers in 2025) it says little until you know what was counted.

## SeatGeek: virtual waiting room

Source: [newsletter summary, December 2023](https://newsletter.systemdesign.one/p/virtual-waiting-room) [S], which cites an InfoQ talk. **Problem**: a concert goes on sale at a fixed second, and autoscaling reacts too slowly. **Action**: hold the crowd on a static page at the CDN and admit it at the rate the shop can take.

```text
before: CDN knows the zone is closed → static waiting page, no backend call
join:   browser → WebSocket → Lambda → DynamoDB: visitor token + arrival time
admit:  periodic "exchanger" swaps visitor tokens for access tokens, up to capacity
notify: DynamoDB stream → Lambda → browser (access token) and → CDN cache (zone state)
enter:  CDN checks the access token → sales pages
```

- **The gate runs at the edge.** When the zone is full, the CDN answers 429 from its own cache, so rejected visitors cost the backend nothing.
- Each concert is its own zone with its own capacity.
- The queue table is itself a hot spot. They split it over partitions and gather from all of them, which costs a read per partition to find who is next.
- Old queues disappear through a TTL.

> Source notes: (1) The "leaky bucket" described holds the access tokens of people inside and is full when the zone is full. That is a *concurrency* limit; tokens must expire, or people who walk away block the door. A leaky bucket in the usual sense limits the *rate*. Real designs want both [R]. (2) The article calls the CDN update a transactional outbox. Streaming a table's own changes is change data capture; it describes no separate outbox table.

**Watch** [R]: first come, first served rewards scripts and fast networks. A common fix is a random position for everyone present at opening, then arrival order. Bind tokens to a session so they cannot be resold. **Does not transfer** to demand that is merely high: a queue for ordinary traffic is an outage with a nicer page. The booking design behind the gate is in sd-interview, `commerce-and-money.md`.

## McDonald's: event platform

Sources: guide [S]; McDonald's posts of August 2022, [part 1](https://medium.com/mcdonalds-technical-blog/behind-the-scenes-mcdonalds-event-driven-architecture-51a6542c0d86) (refused loading) and [part 2](https://medium.com/mcdonalds-technical-blog/mcdonalds-event-driven-architecture-the-data-journey-and-how-it-works-4591d108821f); search excerpts used.

- Broker: Amazon MSK (managed Kafka), one cluster per business domain in a region, autoscaled on metrics such as CPU by a workflow that also reassigns partitions.
- **Schema registry**: producers and consumers validate against it, and compatibility is checked between versions.
- **Language SDKs** carry validation, errors and retries, so teams cannot each get it wrong.
- **Event gateway**: outside producers call HTTP with authentication; the gateway publishes for them.
- **Standby store**: if the broker is unavailable, events go to a database and are replayed later. A secondary source names DynamoDB.
- Tools to fix bad events and run the clusters.

- Events that fail schema validation go to a dead-letter topic, where a tool repairs them. Services cache the schemas ([newsletter, May 2024](https://newsletter.systemdesign.one/p/mcdonalds-architecture) [S]).

**Home delivery** [S, same newsletter]: hexagonal services (domain logic inside, brokers and databases behind adapters), serverless functions and an event bus, with orders in Redis backed by a relational database. A long order is a *paused workflow*: after validation it stores a callback token in a key-value table; when the driver is near, another function looks the token up by order and resumes it. Nothing polls in between.

- The headline is 20,000 orders/s under 100 ms. The article also gives about 64 million customers a day, which averages 741/s. At 20,000/s all of them would be served in 53 minutes, so read the figure as capacity.
- It credits a FIFO queue with exactly-once processing. Such a queue removes duplicate *sends* within a window; the consumer can still run twice, so keep loyalty points idempotent [R].

> Source note: the reference list also cites Taco Bell and FoodHub case studies, and the text does not say which step comes from whom. Do not quote the ordering flow as McDonald's own without checking. "The function waits" most likely means a workflow service waiting on a task token [R]; a plain function is billed while it waits and has a time limit.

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

## PayPal: actors instead of a thousand small machines

Source: [newsletter summary, December 2023](https://newsletter.systemdesign.one/p/actor-model) [S], based on PayPal's post about squbs, its framework on Akka.

**Before**: services on more than 1,000 virtual machines. More network hops added latency, deployment and monitoring were slow, and CPUs sat mostly idle. **Change**: actors. Each owns private state and a mailbox, handles one message at a time and borrows a thread only while it has work, so a few threads (in proportion to cores) serve very many actors. Consistent hashing sends a customer to the same server, which keeps that state in memory and skips a cache or database call. Supervisors restart failed actors. **Result as reported**: a billion transactions a day on 8 virtual machines.

> Source correction: read that as a billion *requests* to one application, not PayPal's payments. 1 billion a day is 11,574/s, or 1,447/s per machine: good, not magical. As I recall, PayPal's own post says "hits", and the company processed about 25 billion payments in all of 2023, some 68 million a day [R].

- **What did the work**: threads that do not block while waiting. Async I/O or virtual threads give much of the same gain with less to learn [R].
- **What it costs**: the article names the learning curve, race conditions and deadlocks. Also [R]: in-memory state is lost in a crash, because a restarted actor begins empty; adding a server moves customers; mailboxes grow without limit unless you add back pressure.
- **Fits** many independent stateful things: sessions, carts, devices, game rooms. For stateless request handling, look first for the symptom: idle CPUs while all threads are busy.
- Akka left its open-source licence in 2022; Apache Pekko is the open fork [R].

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

## Tinder: shards that follow the map

Source: [newsletter retelling, March 2024](https://newsletter.systemdesign.one/p/tinder-architecture) [S] of Tinder's engineering posts. 1.6 billion swipes a day (18,500/s on average), 26 million matches a day, about 500 services.

**Shard by place.** Equal grid squares would leave ocean shards empty and city shards overloaded. Tinder uses Google's S2 cells, numbered along a curve that keeps neighbours close, and stores people who are near each other in the same shard. A search within 160 km asks about three shards in parallel, then filters by preference.

**Hot shards follow the sun.** People in one shard share a time zone, so whole shards peak together, at different hours from others. Several shards chosen at random therefore share each physical server, which evens out its day. A cache absorbs hot reads and rate limits hold back hot writes.

**Moving a user is two writes**: add to the new place's index, remove from the old one. They are not atomic. Someone who switched city and switched straight back could end up listed in the wrong place, because the updates ran out of order. The fix is to send all changes for one user to the same Kafka partition, so they apply in order, with checkpoints to resume after a crash and a periodic job that repairs differences.

**Swipes** go to a stream. Workers check each like against a cache of earlier likes and announce a match over WebSocket. Rejected profiles go to object storage for later analysis, since nobody waits for them.

**Transfer**: random placement of many small shards works wherever load peaks by region. Ordering by key fixes races for one entity and not between two entities. Compare Uber dispatch above, which also shards by map cell but has positions that change every few seconds.

> Source note: closeness on the curve implies closeness on the map, but not the reverse. Two neighbours can be far apart in cell number, so a search must ask for the covering cells and never scan one number range.

## Integration platforms (API of APIs)

Zapier and IFTTT let users connect services: a *trigger* in one app starts *actions* in others. The guide has only a diagram, credited to a paper comparing the two; the general design notes here are [R].

```text
trigger (webhook or poll) → dedupe by event ID → load workflow version → map fields
   → action 1 → action 2 → ...   each step: stored input and output, retry, rate limit
```

**Zapier** as described in a [February 2024 newsletter](https://newsletter.systemdesign.one/p/zapier-architecture) [S]:

| Part | Choice |
|---|---|
| Web and logic | Nginx, Python with Django |
| Workflow definition | A rooted tree stored in MySQL. A step does not know its position; the engine decides what runs next |
| Execution | Celery over RabbitMQ. The message carries only the task ID and the worker loads the data. Workers run on Kubernetes |
| Scaling signal | CPU *and* number of ready messages. CPU alone misses workers that wait on partner APIs [R] |
| Throttling | Counts of in-flight tasks in Redis |
| Customer code | AWS Lambda |
| Session data of a run | A separate MySQL used as a key-value store, with looser consistency |
| History page | Result to S3, then an event to Kafka; an indexer fetches the object and fills Elasticsearch |

- **Schedule spikes**: many tasks are set for the same moment. Zapier adds jitter and does not promise an exact start time. Decide this at launch, because users come to rely on punctuality [R].
- The history path is a reusable shape: large body in object storage, pointer on the log, searchable copy built later.
- A task ID in the queue keeps messages small and data fresh. The row must be committed, and visible on the database that the worker reads, before the message arrives [R].

General design notes:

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
| Tinder | [API gateway](https://medium.com/tinder/how-we-built-the-tinder-api-gateway-831c6ca5ceca), [testing platform](https://medium.com/tinder-engineering/phoenix-tinders-testing-platform-part-iii-520728b9537) | Gateway and experiments; see also the Tinder section above |
| Walmart | [transaction history](https://medium.com/walmartlabs/member-transaction-history-architecture-8b6e34b87c21) | Read model over orders |
| Agoda | [PriceAggregator](https://medium.com/agoda-engineering/priceaggregator-an-intelligent-system-for-hotel-price-fetching-part-3-52acfc705081) | Calling rate-limited suppliers |
| Grubhub | [cloud infrastructure](https://bytes.grubhub.com/cloud-infrastructure-at-grubhub-94db998a898a) | - |
| Alibaba | [real-time infrastructure](https://atscaleconference.com/videos/scaling-alibabas-real-time-infrastructure-for-global-shopping-holiday/) | Annual peak event |
| WeWork | [API specification workflow](https://engineering.wework.com/our-api-specification-workflow-9337448d6ee6) | Spec-first APIs |
| Zendesk | [infrastructure history](https://medium.com/zendesk-engineering/the-history-of-infrastructure-at-zendesk-part-3-foundation-team-forming-and-evolving-9859e40f5390) | Platform team growth |
