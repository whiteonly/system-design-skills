# Web-scale classics, 2006-2022

Tags: [V] the linked article was read in December 2026, [S] secondary, [R] recalled. Where a section is headed "[V] throughout", untagged facts come from the linked article. Lines starting "Calculated" or "Inference" are ours.

Most of these are High Scalability posts, which come in two kinds. **Guest posts by staff** (Salesforce, TripAdvisor) are first-hand. **Write-ups of interviews and talks** (the rest) mix the speaker's facts with the writer's opinion. All describe systems as they were then; none should be quoted in the present tense.

Contents: What they teach together, DataSift, ESPN, Google, Playfish, PlentyOfFish, Salesforce, TripAdvisor, Riot client, Riot API platform, eBay

## What they teach together

| Question | Evidence |
|---|---|
| How far does one big database go? | TripAdvisor: a table of over 1 billion rows stayed on one machine until write IOPS ran out. PlentyOfFish: one main database plus two for search |
| When do replicas stop helping? | Playfish: 12 read replicas failed under a 60% write load; two shards with one replica each fixed it |
| When does a page cache stop helping? | ESPN: personalised pages are one-to-one, so a shared cache no longer protects the database |
| Expire or push? | ESPN: with many servers, an expiry during a live game sends all of them to the database at once |
| How do you isolate tenants? | Salesforce: complete copies of the stack, with groups of copies sharing outer infrastructure |
| How do you run millions of customer rules? | DataSift: compile them together so that a shared condition runs once |
| Push work or pull it? | eBay: workers that pull took hours where pushed jobs took days |
| How do many teams share one program? | Riot: plugins with declared dependencies, state kept outside the UI |

## DataSift 2011: filtering a firehose

Source: [High Scalability, November 2011](http://highscalability.com/blog/2011/11/29/datasift-architecture-realtime-datamining-at-120000-tweets-p.html), from an interview with the CTO and chief architect. [V] throughout.

**Problem.** Resell slices of the full Twitter stream (250+ million tweets a day). Customers write filters in a small declarative language, and one filter may hold millions of terms, such as a celebrity's follower list.

**Scale, 2011**: 936 CPU cores, about 30 staff, four years of work, roughly 1 TB of enriched data a day, peak *delivery* of 120,000 tweets/s.

> Units trap: calculated, 250 million a day is 2,900/s arriving on average. The 120,000/s in the headline is output, after copying matches to many streams. Do not quote it as ingest.

**How filtering scales**

- A compiler places rules on nodes next to rules that share conditions. A shared condition is evaluated once per tweet and its result reused, while each customer still pays.
- Two independent dimensions. *Shards* split the rules: every shard sees the whole stream. *Replicas* inside a shard split the stream: each of N nodes takes 1/N of the tweets.
- So more rules means more shards, and one expensive rule means more replicas in its shard.
- Placement is recomputed at run time when latency crosses a threshold.

```text
tweet → every shard (different rules) → one replica in each (round robin) → merge matches → deliver
```

**Other choices**

| Choice | Reason |
|---|---|
| Copy partner datasets in-house instead of calling their APIs | Each tweet needs 5 lookups. Target under 100 ms each; an answer after 500 ms is dropped |
| 0mq between services | HTTP was too slow and needed too much code; Redis as a queue was faster but did not cope with the volume |
| Own hardware, cloud only for generating test load | Node-to-node network latency on AWS at that time |
| No ordering, no completeness, no counting | Being stateless is what makes the latency reachable. State moves to the customer's application |

**Pain they reported**: connection set-up was a main bottleneck, because each connect triggers authentication, load placement, billing and audit; that part was rewritten from PHP to multithreaded C++. Long-lived HTTP streams exposed network faults that ordinary REST calls had hidden. Real-time billing had to be built.

**Transfers to**: alert rules, ad targeting, fraud rules, any "many standing queries, one stream" problem. **Does not transfer** if consumers need every event in order. The business also depended on one supplier's licence, which is an architectural risk no diagram shows. The post gives per-server stream capacity as both 10,000 and 16,000; treat it as "about ten thousand".

## ESPN 2013: caching for live events

Source: [High Scalability, November 2013](http://highscalability.com/blog/2013/11/4/espns-architecture-at-scale-operating-at-100000-duh-nuh-nuhs.html), a write-up of two ESPN talks. [V] throughout.

**Scale**: peak 100,000 requests/s (the World Cup), a few hundred servers, a couple of dozen engineers. Java, Oracle, SQL Server, JMS brokers. Each sport had its own application and database, so a bad deploy for one did not take down another.

**Each kind of data has its own cache**

| Data | Method | Why |
|---|---|---|
| Scoreboard | Short TTL, request waits for fresh data | Accuracy first |
| Schedules, editorial | Long TTL, stale copy returned at once | Speed first |
| Live scores | Pushed over an open connection; one large server held 100,000+ sockets; fallback was polling every 30-60 s | Freshness for everybody |
| Shared query results | A rules engine finds the queries an update affects, reruns each once and sends results to all servers | Same answer for all users |
| Personalisation | 500+ GB in an in-memory grid: 7 servers with 96 GB each, hundreds of small JVMs per server to limit garbage-collection pauses | One-to-one data, no sharing |

**What broke.** An in-memory object cache expired by database triggers worked while the server count was small and predictable. Mobile traffic multiplied the servers, and each score change then caused a stampede of identical reads. They were moving to a push model: normalise the update, then persist it and send it to the cluster, both asynchronously.

**Personalisation** stored only identifiers (which team you follow). A composer joined those with the shared, cached team data, so six commodity servers handled tens of thousands of requests/s.

**Manual fallback as design**: staff could take over scoring by hand when a feed failed, and official figures overwrote most statistics each night. Fast-then-corrected is a good pattern wherever early data is provisional.

**Watch**: asynchronous persist plus asynchronous push means the cache can show something the database never stored. ESPN had a nightly correction; a ledger does not get one.

## Google's early architecture, about 2006-2008

Source: [High Scalability, undated](http://highscalability.com/google-architecture), compiled from Google papers and talks. [V] for what the post says; for mechanisms use the papers in [classic-papers.md](classic-papers.md).

The useful idea is the layering: products on top, shared infrastructure (GFS, MapReduce, Bigtable) in the middle, cheap machines below.

| Figure | Date | Note |
|---|---|---|
| About 450,000 servers | 2006 | Labelled an estimate |
| 200+ GFS clusters, the largest about 5 PB, up to 40 GB/s | Original post | Undated |
| 6,000 MapReduce programs | Original post | A later note on the same page says 10,000+, with 100,000 jobs and 20+ PB a day |
| 1 PB sorted in 6 h 2 min on 4,000 machines | Later update | Calculated: about 46 GB/s overall, 11.5 MB/s per machine |

**Lessons**

- A shared layer compounds: improve the file system and every product gains. Separate stacks per team do not add up this way.
- The platform lets less experienced engineers ship robust distributed programs, because failure handling is in the library.
- Run duplicate copies of slow tasks and keep the first to finish.
- Compress when CPU is idle and network or disk is the limit.
- Spend by value: better hardware for logs that must not be lost, cheaper for the rest.
- The post lists operation across data centres as unsolved at Google then. Spanner is the later answer.

**Does not transfer**: building your own. The post itself pointed readers without Google's resources to Hadoop; today the equivalent is a managed service [R].

## Playfish 2010: write-heavy social games

Source: [High Scalability, September 2010](http://highscalability.com/blog/2010/9/21/playfishs-social-gaming-architecture-50-million-monthly-user.html), from an interview with two senior engineers. [V] throughout.

**Scale**: 50 million monthly and 10 million daily players, ten games, hundreds of EC2 servers, about 100 servers per operations person. Games were free, so cost per player had to be very low.

**The shape of the load decides everything.** A rich client (Flash) held state and cached reads, so the server mostly received saves: 60% of master database work was writes, where a typical site is read-heavy.

| Tried | Result |
|---|---|
| Unsharded master with 12 read replicas | Performed poorly: replicas repeat every write and add no write capacity |
| Two shards, each a master with one replica | Performance problems on that game ended. Two weeks from start to production |
| One row per virtual item | Rows per player kept growing, so shards grew even with a constant number of players |
| One blob per player | One record per player, smaller index, more players in RAM |

**Cost of blob plus shard**: no ad-hoc indexes and no SQL sums. Aggregates are computed in the application or in batch.

**Optimistic client.** The client acts at once and saves in the background; the server checks that the action was legal. A save could take 3 seconds unnoticed. This works because friends play at different times. It fails for real-time shared worlds, or wherever a rejected action cannot be quietly undone.

**Bounded social graph.** A leaderboard among friends is small. One global board is a single hot structure for 50 million people. Changing the product removed the scaling problem.

**Also**: a brokerless message library, chosen over Thrift because its asynchronous messages make timeouts and errors explicit; services owned by teams with versioned interfaces. They launched the first game in five weeks with a design that could not scale, on purpose. Their rule was to ship without scaling but never ship a feature that scaling would later break.

They kept their own load balancer and key-value layer although managed ones had since appeared, because switching a system they understood was the larger risk. They said a fresh start would probably use the managed load balancer.

## PlentyOfFish: one person, few servers

Source: [High Scalability, undated, with later updates](http://highscalability.com/plentyoffish-architecture), from an interview and the founder's blog. [V] throughout.

A dating site with 45 million visitors and about 1.1-1.2 billion page views a month, run by one person: two web servers behind a hardware load balancer, three database servers, a CDN for 100+ million image requests a day.

Calculated: 2 million page views an hour is 556/s, which matches the quoted 500-600/s. Over a month the average is about 460/s.

**What carried it**

- The CDN took the large images. Those served locally were mostly under 2 KB and came from RAM.
- One main database, two for search. Reads were kept apart from writes, because mixing them caused locking, and paging when RAM was short.
- Denormalised read tables instead of joins, and few database calls per page. His warning was that 20 calls per page cannot be rescued.
- Little framework code, so a slow request was easy to trace. The trouble was nearly always blocking in the database.
- Sticky sessions: if a web server died, users logged in again. Acceptable there, wrong for a shopping basket.
- Ship an idea within a day, watch behaviour, remove it if use does not rise.

**The limit of the lesson.** Later notes on the page describe 512 GB of RAM in the core database and a move to a 250,000-IOPS storage array. Scale-up bought simplicity with increasingly expensive machines, and the page links a cost comparison that favoured scale-out. One operator is also one point of failure. The page is inconsistent about revenue ($6 million and $10 million a year), so do not quote it.

## Salesforce 2013: instances and superpods

Source: [guest post by a site reliability engineer, September 2013](http://highscalability.com/blog/2013/9/23/salesforce-architecture-how-they-handle-13-billion-transacti.html). [V] throughout unless marked.

| Unit | Contains | Purpose |
|---|---|---|
| Org | One customer, heavily customised, from 1 to millions of users | Tenant |
| Instance | A full stack: 10-40 app servers, an 8-node database cluster, search, file storage | A failure or upgrade affects one group of customers |
| Superpod | Several instances sharing load balancers, proxies, mail and storage network | Trouble in shared parts stays inside part of a data centre |

**August 2013**: 23 production instances (17 North America, 4 EMEA, 2 Asia-Pacific), 1.3+ billion transactions a day, peak 24,000 database transactions/s, 15,000+ machines, over 22 PB raw storage.

Calculated: 1.3 billion a day averages 15,000/s, so the peak is only 1.6 times the mean, provided both figures count the same thing. Per instance it is about 650/s. The company-wide total is not one database's load.

**Taking work off the database**, which everything passes through:

- *Cursor server.* Storing query cursors in the database made deletes expensive, and creating tables for them made schema changes expensive. A separate cache on two servers took over.
- *Fileforce.* Objects over 32 KB moved from the database to an in-house object store. Small ones stay in the database, and once 100 or more tiny ones accumulate they are bundled into one file with an offset, as Haystack does. The cost: the store can only be restored together with a matching database backup.
- *Search* served from local flash. They planned to remove the SAN, NFS and SPARC indexing chain in favour of Solr on the same hosts.

APIs were over 60% of application traffic. For a platform product the web page is the minority client.

**Multi-tenant tables.** As summarised in a [2009 post about Stack Overflow](http://highscalability.com/blog/2009/8/5/stack-overflow-architecture.html) [V], customers' custom tables were not real tables. All tenants shared one very wide table of organisation ID, object ID and several hundred generic value columns, interpreted by Salesforce's own layer; Oracle supplied transactions and locking. The reason was that creating databases and altering columns per customer locks and slows everyone. The price is writing your own indexing and query planning. Consider it only when customers define their own schema.

## TripAdvisor 2011: simple parts, late sharding

Source: [guest post by the VP of Engineering, June 2011](http://highscalability.com/blog/2011/6/27/tripadvisor-architecture-40m-visitors-200m-dynamic-page-view.html). [V] throughout.

**Scale**: 40 million monthly visitors, 200+ million dynamic pages a day, about 100 engineers in two dozen teams, about 125 machines per data centre.

| Tier | Size | Calculated average |
|---|---|---|
| Web | 64 stateless servers, 200M pages/day | 2,300/s, 36/s per server |
| Services | 40 machines, about 100 instances of 25 services, 700M+ requests/day | 8,100/s |
| Database | Postgres on 6 pairs, 700M+ queries/day | 8,100/s |
| Cache | 350+ GB memcached on the web servers | - |

**Decisions worth copying**

- **No joins across content types.** Members, reviews and media live in separate databases. Fetch reviews, collect member IDs, fetch those members in one batch, merge in code. Each type can then move to its own machine.
- **Shard late, and over-split.** The largest table passed a billion rows on one machine and was sharded only when tens of millions of changed rows a day reached the write IOPS limit. It became 12 tables on 2 machines. Growing to 3, 4, 6 or 12 machines means copying tables, with no change to the hash.
- **Coarse services**, shaped by how pages use them. A page makes 0 to about 12 calls of 2-15 ms each. Most services are smart caches in front of a database.
- **Rehearsed failover.** Two data centres, one read-write, the other in sync and read-only. They swapped roles every quarter, so the spare was known to work and maintenance had a slot.
- **Pools** of web servers chosen by cookie served both A/B tests and staged releases.

**Rewrites as strategy.** The members feature was rewritten as it went from tens of thousands to millions to tens of millions. They judged that designing for the last stage at the start would have been slower and worse.

**Rejected**: SANs and special hardware, a separate architect role, long-range design. **Watch**: two databases with no join also means no foreign key or shared transaction, so orphans must be handled in code. Their release culture accepted some bugs in exchange for speed; that suits reviews, not payments.

## Riot Games: League client as a desktop platform

Source: [Architecture of the League Client Update](https://technology.riotgames.com/news/architecture-league-client-update), by the architect; no date in the text, which describes 2015 as the present. [V] throughout.

**Trigger.** The 2008 client ran on Adobe AIR. It used too much memory to leave running, HTML5 had overtaken the platform, and a codebase built for one small team now had many teams colliding in it. They first tried hard to reorganise the old code, then accepted the known risk of a rewrite.

| Step | Design | What went wrong or was gained |
|---|---|---|
| A | All logic in JavaScript in an embedded Chromium | Asynchronous protocol handling swamped the UI code, and state in the UI meant it could not be unloaded. A survey found developers *less* productive than before |
| B | Local C++ services expose the game protocol as REST, with events over WebSocket | UI became ordinary web code. The whole UI can be killed and rebuilt from GET requests; what remains uses about 20 MB |
| C | Plugins: each a unit of ownership, test and release, with semantic versions and declared dependencies | Teams stopped editing the same files. A shared client-side object graph had to go, because teams reached into each other's data through it |
| D | Each plugin may choose its JavaScript framework | Even one framework version could not be imposed. Most still used the same one |

Developer satisfaction was up about 15% in the repeated survey and still climbing.

**Lessons**: keep canonical state out of the UI and the UI becomes disposable; a shared data model is coupling even without shared code; they kept the old network protocol so that two risky changes did not overlap. **Watch**: the post leaves visual consistency and independent deployment as open questions. For one team, steps C and D are pure overhead.

## Riot Games: API platform

Source: [Riot Games API deep dive](https://engineering.riotgames.com/news/riot-games-api-deep-dive), part 2 of a series, no date in the text. [V] throughout.

**Origin**: a response to outside sites scraping the platform. Existing API managers were considered and rejected in favour of Netflix's Zuul plus custom filters, to fit Riot's regions and partners.

```text
client → load balancer → Zuul (auth, limits, routing) → game services
                          ├─ rate limiter: one Lua script in Redis, under 2 ms on average
                          └─ metrics: in-memory queue → metrics service → Redis queue → MySQL
```

- **Rate limiting** in one round trip: a script does the check and update atomically, with a leaky-bucket-like method. Repeated violations blacklist the key.
- **Two limits per tier.** Example: 10 calls per 10 s and 500 per 10 minutes. Calculated, that is 1/s in a burst and 0.83/s sustained.
- **Metrics never block a request.** Failed submissions go back on the queue. Inference: the queue is in memory, so a crash loses what it holds. Fine for metrics, not for billing.
- **Configuration by file.** Proxies polled a REST service for keys and routes. As the data grew, queries slowed and large downloads failed on an unreliable internal network. The service now writes files to S3 in each region and proxies read the nearest copy. Inference: this also lets proxies keep reading configuration while the configuration service is down.
- **Regions**: Tokyo, Ireland and Northern California, each with its own proxies, limiter and Redis; metrics from all are stored in one California database. Inference: with a separate Redis per region, a key's limit is counted per region.

**Unfinished**: Hystrix circuit breaking never worked to their satisfaction and was not in production, which left connect and read timeouts as the guard against slow services. Several Netflix parts were later swapped for internal ones; the service-discovery replacement stayed compatible, so no change was needed. **Lesson**: adopt a library to start, but put an interface around it.

## eBay 2022: pull beats push for dependent jobs

Source: [eBay engineering, January 2022](https://tech.ebayinc.com/engineering/a-lightweight-distributed-architecture-to-handle-thousands-of-library-releases-at-ebay/). [V] throughout.

**Problem**: release 3,000+ libraries that depend on each other, where each must wait for its dependencies.

1. Build a dependency graph from the Maven files. Anything whose dependencies are released is ready.
2. Among ready items, first take the one that most others wait for. Otherwise a blocker may run last while workers sit idle.
3. Let workers pull.

| | Push: service starts one Jenkins job per library | Pull: long-running workers ask for the next library |
|---|---|---|
| Total time | 2-3 days | About 2 hours |
| Waste | Job scheduling could exceed the work; dependencies downloaded again on each node | Local dependency cache is reused |
| Fleet | Many nodes to keep healthy and monitor | One node running 20 jobs |

Calculated: 3,000 in 2 hours over 20 workers is about 48 seconds each. The gain came from removing start-up cost and idle time, not from adding machines.

**Generalises to** test suites, data collection and any fan-out of short tasks. **Not covered in the post**: what happens when a worker dies holding a task. Add a lease with a timeout and make the task idempotent. Counting direct dependents is a simple heuristic; with very uneven durations, use the longest remaining path instead [R].
