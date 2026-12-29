# Interview method

How to run a system design round from the first sentence to the last, what each level is judged on, and what to say when it goes wrong. For numbers see `estimation.md`; for practice and scoring see `mock-and-study.md`.

## What the interviewer is measuring

There is no reference answer. [Palantir's guide](https://web.archive.org/web/20210505130322/https://www.palantir.com/2011/10/how-to-rock-a-systems-design-interview/) (2011) calls the finished design a side effect: the reasoning behind each choice is what gets judged, and familiarity over a wide area counts for more than mastery of every topic. The interviewer is collecting evidence on five things, and a good round produces some for each:

| Signal | Strong evidence | Weak evidence |
|---|---|---|
| Problem framing | Cuts scope on purpose, names the one or two hard parts early | Builds everything the prompt could mean |
| Design correctness | A request can be traced end to end; data has one owner | Boxes with no arrows, or arrows with no payload |
| Depth | Explains a mechanism, its failure mode and its cost | Product names in place of mechanisms |
| Trade-off reasoning | "X because our reads are 100:1; I would flip to Y if..." | "X is more scalable" |
| Communication | Leads, checks in, absorbs hints | Silent drawing, or defending a wrong turn |

The candidate is expected to drive. Silence from the interviewer usually means "continue", not "wrong".

**Which kind of question is it?** One plan does not fit all. The [AlgoMaster introduction](https://algomaster.io/learn/system-design-interviews/introduction) (May 2026) names six kinds; the advice for each is ours:

| Kind | Example | Where the time goes |
|---|---|---|
| Whole product | News feed, chat | Cut scope hard, then one or two deep dives |
| One component | Rate limiter, key-value store | Guarantees and failure first; hardly any API or user story |
| Data pipeline | Click counting, crawler | Data flow, late and repeated events, replay |
| API | Public payments API | Resources, errors, idempotency, versions, limits |
| Classes | Parking lot | Responsibilities, state, concurrency (`object-oriented-design.md`) |
| Scale something that exists | "Our database is full" | Ask for measurements, find the limit, migrate without downtime |

## The loop and a time budget

Plan for 40 working minutes in a 45-minute slot and 50 in a 60-minute slot.

| Phase | 45 min | 60 min | Leave this phase with |
|---|---|---|---|
| 1. Requirements | 5 | 6 | 3 core functions, 3-4 numbers for quality, an explicit "not doing" list |
| 2. Estimates | 3 | 4 | Peak QPS, bytes stored, bytes per second, and the decision each one drives |
| 3. API and data model | 5 | 7 | Endpoints, entities, keys, main access paths |
| 4. High-level design | 9 | 11 | A diagram that serves every core function |
| 5. Deep dives | 15 | 18 | Two or three hard parts solved with alternatives compared |
| 6. Failure, scale, wrap-up | 3 | 4 | First bottleneck, single points of failure, what to watch, next steps |

If a phase overruns by more than two minutes, say so and move: "I'll park sharding of the user table; the feed is the interesting part." Running out of time before the deep dive is the most common way that a capable engineer fails.

Order matters less than coverage. A much-read [seven-step version](https://hackernoon.com/anatomy-of-a-system-design-interview-4cb57d75a53f) (2017, by an engineer formerly at Facebook and Microsoft) puts the API *before* the estimates, because writing the calls exposes requirements you misunderstood; then data model, a diagram of 5-6 boxes, 2-3 components in depth, bottlenecks. Use that order when the scope still feels vague. Its other warning is worth keeping: have a system that works before you scale it. Default to API and data before the diagram, because the access paths decide the store and the diagram then follows. For a pipeline problem (crawler, video processing, analytics) draw the data flow first and derive the stores from it.

**Other published splits, and why ours differs.**

| Source | Requirements | Data and API | Diagram | Deep dive | Scale, failure, wrap-up |
|---|---|---|---|---|---|
| [AWS interviewer's framework](https://newsletter.systemdesign.one/p/how-to-prepare-for-system-design-interview) (Jama, 2026) | 5 | 10 | 15 | inside the diagram phase | 5 + 5 |
| [Seven ways to fail](https://newsletter.systemdesign.one/p/design-system-newsletter) (2023) | 5 | inside the diagram phase | 10 | 15 | 5 |
| [AlgoMaster framework](https://algomaster.io/learn/system-design-interviews/answering-framework) (June 2026) | 5-6 + 3-4 for estimates | API 3-4 before the diagram, tables 4-5 after it | 7-8 | 15-16 | 2 |
| This file, 45 min | 5 + 3 for estimates | 5 | 9 | 15 | 3 |

They agree on five minutes of requirements and on keeping time for checking the result. Jama puts the most time into the architecture and discusses caching, asynchronous work and consistency while drawing. That works if you go deep *as you draw*. If you tend to add boxes instead, use a separate deep-dive phase. AlgoMaster draws first and designs the tables from the finished diagram. That suits people who think in flows, but check the keys at once, because a store chosen by habit is the usual victim.

**Checkpoints.** Jama failed an Amazon round in 2021 after drawing at once, without confirming anything, while the interviewer smiled. Friendly silence is not agreement. Ask one short question at the end of each phase: "Is this the right scope?", "Does this data model fit what you had in mind?", "Which failure would you like to explore?" The 2023 post adds: ask *whether* capacity numbers are wanted before spending minutes on them. If the answer is no, still say the one number that decides the design.

## Requirements

**Functional.** Write verbs, not features: "post a tweet", "read home timeline". Three is the right number. Move the rest to an "extended" list and say it is out of scope unless there is time.

**Quality attributes.** Turn each adjective into a number or an ordering:

| They say | You ask or propose |
|---|---|
| "Scalable" | Daily active users, peak-to-average ratio, growth in the next two years |
| "Fast" | p99 target for the main read and the main write, measured at the client or the server |
| "Highly available" | 99.9% or 99.99%? Which function must survive when others are down? |
| "Consistent" | Must a user see their own write at once? Must two users never both win? |
| "Durable" | What may be lost in a crash: nothing, or the last second? |
| "Secure" | Who may read this? Any regulated data? |

**Questions that change the design.** Ask these before cosmetic ones:

1. Who are the users, and is a person or a machine on the other end?
2. What is the read:write ratio, and how skewed is access (celebrity, hot product, flash sale)?
3. What is the largest single item and the largest fan-out?
4. How stale may a read be? Where does stale data cause harm (money, seats, permissions)?
5. One region or several? Mobile clients that go offline?
6. Build new or extend something that already exists? The whole path from the client, or only the backend? Which clients?
7. Retention, deletion and legal constraints?

Even for a famous product, say what you believe it does. Your picture of Twitter or Reddit may differ from the interviewer's ([Pramp, 2018](https://blog.pramp.com/how-to-succeed-in-a-system-design-interview-27b35de0df26)). List the entry points too: user actions, calls from other systems, and offline jobs. The third is easy to forget.

If the interviewer says "you decide", decide aloud and write it down as an assumption. Do not ask more than about eight questions.

## Estimates that earn their time

Compute only numbers that select between designs. Before each one, say what it will decide: "I want to know whether the timeline cache fits in memory." If a number changes nothing, skip it. `estimation.md` has the constants and worked examples.

## API and data model

- 3-5 endpoints. Give method, path, key parameters, response, and errors that matter. Take the caller's identity from the auth token, not from a `user_id` parameter.
- Any write that creates something or moves money carries an idempotency key.
- Lists use cursors, not offsets, when items are inserted at the head. (`sd-api-design`)
- For each entity: primary key, partition key, secondary access paths, rough row size.
- Prove the keys with a two-column list: every query from the requirements, and the key or index that serves it. A row that needs a scan or a join over shards means the schema is not finished.
- Then choose the store from the access path. "Key lookup, no joins, 12 billion rows" is an argument for a key-value store. "NoSQL scales better" is not. (`sd-databases`)

## High-level design

Start with the least that works: client, load balancer, stateless service, one database. Trace the main write, then the main read. Add a component only when you can finish the sentence "without this, ___ breaks at ___".

Checklist of parts to consider, not to include by default: DNS and CDN, load balancer or API gateway, stateless services, cache, primary store, object store, search index, queue or log, workers, ID generation, notification path, metrics.

**Refuse the final-diagram jump.** Do not draw the ten-box version of a famous architecture from memory. Evolve: baseline, find the limit, fix that limit, repeat. `scaling-and-regions.md` shows the full progression.

## Deep dives

Pick the parts where the obvious approach fails. If the interviewer has a preference, take theirs. For each:

1. State the problem with a number ("50M followers, so one post is 50M writes").
2. Give two or three approaches, one line each.
3. Choose, with the reason tied to the stated requirements.
4. Say what the choice costs and how it fails.
5. Say what observation would make you change it.

Where the hard part usually is, by problem family:

| Family | Hard part |
|---|---|
| Links, IDs | Unique keys without coordination; hot keys |
| Feeds | Fan-out for high-follower accounts |
| Chat, notifications | Ordering, delivery guarantees, connection state |
| Video | Encoding pipeline cost, edge delivery |
| Location | Write rate of moving objects, matching races |
| Search, ranking | Index sharding, freshness, approximate counting |
| Collaboration, files | Concurrent edits, conflict resolution, dedupe |
| Booking, money | Double booking, exactly-once effects, reconciliation |
| Games | Authority, latency hiding, cheating |
| Infrastructure | Partitioning, replication, membership, failure |

## Failure and wrap-up

**Close by checking against the board.** Read your own requirements list aloud and point at the part that satisfies each one. A requirement with nothing to point at is a gap that you can still name yourself. Then say what you gave up, and what you would build next with another hour.

Walk the main path and kill each box in turn: what does the user see, and how long for? Cover at least a database primary failover, the loss of the cache (can the database take the load cold?), a slow dependency, and a lagging queue. Then name the first bottleneck at 10x, and two or three signals you would alert on.

**Prefer partial failure to total failure.** Say which part may disappear while the rest works. Two patterns from [Hodges' notes](https://www.somethingsimilar.com/2013/01/14/notes-on-distributed-systems-for-young-bloods/) (2013): search stops at a time limit and returns what it has found so far; private messaging is better fully down for a small share of users than missing some messages for everybody. And one feature's outage must not take an unrelated one with it.

**Rolling the design out over a live system.** Senior rounds often ask. The same notes warn against one big cutover and use a separate flag, ramped slowly, for each step:

1. Write to old and new; the old store stays the truth. Raise the share of writes to 100%.
2. Backfill the history.
3. Read from the new store but throw the result away: this tests load and latency.
4. Compare both answers and count the differences.
5. Serve real reads from the new store, a few percent at first.

Until reads have moved fully, any step can be turned back to zero in seconds. The price is that two versions of the infrastructure exist for weeks. Decide in advance when writes to the old store stop, because after that there is no quick way back.

Terms to use precisely:

- *Hot-hot* standby: both sides process and emit, so the receiver must remove duplicates. *Hot-warm*: both process, one emits.
- *Leaderless quorum*: R + W > N makes read and write sets overlap. It does not by itself give linearizable reads: concurrent writes, sloppy quorums and failed partial writes still produce anomalies. (`sd-consistency-transactions`)
- 99.99% is 8.64 s of downtime a day, or 52.6 min a year.

> Source correction: one source describes vertical scalability as adding functionality. Vertical scaling means a bigger machine; horizontal means more machines.

## Coverage checklist

Use it at minute 35 to catch a hole, not as an outline to recite: requirements, architecture, data design, domain boundaries, scalability, reliability, availability, performance, security and abuse, maintainability, testing, client experience, cost, documentation, migration plan. Senior rounds often turn on the last few: how would you roll this out over the existing system, and what does it cost to run?

## Expectations by level

Titles differ between companies; calibrate with the recruiter. The question can be the same at every level and the bar moves.

| Level | Must show | Usually forgiven | Usually fatal |
|---|---|---|---|
| Junior / new grad | Working end-to-end design, sensible schema and API, takes hints | Weak estimates, no multi-region | Cannot trace a request |
| Mid (about 2-5 years) | All core functions, correct cache and index use, one real deep dive | Needs prompting to find the second bottleneck | Buzzwords with no mechanism |
| Senior | Leads the whole round, finds the hard part unprompted, compares options with numbers, covers failure | Gaps outside own specialty, if admitted | No trade-offs; no deep dive |
| Staff and above | Reframes the problem, spends little time on basics, evolves and migrates, weighs cost, teams and operations | Skipping routine boxes | Over-engineering; ignoring organisational and operational cost |

A quick self-test: a mid candidate answers "how"; a senior answers "why this and not that"; a staff candidate also answers "should we, and in what order".

## Phrases that help

- Scoping: "I'll design posting and reading the feed, and leave search and ads out. OK?"
- Deciding: "I'll assume 100M daily users and a 5x peak. Tell me if that is far off."
- Trading off: "Both work. I prefer A here because reads dominate. The cost is stale counts for a few seconds."
- Not knowing: "I haven't run this in production. From first principles, I'd expect the compaction to be the limit; I'd test it by..." Recognising the need and naming a standard solution, honestly labelled, beats scraps of detail about a product you have never used.
- Taking a hint: "You're pointing at the retry case. If the client retries, this inserts twice. Let me fix that."
- Checking in: "I can go deeper on ranking or on delivery. Which is more useful?"

## Recovering

| Situation | Move |
|---|---|
| Unknown domain | Restate it as entities, reads, writes. Ask for one example user session |
| You found a flaw in your own design | Say it, fix it, move on. This scores well |
| Interviewer disagrees | Ask which requirement it breaks. Test both against it. Change your mind if they are right |
| Stuck on a deep dive | Do the naive version, compute where it breaks, fix that one thing |
| Ten minutes left, no deep dive | Freeze the diagram. Pick the hardest single component |
| "What if traffic is 100x?" | Recompute the one number that hurts most, and change only what it breaks |

**Four ways candidates sink a round.** From [How NOT to design Netflix](https://hackernoon.com/how-not-to-design-netflix-in-your-45-minute-system-design-interview-64953391a054) (2017, by a former Facebook and Microsoft interviewer):

- *Names without reasons.* Each product you mention invites "why that one?". His invented dialogue has a candidate reject MySQL for tweets because relational databases do not scale, and then learn that the interviewer's company does exactly that. Give the property you need first, the product second.
- *Posing as an expert.* The interviewer may have built the component. "I know what it is for, not how it works inside" costs little; a bluff that is found out costs the round.
- *Racing to a known answer.* If you have seen the problem before, still ask for requirements and compare two designs, because your reasoning is what is being scored.
- *Too much detail too early.* One box for the system, then 5-6 components with one line each, then the one or two that the interviewer wants to open.

## Using cheat sheets without being caught by them

A list of components is good for noticing what you forgot, and bad as a design. This [long cheat sheet](https://systemdesign.one/system-design-interview-cheatsheet/) (2022, updated 2023) sketches 16 systems, each as a list of steps. Use it like this: cover the page, design for 35 minutes, then compare. For every component on the sheet that you left out, write down what would break without it. Often the answer is "nothing at this scale".

An interviewer will ask "why?" about each line. Several of its lines do not survive the question:

| The sheet says | Say instead |
|---|---|
| Buy a ticket and take the payment with two-phase commit | A card network cannot join your transaction. Hold the seat with an expiry, charge with an idempotency key, then confirm or release (`commerce-and-money.md`) |
| Rate limiter takes a distributed lock for each user | One atomic operation in the store (a counter increment or a short script) needs no lock |
| Scheduler evicts its cache of due tasks by LRU | Eviction would drop a job that is due. Bound that set by time window; the database keeps the rest |
| Crawler never retries 4xx and 5xx pages | 404 and 410 are final. 429 and 503 mean "later": respect `Retry-After` and back off |
| Partition by place with consistent hashing | Hashing destroys closeness on purpose. Partition by cell or city, and split the hot ones |
| Relational stores are slow for places because coordinates are floats | The type is not the problem. An ordinary index sorts by one dimension; a spatial index covers two |
| Doubling of map tiles when zooming out | Each level *in* has four times the tiles; each level out has a quarter |
| Bellman-Ford for routes, as Dijkstra does not scale | Bellman-Ford is slower still, and only needed for negative weights. Road engines precompute shortcuts (`sd-search-geo-bigdata`) |

The general test for any borrowed line: which requirement needs it, what does it cost, and what happens when it fails?

## Preparing for a particular company

Read three to five posts from its engineering blog and identify the recurring constraint (payments: correctness; streaming: egress; marketplaces: matching). Interviewers draw questions from their own domain. The blog lists are in `sources.md`. Do not present the company's own architecture back to it as if you derived it; use it to ask better questions.

## Take-home and AI-assisted variants

- **Take-home document**: use one page of context and requirements, one diagram, a decision log with rejected options, risks and a rollout plan. Reviewers read the decision log first.
- **Review-a-design round**: find the requirement that the design breaks before commenting on style. Rank the findings by harm.
- **Machine-learning design round**: use the frame in `sd-ml-systems` (objective, data, features, model, serving, monitoring) and keep this file's timing.
- **Object-oriented round**: use `object-oriented-design.md`.
- **Front-end round**: the system is the client. Order: requirements, architecture layers, client data model, API, then optimisations, which deserve a good third of the time. Component questions (autocomplete, modal) are judged on keyboard use, focus and async races. Worked example in `frontend-design.md`.
- **Mobile round**: the marks are in local data, sync, lifecycle and battery, not in the backend. Use `mobile-system-design.md`.
- **Behavioural round, introductions, resume**: `behavioral-and-resume.md`. Part of it is scored during the design round too, each time you are challenged.
- AI tools are allowed in some rounds and banned in others. Ask, and follow the rule given.

## Further reading for this file

Interview process: [Anatomy of a System Design Interview](https://hackernoon.com/anatomy-of-a-system-design-interview-4cb57d75a53f) (the seven steps, with Twitter as the example; its sample API passes `user_id`, which should come from the session), [How NOT to design Netflix in your 45-minute interview](https://hackernoon.com/how-not-to-design-netflix-in-your-45-minute-system-design-interview-64953391a054), Palantir's guide (linked at the top; good on what to practise). Judgement about large systems: [Notes on Distributed Systems for Young Bloods](https://www.somethingsimilar.com/2013/01/14/notes-on-distributed-systems-for-young-bloods/) (eighteen short lessons; read this one first), [Introduction to Architecting Systems for Scale](https://lethain.com/introduction-to-architecting-systems-for-scale/) (load balancing, caching, offline work, platform layer; used in `scaling-and-regions.md`), [Jeff Dean's Stanford talk](https://static.googleusercontent.com/media/research.google.com/en//people/jeff/stanford-295-talk.pdf).
