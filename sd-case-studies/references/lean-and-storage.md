# Lean architectures, database growth and own hardware

Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled.

Contents: Stack Overflow, Levels.fyi, Khan Academy, Figma, Canva (media metadata), Dropbox (early design, leaving S3, sync engine), Others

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

**The stages**, from a [September 2023 newsletter](https://newsletter.systemdesign.one/p/levels-fyi-google-sheets) that a Levels.fyi engineer reviewed before publication [S]:

| Stage | Setup | Reason to move on |
|---|---|---|
| 0 | Google Forms into Sheets: no interface, schema or admin tool to build | Needed a real site |
| 1 | Plain HTML and jQuery; Lambda turns Sheets into JSON on S3 | Sheets API limits, Lambda timeouts, no SQL |
| 2 | Node.js API on EC2 for spam checks, rate limits and duplicates; charts still computed in the browser | Salary data outgrew Sheets |
| 3 | Postgres on RDS for salaries, Metabase for analysts, five services | - |

A spreadsheet holds at most 10 million cells. They hit that and split data over many: sharding, with the usual bookkeeping. By then the site had 2.5 million unique visitors a month and 14 staff. Free cloud credits covered the first two years.

> Source note: five services behind a service mesh for 14 people is a fact about them, not advice. The article shows no need for it.

Use the pattern when data changes slowly, everyone sees the same data, it fits in a few MB, and staff need to edit it. Do not use it for personal data (the whole file is public), concurrent edits to one row, or anything needing transactions. The general idea, precomputed files on a CDN, scales almost without limit for reads.

## Khan Academy: rent the scaling, write the lessons

Source: [newsletter summary, March 2024](https://newsletter.systemdesign.one/p/khan-academy-architecture) [S]. A nonprofit that served 30 million students in April 2020, during distance learning.

- **Someone else serves the video.** YouTube carries it. Where a school blocks YouTube, the files come from S3 through the Fastly CDN: a free host plus an owned fallback for the known gap.
- Google App Engine and Cloud Datastore scale without a growing operations team. Every request passes the CDN; common queries, preferences and sessions sit in Memcache.
- The Python monolith became about 20 services in Go, for faster deploys, smaller failures and tuning per service. A service reaches another's data only through GraphQL.
- **How the rewrite stayed finite**: no added scope, no perfecting, each engineer on a product area, and decisions kept as short records (ADRs).

> Source note: the article tells the traffic peak and the rewrite as one story. As I recall, the rewrite began around the end of 2019 and took years, so the 2020 surge was met mainly by the old monolith on a managed platform behind a CDN [R]. Credit those for the surge, not the services.

**Does not transfer** when video access must be controlled or paid for, or when managed platform prices exceed the salaries saved [R].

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

> Source correction: a [2025 newsletter version](https://newsletter.systemdesign.one/p/postgres-scale) [S] lists federation and "vertical partitioning" as two steps and explains the second as moving *columns* into new tables. At Figma it was one step: groups of whole tables moved to their own database, as in the table above. The article also says the proxy supports transactions; that holds inside one shard only. It is useful on why replicas ran out: reads that cannot accept replication lag still go to the primary.

> Source note: the guide's "3 million monthly users" and "200% since 2018" are early figures and do not match the period of the sharding work. Do not quote them as current.

A later Figma post describes [replacing PgBouncer with their own pooler, PGKeeper](https://www.figma.com/blog/pgkeeper-building-the-bouncer-we-needed-for-postgres/), citing its single-threaded design [S].

## Canva: media metadata from MySQL to DynamoDB

Source: [Canva's engineering post, November 2022](https://www.canva.dev/blog/engineering/from-zero-to-50-million-uploads-per-day-scaling-media-at-canva/) [V]. The media service stores one record per photo or graphic (owner, status, metadata, where the files are), not the files. At publication: over 100 million monthly users, 25 billion user-uploaded media, 50 million more each day (579/s on average).

**What hurt on RDS MySQL, about 2017, near 1 billion media** [V]: schema changes took days, and with gh-ost still up to six weeks; MySQL 5.6 replication capped writes to the replicas; the volume was near its 16 TB limit of that time, and each enlargement added a little I/O latency; ext3 capped a table file at 2 TB; restarts needed downtime because the buffer pool had to be warm.

**Buying time first** [V]: often-changed metadata moved into one JSON column with a schema owned by the service; foreign keys removed; tables denormalised; repeated text such as bucket names shortened; fewer updates per import; finally simple sharding by media ID. That made the main request, loading by ID, fast, and "all media of this user" a query to every shard.

**The live migration** [V]

```text
create / update  → MySQL (truth) → "media 42 changed" → high-priority queue ┐
read of media 42 → MySQL         → "media 42 was read" → low-priority queue  ├→ worker: read 42 from MySQL primary,
scan, newest first, only while the low queue is nearly empty ───────────────┘            write DynamoDB if different
```

- **The message carries the ID, not the change.** The worker always copies the *current* row, so messages may repeat, arrive in any order or wait. No ordered log and no binlog parser were needed.
- **Hot data first.** Recent media get most reads, so copying what is created, changed or read took load off MySQL early.
- **Prove, then switch.** Dual reads with comparison; then reads from DynamoDB with MySQL as fallback for missing items. Lists by owner had to wait until the scan had finished, because a partial list looks complete.
- **Writes moved last**, using conditional and transactional writes to keep the old guarantees. The run book was rehearsed in development and staging, and a flag could return reads to MySQL within seconds. They report no downtime or errors, and lower latency (a chart, no figures).

**What it cost** [V]: a schema change or backfill is now a tested parallel-scan program; no ad-hoc SQL, so changes stream to a warehouse; composite index keys are built by joining strings by hand. It costs less than the RDS clusters did. Asked again, they would strongly consider hosted distributed SQL (Spanner, CockroachDB).

**Our reading** [R]: two workers can handle the same ID at once, and the one that read earlier may write later. Make the copy conditional on a version or update time. The flag covers reads; once writes go only to the new store, returning loses them unless you copy backwards, and the post does not say that they did.

**When it transfers**: almost all access is by ID, records rarely change, and new query types are rare. Figma, above, had the same size problem with relational queries and stayed on Postgres. The queue of IDs transfers to any store.

## Dropbox: the early design

Source: [newsletter summary, April 2024](https://newsletter.systemdesign.one/p/dropbox-architecture) [S]. Scale: 100,000 users, 9 engineers, millions of file syncs a day.

```text
client: watch folder → cut file into 4 MB blocks → SHA-256 each → local metadata database
   ├─ block service → S3               (bytes)
   └─ meta service → Memcached → MySQL (names, versions, log of edits)
block service --RPC--> meta service    (only the meta service touches the database)
notification service --open connection--> clients: "something changed"
```

- **Reads and writes are about equal.** Read-heavy advice (cache, replicas) buys less than usual, so the saving is in not sending bytes: only changed blocks travel, and interrupted transfers resume.
- **Bytes and metadata are separate services.** They differ in size, consistency needs and scaling, and the split makes it possible to replace S3 later without touching metadata.
- A log of edits, kept on both sides, tells a returning client what it missed.
- Notification servers form two levels, for scale. Clients back off exponentially when reconnecting, or a restart becomes a stampede.

> Source notes: identical blocks from different users were stored once. If the *client* can see that an upload was skipped, it learns that someone already has the file, so check ownership on the server or deduplicate per account [R]. The article names Server-Sent Events for notifications; I recall long polling in that period [R]. Its "ACID" list describes product wishes, not database guarantees.

Practice design: sd-storage, `file-sync-and-dedup.md`.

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
