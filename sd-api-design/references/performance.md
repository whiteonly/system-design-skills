# API performance

Contents: measure first · order of work · response caching · payload size and compression · database and downstream calls · slow work · scaling out · timeouts · failure modes · monitoring

This file is about where API time goes and which lever to pull. The levers in depth: sd-caching, sd-reliability (limits, breakers), sd-databases (queries), sd-cloud-devops (autoscaling), sd-core-principles (queueing, profiling).

## Measure first: a latency budget

Take one slow request from a trace and write down where its time went. An invented example, a mobile order screen with a 600 ms target:

| Part | Now | Lever |
|---|---|---|
| DNS, TCP, TLS on a cold connection | 240 ms | connection reuse, edge termination |
| Three sequential API calls, one 80 ms round trip each | 240 ms | one composite call saves 160 ms |
| Server: 51 queries of 1 ms, one by one | 51 ms | a join or batch load, 2 queries |
| Server: application code and JSON | 6 ms | leave it alone |
| Download of 400 KB at 10 Mbit/s | 320 ms | compression, fewer fields |
| Total | 857 ms | |

Here application code that took no time at all would gain 0.7%. That is the usual picture: waiting dominates and computing does not. The free part of [High Performance APIs](https://newsletter.systemdesign.one/p/api-performance) (2026) makes the same point, that speed comes from doing less work rather than from faster code.

Use p95 and p99 per route, from the client's side as well as the server's. A server-side p99 of 50 ms says nothing about the first two rows of the table.

## Order of work

Cheapest and safest first. Stop when the target is met.

1. **Remove calls**: composite endpoint, `expand`, BFF ([gateway-bff.md](gateway-bff.md)).
2. **Remove queries**: N+1, missing index, unbounded lists ([pagination-filtering.md](pagination-filtering.md)).
3. **Reuse connections**: client to edge, service to service, service to database.
4. **Send less**: fields, page size, compression.
5. **Send nothing**: ETag with 304, then a shared cache.
6. **Move work out of the request**: jobs.
7. **Add machines.** This raises throughput. It lowers latency only if requests were queueing.

People tend to start with 5 or 7. Both hide a slow query, and it returns on the first cache miss or traffic peak.

## Response caching

Two questions settle most cases: may two callers share this response, and how old may it be? Shared and seconds old: `public, max-age=…` at the CDN. Private: ETag and `private, no-cache`, which saves the body but not the trip. Neither: do not cache the response, cache the expensive input behind it.

Work out the gain before adding the moving parts. With a hit ratio h, average time = h × hit + (1 − h) × miss. At 80%, 2 ms and 100 ms it is 21.6 ms on average, but the p95 is still about 100 ms. **A cache improves the average; the tail stays at the speed of a miss.** If the target is a p99, make the miss fast.

Every cached route needs a written answer to "what does a user see just after changing this?". Seeing their own old name is the complaint that arrives first.

## Payload size and compression

`Accept-Encoding` offers, `Content-Encoding` states the choice, and `Vary: Accept-Encoding` keeps shared caches correct.

| Situation | Do |
|---|---|
| Body under about 1 KB | do not compress; it already fits in one packet, so no round trip is saved |
| JSON or text to browsers and phones | Brotli at a middle level, or gzip |
| Static files | highest level, compressed once at build time |
| Service to service in one data centre | often nothing; measure |
| JPEG, video, zip, encrypted data | never, they do not shrink |

The network decides. Suppose 100 KB of JSON shrinks to 15 KB for 2 ms of CPU. On a 10 Mbit/s phone link the 85 KB saved are worth 68 ms. On a 10 Gbit/s link they are worth 0.07 ms, so compression loses.

- Compress in one place, usually the edge or proxy, not in the application as well.
- Compression buffers. Flush per event on streams, or messages arrive in clumps.
- Do not compress a response holding a secret together with text the attacker controls (the BREACH attack).
- Dropping unused fields beats compressing them: the database, the serialiser and the client's parser all gain.
- A binary format is a further step for large internal payloads; see the LinkedIn case in [grpc-protobuf.md](grpc-protobuf.md).

## Database and downstream calls

- **Pools**: connections in use = calls per second × time held. At 500 calls/s and 20 ms that is 10 on average; provide perhaps 20 per service, not 200. When the pool is empty, requests wait *before* the query starts, so query time looks healthy while the API is slow. Chart wait time for a connection separately.
- Never hold a database connection while calling another service. It turns their slowness into your pool exhaustion.
- **Independent calls go in parallel**, with one deadline for all. Three calls of 80 ms take 80 ms instead of 240, but the slowest one now sets the tail.
- **You are as fast as your slowest required dependency.** Make optional parts optional: return the page without recommendations after 100 ms.

## Slow work: two meanings of "asynchronous"

| | Non-blocking I/O | Job queue |
|---|---|---|
| What happens | the thread serves others while waiting | the request ends early, a worker continues |
| Caller waits less? | no | yes, gets 202 and an operation to follow |
| Helps with | many concurrent waits per server | work of seconds or more, spikes, retries |
| CPU-heavy work | no help; it blocks the event loop | helps: it runs on workers you scale apart from the API |

*Source correction:* the article above describes a job queue but lists little benefit for CPU-bound work as its drawback. That limit belongs to the left column. Image resizing, exports and PDF creation are classic queue jobs *because* they are CPU-heavy.

A queue changes the contract, not just the code: the caller needs an operation resource, a way to learn the result, and an idempotent worker ([idempotency-batch-lro.md](idempotency-batch-lro.md)). If the caller cannot go on without the result and it takes 300 ms, stay synchronous.

## Scaling out

Autoscaling reacts late: metric window + start-up + warm-up, say 60 + 90 + 30 = 180 s. If traffic can grow 20% per minute, it is 1.2³ = 1.73 times higher by the time new servers help. The existing ones must absorb that, so run them below 1 / 1.73 = 58% of capacity. Faster start-up buys a higher target.

- Scale on what runs out first. An API that waits on others may be full at 20% CPU; use requests in flight per instance.
- For known peaks, scale by the clock beforehand.
- More API servers open more database connections. If the database is the limit, scaling the API makes things worse.
- Keep sessions out of the process, or new servers sit idle while the old ones stay full.

## Timeouts

A missing timeout turns one slow dependency into an outage of every caller, because each waiting request holds a thread, a socket and a pool slot. Set the connect timeout (short, about 1 s or less) and the total deadline separately, and do not trust library defaults, which are often very long or infinite.

Start from the dependency's p99 with some headroom. Set below p99, a timeout fails healthy calls, and their retries add load exactly when the service is slow. Alert when p99 comes close to the timeout. Budgets and retries: sd-reliability.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Fast in the trace, slow for users | connection set-up, big payload, sequential calls | client-side timing, items 1, 3 and 4 above |
| Latency jumps at a certain load, CPU low | pool or concurrency limit reached | measure wait time; shorten hold time before raising limits |
| Good average, bad p99 after adding a cache | slow misses | fix the miss path |
| Database overload after a cache restart | all keys miss at once | request coalescing, warm-up, load shedding |
| Slower after compression was enabled | small bodies, or level too high | minimum size, lower level |
| Scale-out made it worse | database connections multiplied | pooler, cap on instances |
| Errors in the first minutes of each peak | autoscaler lag | headroom, scheduled scaling |

## Monitoring

Per route: rate, p50/p95/p99, response bytes, queries per request, downstream calls per request, cache hit ratio, connection wait time. Put a budget on queries and bytes per route in CI: a jump from 3 to 53 queries is easier to see in a test than in production.
