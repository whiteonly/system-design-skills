# Incidents and reversals

Outages show how a design really behaves, and reversals show its cost. Both are better evidence than launch posts. Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled.

## Incidents

### GitHub, October 2018: 43 seconds became 24 hours

Source: [post-incident analysis](https://github.blog/2018-10-30-oct21-post-incident-analysis/) [V].

Maintenance cut the link between the US East hub and the main East data centre for 43 seconds. Orchestrator, seeing a majority without the East, promoted MySQL primaries on the West coast. When the link returned, both sides held writes the other lacked, and applications in the East now crossed the country for each query. GitHub chose data integrity over speed, restored replicas from backup, and was degraded for 24 hours 11 minutes. One busy cluster had 954 writes to reconcile.

- Automatic failover across regions needs the *application* to work from the other region too. If it does not, keep promotion inside a region and let a person decide on the rest.
- Set the failover delay longer than a common network blip.
- Asynchronous replication plus automatic promotion means accepting lost or forked writes. Say so beforehand.
- Test how long a multi-terabyte restore takes. Theirs took hours.

### Reddit, March 2023: the Pi Day outage

Source: r/RedditEng post, read through summaries [S]. 314 minutes.

An upgrade of the oldest, largest Kubernetes cluster from 1.23 to 1.24 removed the `master` node label. The network layer (Calico) picked its route reflectors by that label, found none, and pod networking failed across the cluster. The setting was not in code where someone would see it.

- Search configuration, not only code, for names removed in an upgrade.
- One very large hand-built cluster cannot be rehearsed. Prefer several alike, upgraded one at a time.
- Kubernetes control planes do not support simple downgrade, so rollback means restoring a backup. Rehearse it.

### Slack, June 2021: one zone hurt every zone

Source: [Slack's Migration to a Cellular Architecture, August 2023](https://slack.engineering/slacks-migration-to-a-cellular-architecture/) [V].

A failing network link in one AWS zone gave a *grey failure*: components disagreed on who was healthy, and requests crossing zones spread the errors. The response was to keep each request inside one zone, so that a zone is a unit that can be drained at the edge. Targets: drain within 5 minutes, in 1% steps, with no user-visible errors, and with no dependence on anything in the drained zone. Envoy weights do the shifting.

- You do not need to diagnose a grey failure; you need to leave it.
- Costs: each zone needs spare capacity (three zones: each must take 50% more), and strongly consistent stores cannot be fully siloed.

### Others worth knowing

All [R]; find the official postmortem before quoting details.

| Incident | Mechanism | Lesson |
|---|---|---|
| AWS S3, February 2017 | Operator command removed too many servers; full restart was slow | Limit tools' blast radius; rehearse cold start |
| GitLab, January 2017 | Wrong database directory deleted; several backup methods had been failing silently | A backup is real only after a restore |
| Cloudflare, July 2019 | One firewall regex used all CPU worldwide | Stage configuration like code |
| AWS Kinesis, November 2020 | Added servers pushed each past an OS thread limit | All-to-all meshes have hidden ceilings |
| Facebook, October 2021 | Backbone withdrawn, DNS routes with it; internal tools down too | Recovery tools must not depend on production |
| Roblox, October 2021 | Consul contention; about three days | Shared coordination is a single failure domain |
| AWS us-east-1, October 2025 | DNS automation race for DynamoDB, then dependent services | Know which control planes you rely on indirectly |

## Reversals

### Segment: 140+ services back to one

Source: [Goodbye Microservices, July 2018](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices) [V].

Segment sends customer events to 140+ destinations. A shared queue meant one slow partner delayed all, so each destination got its own queue, service and repository. Shared library versions then drifted, each destination added operational work, and three full-time engineers spent most of their time keeping things alive. They built one service, one repository, one version of each of 120 dependencies, and a system (Centrifuge) that isolates delivery without a queue per partner. Tests replay recorded HTTP traffic, cutting the run from up to an hour to milliseconds. Library improvements went from 32 to 46 in a year.

Given up, by their own account: one crash affects everything, in-memory caches work less well, and a dependency upgrade can break many destinations.

Lesson: the need was fault isolation between *partners*. That is a queueing problem, and process boundaries were an expensive way to solve it.

### Prime Video: a monitoring tool, not the service

Source: secondary coverage of the March 2023 post, for example [InfoQ](https://infoq.com/news/2023/05/prime-ec2-ecs-saves-costs) [S].

A tool that inspects streams for audio and video defects was built from Step Functions and Lambda, passing frames through S3. State transitions and storage calls made it costly at volume. Putting the steps in one ECS task, exchanging data in memory, cut infrastructure cost by over 90%.

More detail from a [2023 newsletter account](https://newsletter.systemdesign.one/p/prime-video-microservices) [S]:

- The first version was meant only for the most-watched streams. The need grew to thousands at once, so the design failed at a load it was not built for.
- Two separate limits appeared: price per state transition, at least one for every second of video, and an *account-wide quota* on transitions. More money fixes only the first.
- After the merge, scaling meant many detector instances per EC2 machine, and more machines. Capacity was reserved in advance at a discount, a part of the saving that has nothing to do with architecture.

What to conclude:

- It was one internal workload. Prime Video did not "return to a monolith".
- Serverless orchestration charges per step. Example with an assumed $25 per million transitions: 1 step per second per stream, over 1,000 streams for 30 days = 2.6 billion transitions = $64,800. Fine per order, wrong per frame.
- Good sequence even so: ship quickly with managed parts, measure, then merge the hot path.

### Uber: Postgres to MySQL

Source: [Uber Engineering, July 2016](https://www.uber.com/blog/postgres-to-mysql-migration/) [V]. Based on Postgres 9.2.

| Complaint in 2016 | Today [R] |
|---|---|
| Updating one column rewrites entries in every index, since indexes point at physical rows | Still true in general. HOT updates avoid it when no indexed column changes and the page has room; lower `fillfactor` to help |
| Physical replication is bulky across data centres | Logical replication is built in since version 10 |
| Major upgrades need long downtime | Logical replication allows a short cutover |
| One process per connection | Still true; a pooler is standard |

InnoDB's secondary indexes store the primary key, so moving a row does not touch them, but a lookup needs two steps. It is a trade, not a win. The post was also about building Schemaless on top, a sharded append-only store. Lesson: the cause was a specific write pattern with many indexes. Do not cite it as "Postgres does not scale"; Figma and Reddit in this collection show the opposite.

### More changes of mind

| Company | From → to | Reason | Where |
|---|---|---|---|
| Discord | MongoDB → Cassandra → ScyllaDB | RAM limit, then hot partitions and GC | [messaging-realtime.md](messaging-realtime.md) |
| Airbnb, Uber | Many services → grouped domains | Dependency graph beyond human grasp | [marketplaces-commerce.md](marketplaces-commerce.md) |
| Pinterest | Seven data stores → four | Each failed differently | [social-feeds.md](social-feeds.md) |
| LinkedIn | Removed mid-tier caches | Invalidation complexity | [social-feeds.md](social-feeds.md) |
| Dropbox | S3 → own storage | Exabyte scale, core business | [lean-and-storage.md](lean-and-storage.md) |
| Stack Overflow | Own servers → cloud | Site closing, coupling to hardware | [lean-and-storage.md](lean-and-storage.md) |
| Dropbox | Old sync engine → full rewrite | Data model could not express valid states | [lean-and-storage.md](lean-and-storage.md) |
| Slack | Shard by workspace → Vitess | Tenants outgrew shards | [messaging-realtime.md](messaging-realtime.md) |

The last few rows run in opposite directions, which is the point. There is no industry-wide destination. Each move followed a constraint that can be named.

## Breaking a monolith, if you must

Main source: [How to break a Monolith into Microservices, April 2018](https://martinfowler.com/articles/break-monolith-into-microservices.html) [V], by Zhamak Dehghani of Thoughtworks. It is a consultant's guide built on an invented online shop, not a case with results. Its first advice is to check whether the split is right at all, since the total cost is high.

| Step | Advice in the article [V] | Shop example |
|---|---|---|
| 1. Warm up | Extract something simple at the edge, needing few client changes and perhaps no data store. The early risk is *operating* services, so build the pipeline, monitoring and security with it | Login |
| 2. Order by dependency | New services should not call back into the monolith; the monolith calling them is fine. If a call back is unavoidable, add a clean API and an anti-corruption layer | Promotions before checkout, because checkout uses promotions |
| 3. Break the sticky part | Find the vague concept everything depends on and split it by meaning. Do not move it out whole | The web session: wish list, payment preferences |
| 4. Take the data too | Moving only the interface or logic leaves everyone tied to one schema | Capability, its data and its callers move together |
| 5. Choose by value and change | Compare commit history with the roadmap | Personalisation |
| 6. Usually rewrite | Old code is full of configuration, storage and framework glue. Reuse only valuable, clean logic | Rewrite customer profile; reuse pricing rules |
| 7. Start large | Splitting along database tables gives many thin services that cannot be released alone | One "buy" service first; basket and checkout later |
| 8. Finish each step | Build, move *all* consumers, delete the old path | Two login paths are worse than one |

Step 8 is the one most often skipped. Programmes lose funding or attention, so each step should leave the system better even if it is the last. Count old paths still alive, not services created.

What the cases in this collection add:

- Name the pain with a number first: deploy lead time, merge conflicts, blocked teams.
- Enforce module boundaries inside the monolith and measure again. If that fixes it, stop; Shopify kept its core as one application this way [R].
- Segment shows the danger in steps 5 and 7: one service per partner was a natural boundary and still too small to operate.
- Standardise request identity, tracing, ownership records and service templates before the tenth service. Airbnb and Uber both paid for doing this late.
- Step 6 needs care [R]: a rewrite also loses undocumented rules. Run old and new side by side and compare results before switching.

See sd-architecture-microservices.

## Using a postmortem

Ask of any incident: what was the trigger, what latent condition made it matter, what made it last, what would have limited it? Duration usually comes from the third. GitHub's trigger lasted 43 seconds and the outage 87,060, about 2,000 times longer. Review the user's design for the same latent condition, not for the same trigger.
