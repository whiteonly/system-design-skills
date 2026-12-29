# Using case studies well

Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled.

## The six-part reading

Extract these from any post, talk or paper. If a part is missing, say it is missing.

| Part | Question | Example: Discord messages |
|---|---|---|
| Before | What ran, at what size? | 177 Cassandra nodes, trillions of messages, early 2022 [V] |
| Trigger | What measurable thing became unacceptable? | Hot partitions raising latency across the cluster, compaction backlog, GC pauses, on-call load [V] |
| Rejected | What else was considered, and why not? | The off-the-shelf Spark migrator: about 3 months estimated against 9 days for their own [V] |
| Change | The mechanism, in one sentence | Coalesce identical reads in a service that owns each channel, over a database without a garbage collector [V] |
| Cost | What got worse or had to be built? | A new service tier, a custom migrator, storage engine tuning; hot partitions still possible [V] |
| Result | Before and after, same metric | History fetch p99 from 40-125 ms to 15 ms [V] |

Note what this shows. Two changes were made, a request-coalescing layer and a new database, so the latency gain cannot be credited to the database alone. Many "X is faster than Y" claims fall apart at this step.

## Grading the source

Strongest first:

1. **Peer-reviewed paper with a production section** (Dynamo, Memcache at Facebook, DynamoDB 2022). Has method and numbers. Still written by the builders.
2. **Public postmortem.** Unusually honest, because the failure was visible.
3. **Engineering blog by the team that built it.** Good on mechanism, thin on cost. Written near launch, before long-term problems appear.
4. **Conference talk.** Often franker than the blog, especially in questions.
5. **Contemporary third-party write-up** (High Scalability). Often the only record of old systems; mixes the speaker's words with the writer's opinion. Check the byline: the Salesforce and TripAdvisor posts there were written by staff and belong at level 3.
6. **Infographic or newsletter summary.** Good for discovery. Do not quote numbers from it unchecked.

Checking the guides behind this skill against their primaries shows why level 6 needs care:

| Claim in a summary | Primary says |
|---|---|
| Shopify recommends a 1 s write timeout | 5 s for write and for read, 1 s for *opening* the connection [V] |
| TikTok's clone went from 40 minutes to 2 | 23 min 16 s to 2 min 3 s [V] |
| Stack Overflow runs on 9 on-premises web servers | True in 2016; fully in the cloud since 2025 [V] |
| Airbnb's monolith was eliminated | In late 2021 the speaker described a deprecation in its third year [V] |
| DataSift processed 120,000 tweets/s (headline) | That was peak *delivery* across customer streams; intake was 250 million a day, 2,900/s on average [V] |
| Uber's index handled a million writes/s | It was the design goal, in a 2015 talk write-up [V] |

Two more from newsletters, judged by arithmetic and recall, not by opening the primary:

| Claim | Check |
|---|---|
| PayPal ran a billion transactions a day on 8 machines | Plausible for one application's requests, not for the company's payments [R]; see [marketplaces-commerce.md](marketplaces-commerce.md) |
| McDonald's handles 20,000 orders/s | 64 million customers a day average 741/s, so this is capacity [S, calculated] |

### Tests for a number

- **Unit**: requests, queries, events, messages and fan-out deliveries differ by orders of magnitude for the same traffic.
- **Average or peak**: divide a daily total by 86,400, then compare with any "peak" quoted. A peak of 2-5x average is common for consumer traffic.
- **Population**: registered, monthly, daily, or concurrent?
- **Baseline**: "20-33x better" than what? For YouTube's VCU it is a tuned software baseline on ordinary servers [V].
- **In or out**: fan-out makes delivery far larger than intake. Ask which side was counted.
- **Goal or measurement**: "designed for" is not "observed".
- **Whole company or one unit**: Salesforce's 1.3 billion transactions a day in 2013 were spread over 23 instances, about 650/s each on average [V, calculated].
- **Self-consistency**: a page updated over years can disagree with itself. The PlentyOfFish post gives two revenue figures, and the Google one two counts of MapReduce programs. Quote neither without its date.
- **Cross-check**: multiply it out. Discord: 177 nodes x about 4 TB = 708 TB, and 72 nodes x 9 TB = 648 TB. The two layouts hold similar totals, so the figures agree. Also 3.2 million messages/s x 9 days (777,600 s) = 2.5 trillion, which fits "trillions".

## When copying a big company's design is wrong

**Different scale.** Work out the user's real load first. Levels.fyi reported one of its busiest services on a single Node.js instance at 60,000 requests an hour [V]. That sounds large and is 17 per second on average.

**Different bottleneck.** Uber's 2016 move from Postgres to MySQL turned on index write amplification, WAL-based replication across data centres, version upgrades and connection counts, on Postgres 9.2 [V]. Logical replication (built in since Postgres 10) changes two of those four [R]. A team with 50 connections and few indexes has none of these problems.

**Different load shape.** Playfish's games kept state in the client, so 60% of database work was writes. Twelve read replicas did not help; two shards did [V, 2010]. The usual advice of cache first, replicas next assumes a read-heavy site. Check the read:write ratio before borrowing the order of steps.

**Different organisation.** A write-up of a 2016 Uber talk says the service count followed from hiring, from 200 to 2,000 engineers in 18 months, and not from traffic [V]. Service boundaries at Uber (about 2,200 services in 2020 [V]) reflect thousands of engineers. Uber's own advice in that post is that startups should consider delaying, because the operational benefit rarely offsets the complexity at small scale [V].

**Hidden platform.** The visible design rests on things the post takes for granted: deploy tooling, service discovery, tracing, on-call rotations, a storage team. Threads launched in 2023 after about five months of technical work by a small team [S], on key-value stores, a serverless platform and capacity pools that Meta had built over years [V]. The lesson is the value of the platform, not that five months is enough.

**Different loss tolerance.** The original Kafka producer did not wait for broker acknowledgement [V]. That suited activity logs. It is wrong for payments. Kafka today is configured differently, but the point holds: read what the design was allowed to lose.

**The gap has closed.** GFS, Magic Pocket, in-house sharding layers and home-grown gateways filled holes. Ask what the same team would buy now.

**Fashion and incentive.** Posts help hiring and promotion. New technology is over-represented; "we added an index" is under-represented.

**Different stage.** TripAdvisor rewrote its members feature as it grew from tens of thousands to millions to tens of millions, and judged that designing for the last stage first would have been slower and worse [V, 2011]. Copy the version that matches the user's stage.

### Growth ladders are teaching stories

Posts such as [scaling to 10 million users on AWS](https://newsletter.systemdesign.one/p/aws-scale) (2023) and [to 100 million on GCP](https://newsletter.systemdesign.one/p/google-cloud-scalability) (2024, free part ends at one million) [S] follow invented startups. Use them for the *order* of steps and the trigger of each. The user counts are decoration: no request rate, data size or cost comes with them.

| Trigger in the stories | Step |
|---|---|
| Memory or disk full on the only machine | Bigger machine, then the database on its own machine |
| A zone or the only server fails | Second zone, load balancer, replica with failover |
| Servers at capacity | Sessions out of the servers, then more servers |
| Repeated reads, static files | Cache, CDN and object storage |
| Peak far above average | Autoscaling |
| Cached DNS still points at dead servers | One global address with health checks |
| Writes contend | Split by domain, then shard; or adopt a distributed SQL database |

Where they disagree is informative. The AWS story shards by hand late on and loses joins across databases. The GCP story moves to Spanner at one million users to avoid that work, which trades engineering time for money and lock-in [R].

> Source corrections [R]: running each server "at full capacity" (AWS story, half a million users) contradicts its own 99.99% target. With two zones, losing one doubles the load on the other, so stay below 50%; with three, below 67%. The AWS story treats microservices as a stage everyone reaches; Shopify and Stack Overflow show otherwise.

Thresholds in real units: sd-core-principles, `staged-scaling.md`.

### What to copy instead

| Copy | Avoid copying |
|---|---|
| The order in which they tried things | The final diagram |
| The metric that triggered the change | The date or user count at which it happened |
| The safety method: dual write, shadow read, percentage rollout, rollback | The specific database |
| The failure they did not expect | The staffing model |
| The constraint they accepted ("no cross-shard transactions") | The branding of the pattern |

## Migration method that recurs

The most transferable material in this whole collection is how the changes were made. The same sequence appears at Discord, Figma, Reddit, Levels.fyi and Airbnb.

1. **Put an interface in front** of the old store, so callers stop caring.
2. **Dual write**, old store authoritative. Decide what happens when one write fails: log and repair, never fail silently.
3. **Backfill** history. Guard against an old backfill row overwriting a newer live write: compare versions or insert only if absent.
4. **Shadow read** and compare, sampling in production. Classify mismatches; some are bugs in the *old* path.
5. **Shift reads by percentage**, with a switch to go back.
6. **Make the new store authoritative**, keep writing to the old one for a rollback window.
7. **Delete the old path.** Budget for it. Unfinished migrations are a standing tax, and Airbnb's speaker lists finishing them as a lesson [V].

Figma adds one refinement: separate *logical* sharding (the application behaves as if sharded, through views on one physical database, reversible by configuration) from *physical* sharding (data moves) [V]. The risky behaviour change is then tested without the irreversible step.

Canva replaces step 2 with a queue: each write or read sends only the *ID*, and a worker copies the current row from the old store. That avoids half-failed dual writes and needs no ordering, at the price of a short lag ([lean-and-storage.md](lean-and-storage.md)) [V].

Watch during migration: mismatch rate, dual-write failure count, replication or CDC lag, backfill rate, p99 on both paths, and the age of the oldest unreconciled row.

## Precedent brief template

Use this when the user asks for a precedent to support a design. Half a page is enough.

```text
Question        Should we shard Postgres now?
Our numbers     1.2 TB, biggest table 400 GB, 9k peak QPS, 4 engineers
Precedent A     Figma 2020-2023. Trigger: multi-TB, billion-row tables; vacuum and
                RDS IOPS limits. Did vertical split first. Evidence: primary, 2024.
Precedent B     Slack 2016-2020. Trigger: workspace shards could not hold large customers.
                Adopted Vitess instead of writing sharding. Evidence: primary, 2020.
Counterexample  Stack Overflow 2016. About 5.8k SQL queries/s on average, 4 SQL Servers,
                no sharding mentioned. Evidence: primary, 2016.
What transfers  Order of steps; hash the shard key; co-locate tables that join.
What does not   Figma's proxy (dedicated database team, nine months to first table).
Recommendation  Do not shard. Add pooling and one replica, split out the event table.
Revisit when    Any table passes 1 TB, vacuum misses its window, or IOPS exceed 70%.
Confidence      High on the order; medium on the thresholds, which are ours.
```

(504,816,843 SQL queries in a day / 86,400 = 5,843 per second.)

## Worked example: "Discord uses ScyllaDB, should we?"

User: a support-chat product, 40 messages per second at peak, 300 GB, Postgres, three engineers.

- Load: 40 x 86,400 = 3.5 million a day even if peak lasted all day. One Postgres instance handles this easily.
- Discord's trigger was hot partitions and JVM and compaction toil at 177 nodes. The user has neither.
- What Discord ran at a comparable size was a single replica set, and it left at about 100 million messages when data and index no longer fitted in RAM [S].
- Transferable now: a message key of (conversation, time-ordered ID); reading newest-first; coalescing identical reads if one conversation becomes hot; a plan to move old messages out.
- Answer: stay on Postgres, partition the message table by time, and revisit when the hot index no longer fits in memory.

## Failure modes of case-based reasoning

| Symptom | Cause | Fix |
|---|---|---|
| Every precedent agrees | Searched for confirmation | Search "moving away from X", "X postmortem" |
| Design needs six new systems | Copied an end state | Ask which single measured problem comes first |
| Argument rests on a company name | No constraint match | Redo the fit test in SKILL.md |
| Numbers disagree between articles | Different years or units | Date each one; quote the primary |
| A rule says "never do X", yet a success did X | The success had a condition that made X safe: PlentyOfFish used sticky sessions because a lost login was harmless there | State the condition with the rule |
| "They are huge, so it scales" | Their load is split over thousands of cells or shards | Compare per-node or per-shard load instead |
