# Netflix

Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled. The Netflix tech blog refused automated loading, so much of this file is [S] or [R]. Two overview articles were read in full; both are second-hand compilations. Video encoding and delivery are in [video-pipelines.md](video-pipelines.md); push in [messaging-realtime.md](messaging-realtime.md).

Contents: Overall architecture, Press play step by step, Moving to AWS, API evolution, Java, Caching, Databases, Delivery pipeline, Resilience, Microservice dependencies, Others

## Overall architecture and tech stack

Two planes that barely touch. This split is the key to reading any Netflix post.

| | Control plane | Data plane |
|---|---|---|
| Runs on | AWS, several regions | Open Connect: Netflix's own CDN boxes at internet providers and exchanges |
| Does | Sign-in, browse, recommendations, playback authorisation | Sends video bytes |
| Scales with | Requests | Terabits |
| If it fails | Cannot start new titles | Client switches to another server |

Components named by two source guides [S]: Swift and Kotlin apps, React web; GraphQL between client and server; Zuul (edge proxy), Eureka (discovery) and Spring Boot; EVCache, Cassandra and CockroachDB; Kafka and Flink; S3 and Open Connect for video; Spark, Redshift and Tableau for analysis; Jenkins, Gradle, Spinnaker, Atlas, Chaos Monkey and PagerDuty for operations.

Read this as a catalogue across years. Some items (Hystrix, parts of the Netflix OSS set) are in maintenance and were superseded, including at Netflix [R].

The [360-degree view, November 2015](http://highscalability.com/blog/2015/11/9/a-360-degree-view-of-the-entire-netflix-stack.html) [V] is a link roundup by a CDN vendor's writer, not a Netflix document. Useful for dating: 69 million subscribers in 50 countries; Asgard (not yet Spinnaker) for deploys; Hystrix, Ribbon, Eureka and Zuul as the service kit; EVCache and Dynomite over Memcached and Redis. It lists tools without reasons or costs, so it cannot support a design choice.

Also listed: talk [Guide to Microservices](https://www.youtube.com/watch?v=CZ3wIuvmHeM&t=2837s).

### What happens when you press play

Source: [High Scalability, December 2017](http://highscalability.com/blog/2017/12/11/netflix-what-happens-when-you-press-play.html) [V], a book chapter for beginners that its author says merges sometimes contradictory sources. Then: 110 million subscribers, over 1 billion hours watched a week.

1. The client sends a play request to a playback service in AWS.
2. The service checks the licence for that title and place, and picks files for the device and network.
3. It returns URLs for up to ten Open Connect servers, chosen by the client's IP address and data from internet providers.
4. The client tests them, takes the best, and keeps testing while it plays.
5. If quality drops, it lowers the bitrate or switches server.

A [shorter retelling, November 2023](https://newsletter.systemdesign.one/p/how-does-netflix-work) [S] gives the same flow at 247 million subscribers and about 700 microservices, and adds why internet providers host the boxes: without them they would have to buy more capacity to carry the traffic. It says the CDN handles everything after play is pressed; step 2 shows that playback authorisation still runs in AWS.

So the control plane narrows the choice, and the client decides with what it can measure. Servers need not know about each other, and one failing affects only its own streams until they switch. This depends on owning the player: Netflix supplies the SDK even on televisions.

### Moving to AWS, and why the CDN went the other way

| Year | Step [V] |
|---|---|
| 2007 | Streaming starts from two adjoining own data centres; small own CDN at five US sites |
| 2008 | Database corruption stops DVD shipping for three days in August; the move to AWS begins |
| 2009 | Third-party CDNs replace the small one, freeing time for client logic |
| 2011-2012 | Open Connect is developed and launched |
| About 2016 | Last of the move out of its data centres, over eight years after it began |

The same company outsourced servers and brought delivery in-house. The test was the same: is this what we must be better at than others? General servers were not. Delivering known, large files to known subscribers was, and a CDN built for everybody could not use that knowledge.

**Do not copy the CDN step** without comparable egress. The article puts Netflix above 37% of peak US internet traffic, which is why internet providers would house its servers for free.

Elastic capacity made AWS cheaper per stream than its old data centres, according to the article. That compares against its own under-used hardware, not against every alternative.

> Source note: the article gives 36 million members in 50 countries for 2007. That fits several years later, not the launch year, so do not quote it with that date.

## Evolution of the API layer

| Stage [S] | Shape | Why it ended |
|---|---|---|
| 1 Monolith | One deployable | Release coupling, shared failure |
| 2 Direct access | Clients call each service | Chatty over slow networks; internals exposed; every client redoes aggregation |
| 3 Aggregation gateway | One layer joins several services per screen | The aggregation team became the bottleneck as domains multiplied |
| 4 Federated gateway | GraphQL router; each domain team owns its part of one schema | - |

Between 3 and 4 came per-client backends (next section). The recurring force is who owns the aggregation code. Each stage moves it: nobody → client → one central team → the domain teams.

**Federation costs** [R]: query planning and a hop per subgraph; one slow subgraph delays the whole response unless fields are nullable; N+1 loads need batching; schema changes need compatibility checks in CI; authorisation must be per field owner; cost limits on queries are mandatory.

**When it fits**: several client types, many domain teams, one connected data model. With two teams, a hand-written backend per client is cheaper.

## How Netflix uses Java

From the guide [S], a 2023 talk [How Netflix Really Uses Java](https://qconsf.com/presentation/oct2023/how-netflix-really-uses-java), and excerpts:

1. **Gateway era**: services in Java 8 behind a Zuul gateway, with fault-tolerant client libraries.
2. **Backend for frontend**: device teams wrote Groovy scripts on the server using RxJava, because a TV and a phone need different payloads; Zuul became a plain proxy. The cost: UI developers had to write server code, and reactive code is hard to debug.
3. **GraphQL federation**: Java services with the DGS framework on Spring Boot, exposing schema parts.

Later points [S]: the move from Java 8 to 17 is reported to have cut CPU use by about 20% without a rewrite; virtual threads (Java 21) reduce the case for reactive code. The [DGS documentation](https://netflix.github.io/dgs/advanced/virtual-threads) covers them [S]. Virtual threads help blocking I/O, not CPU-bound work, and in early versions could pin carrier threads inside `synchronized` blocks (addressed in JDK 24 [R]).

> Source note: the guide says *every* Netflix backend application is Java. "Predominantly Java" is safer; Python, Node.js and Go are also in use [R].

Lesson: runtime upgrades are often the cheapest performance project available. Measure one before designing a rewrite.

## Four ways Netflix uses caching

EVCache is a distributed layer over memcached, replicated between availability zones. Use cases from the guide [S], with the design consequence added [R]:

| Use | Example | If the entry is lost | Consequence |
|---|---|---|---|
| Look-aside | Service checks EVCache, then the backing service or Cassandra | Slower, still right | Size the backing store for a zone's cache failing, or shed load |
| Transient store | Playback session shared by several services | Session state is gone | Replicate; make the session restartable |
| Primary store | Home page precomputed nightly for each profile | No page until recomputed | Needs a fallback, such as a generic popular list |
| High-volume published data | UI strings and translations | Text missing | Push asynchronously; keep the last good version on clients |

The label "cache" hides four durability needs. Before calling something a cache, ask what happens if it is emptied now. If the answer is not "slower", it is a database and needs a recovery plan. Watch hit rate *per use case*, evictions, cross-zone replication lag, and backend load during a forced flush.

The guide opens with a 90-second attention span; treat it as product motivation, not a design parameter. See sd-caching.

## Databases by job

From the guide [S], with the reason each fits [R]:

| Kind | Netflix choice | Used for | Why |
|---|---|---|---|
| Relational | MySQL | Billing, subscriptions, tax | Transactions, audit |
| Distributed SQL | CockroachDB | Multi-region active-active, workflows | Strong consistency over regions, at a latency cost |
| Wide column | Cassandra | Viewing history, devices, user data; the usual default | High write rate, tunable consistency, no single leader |
| Key-value cache | EVCache | Home page, recommendations | Sub-millisecond reads |
| Analytics | Druid, Redshift, Spark, Iceberg on S3 | Events, reports | Columnar scans |
| Metrics | Atlas (in memory) | Operational metrics | Recent data, many dimensions |
| Objects | S3 | Media, logs, tables | Cheap and durable |

Netflix can afford many stores because platform teams run each one behind a common data-access layer. A ten-person company should not copy this table; one Postgres and an object store covers most of it.

> Source correction: the guide files Redshift and Druid with "columnar databases" and Cassandra as "wide-column". The names are confusingly close. Cassandra stores each partition's rows together and suits lookups by key; it is not a columnar analytics store.

The 2017 overview also names DynamoDB beside Cassandra, with data copied to all three regions so that any one can serve any member [V].

**Media database**: [NMDB post](https://medium.com/netflix-techblog/implementing-the-netflix-media-database-53b5a840b42a) (title only).

## Delivery pipeline

Stages named in the guide [S]:

```text
plan (Jira, Confluence) → code (mostly Java) → build (Gradle, plugins)
 → bake a machine image (AMI) → test, including failure tests
 → Spinnaker canary → Atlas metrics judged by Kayenta → PagerDuty
```

**Baked images**: servers are replaced, never patched, so rollback means running the previous image. Containers now play this role for much of the fleet [R].

**Automated canary analysis**: run the new version beside a *fresh baseline* of the old version with equal traffic, then compare metric distributions. Compare against new baseline instances, not long-running production ones, because warm caches and JIT make old servers look better.

**Sizing a canary** [R]: with a 0.1% error rate and 100 requests/s to the canary, 10 minutes gives 60,000 requests and about 60 expected errors, enough to notice a doubling. At 1 request/s you expect 0.6 errors and learn nothing. Low-traffic services need longer canaries or synthetic checks.

**Watch**: false-alarm rate of the canary judge, share of deploys rolled back, time from commit to full rollout. See sd-cloud-devops.

## Resilience culture

- **Chaos Monkey** terminates instances in working hours, so that handling failure is normal. It is safe only because services are stateless and redundant first. Breaking a system you know is fragile teaches nothing [R].
- **Regional evacuation** [V, 2017 overview]: three regions (Virginia, Oregon, Dublin), three zones in each. A region is failed on purpose every month, and traffic moves away in about six minutes. Data must already be in all three. This needs spare capacity: with three equal regions, each survivor's load rises by 50% [R]. The monthly drill is the part to copy; an untested failover is a guess.
- **Fallbacks by product value**: if personalisation fails, show popular titles. Decide the degraded page with product owners in advance.
- **Load shedding by priority**: prefetch requests are dropped before playback requests [R].

## Microservice dependencies

Source: [Microservices Lessons From Netflix, October 2023](https://newsletter.systemdesign.one/p/netflix-microservices) [S]. Only the free part was available: the reasons for the move and the first group of lessons. It covers the same ground as the talk [Guide to Microservices](https://www.youtube.com/watch?v=CZ3wIuvmHeM&t=2837s), which was not opened.

They left the monolith because faults were hard to find among many changes to one codebase, one machine could not grow further, and many parts could take everything down.

- **Availability multiplies.** A page that needs ten services, each up 99.9% of the time, is up 0.999^10 = 99.0%: over 7 hours of trouble a month instead of 43 minutes. Reliability work on each service cannot fix this; needing fewer of them can.
- **So name the critical services** and build a path that works with only those. Every other call gets a circuit breaker and a fallback, down to a static page.
- **Test the breaker.** Inject failures with artificial traffic. An untried fallback is another fault waiting.
- **Test combinations grow** faster than services, so testing the critical set alone is realistic where testing all combinations is not.
- **A shared gateway tends to become the next monolith.** Teams' client libraries run inside it, bringing their memory use, bugs and transitive dependencies. Keep logic out of it.

> Source correction: the article relies on exponential backoff against thundering herds. Clients that failed together also back off together, so add random jitter. It also calls calls between services "intra-service"; they are inter-service.

## Others

Titles only: [Hexagonal architecture](https://netflixtechblog.com/ready-for-changes-with-hexagonal-architecture-b315ec967749), [Simone simulation service](https://medium.com/netflix-techblog/https-medium-com-netflix-techblog-simone-a-distributed-simulation-service-b2c85131ca1b), [Scaling the global CDN, talk](https://www.youtube.com/watch?v=tbqcsHg-Q_o).
