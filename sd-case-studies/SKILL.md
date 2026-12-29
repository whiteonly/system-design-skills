---
name: sd-case-studies
description: "How real systems were built and evolved: Netflix, Uber, Airbnb, Twitter/X, Discord, Slack, Figma, Shopify, YouTube, WhatsApp, Stack Overflow, plus classic papers (MapReduce, GFS, Dynamo, Spanner, Kafka), video pipelines, talks and engineering blogs. Use for: who solved this before, how does X do it, should we copy Netflix, why did they leave Cassandra or microservices, explain this paper, find a precedent or postmortem to support a design. For the concept itself use the topic skill (sd-databases, sd-caching); for practice problems use sd-interview."
---

# System design case studies

A case study is evidence about one company, at one date, under its constraints. It is useful for finding options, failure modes and orders of magnitude. It does not prove that a design fits the user.

## Evidence tags

Every reference file marks facts with one of these. Carry the distinction into answers.

| Tag | Meaning | How to present it |
|---|---|---|
| [V] | The linked page or paper was opened in December 2026 and says this | "Discord's 2023 post says..." |
| [S] | Stated by a source guide or a secondary write-up; primary not checked | "A secondary summary reports..." |
| [R] | Recalled general knowledge | "From memory, worth confirming..." |

A link beside an [R] fact shows where to check it. It does not mean the page was read. Entries described as "title only" have not been read at all.

## How to work a problem here

1. **Name the constraint, not the product.** "We need a chat app like Discord" becomes "ordered append per channel, hot channels, read-recent-first, unbounded history". Precedents match on constraints, and the best one is often from another industry.
2. **Get the user's numbers**: peak requests per second, data size and growth, read:write ratio, tolerated staleness and loss, team size, what they already run. Without these, no precedent can be judged. If they are missing, assume, say so, and continue.
3. **Find two or three precedents** in [lessons-index.md](references/lessons-index.md). Include at least one that chose the opposite or reversed itself. One example is an anecdote; a disagreement shows the deciding variable.
4. **Read each as before → trigger → options rejected → change → cost → result.** The trigger and the rejected options carry most of the value, and summaries usually drop them.
5. **Run the fit test** below.
6. **Transfer the mechanism, not the stack.** "Coalesce identical in-flight reads" transfers to a small service. "Use ScyllaDB" may not.
7. **State the trigger for adopting it later**, for example "shard when the largest table's vacuum cannot finish in the quiet window".
8. **Date and grade the evidence** in the answer. Architectures change: Stack Overflow, the standard on-premises example, left its last data centre in 2025.

### Fit test

Recommend copying the design only if most answers are yes. A "no" on 1, 2 or 5 usually settles it.

| # | Question | If no |
|---|---|---|
| 1 | Is the user within about 10x of the load where the company made the change? | Use what the company ran *before* the change |
| 2 | Is the same resource the bottleneck (connections, IOPS, vacuum, team coordination)? | The fix does not address their problem |
| 3 | Are the consistency and loss requirements the same? | Check what the design gave up |
| 4 | Is the access pattern alike (skew, recency, fan-out)? | Results will not carry over |
| 5 | Can the team run it, given the platform staff the company had? | Prefer the managed or simpler version |
| 6 | Were today's managed options available then? | Re-evaluate; many in-house systems filled a gap that has closed |
| 7 | Does the source report outcomes and costs, not only the design? | Treat it as an idea, not evidence |

## Decision guide

| Situation | Start from | Flips when |
|---|---|---|
| New product, small team | Levels.fyi, Stack Overflow, early Instagram: few parts, one database, cache | Hard real-time, regulatory or very high fan-out needs exist on day one |
| "Should we move to microservices?" | Shopify (modular monolith) against Airbnb and Uber (services, then regrouping) | Deploy queues and unclear ownership, measured, are the actual bottleneck |
| "Our microservices are painful" | Segment, Prime Video monitoring, Uber DOMA | Parts really do need separate scaling or isolation |
| One relational database is at its limit | Figma's order: bigger box → replicas and pooling → split by table group → shard | The data is truly key-value, or a managed distributed SQL migration fits the runway |
| Hot keys or thundering herds | Facebook leases, Discord coalescing, Facebook Live edge queueing | Load is evenly spread; then plain capacity is enough |
| Social feed | Twitter's hybrid of push and pull | Follower counts are bounded: push only. Very low read rate: pull only |
| Fixed-time sale or launch | SeatGeek's waiting room at the CDN; Shopify's pods and early refusal; Hotstar's pre-warming | Demand is high but spread out: autoscale and cache |
| Millions of idle connections | WhatsApp, Slack gateway servers, Netflix Zuul Push | Updates are rare enough for polling or OS push |
| Video upload and playback | Managed transcoding, then the Netflix/YouTube ideas one at a time | Volume makes encode or egress the largest bill |
| "Should we build our own X?" | Dropbox Magic Pocket, YouTube VCU, Slack choosing Vitess | Nearly always buy or adopt, unless X is a top cost at stable, huge scale |
| "Should we rewrite?" | Dropbox sync engine's preconditions | Incremental fixes are not yet exhausted: do those |

## Reference map

| File | Read it when |
|---|---|
| [lessons-index.md](references/lessons-index.md) | First stop for "who solved this before?" Pattern to company lookup, and an A-Z of every company listed |
| [using-cases.md](references/using-cases.md) | Judging whether to copy a design, writing a precedent brief, grading a source, growth-ladder tutorials, a worked example |
| [social-feeds.md](references/social-feeds.md) | Twitter/X, Facebook, Threads, Instagram, Pinterest, LinkedIn, Reddit, Tumblr, Flickr, Bluesky, Hashnode |
| [messaging-realtime.md](references/messaging-realtime.md) | Discord, Slack, WhatsApp, Telegram, push notification systems, presence (LinkedIn), Messenger, Riot chat, LINE, WeChat, Hotstar's emoji stream, Canva, Google Docs |
| [marketplaces-commerce.md](references/marketplaces-commerce.md) | Uber, Lyft, Apple AirTag, Airbnb, Shopify, SeatGeek's waiting room, McDonald's, Amazon, PayPal, Zerodha, Tinder, Zapier and integration platforms |
| [netflix.md](references/netflix.md) | Netflix API layer, Java, caching, databases, delivery pipeline, resilience culture |
| [video-pipelines.md](references/video-pipelines.md) | Building video upload, transcoding, packaging, CDN and live; YouTube, Facebook Live, Egnyte, Justin.tv, Disney+ launch, Hotstar, GIPHY, Zoom calls |
| [lean-and-storage.md](references/lean-and-storage.md) | Stack Overflow, Levels.fyi, Khan Academy, Figma, Canva (MySQL to DynamoDB, live), Dropbox, Medium, Evernote: small teams, database growth, own hardware |
| [classic-papers.md](references/classic-papers.md) | MapReduce, GFS, Bigtable, Dynamo, Chubby, ZooKeeper, Spanner, Dapper, Kafka, Memcache, TAO, Haystack |
| [classic-papers-measurements.md](references/classic-papers-measurements.md) | You need a number from one of those papers: measured results with their test conditions, and errors in the printed figures |
| [open-source-systems.md](references/open-source-systems.md) | ZooKeeper, Kafka, HDFS, HBase, Cassandra, MongoDB, Memcached, Redis, Storm, Spark: purpose, limits at the date of the source, what changed since; scaling patterns |
| [web-scale-classics.md](references/web-scale-classics.md) | DataSift, ESPN, early Google, Playfish, PlentyOfFish, Salesforce, TripAdvisor, Riot Games, eBay: rule filtering, live-event caching, write-heavy sharding, tenant cells, late sharding, plugin clients, API gateways, pull workers |
| [incidents-reversals.md](references/incidents-reversals.md) | Outages with public postmortems, and companies that undid a popular decision |
| [developer-platforms.md](references/developer-platforms.md) | Monorepos, clone times, CI/CD at Uber and Netflix, automated repair and internal serverless (XFaaS) at Meta, test runs at Yelp |
| [talks-and-blogs.md](references/talks-and-blogs.md) | What to watch or read, engineering blog list, finding a primary source or a dead link |
| [sources.md](references/sources.md) | All 324 source links; those that returned "not found" are marked. Search by company name; do not read it whole |

## Going deeper

| Level | Where it lives |
|---|---|
| 1 Concept: what they built | First paragraph of each case; `lessons-index.md` |
| 2 Mechanism: why it works | Case bodies and `classic-papers.md` |
| 3 Implementation: IDs, key layouts, code | Pinterest and Instagram ID layouts, coalescing code in `messaging-realtime.md`, encoding ladder in `video-pipelines.md` |
| 4 Production: what broke, what it cost | `incidents-reversals.md`, "Cost" and "Watch" lines in each case |
| 5 Papers, code, open problems | `classic-papers.md` reading order; `talks-and-blogs.md`; open-source repos (twitter/the-algorithm, Vitess, Zuul, EVCache, Ringpop) |

When the user wants more than these files hold: open the primary source (search `sources.md`, then the company's blog, then the paper), look for a newer post by the same team, and look for a later reversal. Report what you opened and what you are recalling. If the primary will not load, say so and lower the confidence. Never fill a gap with a plausible number.

## Common mistakes

- **Quoting an old architecture in the present tense.** Give the year every time.
- **Copying the end state.** Most famous designs are the fourth version. The user is probably at the first or second.
- **Reading a company-wide claim into one team's post.** Prime Video's "monolith" was one monitoring tool.
- **Confusing Dynamo (2007 paper, leaderless, client-reconciled) with DynamoDB** (managed service, leader per partition).
- **Averages passed off as peaks**, registered users as concurrent users, edge requests as application requests.
- **Survivorship.** Companies that failed with the same design wrote no post. Published posts also double as recruiting.
- **Mistaking an organisational fix for a performance fix.** Many service splits solved ownership and deploy contention, and made latency worse.
- **Citing a tool because it is on a "tech stack" picture.** Such lists show presence, not importance, and mix eras.
- **Dropping the cost.** If a case seems to have no downside, the source has not been read closely enough.

## Related skills

Concepts belong to the topic skills: sd-databases, sd-data-scaling, sd-caching, sd-messaging-events, sd-consistency-transactions, sd-architecture-microservices, sd-api-design, sd-storage, sd-reliability, sd-observability, sd-ml-systems (ranking), sd-payments-fintech, sd-search-geo-bigdata, sd-cloud-devops, sd-engineering-practice. sd-interview owns practice problems. The router is system-design.
