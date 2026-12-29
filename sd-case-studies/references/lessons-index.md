# Who solved this before?

Look up a problem or a company, then open the file named. "Counter" is a precedent that went the other way or shows the limit. Evidence tags are in the target files.

Files: SF = [social-feeds.md](social-feeds.md), MR = [messaging-realtime.md](messaging-realtime.md), MC = [marketplaces-commerce.md](marketplaces-commerce.md), NF = [netflix.md](netflix.md), VP = [video-pipelines.md](video-pipelines.md), LS = [lean-and-storage.md](lean-and-storage.md), CP = [classic-papers.md](classic-papers.md), IR = [incidents-reversals.md](incidents-reversals.md), DP = [developer-platforms.md](developer-platforms.md), WC = [web-scale-classics.md](web-scale-classics.md), OS = [open-source-systems.md](open-source-systems.md)

Contents: Lookup by problem, Recurring lessons, Practical system design, Company A to Z, One lesson per article read

## Lookup by problem

### Data and storage

| Problem | Precedent | Counter or limit | File |
|---|---|---|---|
| Relational database out of room | Figma: replicas, split by table group, then shard | Stack Overflow 2016: stayed on a few big servers | LS |
| Move a huge key-lookup table to another store, live | Canva: queue of changed IDs, worker copies the current row, newest first | Lists by owner wait for the full copy; ad-hoc SQL is lost | LS |
| Shard MySQL without building it all | Slack adopts Vitess | Pinterest shards by hand with location in the ID | MR, SF |
| IDs without an ID service | Instagram, Pinterest 64-bit layouts | Creation time leaks; Pinterest objects can never move shard | SF |
| One customer outgrows its shard | Slack leaves workspace sharding | Shopify pods keep it, with large shops as the hard case | MR, MC |
| Hot partition | Discord: route and merge reads | A new database alone does not remove it | MR |
| Read mostly recent data | Reddit: range partition by increasing ID | Newest partition takes all writes | SF |
| Billions of small files | Haystack; YouTube thumbnails in Bigtable | Deletes need compaction | CP, VP |
| Leave S3 | Dropbox | Sensible only at very large, steady volume | LS |
| Always accept writes | Dynamo | Application must merge conflicts | CP |
| Transactions across regions | Spanner | 72-103 ms commits measured by F1 | CP |
| Social graph reads | TAO | Eventually consistent; limited queries | CP |
| Too many kinds of store | Pinterest cuts to four | Netflix runs many, with platform teams | SF, NF |
| Keep each user's data near the user | Instagram: cluster per continent plus Akkio placement; WeChat: home region | Full replication is simpler for small data | SF, MR |
| Shard by location | Tinder: S2 cells, random shard placement | Moving a user is two non-atomic writes | MC |
| Sync files between devices | Dropbox early design: blocks by hash, metadata apart from bytes | Read-heavy caching advice fits badly | LS |

### Load, caching and fan-out

| Problem | Precedent | Counter or limit | File |
|---|---|---|---|
| Cache stampede | Facebook leases; Discord coalescing; edge queueing for Live | Hot instance risk | CP, MR, VP |
| Cache invalidation | Facebook deletes from the commit log; Uber CacheFront | LinkedIn removed mid-tier caches | CP, MC, SF |
| Cache node fails | Facebook Gutter pool | Costs about 1% spare | CP |
| Celebrity fan-out | Twitter: merge at read time | Bounded audiences can just push | SF |
| Ranked feed in a time budget | Twitter: funnel of cheaper to costlier models | Compute moves to read time | SF |
| Flash sales | Shopify pods, edge, rehearsals | Largest tenants still hurt | MC |
| Launch day spike | Threads: reshard early, defer work | Relied on an existing platform | SF |
| Static content for millions | Levels.fyi: JSON on a CDN | Breaks as files grow to several MB | LS |
| Feed for a small team | Hashnode: score, precompute for active users, serverless | One function per feed is costly at high volume | SF |
| More workers make the queue slower | Reddit: split the vote queue by subreddit | One huge subreddit still fills one queue | SF |
| Launch with unknown load | Disney+: partitions made in advance, copies of hot items | Every copy must be updated | VP |
| Known event, sudden crowd | Hotstar: pre-warm, panic mode, mixed instance types | Needs a known start time | VP |
| New viral file hits the origin | GIPHY: origin shield | One more hop on a miss | VP |
| Fixed-second ticket sale | SeatGeek: waiting room at the CDN | Arrival order rewards scripts | MC |

### Real time

| Problem | Precedent | Counter or limit | File |
|---|---|---|---|
| Millions of sockets | WhatsApp, 2 million+ per server | Mass reconnect when a server dies | MR |
| Group chat delivery | Slack gateway and channel servers | Channel failover pauses delivery | MR |
| Presence | Slack: only for visible users; LinkedIn | Quadratic otherwise | MR |
| Notify offline and online devices | Netflix: push plus stored messages to pull | Needs a store per device | MR |
| Match nearby people | Uber: cells as shard keys | Dense cities make hot cells | MC |
| Broker cluster stops scaling | Hotstar: separate clusters fed by one stream | Only when everyone gets the same data | MR |
| Many sessions to internal services | Canva: RSocket streams on few connections | One lost connection hits many streams | MR |
| Several people edit one document | Google Docs: operational transformation | Hard to implement correctly | MR |
| Chat history paging | Slack: cursor instead of page number | No jump to a page | MR |
| Find the nearest free driver | Lyft: sorted set per small cell, scored by last report | Entry in the old cell lingers for seconds | MC |
| Locate a device with no GPS or network | Apple AirTag: passing phones report, encrypted for the owner | Needs a huge installed base | MC |

### Architecture and organisation

| Problem | Precedent | Counter or limit | File |
|---|---|---|---|
| Monolith slows teams | Airbnb, LinkedIn, Uber | Shopify keeps one, with modules | MC, SF |
| Too many services | Uber domains; Airbnb service blocks | Facade can become a monolith | MC |
| Undo microservices | Segment; Prime Video tool | Lose process isolation | IR |
| One API for many clients | Netflix: gateway, then BFF, then federation | Overkill for two teams | NF |
| Gateway team is the bottleneck | Uber: self-service gateway | Generated code grew too large to link | MC |
| Event standards across a company | McDonald's: schemas, SDKs, gateway | Replay path loses order | MC |
| Rewrite or refactor | Dropbox sync engine | Shopify never rewrote | LS, MC |
| Pay down delivery debt | LinkedIn "Inversion" pause | Needs top-level support | SF |
| Users can leave with their data | Bluesky: own repository, derived indexes | Index operators process the whole network | SF |
| Availability falls as services multiply | Netflix: name the critical set, fallbacks for the rest | Fallbacks need regular tests | NF |
| Tiny team, surge of users | Khan Academy: managed platform, CDN, YouTube for video | Platform prices and lock-in | LS |
| User-built workflows | Zapier: tree in MySQL, task IDs in a queue, history indexed later | Jitter: no exact start time | MC |

### Reliability and operations

| Problem | Precedent | Counter or limit | File |
|---|---|---|---|
| A sick zone | Slack drains by zone | Needs spare capacity | IR |
| Shared Redis takes all down | Shopify pods | More small clusters to run | MC |
| Automatic failover | GitHub 2018 shows the danger | Manual failover is slower | IR |
| Payment retries | Shopify: idempotency and reconciliation | - | MC |
| Safe rollout | Netflix canary analysis | Low traffic gives no signal | NF |
| Trace thousands of services | Dapper | Sampling misses rare errors | CP |
| Leader election | Chubby, ZooKeeper | Unsafe without fencing | CP |
| Slow CI | Pinterest refspec; TikTok Sparo | - | DP |
| CPUs idle while threads are all busy | PayPal: actors | Async I/O or virtual threads may be enough | MC |
| Background load peaks | Meta XFaaS: delay what can wait, throttle by backend health | Trusted internal code only | DP |

### Media

| Problem | Precedent | Counter or limit | File |
|---|---|---|---|
| Transcode uploads | Chunked pipeline; YouTube VCU | Custom chips only at YouTube's volume | VP |
| Cut bandwidth | Netflix per title, per shot | Pays only for popular titles | VP |
| Live to huge audiences | Facebook Live | Netflix 2024 had trouble at 65 million streams | VP |
| Group video calls | Zoom: forward layered streams, do not mix | Output grows with the square of the meeting | VP |
| Faster first paint | Airbnb: flush the head first | Status code is fixed at the first flush | MC |

## Recurring lessons

1. **Do the boring steps first**: larger machine, index, cache, replicas, pooling. Figma, Slack, YouTube and Pinterest all did before sharding.
2. **Merge duplicate work before adding capacity.** Three companies cured herds by queueing identical requests.
3. **Keep the coordinator out of the data path.** GFS, Bigtable, Magic Pocket.
4. **Isolate by tenant, partner or zone, and include every shared part.** Shopify's Redis was the one that was missed.
5. **Organisation is often the trigger.** Airbnb, Uber and LinkedIn split over ownership and deploys.
6. **Grouping follows splitting.** Hundreds of services become domains or blocks.
7. **Stragglers and grey failures cost more than crashes.** MapReduce, Slack, Dynamo's p99.9 focus.
8. **Migrate with dual write, compare, percentage, rollback.** See [using-cases.md](using-cases.md).
9. **Whatever you call a cache may be a database.** Netflix, Levels.fyi.
10. **Every design is dated.** Look for the next post.

## Practical system design

Small group of sources listed under this name, and where each is used.

| Source | Use |
|---|---|
| [Messenger before New Year's Eve](https://spectrum.ieee.org/how-facebooks-software-engineers-prepare-messenger-for-new-years-eve) | Preparing for a predictable peak: MR |
| [YouTube architecture](http://highscalability.com/youtube-architecture), [2012 talk](https://www.youtube.com/watch?v=w5WVu624fY8) | Long tail and database growth: VP |
| [Scalable System Design Patterns, 2010](http://horicky.blogspot.com/2010/10/scalable-system-design-patterns.html) | Catalogue of patterns (load balancer, scatter-gather, result cache, pipe and filter, map-reduce [R]); compare with the lookup above |
| [Break a monolith into microservices](https://martinfowler.com/articles/break-monolith-into-microservices.html) | Extraction order: IR |
| [Zerodha tech stack](https://zerodha.tech/blog/hello-world/) | Small team, own servers: MC |

**From precedent to design in practice**: estimate load; pick the simplest precedent that held at 2-3x that load; list what it gave up and confirm the user accepts it; copy its safety method; write down the metric that would trigger the next step.

## Company A to Z

Architecture articles in the sources and where they are treated. Those marked * are title only; open the link before describing them.

| Company | File | Company | File |
|---|---|---|---|
| Agoda* | MC | Netflix | NF, VP, MR |
| Airbnb | MC | New York Times* | LS |
| Alibaba* | MC | Palantir* | LS |
| Amazon | MC, CP | PayPal | MC |
| Apple AirTag | MC | Pinterest | SF, DP |
| Bluesky | SF | Playfish | WC |
| Canva | MR, LS | PlentyOfFish | WC |
| Cinchcast | VP | Prime Video | IR |
| DataSift | WC | Quora* | SF |
| Discord | MR | Reddit | SF, IR |
| Disney+ | VP | Riot Games | MR, WC |
| Dropbox | LS | Salesforce | WC |
| eBay | WC | SeatGeek | MC |
| Egnyte | VP | Segment | IR |
| ESPN | WC | Shopify | MC |
| Evernote* | LS | Slack | MR, IR |
| Facebook/Meta | SF, CP, VP, DP | Splunk* | LS |
| Figma | LS | Stack Overflow | LS |
| Flickr | SF | Swiggy* | MR |
| GIPHY | VP | Telegram | MR |
| GitHub | IR | Threads | SF |
| Glassdoor* | SF | TikTok | DP |
| Google | CP, WC | Tinder | MC |
| Google Docs | MR | TripAdvisor | WC |
| Grubhub* | MC | Tumblr | SF |
| Hashnode | SF | Twitter/X | SF |
| Hotstar | VP, MR | Uber | MC, IR, DP |
| Instagram | SF | Walmart* | MC |
| Justin.tv | VP | WeChat | MR |
| Khan Academy | LS | WeWork* | MC |
| Levels.fyi | LS | WhatsApp | MR |
| LINE | MR | Yelp | DP |
| LinkedIn | SF, MR | YouTube | VP |
| Lyft | MC | Zapier, IFTTT | MC |
| Mailbox | MR | Zendesk* | MC |
| McDonald's | MC | Zerodha | MC |
| Medium* | LS | Zoom | VP |

## One lesson per article read

Each source below was read in full in December 2026, except where marked as a free part. Rows called "retelling", and most dated 2023-2025, are secondary newsletter summaries. The linked file has the mechanism, numbers and limits.

| Source | Most transferable lesson | File |
|---|---|---|
| Airbnb page streaming 2023 | Send the document head before the body is ready, and check that no proxy buffers it. | [marketplaces-commerce](marketplaces-commerce.md) |
| Amazon | Give each piece of data one owning team behind a service, and choose consistency per operation: baskets always accept, orders must agree. | [marketplaces-commerce](marketplaces-commerce.md) |
| Apache Cassandra (deck, 2014) | Choose read and write quorums per operation so that they overlap only where fresh reads are needed. | [open-source-systems](open-source-systems.md) |
| Apache HBase (deck, 2012) | In a range-partitioned store the row key is the design: each question may need its own key layout. | [open-source-systems](open-source-systems.md) |
| Apache Kafka (deck, 2013) | Keeping the position in the consumer and the data in a log makes many readers per write cheap. | [open-source-systems](open-source-systems.md) |
| Apache Spark (deck, about 2015) | Avoiding repeated disk passes and cutting shuffle files matters more than faster code in batch processing. | [open-source-systems](open-source-systems.md) |
| Apache Storm (deck, about 2012) | Acknowledged streams give at-least-once processing, so stateful steps must be idempotent. | [open-source-systems](open-source-systems.md) |
| Apache ZooKeeper (deck, 2013) | For locks and elections, each waiter should watch only the node before its own, or every release wakes the whole herd. | [open-source-systems](open-source-systems.md) |
| Apple AirTag 2025 (free part) | Let nearby devices that already have power and a network do the costly work, and encrypt the result so that they and the server cannot read it. | [marketplaces-commerce](marketplaces-commerce.md) |
| Bigtable, 2006 | Row key design is the schema, and simple protocols on well-used features beat clever ones on rarely used features. | [classic-papers](classic-papers.md) |
| Bluesky 2025 (free part) | Let users write only to their own store and derive every count and feed from a shared stream. | [social-feeds](social-feeds.md) |
| Canva media 2022 | Replicate by queueing only the ID that changed and copying the current row, so order and repeats stop mattering, and move hot data first. | [lean-and-storage](lean-and-storage.md) |
| Canva 2024 | Multiplex many long-lived streams over few internal connections, with flow control for each stream. | [messaging-realtime](messaging-realtime.md) |
| Chubby, 2006 | Fence locks with a generation number, and expect users to treat a nearly always available service as if it never fails. | [classic-papers](classic-papers.md) |
| Cinchcast 2012 | Move the workload that does not fit (text search, sessions) out of the main database before scaling the database itself. | [video-pipelines](video-pipelines.md) |
| Dapper, 2010 | Instrument the few shared libraries instead of every service, sample hard, and keep or drop whole traces. | [classic-papers](classic-papers.md) |
| DataSift | Evaluate many standing rules cheaply by compiling them together so a shared condition runs once; split rules by shard and the stream by replica. | [web-scale-classics](web-scale-classics.md) |
| Disney+ launch 2019 | Autoscaling needs time, so set partitions for the peak before launch and spread hot items over several keys. | [video-pipelines](video-pipelines.md) |
| Dropbox early design 2024 | Send only changed blocks and keep metadata apart from bytes, because a sync product writes about as much as it reads. | [lean-and-storage](lean-and-storage.md) |
| Dropbox Nucleus testing (2020) | Design the system so that every run is deterministic from a seed, and random testing becomes a debugging tool. | [lean-and-storage](lean-and-storage.md) |
| Dynamo retelling 2024 | A quorum formula promises overlap only with strict membership; check retellings of a paper against the paper. | [classic-papers](classic-papers.md) |
| Dynamo, 2007 | Decide who merges conflicts before choosing always-writable storage, and separate partitioning from placement. | [classic-papers](classic-papers.md) |
| eBay | For dependent short jobs, let long-running workers pull, most-blocking item first; it beat pushed jobs by days. | [web-scale-classics](web-scale-classics.md) |
| Egnyte 2018 | Measure when files are first watched and what plays natively, then transcode asynchronously with backlog autoscaling and progress-based health checks. | [video-pipelines](video-pipelines.md) |
| ESPN | When server count grows, push changed values to caches instead of expiring them, or every live update stampedes the database. | [web-scale-classics](web-scale-classics.md) |
| Facebook Live 2015 | Merge identical misses at each cache layer, because even 1.8% leakage overwhelms one live origin. | [video-pipelines](video-pipelines.md) |
| Facebook Live 2016 | Coalescing alone moves the hot spot to one cache host, so also cache in each proxy and predict site load before the spike is measured. | [video-pipelines](video-pipelines.md) |
| Facebook Live retelling 2024 | Hash the stream ID so a broadcaster who reconnects finds the same server. | [video-pipelines](video-pipelines.md) |
| Facebook Messenger 2018 | Before a known peak, decide what to drop first (receipts, presence accuracy, clean-up) and build the switches. | [messaging-realtime](messaging-realtime.md) |
| Figma retelling 2025 | Replicas stop helping when reads cannot accept lag or when writes are the limit; then split by table group before sharding rows. | [lean-and-storage](lean-and-storage.md) |
| Flickr about 2007 | A user-to-shard lookup allows moving heavy users, and writing a relation to both users' shards keeps each page on one shard at the cost of repair jobs. | [social-feeds](social-feeds.md) |
| GIPHY 2023 | Put one shield cache between all edges and the origin, so a new viral file is fetched about once. | [video-pipelines](video-pipelines.md) |
| Google Docs 2025 (free part) | When latency forbids locks, edit locally and merge operations, not text. | [messaging-realtime](messaging-realtime.md) |
| Google File System, 2003 | Keep the coordinator out of the data path, and do not persist state that its owner can report on request. | [classic-papers](classic-papers.md) |
| Google social infrastructure (talk) | Abstract only: social products require global mutable data, no natural shard key, hot spots and low latency together, so tenant-style sharding advice does not fit. | [talks-and-blogs](talks-and-blogs.md) |
| Google | Shared infrastructure layers compound: one improvement or failure-handling fix benefits every product built on them. | [web-scale-classics](web-scale-classics.md) |
| Growth ladder on AWS 2023 | Copy the order of steps and the trigger of each, never the user counts. | [using-cases](using-cases.md) |
| Growth ladder on GCP 2024 (free part) | One global address with health checks beats DNS changes that wait for client caches to expire. | [using-cases](using-cases.md) |
| Hashnode 2024 | A simple score precomputed for active users only is enough for a small read-heavy feed. | [social-feeds](social-feeds.md) |
| Haystack (Facebook), 2010 | When cache misses are a long tail, make the origin cheap: pack small objects into big files and keep a tiny index in memory. | [classic-papers](classic-papers.md) |
| HDFS (official docs 3.3.5, 2023) | Stop using a silent node quickly but rebuild its data slowly, so that flapping machines do not cause copy storms. | [open-source-systems](open-source-systems.md) |
| Hotstar emojis 2019 | Aggregate before fan-out, and copy one stream to independent broker clusters when one cluster stops growing. | [messaging-realtime](messaging-realtime.md) |
| Hotstar scaling 2018-2019 | Pre-warm for known events and rank features so optional ones can be switched off under load. | [video-pipelines](video-pipelines.md) |
| How to break a monolith (Thoughtworks, 2018) | A migration step is finished only when all consumers have moved and the old path is deleted. | [incidents-reversals](incidents-reversals.md) |
| Instagram 2011 | Three engineers can serve 14 million users with few proven parts, provided the working set fits in memory and replicas are warm before failover. | [social-feeds](social-feeds.md) |
| Instagram 2024 (free part) | Keep each user's data on their continent, find it through a small replicated location table, and move it by measured use. | [social-feeds](social-feeds.md) |
| Justin.tv 2010 | Live video cannot be oversubscribed, so put a smart load controller over simple servers, copy hot streams in a tree and spill to a CDN. | [video-pipelines](video-pipelines.md) |
| Khan Academy 2024 | Rent scaling and video delivery, keep an owned fallback for the known gap, and refuse extra scope during a rewrite. | [lean-and-storage](lean-and-storage.md) |
| Levels.fyi stages 2023 | Let each stage of the stack end at a named limit (API quota, timeout, cell count) before building the next. | [lean-and-storage](lean-and-storage.md) |
| LINE stickers 2018 | Client-side load balancing, circuit breakers and versioned configuration support splitting a monolith whose restart took hours. | [messaging-realtime](messaging-realtime.md) |
| LinkedIn presence 2018 | Detect "offline" with expiring heartbeats plus a resettable timer, so short disconnects cause no events. | [messaging-realtime](messaging-realtime.md) |
| LinkedIn retelling 2023 | Start with readable JSON to decouple teams and change to a binary format when serialisation is a measured bottleneck. | [social-feeds](social-feeds.md) |
| LinkedIn settings platform (2019) | Unify scattered stores by first putting one service in front of them, then moving callers, then data. | [social-feeds](social-feeds.md) |
| Lyft 2024 (free part) | Shard positions by small cells, expire silent drivers by score, and keep a match changeable until pickup. | [marketplaces-commerce](marketplaces-commerce.md) |
| Mailbox 2013 | Admit new users through a queue when each one brings heavy background work, so load grows at a rate you choose. | [messaging-realtime](messaging-realtime.md) |
| MapReduce, 2004 | Restrict the programming model so work can be re-run safely, then duplicate the last slow tasks, because stragglers can cost more than crashes. | [classic-papers](classic-papers.md) |
| McDonald's delivery 2024 | Model a long order as a paused workflow resumed by a stored token, and test headline rates against daily volume. | [marketplaces-commerce](marketplaces-commerce.md) |
| Memcache at Facebook, 2013 | Use leases for single-flight fills, send deletes from the database commit log, and fail over to a small spare pool instead of rehashing. | [classic-papers](classic-papers.md) |
| Memcached at Netlog (deck, about 2010) | Put a random version in cache keys so that one delete invalidates an unknown set of related entries. | [open-source-systems](open-source-systems.md) |
| Meta XFaaS 2025 (free part) | Delay calls that can wait and throttle by the health of the backend, so that capacity need not match the peak. | [developer-platforms](developer-platforms.md) |
| MongoDB (deck, about 2010) | Flexible documents speed the start, but unbounded embedding and unversioned shapes become costs later. | [open-source-systems](open-source-systems.md) |
| Netflix 2015 | A tool roundup dates a stack but gives no reasons or costs, so it cannot justify a design choice. | [netflix](netflix.md) |
| Netflix 2017 | Outsource what does not set you apart (servers) and own what does (delivery), and rehearse regional failover every month. | [netflix](netflix.md) |
| Netflix microservices 2023 (free part) | Availability multiplies along dependencies, so define the critical set and give every other call a tested fallback. | [netflix](netflix.md) |
| Netflix overview 2023 | Internet providers host the CDN boxes because it saves them capacity too. | [netflix](netflix.md) |
| PayPal actors 2023 | Few threads can serve very many stateful units if none blocks, but state in memory needs a recovery plan. | [marketplaces-commerce](marketplaces-commerce.md) |
| Pinterest 2012 | Split shards at 50% full and switch off idle instances at night to grow calmly with a tiny team. | [social-feeds](social-feeds.md) |
| Pinterest 2013 | Cut to a few mature stores, put the shard in the ID, and budget twice the planned time for copying and verifying data. | [social-feeds](social-feeds.md) |
| Playfish | Check the read:write ratio first: read replicas do nothing for a write-heavy load, while sharding and one blob per user do. | [web-scale-classics](web-scale-classics.md) |
| PlentyOfFish | A CDN, denormalised reads and few database calls per page let very few servers go a long way, until one database box becomes the cost. | [web-scale-classics](web-scale-classics.md) |
| Prime Video monitoring 2023 | Pay-per-step orchestration suits rare events; per second of video it hits both price and account quota. | [incidents-reversals](incidents-reversals.md) |
| Reddit 2025 (free part) | If more workers slow a queue, partition it by the thing they are locking. | [social-feeds](social-feeds.md) |
| Redis (deck, 2011) | Single-threaded execution makes atomicity easy and makes every slow command everybody's problem. | [open-source-systems](open-source-systems.md) |
| Riot Games (API platform) | Distribute growing gateway configuration as files in regional object storage, not through a polled service. | [web-scale-classics](web-scale-classics.md) |
| Riot Games (League client) | Keep canonical state out of the UI so the UI is disposable, and use versioned plugins to stop teams colliding. | [web-scale-classics](web-scale-classics.md) |
| Riot Games chat about 2015 | An always-writable store works for data whose concurrent edits can be merged, such as friend lists, if objects stay small. | [messaging-realtime](messaging-realtime.md) |
| Salesforce | Replicate the whole stack per group of tenants and move cursors, files and search off the shared database. | [web-scale-classics](web-scale-classics.md) |
| Scalable system design patterns (Ricky Ho, 2010) | Eight reusable shapes cover most distributed work, but choose one by how it behaves when a worker is slow or lost. | [open-source-systems](open-source-systems.md) |
| SeatGeek 2023 | Answer the crowd at the edge from cached state and admit by capacity, so that rejected visitors never touch the backend. | [marketplaces-commerce](marketplaces-commerce.md) |
| Shopify (2018) | After sharding the database, look for the one shared dependency that can still take every tenant down. | [marketplaces-commerce](marketplaces-commerce.md) |
| Shopify flash sales 2023 | Isolate data by shard but share stateless workers, and refuse excess load early. | [marketplaces-commerce](marketplaces-commerce.md) |
| Slack design exercise 2023 | Page chat history with a cursor and a unique tiebreaker, and deduplicate sends by a client-made token. | [messaging-realtime](messaging-realtime.md) |
| Slack shared channels 2019 | A tenant shard key is a product assumption; keep one copy of a shared object at its home and give each side a row of overrides. | [messaging-realtime](messaging-realtime.md) |
| Slack talk 2017 | Replace a full start-up snapshot with an edge cache and on-demand loading, bridging old clients with synthetic events. | [messaging-realtime](messaging-realtime.md) |
| Spanner retelling 2024 (free part) | Accurate clocks are not enough; waiting out the uncertainty is what makes timestamps safe. | [classic-papers](classic-papers.md) |
| Spanner, 2012 | Expose clock uncertainty as a bounded interval and wait it out, which buys ordered transactions across sites at a cost in commit latency. | [classic-papers](classic-papers.md) |
| Stack Overflow | Scale-up with a simple two-tier design suits text-heavy, read-mostly sites; copying another site's schema cost more than the hardware choice. | [lean-and-storage](lean-and-storage.md) |
| TAO (Facebook), 2013 | Once the data model is fixed, move cache control logic from clients into the cache and offer only narrow queries that can be fast. | [classic-papers](classic-papers.md) |
| Tinder 2024 | Shard by map cell, mix shards from different time zones on each server, and order each user's moves by key. | [marketplaces-commerce](marketplaces-commerce.md) |
| TripAdvisor | Shard only at a measured limit, and split into more tables than machines so later growth is a copy and not a rehash. | [web-scale-classics](web-scale-classics.md) |
| Tumblr 2012 | When posts are small and inbox entries are large, copy all posts into every cell so that no feed read crosses cells. | [social-feeds](social-feeds.md) |
| Twitter 2011 | Time as the only shard key makes the newest shard hot and forces a new cluster every few weeks; spread by ID instead. | [social-feeds](social-feeds.md) |
| Twitter 2013 | Fan out on write when reads far exceed writes, but merge the largest accounts at read time because they delay delivery and break ordering. | [social-feeds](social-feeds.md) |
| Twitter about 2007 | Early gains came from caching, denormalising and queues rather than from a faster language, and per-user limits prevent outages. | [social-feeds](social-feeds.md) |
| Twitter images 2016 | Pass a media ID instead of the media, make uploads resumable, and expire anything that can be regenerated. | [social-feeds](social-feeds.md) |
| Uber (1,000 services, 2016) | Service count follows hiring, not traffic; standardise typed calls, tracing and context propagation before the count explodes. | [marketplaces-commerce](marketplaces-commerce.md) |
| Uber (dispatch, 2015) | Shard location by map cell, make every request retryable and every process killable, and use client-held state for failover. | [marketplaces-commerce](marketplaces-commerce.md) |
| WeChat 2023 | Cap group size and give each user a home region, so few operations need global agreement. | [messaging-realtime](messaging-realtime.md) |
| WhatsApp 2012-2014 | Raise connections per server by measuring contention and queue length, testing with copied live traffic instead of scripts. | [messaging-realtime](messaging-realtime.md) |
| WhatsApp retelling 2023 | Keep the product narrow and build on an existing server, so that a small team has less to operate. | [messaging-realtime](messaging-realtime.md) |
| Yelp Seagull (2017) | Pack tests into equal-time bundles from past durations, and run the bursty load on autoscaled spot capacity. | [developer-platforms](developer-platforms.md) |
| YouTube about 2007 | Caching does little for the long tail, and many tiny files (thumbnails) can be harder to serve than video. | [video-pipelines](video-pipelines.md) |
| YouTube retelling 2023 | Add jitter to cache expiry of popular items, and show approximate counters that are updated later. | [video-pipelines](video-pipelines.md) |
| Zapier 2024 | Put the task ID in the queue, scale workers on backlog as well as CPU, and spread scheduled work with jitter. | [marketplaces-commerce](marketplaces-commerce.md) |
| Zerodha (2020) | A 30-person team can run a very large broker with plain, self-hosted tools if it owns its trade-offs and rewrites when needed. | [marketplaces-commerce](marketplaces-commerce.md) |
| Zoom 2023 | Route media on the server and leave decoding and layout to clients. | [video-pipelines](video-pipelines.md) |
