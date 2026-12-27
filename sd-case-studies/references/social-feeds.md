# Social and feed products

Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled.

High Scalability posts are usually one writer's notes on a talk or interview. [V] there means the post says it, not that the company confirmed it.

Contents: Twitter/X (timeline, early growth, images, stack, ranking), Facebook and Threads, Instagram, Pinterest, LinkedIn, Reddit, Bluesky, Hashnode, Tumblr dashboard, Flickr, others

## Twitter: timeline fan-out

Source: [High Scalability, July 2013](http://highscalability.com/blog/2013/7/8/the-architecture-twitter-uses-to-deal-with-150m-active-users.html), second-hand notes on the talk [Timelines at Scale](https://www.infoq.com/presentations/Twitter-Timeline-Scalability) (QCon San Francisco 2012; its page has only an abstract).

**Load, 2012-2013** [V]

| Measure | Value |
|---|---|
| Active users | 150 million |
| Timeline reads, home and search | 300,000/s |
| Tweets written | 400 million a day: about 5,000/s average, 7,000/s at daily peak, over 12,000/s in big events |
| Timeline inserts | 30 billion a day, about 300,000/s |
| Time to reach 1 million followers | 3.5 s at p50, up to 5 minutes at p99 |
| Timeline service response | 5 ms median, 100 ms p99; p99.9 touches disk |

30 billion / 400 million = 75 inserts per tweet on average. The average is harmless. The skew is the problem.

**Mechanism** [V]: the write API queues the tweet and releases the client. Fan-out workers read the follower list and push the tweet ID into each follower's list in Redis, in pipelined batches of about 4,000 destinations. A list is capped at 800 entries and kept on three machines; a read uses whichever answers first. An entry is the tweet ID, author ID and 4 bytes of flags. Text and user data are fetched afterwards from separately cached services. Only users seen in about the last 30 days keep a list. Others are rebuilt from the graph and from MySQL on return.

**Tried first and dropped** [V]: building each timeline at read time with one large query.

**Search is the mirror image** [V]: a tweet is written to one in-memory index machine (plus replicas), and each query asks every shard. That costs about 100 ms per read, against tens of milliseconds for the home timeline. It is acceptable because far fewer people search. Put the expensive work on whichever operation is rarer.

**Where it breaks** [V]: one account had 31 million followers. Delivery could take minutes, so followers saw the same tweet minutes apart and a reply could land before the tweet it answered. Sorting by ID did not cure that. The answer was to stop fanning out the largest accounts and merge their tweets at read time, reported to save tens of percent of compute. The post describes this partly as current and partly as planned.

**Deciding push or pull per author**

```text
push cost per tweet      = followers_active x insert_cost
pull cost per read       = accounts_followed_that_are_pull x fetch_cost
```

At 300,000 inserts/s, one tweet to 31 million followers would occupy the whole fan-out tier for about 100 seconds. Choose the threshold from fan-out queue delay, not from a round follower count.

**Failure modes**: fan-out backlog (watch age of oldest queued job, p99 delivery time); inconsistent ordering between push and pull parts (merge on time-ordered IDs); deletes and blocks after fan-out (filter at read time, since the ID list is only a candidate list; Twitter applied country-specific filtering there [V]); memory growth from inactive users (evict and rebuild).

**Does not transfer** when follower counts are bounded, when reads barely exceed writes, or when every reader must see the same order.

## Twitter: early growth and MySQL

**About 2007, one database** ([High Scalability](http://highscalability.com/scaling-twitter-making-twitter-10000-percent-faster) [V]; the page is undated [year R], mixes several sources and carries later update notes). About 350,000 users, 600 requests/s, 180 Rails instances, one MySQL server with one read-only replica for reports.

- No monitoring existed at first, so bottlenecks were guesses. Graphs came before fixes.
- Most of the gain came from design: caching, denormalised friend-ID lists, and moving work to queues. The lead architect of the time credited a faster language with only 10-20%.
- Several queue systems were tried. One was dropped because nobody on the team knew how to repair it under pressure, which is a fair reason to reject any tool.
- About 90% of requests were API calls, so page caching was pointless; API responses were cached instead.
- Abuse caused outages: accounts adding 9,000 friends in a day. Per-user limits are a scaling feature.
- Later notes on the page say back-end work moved to Scala on the JVM, everything was held in RAM, and peaks reached 300 tweets/s.

**2011, the time-sharding trap** ([High Scalability, December 2011](http://highscalability.com/blog/2011/12/19/how-twitter-stores-250-million-tweets-a-day-using-mysql.html) [V], notes on a database team talk; the title says 250 million tweets a day). The earlier plan had been to partition by time, because requests cluster on recent data. That locality became the fault: the newest shard took nearly all traffic, older machines sat idle, and a machine with all its replicas filled up every three weeks, each time needing a new cluster and a timed cut-over.

The replacement, T-bird, spread tweets by Snowflake ID over MySQL using the Gizzard sharding layer, which did replication itself (MySQL's own replication and binary logs were off). Capacity then grew gradually. MySQL was judged unfit for generating IDs and for the graph. Cassandra, Hadoop and Vertica took fast writes, batch and analytics.

Lesson: time locality is good for caches and retention, and bad as the *only* shard key. Use a spread key across shards and time inside a shard. Much of this stack was later replaced by Manhattan, an in-house key-value store [R].

## Twitter: images and on-demand variants

Source: [High Scalability, April 2016](http://highscalability.com/blog/2016/4/20/how-twitter-handles-3000-images-per-second.html) [V], notes on a talk.

**Before, 2012**: the image travelled inside the tweet request, through every service. A failure at 95% restarted the whole upload. All sizes were made up front and kept for good, even for some deleted tweets, and adding a size meant backfilling everything.

**After, 2016**

1. Upload is its own endpoint and returns a media ID. Later calls pass only the ID.
2. Uploads are resumable: open a session, append numbered segments, finalise. For files over 50 KB, failures fell 33% in Brazil, 30% in India and 19% in Indonesia.
3. The original is kept until deleted. Resized variants expire after 20 days and are regenerated on request behind the CDN.

| Policy for variants | Storage growth a day | Resize machines per data centre |
|---|---|---|
| Keep all | 6 TB | Not given |
| Generate on every miss, store none | 1.5 TB | 150 |
| Keep 20 days | Slightly above 1.5 TB (nearly 4 TB saved) | About 75 |

About half of requested images were at most 15 days old. The expiry was credited with saving $6 million in 2015. **Rule**: store what cannot be recreated, expire what can, and set the expiry from the measured age of requests.

**Format**: WebP was about 25% smaller but poorly supported at the time. Progressive JPEG won: 60% slower to encode, but p95 load time fell 27% and load failures 74% in an ongoing test. Client support has changed since, so re-test formats.

> Source note: the post says 3,000 images "(200 GB)" per second. That is 67 MB per image, which is implausible. Quote the 3,000, not the 200 GB.

## Twitter 1.0 stack and 2012 against 2022

Stack before the 2022 acquisition, as listed by the source guide [S]: Swift, Kotlin and a PWA on clients; React and Redux on the web; Finagle services on Mesos; Pelikan and Redis for caching; Manhattan, MySQL and PostgreSQL for storage.

What changed over the decade [R]:

| Area | About 2012 | About 2022 |
|---|---|---|
| Application | Rails monolith being split | Large set of JVM services, GraphQL API layer |
| Timeline | Reverse chronological, push fan-out | Ranked, mixes accounts not followed |
| Scheduling | Mesos adoption | Mesos, with a Kubernetes migration under way |
| Storage | Sharded MySQL, Redis | Manhattan, with MySQL and Postgres for some uses |
| Work per read | Look up a list | Retrieve, score and filter candidates |

The last row matters most. Moving from chronological to ranked shifts cost from write time to read time, and changes the scaling unit from memory to compute. The infographic has no explanatory text, so treat this table as recalled context.

## Twitter: For You ranking

Sources: the [engineering post, 2023](https://blog.x.com/engineering/en_us/topics/open-source/2023/twitter-recommendation-algorithm) (search excerpt only; page refused loading) and the [code repository](https://github.com/twitter/the-algorithm).

1. **Candidate sourcing**: about 1,500 posts from a pool of hundreds of millions [S]. In-network posts supply about half [V, repository]; the rest come from graph and embedding retrieval.
2. **Light then heavy ranking**: the heavy ranker is a neural network of about 48 million parameters predicting several engagement types [S].
3. **Filtering and heuristics**: visibility, author diversity, in/out-of-network balance, feedback fatigue, dedupe.
4. **Mixing**: interleave ads and follow suggestions.

The "1.5 seconds" latency in the guide's title is from a secondary source; it was not confirmed. The funnel is the reusable part: each stage handles fewer items with a costlier model. Budget it: 1,500 items at 1 ms each is 1.5 s serially, so scoring must be batched. Published code also lacks trained weights and data [R], so it explains structure, not behaviour. See sd-ml-systems for ranking design.

Also listed: [ad platform](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2020/building-twitters-ad-platform-architecture-for-the-future.html) and [ads pacing](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2021/how-we-built-twitter-s-highly-reliable-ads-pacing-service) (titles only).

## Facebook: cache, graph and photos

Three papers describe the core. Mechanisms are in [classic-papers.md](classic-papers.md).

- **[Memcache, 2013](https://cs.uwaterloo.ca/~brecht/courses/854-Emerging-2014/readings/key-value/fb-memcached-nsdi-2013.pdf)**: look-aside cache serving over a billion requests per second [V].
- **[TAO, 2013](https://cs.uwaterloo.ca/~brecht/courses/854-Emerging-2014/readings/data-store/tao-facebook-distributed-datastore-atc-2013.pdf)**: a graph-aware cache over MySQL; 99.8% of requests are reads [V].
- **[Haystack, 2010](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Beaver.pdf)**: photo store aiming for at most one disk operation per read [V].

The sequence teaches something. A generic look-aside cache left every client responsible for invalidation and for whole-list fetches. TAO moved those rules into the service because the data had one dominant shape, objects and typed edges. Build a specialised layer only after the shape is proven.

## Threads (Meta, 2023)

Source: [Meta engineering, December 2023](https://engineering.fb.com/2023/12/19/core-infra/how-meta-built-the-infrastructure-for-threads/) [V].

100 million sign-ups in five days. Enabled by: a multi-tenant key-value store (ZippyDB) resharded *before* launch by mapping keys to many logical shards; a serverless queue platform that delayed non-urgent work; capacity pools that could be shifted by configuration. The unexpected load was new users asking to follow everyone they followed on Instagram. It was absorbed as asynchronous work with rate limits that protected the social graph store.

Lesson: at launch, the dangerous load is often the onboarding side effect, not the core request.

## Instagram

Sources: [What Powers Instagram, 2011](http://instagram-engineering.tumblr.com/post/13649370142/what-powers-instagram-hundreds-of-instances), [High Scalability, 2011](http://highscalability.com/blog/2011/12/6/instagram-architecture-14-million-users-terabytes-of-photos.html), talk [Scaling Instagram Infrastructure](https://www.youtube.com/watch?v=hnpzNAPiC0E).

**Early design, December 2011** (High Scalability's digest of Instagram's own post [V]): 14 million users in just over a year, 150 million photos by August, three engineers, over 100 EC2 instances.

| Part | Choice |
|---|---|
| Web | 25+ Django servers, CPU-bound; TLS ends at the load balancer |
| Main data | 12 PostgreSQL primaries, 12 replicas in another zone, PgBouncer for pooling |
| Feeds, sessions | Redis, with replicas doing the disk dumps because dumping on the primary was too heavy |
| Photos | S3 and CloudFront |
| Async work | Gearman with about 200 Python workers: cross-posting, notifications, feed fan-out |

The hidden limit was disk seeks on network storage, so the working set had to fit in memory. A replica starts with a cold page cache, so they managed which data was in memory around a failover. That check is still worth copying. Their stated rules: keep it simple, do not rebuild what exists, prefer proven tools. This suits a small team with one main object type. It says little about products with heavy joins or strict transactions.

**Sharded IDs** (post read via search excerpts [S]): 64 bits = 41 bits of milliseconds since a custom epoch + 13 bits logical shard + 10 bits per-shard sequence. Generated inside Postgres, so there is no ID service to run.

```sql
-- shape of the calculation; 13 + 10 = 23 low bits
id := (now_ms - epoch_ms) << 23;
id := id | ((user_id % logical_shards) << 10);
id := id | (nextval('shard_7.media_id_seq') % 1024);
```

Check: 2^41 ms = 69.7 years. (The original post says 41 years, a slip that some copies repeat.) 13 bits gives 8,192 logical shards; 10 bits gives 1,024 IDs per shard per millisecond. Thousands of logical shards map to a few machines, so growth means moving whole shards, never rehashing rows.

Watch: clock steps backwards produce out-of-order or duplicate IDs; IDs reveal creation time.

### Instagram: later scaling, processes and continents

Source: [newsletter, June 2024](https://newsletter.systemdesign.one/p/instagram-infrastructure) [S]. Only the free part was available, and its performance chapter is cut off. The source gives no dates for these changes.

**More users per server.** Python runs one process per core-bound worker because of its global lock, so memory limits how many processes fit. Two levers: rewrite stable, heavily used functions in Cython or C++, and move objects from private to shared memory when one copy is enough. Deleting unused code also frees memory, since every process loads it.

**Feed data by continent.** One Cassandra cluster across the world makes quorums cross oceans. They run one cluster per continent holding that continent's users, plus a single replica in another region for disasters. Reads stay local; a regional failure is survived with extra latency.

**Finding and moving a user's data**: a placement service, Akkio, sits beside the path.

```text
app ─► Akkio proxy ─► location cache ─(miss)─► small location table, copied to every region
app ◄─ cluster for this user (kept by the app) ─► app then reads that cluster directly
proxy also counts accesses per user and region; past a threshold, the data moves
```

- The lookup costs about 10 ms, and its result is remembered.
- The location table can be replicated everywhere because it is small. The user data cannot.
- The threshold stops a holiday from moving someone's data twice.

**Transfer**: worthwhile when each record is used mostly from one place and full replication is too expensive. With two regions and modest data, replicate everything instead. Remembered locations go stale after a move, so the old cluster must reject or redirect [R].

## Pinterest: sharding by hand

Source: [High Scalability, April 2013](http://highscalability.com/blog/2013/4/15/scaling-pinterest-from-0-to-10s-of-billions-of-page-views-a.html) [V], notes on a talk by two of its engineers; also a [May 2012 update](http://highscalability.com/blog/2012/5/21/pinterest-architecture-update-18-million-visitors-10x-growth.html) [V] and a [talk](https://www.youtube.com/watch?v=jQNCuD_hxdQ&list=RDhnpzNAPiC0E&index=11).

**The trap**: by September 2011 the team ran MySQL, Cassandra, Membase, Memcached, Redis, MongoDB and Elasticsearch at once. It had three engineers, and traffic doubled every six weeks. Each store failed in its own way. They cut back to MySQL, Redis, Memcached and Solr and grew by adding more of the same.

| | Sept 2011 | Jan 2012 | Oct 2012 |
|---|---|---|---|
| Engineers | 3 | 6 | 40 |
| Web + API servers | 16 + 2 | 90 + 50 | 180 + 240 |
| MySQL primaries | 5, split by function | 66 | 88 |
| Redis / Memcached | 10 / 8 | 59 / 51 | 110 / 200 |
| Other stores | Cassandra, Membase, MongoDB, Elasticsearch | Solr | Solr |

**Why not automatic clustering**: the cluster manager runs the same code on every node, so its bugs hit all of them; this took the site down four times. They met stuck rebalances, load piling on one node, and a new secondary that took over at about 80% copied and lost the remaining 20%. They preferred data that does not move by itself.

**ID layout**: 16 bits shard, 10 bits type, and the rest for a per-table auto-increment ID. The ID *is* the location, so no lookup service is needed (a lookup would have added a query of about 3 ms). Eight servers x 512 databases = 4,096 virtual shards at first, of 65,536 possible. New users go to a random open shard, and their boards and pins stay with them, so a profile page reads one shard.

```python
LOCAL, TYPE = 36, 10                              # top 2 bits spare, see note
def shard_of(i):  return (i >> (LOCAL + TYPE)) & 0xFFFF
def type_of(i):   return (i >> LOCAL) & 0x3FF
def local_of(i):  return i & ((1 << LOCAL) - 1)   # 68.7 billion rows per type per shard
```

> Source correction: the 2013 notes give no width for the local ID, only "the rest", which implies 38 bits. Pinterest's own later post, from memory, uses 36 and leaves 2 spare [R]. Spare high bits also avoid signed-integer trouble.

**Objects and mappings** [V]: an object row is a local ID plus a versioned blob; a relation is a separate table such as `user_likes_pins`, with its reverse stored too. New fields need no table change, and old blobs are upgraded when read. A new index is a new table that is filled and later dropped.

**Splitting a shard** [V]: attach replicas, switch the application's shard map to them, let the old primary replicate the last writes, then cut the link.

**Migration** [V]: joins were removed first, then nearly every query cached, then data copied (500 million pins, 1.6 billion follower rows) while writes went to both systems. Planned at 2 months, it took 4-5, under a feature freeze, with several re-runs because users found missing boards. Budget for the copy and its verification, not only the shard code.

**One exception** [V]: the user table stays in a single large database, because unique names and emails need one place to check.

**What came next** [V]: every app server held connections to every cache and database, reaching 30,000 on memcached. Putting a service in front of each data type cut the clients to about 30 machines.

**Cost figures, 2012 update** [V]: 12 employees in December 2011; 18 million visitors in March 2012; 410 TB in S3; EC2 at about $52 an hour at peak and $15 at night, after cutting instances by 40%. Shards were split at 50% full, which leaves room to do it calmly.

**Cost**: no cross-shard joins or foreign keys, and no transactions across shards; the application does joins; a virtual shard can move between hosts but an object can never change shard.

**Has it aged?** Partly. Managed distributed databases are far more mature than in 2011, so "clustering is too risky" needs re-testing. "Few technologies, well understood" has held up.

Also listed: [action counting for ads](https://medium.com/@Pinterest_Engineering/building-a-real-time-user-action-counting-system-for-ads-88a60d9c9a) and [following and interest feeds](https://medium.com/@Pinterest_Engineering/building-a-dynamic-and-responsive-pinterest-7d410e99f0a9).

## LinkedIn

Source: [A Brief History of Scaling LinkedIn, 2015](https://www.linkedin.com/blog/engineering/architecture/brief-history-scaling-linkedin) [V].

- 2003: one application, "Leo", did everything. The member graph and search left first, because they had different resource needs (memory-bound graph, Lucene index).
- Over 150 services by 2010, over 750 by 2015.
- Mid-tier caches were added, then many were *removed*, because invalidation across a deep call graph became unmanageable. Caching closest to the data proved easiest to reason about.
- Kafka came from replacing many point-to-point pipelines with one log; over 500 billion events a day in 2015.
- In late 2011 "Inversion" paused features to fix tooling and deployment.
- "Super blocks": one API in front of a group of services, to limit fan-out per client. Uber later did something similar with domains.

Also listed: [presence platform](https://engineering.linkedin.com/blog/2018/01/now-you-see-me--now-you-dont--linkedins-real-time-presence-platf) (see messaging-realtime.md).

**After 2015** ([newsletter retelling, October 2023](https://newsletter.systemdesign.one/p/scalable-software-architecture) [S], 930 million members): the stages above, then copies of the data in several data centres with users sent to a near one, and a move from JSON to Protocol Buffers between services once serialisation became a bottleneck. JSON over HTTP had been the right start, because it let teams decouple. The binary format came when measurement showed the cost.

> Source correction: the retelling presents caching as simply the right choice. LinkedIn's own 2015 history says many mid-tier caches were later removed.

### LinkedIn: one platform for member settings

Source: [Building member trust through a settings platform, May 2019](https://engineering.linkedin.com/blog/2019/05/building-member-trust-through-a-centralized-and-scalable-setting) [V]. Written while the migration was still in progress, so the results are expectations.

**Problem**: hundreds of settings (visibility, use of data, email frequency). The old service stored a simple value per member. Teams that needed more, such as a setting per member *and* group, built their own stores. A new setting took about five weeks, two of them real work, and about 50 were added a year. That is around 100 developer-weeks a year.

**Design**

- **Values and definitions are separate.** Values live in Espresso, LinkedIn's key-value store: a target of 600,000 queries/s and over 2 million values/s with batches. Definitions live in Oracle, because questions like "which settings are children of this one?" are relational. They change rarely, so an in-memory cache sits in front.
- **Settings have parents.** Turning "all email" off makes every child act as "never" while its own value is kept, so turning it on again restores the choices. Each definition has both a *default* value (never set) and an *off* value (parent is off).

```text
effective(s) = off_value(s)           if any parent is off
             = stored(s)              if the member chose one
             = default_value(s)       otherwise
```

- **Definitions are data, with review.** The old path needed code changes, which was slow but gave history and approval. The new one keeps both: drafts, approval, numbered versions, and old versions marked deprecated, never deleted.

**Migration**: first *federate*: the new service takes every call and passes it to the old stores. Then move the callers, then the data, then switch off the old services. In May 2019 it was in the first phase.

**Left open**: offline and stream readers were not served yet, and *enforcing* a choice in every product was named as future work. Storing consent is not the same as obeying it.

Transfers to: feature flags, notification preferences, entitlements. For a small product, one table keyed by (entity type, entity ID, setting) and definitions in code is enough; the platform pays when many teams each build their own.

## Reddit: core architecture

Core, from a guide that says details may be out of date [S]: Fastly CDN → load balancer → a Python monolith being broken into Go services; GraphQL, federated from 2021 with Go subgraphs added in 2022; Postgres for the core model behind memcached; Cassandra for many newer features; Debezium change capture for replication and cache consistency; RabbitMQ for deferred work such as votes; Kafka for safety checks; Kubernetes on AWS, with Spinnaker, Drone and Terraform.

**Why votes are asynchronous**: a vote touches scores, hot listings, karma and anti-abuse checks. Accept it, queue it, and let the counter be briefly wrong.

> Source correction: the guide presents "Domain Graph Services" as the general name for federated subgraphs. DGS is Netflix's term and framework; the general term is *subgraph*.

**Media metadata store** ([InfoQ summary, 2024](https://www.infoq.com/news/2024/03/reddit-metadata-s3-postgres/) [V]): metadata scattered over many systems was unified in Aurora Postgres, used as a key-value store with JSONB and no joins. Range partitions on the increasing post ID keep recent index pages in memory. At 100,000 requests/s: p50 2.6 ms, p90 4.7 ms, p99 17 ms. Postgres was chosen over Cassandra for ad-hoc debugging and query flexibility. Migration was dual write, backfill, dual read with comparison, gradual cutover.

Lesson: when access is recent-heavy, partitioning by a monotonic ID is a cache-locality technique, not only a retention one.

**Lists and votes** ([newsletter, July 2025](https://newsletter.systemdesign.one/p/reddit-architecture) [S]; only the free part was available, and it describes an earlier period without dates):

- A listing is a cached array of post IDs with their rank, computed by workers when posts or votes arrive and never by sorting the posts table on a page view. Popular lists are also kept in Cassandra so that they survive a cache loss.
- Many workers changing one list must not overwrite each other, so each read-change-write took a ZooKeeper lock. At peak, workers spent their time waiting for locks and votes sat in the queue for *hours*. Adding workers made it worse.
- **Fix**: split the vote queue by subreddit ID modulo N. Workers on different queues rarely want the same lock, and the same number of workers kept up.

**Transfer**: when more consumers slow a queue down, look for a shared lock and partition the queue by whatever is being locked. Two limits: one huge subreddit still fills one queue, and a list that spans subreddits, such as a front page, is still touched from several queues. A changed N also needs a drain or a hand-over.

Reddit's 2023 outage is in [incidents-reversals.md](incidents-reversals.md).

## Bluesky: public data, separate indexes

Source: [newsletter, January 2025](https://newsletter.systemdesign.one/p/how-does-bluesky-work) [S], written from the team's documentation. The main walkthrough was free; the ending was not. Official names are added in brackets [R].

Bluesky is one application on an open protocol, AT Protocol. The aim is that no single operator controls identity, data, feeds and moderation at once.

| Part | Job |
|---|---|
| Data server [PDS] | Holds each user's repository in its own SQLite file, plus media; signs users in; proxies their requests |
| Crawler [relay] | Subscribes to all data servers over WebSocket and merges their changes into one stream. It keeps no index |
| Index server [AppView] | Consumes the stream, counts likes and followers, builds timelines. Go, ScyllaDB, Redis |
| Feed generators, labellers | Separate services on the same stream, which others may run |

**The key rule**: a user writes only to their own repository. A like is stored with the person who liked, a follow with the follower. So no write crosses servers, a repository can move to another host, and every total ("how many likes?") is *derived*, like a search engine counting links. An index can be rebuilt from the repositories.

- **A feed returns only post IDs.** The index server fills in content. A third party can therefore run a ranking algorithm without holding the data. Over 50,000 custom feeds existed.
- **Moderation produces labels, not deletions.** A service attaches a label, and each user chooses to hide, warn or show. The choice travels with the request as a header.
- **Identity**: a permanent identifier [DID] plus a changeable, domain-based handle. Posts refer to the identifier, so renaming breaks nothing.
- **Video**: up to 90 seconds, HLS in 5-second segments behind a CDN. Views are counted by requests for the master playlist, and watch time by the last segment fetched.

**"Followed by people you know"** is the intersection of the people I follow and the followers of the profile. One query per followed account does not scale. An in-memory graph service held both sets per user; replacing long identifiers with 64-bit integers saved memory, and roaring bitmaps then saved more and made start-up faster. They choose a format per block of IDs: sorted array if sparse, bit array if dense, runs if contiguous (sd-databases has the structure).

**Cost**: likes and counts lag; anyone running an index must process the whole network; everything in a repository is public. **Fits** when users must be able to leave with their data, or outsiders must build on it. An ordinary product with one operator gains little from the extra parts.

> Source corrections: (1) The article credits one data server with 6 million repositories for $150 a month. That matches a published 2024 test of running a *relay*, not a data server [R]; do not size user storage from it. (2) It says a custom domain is proved by placing a public key in a DNS record. The record holds the user's permanent identifier (DID) [R]. (3) It uses the post's timestamp as a unique paging cursor. Timestamps can repeat, so pair them with an ID.

## Hashnode: a feed for a small team

Source: [newsletter, January 2024](https://newsletter.systemdesign.one/p/feed-architecture) [S]. A blogging platform with 2.3 million developers and hundreds of new articles a day. Few writes and many reads: the easy end of the feed problem, and closer to most products than Twitter is.

- **A score, not a model.** Likes, views and comments are normalised so that big numbers do not crowd out the rest, and an article already shown to this reader drops in rank. Explainable, and cheap to change.
- **Precompute for active users only**, meaning those who logged in during the last few days. The result sits in Redis, so opening the home page is one read.
- **Serverless**: publish and like events go to EventBridge; one Lambda function finds the author's active followers from a metadata cache; Step Functions then runs one function per feed in parallel. The step engine handles the tracking, so the functions stay simple. Articles are in MongoDB.

The article says the cache layout is unknown and *suggests* a Redis list of a few hundred article IDs per user, article data in a separate cache fetched with one multi-get, and merging famous authors at read time. Treat those as the author's advice and not as Hashnode's design.

**When this stops fitting**: cost follows publishes x active followers. 500 articles a day to 2,000 active followers each is 1 million recomputations a day, which is fine. At Twitter's volume, always-on workers are far cheaper than one function call per feed.

## Tumblr: dashboard inbox in cells

Source: [High Scalability, February 2012](http://highscalability.com/blog/2012/2/13/tumblr-architecture-15-billion-page-views-a-month-and-harder.html) [V], an interview with a Tumblr engineer. The cell design was still being built, so there are no results for it.

**Scale**: 500 million page views a day, 40,000 requests/s at peak, about 1,000 servers, about 20 engineers. 70% of views were the dashboard, a followed-accounts feed that differs per user and gains little from page caching.

**Why Tumblr differed from Twitter**: over 50 million posts a day reached many hundreds of followers *each*. Large fan-out was the normal case, not a celebrity exception.

**Before**: gather posts from each followed account at read time. Expected to last about six more months. Sharding by time left one shard always hot, and replicas lagged.

**After**: an inbox per user, inside self-contained cells.

```text
post ─► firehose (Kafka, one week kept, replayable) ─► every cell
cell = HBase + services + Redis, home to a range of users
       table 1: every post, once per cell      (about 50 GB/day)
       table 2: post IDs per user inbox        (about 2.7 TB/day)
```

- Specified for 1 million writes/s and 50,000 reads/s. Check: 1 million x 24-byte keys x 86,400 s = 2.1 TB a day, near the figure quoted.
- **The point that is easy to miss**: every cell stores *all* posts. Copying the small table everywhere means no cross-cell read, and a new follow needs no post backfill.
- **Rejected**: one shared post cluster, since its failure would stop the whole site.
- Authors with millions of followers, and users who follow huge numbers, use selective materialisation instead of full push.
- Cell size is a business choice: the number of users who lose service together, against the cost of another full copy of posts.

**Adoption habit**: HBase and Redis were first used where damage was limited (short links, notifications) before anything critical. Most data stayed in sharded MySQL.

**Does not transfer** if the shared table is large compared with the per-user table; then copying it into each cell dominates cost.

## Flickr: federated shards

Source: [High Scalability](http://highscalability.com/flickr-architecture) [V], compiled from several talks. The page is undated; the numbers fit about 2007 [R].

**Scale**: over 4 billion queries a day, 470 million photos in 4-5 sizes, 12 TB of metadata, more than 400,000 users per shard.

- **Lookup, not formula**: a central database maps each user to a shard, heavily cached. New users go to a random shard, and heavy users can be moved by hand (3-4 minutes for one with 192,000 photos). Pinterest chose the reverse: location inside the ID, no lookup, no moves.
- **Write both sides**: a comment or favourite is stored on both users' shards, so either page reads one shard. Two transactions are opened, and the second commits after the first. A crash between commits still leaves a mismatch, so a repair job is needed.
- **Replica lag** was removed by keeping each user on one server of an active pair instead of reading from any replica.
- **Half load by rule**: each server of a pair runs at up to 50%, so one can carry both during maintenance. Spikes broke the rule at 6,000-7,000 queries/s against a planned 4,000, so redundancy was thinnest when traffic was highest.
- **Two kinds of search**: an owner's own tag changes go to the shards, since they must show at once; everything else goes to a slower index.
- Uploads ran 40-50% higher on Sundays, and the first working day of the year beat every earlier peak by 20-40%. Plan from your own calendar.

"Ticket server" IDs from small MySQL hosts are not in this article [R]. See also the [Tripod refactor](https://yahooeng.tumblr.com/post/157200523046/introducing-tripod-flickrs-backend-refactored) (title only).

## Tumblr, Flickr, Quora and others

Tumblr and Flickr have their own sections above. The rest are listed, not opened, unless noted.

| Company | Link | Why look |
|---|---|---|
| Quora 2016 | [counting talk](https://www.infoq.com/presentations/quora-analytics) | Quanta, a near-real-time counter system for ads, views and dashboards, built on existing cloud infrastructure [V, abstract only; no transcript on the page] |
| PlentyOfFish | [web-scale-classics.md](web-scale-classics.md) | One person and a few servers on a Microsoft stack |
| Glassdoor | [nearline system](https://medium.com/glassdoor-engineering/building-a-nearline-system-for-scale-and-performance-part-ii-9e01bf51b23d) | Between batch and online |
| DataSift 2011 | [web-scale-classics.md](web-scale-classics.md) | Stream filtering; the 120,000 tweets/s is delivery, not intake |
| Google social SRE | [talk, 2016](https://www.usenix.org/conference/srecon16/program/presentation/alvidrez) | Reliability of social infrastructure |
