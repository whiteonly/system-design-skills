---
name: sd-interview
description: "System design interview practice and complete worked designs. Use for prompts like design Twitter, Uber, WhatsApp, Netflix, ChatGPT, a URL shortener, rate limiter, ticket booking, web crawler, stock exchange or parking lot; for mock interviews, scoring, study plans, back-of-the-envelope estimates, senior or staff expectations; for mobile (offline sync), front-end and object-oriented design rounds; for behavioral interviews (STAR) and engineer resumes; and for what happens when you type a URL. For depth on one component use its topic skill (sd-caching); for real systems, sd-case-studies."
---

# System design interviews

Worked designs for about 80 problems, the method for running a round, estimation, mock interviews with a scoring rubric, mobile and front-end rounds, object-oriented design with tested code, and the behavioural and resume side of the loop.

## How to work a problem here

First find out which of these the user wants, because the right behaviour differs:

| User wants | Do this |
|---|---|
| "Design X" (an answer) | Produce the design with the eight parts below. Read the matching reference first |
| Practice or a mock | Be the interviewer: short vague prompt, one question per message, no teaching until the end. Read `references/mock-and-study.md` |
| Feedback on their answer | Score with the rubric, quote evidence, name the two changes that matter most |
| Help inside their attempt | Give the smallest hint that unblocks them, not the solution |
| Behavioural practice or a resume review | Work only from their facts, never invent numbers. Read `references/behavioral-and-resume.md` |
| A study plan | Ask time available, level, target company; then use the plan tables |
| A real system to build | Use the design as a start, but use their numbers, team and existing stack, and prefer the smallest version |

If it is unclear, choose from the wording and say so in one line. Do not stop to ask about scope that you can assume and state.

**The eight parts of a design**, in this order, since each decides the next:

1. **Scope**: about three core functions, quality targets as numbers, and what is left out.
2. **Estimates**: peak requests, stored bytes, bandwidth. Keep only numbers that decide something, and say what they decide.
3. **Data model**: keys and access paths. These choose the store.
4. **API**: 3-5 operations, idempotency on writes, cursors on lists.
5. **High-level design**: the fewest boxes that serve the scope, with one write and one read traced through.
6. **Deep dives**: two or three places where the obvious approach breaks. Compare options, choose, state the cost.
7. **Bottlenecks and failures**: kill each box and say what the user sees.
8. **Follow-ups**: what changes with 10x load, a second region, or the next feature.

Look for the *one hard thing* in each problem and spend most of the effort there. For a feed it is fan-out, for booking it is the race for one seat, for Uber it is the ping rate and matching. The rest is routine and should be short.

## Decision guide

**Default choices, and what flips them**

| Question | Default | Flip when |
|---|---|---|
| Store | One relational primary with a standby | Size beyond a few TB, thousands of writes/s sustained, or pure key access at large scale: partitioned key-value |
| Reads slow | Index, then cache, then replicas | Results must be fresh: read the primary, or carry a version |
| Feed | Push on write | Authors with more than 10k-100k followers, or ranking with fresh features: pull |
| Live updates | WebSocket | One direction only: server-sent events. Rare updates: polling. The receiver is another company's server: webhooks |
| Work after the response | Queue and idempotent workers | The user needs the result now: do it in the request |
| Unique keys | Random code with a unique constraint, or a time-ordered 64-bit ID | Gapless numbers are required: transactional counter |
| Concurrent claim on one thing | Conditional update with an expiring hold | Extreme contention: a waiting room or one serial owner |
| Several services change together | Saga with outbox | All in one database: a plain transaction |
| Counting | Exact, partitioned by key | Memory-bound or many dimensions: sketches. Money: always exact |
| Regions | One region, three zones | Loss of a region is unacceptable, distant users, or residency law |
| Services | Few, split by data ownership | Never split only because the diagram looks bare |

**Time in a 45-minute round**: requirements 5, estimates 3, API and data 5, diagram 9, deep dives 15, failures and wrap-up 3. Protect the deep dives.

**Level**: juniors must produce a design that works; seniors must find the hard part unprompted and argue trade-offs with numbers; staff must also question the problem, plan migration, and weigh cost and teams.

## Problem index

| Problem | File in `references/` |
|---|---|
| URL shortener (TinyURL, Bitly), Pastebin, unique ID generator (Snowflake) | `links-and-ids.md` |
| Twitter timeline and search, Facebook news feed, Facebook timeline, Instagram and picture sharing, social graph and shortest path, graph search, tagging service | `feeds-and-social.md` |
| WhatsApp, Messenger, Facebook chat, chat on Redis, notification service (push, SMS, email, scheduled sends), email delivery, Gmail | `messaging-and-email.md` |
| Live comments on a video, online presence, distributed counter (likes, viewers, unread badges), shared real-time platform | `live-interaction.md` |
| Netflix, YouTube, live broadcast (ESPN), live social streaming (Twitch), music streaming (Spotify) | `video.md` |
| Uber, DoorDash, AirTags, blurring faces and plates on maps | `location.md` |
| Web crawler, Google search, search autocomplete (type-ahead), query cache, Amazon sales rank, top-K, trending, recommendations | `search-crawl-rank.md` |
| Key-value store, cache (Memcached), CDN, rate limiter, S3, garbage collection | `infrastructure.md` |
| Google Docs, Dropbox, Kanban board (Trello) | `collaboration-and-files.md` |
| BookMyShow, hotel and home booking (Airbnb, Booking.com), IRCTC, e-commerce, payment gateway (Stripe), subscriptions (Adobe), stock exchange, Mint | `commerce-and-money.md` |
| Online chess, chess engine, card game, real-time game (WarCraft), leaderboard | `games.md` |
| Google Analytics, anomaly detection and PagerDuty, experiment platform, cloud provider (AWS) | `analytics-and-ops.md` |
| ChatGPT, or any chat assistant on a language model | `llm-product-designs.md` |
| Mobile round: offline photo feed, sync engine, outbox, push, local database | `mobile-system-design.md` |
| Front-end round: timeline UI, client store, pagination, windowed lists | `frontend-design.md` |
| Scaling to millions on AWS, several datacentres | `scaling-and-regions.md` |
| Job scheduler, distributed lock service, message queue (Kafka), load balancer, code deployment, online editor and judge (LeetCode), authentication, metrics and logging | `more-designs-platform.md` |
| Zoom, Tinder, Reddit, Google Maps, Yelp and nearby places, flight booking, Shopify, digital wallet, UPI and instant payments | `more-designs-products.md` |
| Parking lot, call center, deck of cards, hash map, LRU cache, chat server, circular array (classes and code) | `object-oriented-design.md` |
| Vending machine (classes, state machine, giving change) | `object-oriented-more.md` |
| "What happens when you type a URL", press Play, send money; I/O wait, Paxos, locks, isolation | `browser-and-low-level.md` |

**A problem that is not listed**: match it by its hard part, then reuse the nearest design. Examples: Slack is chat with larger channels and search; Google Calendar is recurring events plus notifications, with reminders as jobs in a scheduler (`more-designs-platform.md`); Quora is Reddit with answers instead of comment trees (`more-designs-products.md`); a workflow engine is the job scheduler plus dependencies; a shareable favourites list is a small document with an access list.

## Reference map

| File | Read it when |
|---|---|
| `references/method.md` | Someone asks how to approach a round, about levels, phrasing, timing, or recovering from trouble |
| `references/estimation.md` | You need any number: latency, capacity, sizing formulas, worked examples |
| `references/mock-and-study.md` | Mock interview, scoring, drills, microservices concept questions, study plans, books, papers |
| `references/behavioral-and-resume.md` | Behavioural rounds, the introduction, STAR stories, resume bullets and tailoring |
| The 21 design files above | A named problem; read only the section you need |
| `references/sources.md` | You need the original links |

## Going deeper

1. **Concept**: the scope and high-level parts of a design.
2. **Mechanism**: its deep dives.
3. **Implementation**: the SQL, scripts and Python in the files; ask for more and write it, then run it.
4. **Production**: the bottleneck and failure parts, then the topic skill that owns the component.
5. **Research**: the papers in `references/mock-and-study.md`, links in `references/sources.md`.

When the user keeps asking "and then?", go down one box at a time: choose the component, open its topic skill, compute its load from the design's own estimates, and work through what fails. Beyond what the files hold, open primary sources, and tell the user which facts you verified and which you recall. Company numbers age quickly, so give the year or say that it is an assumption. All estimates in these files are assumptions for practice unless a source is named.

## Common mistakes

- Drawing the final famous architecture at once instead of growing it from a simple one.
- Sharding a system that fits on one machine. Pastebin at 39 reads/s does; a week of Amazon sales data does too.
- Scaling a system that does not work yet. First serve every core function once, then grow it.
- Estimating the wrong flow: uploads instead of egress for video, riders instead of driver pings for Uber.
- Sizing a cache as 20% of *requests* rather than of distinct hot items.
- "Exactly-once delivery" from a broker. Say at-least-once plus idempotent effect.
- Check-then-act for seats, stock or drivers. The condition belongs inside the write.
- A cache with no answer to "what if it is empty?"
- Naming Kafka, Redis or Cassandra without the property that is needed.
- Treating a timeout from a payment provider as a failure.
- Counting open sessions as busy connections. Each resource has its own holding time.
- In a mobile round, designing the backend and leaving the phone as one box.
- As mock interviewer: teaching too early, or praising a weak round.
- Filling in a user's resume or story with numbers they did not give.

## Related skills

Concepts: `sd-core-principles`, `sd-consistency-transactions`, `sd-reliability`. Components: `sd-networking`, `sd-traffic-management`, `sd-api-design`, `sd-databases`, `sd-data-scaling`, `sd-caching`, `sd-storage`, `sd-messaging-events`, `sd-architecture-microservices`, `sd-security-identity`, `sd-observability`, `sd-cloud-devops`. Domains: `sd-search-geo-bigdata`, `sd-ml-systems`, `sd-payments-fintech`. Real systems: `sd-case-studies`. Working practice: `sd-engineering-practice`. Not sure which: `system-design`.
