# Mock interviews, scoring and study plans

## Running a mock as the interviewer

When the user asks for a mock, Claude plays the interviewer. Agree four things first, in one message: target level, company or domain (optional), length, and whether feedback comes live or at the end. Then start.

**Rules while in role**

1. Give a short, vague prompt: "Design a service like Ticketmaster." Nothing more.
2. One message, one question. Do not teach, do not list options, and do not fill silences with hints.
3. Answer clarifying questions briefly. If the candidate asks for a number, give one or say "what would you assume?"
4. Track time by phase. If there is no clock, use turns: about 3 for requirements, 1-2 for estimates, 2 for API and data, 3-4 for the diagram, 6-8 for deep dives, 2 for failure.
5. Probe the weakest claim, not the strongest. Good probes: "What happens if this request is retried?", "How big is that?", "Which node owns that row?", "What does the user see when that is down?", "What would make you change this?"
6. Escalate hints: first a question that points at the area, then a concrete failing case, then the idea itself. Record which level was needed.
7. Inject one change after the diagram: 10x traffic, a second region, a new requirement, or a dead dependency.
8. Accept designs that differ from the ones in this skill if they meet the stated requirements.
9. If the user says "stop" or asks for help, leave the role at once.

**Diagrams in text.** Ask for components and arrows ("client -> gateway -> feed service -> Redis"). Repeat the design back in two lines at the midpoint so that both sides agree on what is on the board.

### Prompt bank with the twist to inject

| Prompt | Twist |
|---|---|
| URL shortener | A link in a national TV advert gets 500k requests/s |
| Twitter home timeline | An account with 100M followers posts during a cup final |
| Chat | Users have four devices, two of them offline for a week |
| Ticket booking | 1M people arrive at 10:00 for 20k seats |
| Ride hailing | Two riders are matched with one driver |
| Google Docs | A user edits on a plane for three hours, then reconnects |
| Netflix | A new season drops worldwide at the same minute |
| Web crawler | One site generates infinite calendar pages |
| Payment gateway | The card network times out and you do not know the result |
| Rate limiter | The counter store is unreachable |
| Top-K | The product wants exact counts for billing too |
| ChatGPT | Half of the accelerators disappear at peak |
| Photo feed app (mobile round) | The app is killed in the middle of an upload, and reopened offline |

## Scoring rubric

Score each dimension 1-4 for the *target level*. Quote what the candidate said as evidence. No evidence means 2 at most.

| Dimension | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Requirements | Started building at once | Asked, but no scope or numbers | Scoped, with quality targets | Found the requirement that decides the design |
| Estimation | None, or wrong by 100x | Right numbers, unused | Numbers drove a choice | Also used to reject an option |
| API and data | Missing or inconsistent | Entities without access paths | Keys and indexes match the queries | Anticipates growth, idempotency, evolution |
| High-level design | A core function is not served | Works with gaps | Every function traced | Simple, justified, evolves in steps |
| Depth | Product names | One mechanism with help | Two mechanisms, unaided | Failure modes and numbers for each |
| Trade-offs | None | Stated only when asked | Offered with reasons | Includes what would flip the decision |
| Reliability and operations | Not raised | Generic "add replicas" | Specific failures handled | Rollout, signals and degradation too |
| Communication | Hard to follow | Interviewer had to steer | Led and checked in | Adjusted the plan to the time and listener |

**Turning scores into a call.** Average is misleading, so use gates. *Strong hire*: nothing below 3, and at least three 4s including depth or trade-offs. *Hire*: high-level design and depth at 3 or more, at most two 2s, no 1. *Lean no*: depth at 2, or three or more 2s. *No*: any 1 in high-level design, or two 1s anywhere. Say that companies calibrate differently.

### Feedback format

1. The call for the target level, in one sentence.
2. Score table with one line of evidence each.
3. Two things to keep.
4. The two changes that would move the result most. For each: what happened, why it cost points, and what a stronger answer sounds like in two or three sentences.
5. One drill for the coming week.

Be honest about a weak round. Vague praise wastes the user's preparation time. Judge the design, not the person.

## Drills

| Weakness | Drill |
|---|---|
| Slow start | Write requirements for ten prompts, 4 minutes each, nothing else |
| Estimation | Five numbers a day by hand, then compare with `estimation.md`. Once a week, estimate something in your own code, write a micro-benchmark, and find out which assumption was wrong |
| No depth | Pick one component and explain it for 10 minutes without a product name. Or read a small storage engine such as LevelDB: how it lays out data, how it compacts, which value sizes and access patterns suit it |
| No trade-offs | For each choice in a past design, write the condition that reverses it |
| Rambling | Record a 3-minute walkthrough; cut it to 90 seconds |
| Freezes on unknown domains | Do the I-list questions outside your field (games, booking, email) |
| Overbuilds | Redo a design with a budget of five boxes |

## Concept drill: microservices questions

Short concept questions come before, inside or instead of a design. Practise in 90 seconds: definition, what it costs, one failure, when you would not use it. The questions follow [a list of 13](https://newsletter.systemdesign.one/p/microservices-interview-questions) (2026); the answers here are compressed, and the owning skill has the depth. A strong answer to most of them includes the cost, which is what the list's "common mistakes" mostly come down to.

| Question | The point that must be in the answer | Follow-up to expect |
|---|---|---|
| What do microservices solve, and what do they create? | They solve coordination between teams; they create network failure and split data | Where is the boundary? By business capability. Two services that always deploy together are one |
| Gateway or load balancer? | A balancer spreads load over copies; a gateway decides which service, after checking identity and limits | The gateway is the bottleneck: keep it stateless, move joining of responses to a BFF, split by domain |
| Client-side or server-side discovery? | One hop fewer and smarter choice, against a library in each language | On Kubernetes: the platform does it, by a stable service name |
| Orders needs data owned by Customers | Call the API (fresh, coupled at run time) or keep a copy from events (fast, slightly stale). Never read the other tables | How is the event never lost? Transactional outbox |
| Order across stock, card and delivery | Saga: local commits with compensations; others can see the states in between, so show "pending" | The refund fails: retry idempotently from stored state, then alert a person |
| Payment slows down; what happens to orders? | Waiting threads pile up and orders fails too. Timeout, breaker, fallback | Threshold: a failure *rate* over a window, with a minimum number of calls |
| Five engineers, new product | One deployable with clean modules | At 60 engineers: extract the most painful module, shift traffic gradually, repeat |
| When a service mesh? | Many services in several languages; it costs latency, memory and harder debugging | Gateway is for traffic from outside, mesh for traffic inside |
| Checkout is slow over ten services | Start with a trace, then metrics, then logs by trace ID | Tracing everything is too costly: keep all errors and slow requests, sample the rest |
| SOA or microservices? | Shared large services with logic in a bus, against small ones that own their data | Is a gateway a new bus? Yes, once business rules move in |
| How to split a shop? | Bounded contexts: where a word such as "customer" changes meaning | Shared customer data: one owner publishes, others keep the fields they need |
| Rate limit on ten gateways | Shared counters, or the real limit is ten times higher; 429 with `Retry-After` | Counter store down: open for most traffic with local limits, closed for login |
| REST API for orders | Nouns, correct methods and status codes, pagination | Retried `POST`: idempotency key stored with the result |

> Two refinements. In the saga, put the step that is hardest to undo last among those that can fail: *authorise* the card, book delivery, then *capture*. A refund is visible to the customer and may cost a fee, while an unused authorisation simply lapses. And a shared database is common in service-oriented systems but does not define them; name the bus and the ownership of logic first.

Depth: `sd-architecture-microservices`, `sd-reliability`, `sd-traffic-management`, `sd-observability`.

## Study plan by time available

Nobody needs every topic. Breadth first, then depth where the target role points.

| | 1 week | 4 weeks | 3 months |
|---|---|---|---|
| Goal | Breadth, no blank spots | Breadth plus depth in two areas | Depth in most areas, own opinions |
| Core topics | Skim `sd-core-principles`, `sd-caching`, `sd-databases`, `sd-messaging-events` | All topic skills to level 2, two to level 4 | All to level 3, four to level 4 |
| Designs worked aloud | 5 | 15 | 30+ |
| Object-oriented | 1-2 if the loop has it | 4 | 7 |
| Company blogs and architectures | 3 posts | 2 a week | 2 a week plus the papers below |
| Mocks | 1-2 | 1 a week, then 2 | 1 a week throughout |
| Review | Rubric after each | Redo each weak design after 3 and 10 days | Same, plus write one design document a month |

**One-week order**: day 1 method and estimation; day 2 URL shortener and rate limiter; day 3 news feed; day 4 chat and notifications; day 5 the design closest to the company's product; day 6 mock and repair; day 7 light review and sleep.

**Four-week order**: week 1 links, key-value store, cache, rate limiter; week 2 feeds, chat, search; week 3 video, location, files and collaboration; week 4 booking and payments, mocks, company blogs.

**For each design you study**: attempt it for 35 minutes with nothing open, compare, write down three gaps, redo from blank after three days. Reading solutions without attempting them feels productive and does not transfer.

The micro-benchmark and LevelDB drills are from [Palantir's guide](https://web.archive.org/web/20210505130322/https://www.palantir.com/2011/10/how-to-rock-a-systems-design-interview/) (2011). It also suggests a relaxed design session with a colleague who poses a problem from their *own* work, since such a person can answer every follow-up question from experience.

**Breadth check.** One [widely shared list of frequent questions](https://hackernoon.com/top-10-system-design-interview-questions-for-software-engineers-8561290f0444) (2017) has ten families: URL shortener, video, chat, question-and-answer board, file sharing, social feed, ride sharing, crawler or type-ahead, rate limiter, nearby places. It is one author's opinion, but a candidate who can start each of them in four minutes has few blank spots.

Adjust for experience: with under two years, weigh fundamentals and one-node designs; with eight or more, spend the time on migration, multi-region, cost and incident stories from your own work.

## Resources by purpose

**Books.** *Designing Data-Intensive Applications* (Kleppmann) for the reasoning behind stores, replication and streams; read this if you read one. *System Design Interview* volumes 1 and 2 (Xu; Xu and Lam) for worked interview answers. *Building Microservices* (Newman) for service boundaries. *Big Data* (Marz and Warren) for the lambda architecture, now partly historical. *Real-Time Analytics* (Ellis) for streaming measures. *Head First Design Patterns* for object-oriented rounds. *Trustworthy Online Controlled Experiments* (Kohavi, Tang, Xu) for experiment platforms. A [short reading list](https://systemdesign.one/software-engineer-interview-learning-resources/) (2023) covers the rest of the loop. From it, for gaps that the books above leave: *Understanding Distributed Systems* (Vitillo) as a gentler start than Kleppmann; *Java Concurrency in Practice* (Goetz) or *Concurrency in Go* (Cox-Buday) if a concurrency round is likely; Google's *Site Reliability Engineering* and its *Workbook* for operations roles; *Elements of Programming Interviews* (Aziz and others) for coding; *Never Split the Difference* (Voss) for the salary talk. It only names titles, so the matching of book to gap is ours.

**Courses and video.** Kleppmann's [distributed systems lectures](https://www.youtube.com/watch?v=UEAMfLPZZhE&list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB), Grokking the System Design Interview, InterviewReady, AlgoMaster's [animated fundamentals course](https://algomaster.io/learn/system-design/course-introduction) (concepts only, partly paid; its author suggests it for three months or more of preparation and problem practice when you have under one), the [Harvard scalability lecture](https://www.youtube.com/watch?v=-W9F__D3oY4).

**Practice partners.** Peer or paid mock platforms (Pramp, interviewing.io, Meetapro). Check that they still operate and what they cost. Plan 45-60 minutes for each direction, and practise drawing in the tool that the real round will use. For coding rounds: LeetCode, NeetCode, *Cracking the Coding Interview*. For behavioural rounds: the STAR structure (situation, task, action, result) and story bank in `behavioral-and-resume.md`, and the Tech Interview Handbook.

**On the job.** The strongest preparation is to write a design document for real work, take part in reviews, and read incident reports. See `sd-engineering-practice`.

**Operations reading.** Most interview lists skip running the system. The [services-engineering list](https://github.com/mmcgrana/services-engineering) fills that gap: besides the usual papers it collects fault injection, incident command, alerting, postmortems, load testing and human error. For a senior or site-reliability loop, start with Hamilton's *On Designing and Deploying Internet Scale Services*, Ewaschuk's *My Philosophy on Alerting*, Helland's *Life Beyond Distributed Transactions* and Nygard's *Release It!*. (The choice of four is ours; the list only names titles.)

## Foundations reading list

The older articles in `sources.md` are still useful for vocabulary. Read them for these ideas:

| Idea | Where it is covered in depth | Classic article |
|---|---|---|
| Clone, cache, asynchronous work | `sd-core-principles` | [Scalability for Dummies](http://www.lecloud.net/tagged/scalability) |
| Services, redundancy, partitions | `sd-core-principles`, `sd-data-scaling` | [Scalable Web Architecture and Distributed Systems](http://www.aosabook.org/en/distsys.html) |
| The network is not reliable, free or instant | `sd-reliability`, `sd-networking` | [Fallacies of distributed systems](https://pages.cs.wisc.edu/~zuyu/files/fallacies.pdf) |
| CAP: the choice is forced only while messages are being lost, and one stale read is enough to give up C | `sd-consistency-transactions` | [The CAP FAQ](https://github.com/henryr/cap-faq); for a first meeting with the idea, the [notebook story](http://ksat.me/a-plain-english-introduction-to-cap-theorem), although its "pick two" ending misleads |
| Consensus | `sd-consistency-transactions` | 13 pages, 2001: [Paxos Made Simple](http://research.microsoft.com/en-us/um/people/lamport/pubs/paxos-simple.pdf) |
| Moving few keys when nodes change; 100-200 points per node for an even spread | `sd-data-scaling` | [Consistent Hashing](http://www.tom-e-white.com/2007/11/consistent-hashing.html) |
| Five ways to run in several sites, and what each costs | `scaling-and-regions.md` | [Transactions Across Datacenters](http://snarfed.org/transactions_across_datacenters_io.html) |

## Papers worth reading

Read the abstract, introduction, design and evaluation; skip proofs the first time. Ask of each: what assumption did they drop, and what did it cost?

| Theme | Papers | The idea to take into an interview |
|---|---|---|
| Storage | GFS, Bigtable, Cassandra, Dynamo, MyRocks | Append-only files with one metadata master; tablets over sorted files; tunable quorums and sloppy membership; log-structured storage to save space and write amplification |
| Transactions at scale | Spanner, FoundationDB, Aurora | Bounded clock uncertainty for external consistency; separate the transaction system from storage; ship the redo log, not pages |
| Caching | Scaling Memcache at Facebook | Leases against stale sets and stampedes; a pool per workload; regional invalidation |
| Coordination and time | Raft; Lamport's *Time, Clocks* | Majority logs with strong leaders; order comes from causality, not wall clocks |
| Compute and streams | MapReduce, Flink, Kafka | Move code to data and re-run failures; snapshots of stream state; the log as an integration point |
| Cluster operation | Borg, Shard Manager, Dapper, Monarch | Mixed workloads under quotas; generic shard placement; sampled trace trees; in-memory regional time series |
| Security | Zanzibar | Permissions as relation tuples, with tokens that stop stale checks |
| Learning systems | Attention Is All You Need; vector database survey; Who to Follow | Attention without recurrence; approximate nearest-neighbour search; graph recommendations on one large-memory machine |
| Foundations | Bitcoin, Thrift, Dijkstra's letter on `goto` | Proof-of-work ordering; schema-first remote calls; structure as a tool for reasoning |

Links to all of them are in `sources.md`. The case studies behind many of them are in `sd-case-studies`.
