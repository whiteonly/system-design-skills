# Lean architectures, database growth and own hardware

Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled.

Contents: Stack Overflow, Levels.fyi, Figma, Dropbox, Others

## Stack Overflow: what it really ran on

Source: [The Architecture, 2016 Edition](https://nickcraver.com/blog/2016/02/17/stack-overflow-the-architecture-2016-edition/) [V]. Older: [High Scalability, 2009](http://highscalability.com/blog/2009/8/5/stack-overflow-architecture.html) [V], a third-party write-up of the founders' posts.

A source guide contrasts the interview answer (microservices, sharding, event sourcing) with reality: a monolith on a few owned servers. One measured day, 9 February 2016:

| Metric | Per day | Average per second |
|---|---|---|
| HTTP requests at the load balancer | 209,420,973 | 2,424 |
| Page loads | 66,294,789 | 767 |
| SQL queries from HTTP requests | 504,816,843 | 5,843 |
| Redis operations | 5,831,683,114 | 67,496 |

Hardware: 9 primary web servers (plus 2 for development and meta), 4 SQL Servers, 2 Redis servers, 3 Elasticsearch, 3 for the tag engine, 4 HAProxy. Question pages rendered in about 23 ms on average. The author notes that one web server had carried the site during unplanned tests, and does not recommend it.

**Why it worked**

- Nearly all traffic is anonymous reading of small text pages.
- 2,424 requests/s over 9 servers is 269 each. It is modest work done efficiently.
- Performance was a feature: compiled .NET, hand-written SQL, layered caches.
- Large memory on SQL Server kept the working set in RAM.
- The team had rare depth in Windows, SQL Server and hardware.

**Where it started, August 2009** [V]: 16 million page views a month on two web servers (4 cores, 8 GB each) and one database server (8 cores, 48 GB), plus a fourth machine added for a sister site. ASP.NET MVC, SQL Server 2008, LINQ to SQL, with the web code calling the database directly. Search used SQL Server full text. 86% of traffic came from Google.

Calculated: 16 million a month is about 6 page views/s on average. By February 2016 it was 767/s, some 120 times more, still on a monolith and a relational database.

What they learned at the small stage:

- The database was the bottleneck about 90% of the time. Applications scale out, databases scale up, so keep state in the database and the web tier replaceable.
- Faster CPU cores improved typical query times almost linearly while data fitted in RAM.
- **Their named mistake**: copying part of Wikipedia's schema. Too many joins in key queries were costly even with the data in memory, and a painful refactor was needed.
- A network driver update turned new servers from twice as slow into twice as fast. Measure before blaming the design.
- Per-server commercial licences favour scale-up. Open source makes scale-out cheaper, so licensing shaped the architecture.
- At a handful of servers, networking gear (firewall, load balancer, switches) can cost more than the servers.
- The known weakness of one large database server was lack of redundancy.

**When it does not transfer**: the write-up itself notes there was little media and no large social graph. Hardware prices and the case for buying over renting are of 2009.

> Source note: "hand-written SQL" describes 2016. In 2009 the site used LINQ to SQL.

**Then it changed.** Teams moved to Azure in 2021-2023, and the public sites to Google Cloud before the data centre contract ended on 31 July 2025 ([part 1](https://stackoverflow.blog/2025/08/28/moving-the-public-stack-overflow-sites-to-the-cloud-part-1/) [V]; [The Great Unracking, December 2025](https://stackoverflow.blog/2025/12/24/the-great-unracking-saying-goodbye-to-the-servers-at-our-physical-datacenter/) [S]). Reasons included the site closing, test environments that did not match production, and code that assumed its own servers and low latency. After: Kubernetes, SQL Server on large VMs, managed Redis, Cloudflare.

> Source correction: "9 on-premise web servers" is a 2016 fact. Say "ran", not "runs".

Lesson: simple hardware and a monolith served one of the largest sites for over a decade. What aged was the coupling between code and infrastructure, not the monolith.

## Levels.fyi: Google Sheets as a backend

Source: [their post, February 2023, updated January 2024](https://www.levels.fyi/blog/scaling-to-millions-with-google-sheets.html) [V].

The detail that summaries drop: **users never read from Sheets.** A Lambda function turned the sheet into JSON files on S3, served by CloudFront. Browsers downloaded JSON and computed the charts. Sheets was the write store and admin screen; the CDN was the read path. It lasted about 24 months of growth, on a site with 1-2 million monthly visitors when the post was written.

```text
write: form → API Gateway → Lambda → append to sheet
read:  sheet → Lambda (scheduled) → JSON → S3 → CDN → browser does the maths
```

**What ended it**: JSON files of several MB slowing first load, Lambda timeouts, Sheets write limits, no SQL for analysis, and easy scraping. **Migration**: write to both; split the JSON and replace each part with an API; then move everything. Sheets was still in use beside Postgres in 2024.

Use the pattern when data changes slowly, everyone sees the same data, it fits in a few MB, and staff need to edit it. Do not use it for personal data (the whole file is public), concurrent edits to one row, or anything needing transactions. The general idea, precomputed files on a CDN, scales almost without limit for reads.

## Figma: Postgres growth

Source: [How Figma's Databases Team Lived to Tell the Scale, March 2024](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/) [V]; first-phase detail from the guide [S].

| Stage | Action | What it bought | What ended it |
|---|---|---|---|
| 2020 | One Postgres on RDS at the largest size (guide: r5.12xlarge to r5.24xlarge [S]) | Time | No bigger box |
| Next | Read replicas, PgBouncer, caching | Reads and connections | Writes still on one machine |
| By end of 2022 | About a dozen databases, split by table group | Separate capacity and failure | Tables of several TB and billions of rows: vacuum trouble, IOPS near RDS limits |
| September 2023 | First horizontally sharded table, about nine months' work | Continued growth | - |

Overall growth was nearly 100x from 2020.

**Horizontal design** [V]

- **Colos**: tables that share a shard key (user, file or organisation ID) and layout. Joins and transactions work inside one key.
- **Hash the key** to avoid hot shards from sequential IDs. The cost is inefficient range scans.
- **Logical before physical**: Postgres views imitate shards on one database and are rolled out by percentage. Overhead was under 10% in the worst load tests. Data moves only after behaviour is proven.
- **DBProxy**, a Go service: parses SQL, plans, routes, sheds load, hedges requests. It supports the subset of SQL that covered about 90% of queries, found by replaying real queries through a planner in shadow.
- **Given up**: atomic cross-shard transactions, and easy global unique indexes.
- First cutover: about 10 seconds of partial primary unavailability.

**Why not a distributed database?** CockroachDB, TiDB, Spanner and Vitess were considered. Each needed a risky move between stores and new operational skill, and there were only months of runway. The post says they would reconsider with more time. The decision was about the *deadline*, not about which is better.

Lesson: sharding late under pressure removes options. Track months of runway for the largest table: `(limit - now) / monthly growth`. A 3 TB table growing 8% a month reaches 6 TB in about 9 months (1.08^9 = 2.0).

> Source note: the guide's "3 million monthly users" and "200% since 2018" are early figures and do not match the period of the sharding work. Do not quote them as current.

A later Figma post describes [replacing PgBouncer with their own pooler, PGKeeper](https://www.figma.com/blog/pgkeeper-building-the-bouncer-we-needed-for-postgres/), citing its single-threaded design [S].

## Dropbox: leaving S3

Source: [Inside the Magic Pocket, May 2016](https://dropbox.tech/infrastructure/inside-the-magic-pocket) [V].

- Blocks of up to 4 MB, immutable, encrypted, named by SHA-256 of their content. Blocks collect in 1 GB buckets, and buckets in volumes replicated or erasure coded across machines.
- Each block is stored in at least two regions, copied within about a second.
- A **cell** is about 50 PB raw with one simple coordinating master. The master is outside the data path, so reads continue without it. Growth adds cells rather than a cleverer master.
- An index in sharded MySQL maps block to cell and bucket. Repair starts 15 minutes after a storage node goes silent.

**Why it worked**: multi-exabyte steady data, one narrow immutable API, and storage as the core of the business. Metadata and most other systems are different problems.

**Break-even thinking** [R]: at an illustrative $20 per TB-month, 1 PB is $20,000 a month, less than one or two engineers. At 500 PB it is $10 million a month, and a team is affordable. Below tens of petabytes, negotiate with the provider. The hidden cost is verification: scrubbing disks, checking indexes, testing repair.

## Dropbox: rewriting the sync engine

Sources: [Rewriting the Heart of Our Sync Engine, March 2020](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine) [V]; [Testing sync at Dropbox, April 2020](https://dropbox.tech/infrastructure/-testing-our-new-sync-engine) [V].

The old engine ran on hundreds of millions of machines, and its data model predated sharing. It could receive a file before its parent folder, so a real error looked the same as a normal passing state. The new engine, Nucleus, is written in Rust.

| | Old engine | Nucleus |
|---|---|---|
| Stores | Work still to do | Observations: three trees |
| Identity | Full path, so moving a folder became a delete and an add for everything in it | Permanent ID, so a move is one atomic update |
| Invalid states | Tolerated | Rejected at the protocol: no file without its parent |
| Concurrency | Threads anywhere, global locks, fixed timeouts | One control thread; I/O and hashing in pools |

**The three trees**: *remote* (the cloud), *local* (the disk) and *synced* (the last state on which both agreed). The third works like a merge base in version control:

```text
file in remote, not in local:
   not in synced → added remotely → download it
   in synced     → deleted locally → delete it remotely
```

Without the third tree these two cases look the same. Sync is finished when all three are equal, which is also an easy thing to assert. Any two-way sync needs this base.

**Testing by seed**: every random choice (starting files, scheduling, injected failures) comes from one seeded generator. Tens of millions of runs happen each night, and a failure is filed with its seed and commit, so it replays exactly. Even the default hash map had to be replaced, because its order was random.

| Suite | Covers | Cost or gap |
|---|---|---|
| CanopyCheck | The planner only: starts from one random tree, alters it to make the others, and shrinks failures to a minimal case | No I/O or timing; over 200 rounds counts as an endless loop |
| Trinity | The whole engine with disk, network and clock mocked; reorders replies, injects faults, simulates crashes | Cannot shrink failures easily; mocks can drift from reality |
| Trinity on a real file system | Operating system layer | About 10x slower; cannot check durability across a reboot |
| Heirloom | The real server protocol | About 100x slower than Trinity, less deterministic |

Equality of the trees is not a sufficient check: an engine that deleted everything would pass. Add rules such as "a file that exists only on the server must exist everywhere at the end".

Their conditions for a rewrite: incremental work is exhausted; the old system is deeply understood; the time is truly funded; slower features are accepted; the principles of the new system are clear. Lesson: a rewrite is justified when the *data model* is wrong. Slow or ugly code can be fixed in place.

**What transfers to a small team**: pass clock, random source, network and disk in as parameters, keep decisions in one pure function, and print the seed on failure. That is cheap at the start and very costly to add later. The full simulator pays off when state is hard to repair and clients cannot be fixed centrally. For an ordinary web service, a few property tests are enough [R].

Talks: [Scaling Dropbox](https://www.youtube.com/watch?v=PE4gwstWhmc), [SRE at Dropbox](https://www.youtube.com/watch?v=ggizCjUCCqE).

## Others

Titles only.

| Company | Link | Why look |
|---|---|---|
| Medium | [the stack behind 2.6 millennia of reading](https://medium.engineering/the-stack-that-helped-medium-drive-2-6-millennia-of-reading-time-e56801f7c492) | Mid-size content site |
| Evernote | [architecture digest](https://evernote.com/blog/a-digest-of-evernotes-architecture/) | Known for sharding by user, each shard self-contained [R] |
| Palantir | [Stack Overflow Enterprise on AWS](https://medium.com/@palantir/terraforming-stack-overflow-enterprise-in-aws-47ee431e6be7) | Hosting a vendor product with Terraform |
| New York Times | [games platform to GCP](https://open.nytimes.com/play-by-play-moving-the-nyt-games-platform-to-gcp-with-zero-downtime-cf425898d569) | Migration with zero downtime |
| Riot Games | [web-scale-classics.md](web-scale-classics.md) | Desktop client as plugins; API gateway and rate limiter |
| Splunk | [architecture](http://www.splunk.com/view/SP-CAAABF9) | Log indexing product |
