# Invalidation and TTL design

Three things get confused. **Expiration**: the entry got too old. **Invalidation**: the source changed. **Eviction**: there was no room. The first two are about correctness, the third about capacity. LRU is not an invalidation strategy.

> Source correction: one source links "cache invalidation" to an article on replacement algorithms. Those choose what to drop for space and know nothing about staleness.

## Choosing an invalidation method

| Method | Staleness | Cost | Fits |
|---|---|---|---|
| TTL only | Up to TTL | None | Data where a time bound is acceptable |
| Delete on write | Milliseconds, plus races | A hook on every write path | Entities with one owning service |
| Versioned (immutable) keys | None for the holder of the new pointer | One pointer lookup; old copies linger | Assets, config, published documents |
| Generation (namespace) bump | Immediate for the group | One extra read per lookup; bulk miss afterwards | "Drop everything for tenant 7" |
| Tags or surrogate keys | Immediate for dependants | An index of tag to keys | Pages assembled from many entities |
| CDC from the database log | Pipeline lag | A streaming pipeline | Many writers, or writers you do not control |
| Validation (ETag or version check) | None | A cheap origin check per read | Large bodies, cheap version lookup |

**Recommendation:** delete on write for freshness, **plus** a TTL as a backstop, plus CDC when more than one code path writes the table. Move to versioned keys wherever content can be immutable, because then nothing needs invalidating.

What flips it: if staleness of a minute hurts nobody, use a TTL alone. It is the only method with no failure mode of its own.

## Setting the TTL

Start from harm, not habit: "how long may this be wrong, and who notices?" That is the ceiling. Then check that the hit rate at that TTL is worthwhile.

For a key read at rate `λ` (Poisson) with a fixed TTL `T` from fill, each cycle has one miss and `λT` hits:

`h = λT / (1 + λT)`

| λ | T | λT | h |
|---|---|---|---|
| 0.1/s | 60 s | 6 | 85.7% |
| 0.1/s | 600 s | 60 | 98.4% |
| 1/s | 60 s | 60 | 98.4% |
| 0.001/s | 600 s | 0.6 | 37.5% |

Diminishing returns are steep: once `λT` is about 100, a longer TTL only adds staleness. Short TTLs work very well on hot keys. At 1,000 rps, a **one-second** TTL yields 99.9%. This "micro-caching" is the most underused trick for dynamic data.

With writes that delete the key at rate `w` as well, mean entry life is `E = (1 - e^(-wT)) / w` and `h = λE / (1 + λE)`. Example: λ = 1/s, one write a minute, T = 300 s gives E = 59.6 s and h = 98.3%. Raising T further does nothing, because writes already end the entry's life.

**Fixed or sliding.** A sliding TTL (reset on each read) keeps hot keys forever, so a missed invalidation is never corrected. Use sliding for sessions, fixed for copies of data. If you must slide, add an absolute maximum age.

**Jitter.** Keys written together expire together. Use `ttl = base * (1 + uniform(-0.1, 0.1))`. A nightly job that writes 1,000,000 keys with a one-hour TTL otherwise hands the database a million reloads an hour later. Over +/-10% of 3,600 s (a 720 s window) that becomes about 1,400 per second, which may still be too much. Widen the jitter until the rate fits your spare capacity.

**Soft and hard TTL.** Store `soft_expiry` inside the value and give the key a longer physical TTL. After the soft limit, serve the old value and refresh in the background; after the hard limit, block. This also gives you something to serve during an origin outage. Example: soft 60 s, hard 1 h.

**Starting points, adjust to harm:** feature flags 10-30 s plus push; product details 5-60 min plus delete on write; prices display-only for 1 min and re-checked at checkout; permissions 30 s or less plus push; not-found results 10-60 s; immutable content one year.

## Deleting by key: getting the write path right

1. Commit the transaction.
2. In an after-commit hook, delete all keys derived from the entity.
3. If the delete fails, retry briefly, then hand it to a durable queue. Do not fail the user's write.
4. TTL catches whatever remains.

To survive a crash between 1 and 2, write the invalidation into an **outbox table in the same transaction** and let a relay publish it, or use CDC.

Know which keys to delete. Keep key construction in one module and give each entity a `keys_for(entity)` function, used by both the reader and the invalidator. Most stale-cache incidents are a derived key someone added to the read path only.

## Group invalidation

**Generation counter.** Keep `gen:tenant:7 = 41` and build keys as `t7:g41:product:9`. `INCR` the generation to orphan the whole group in O(1); eviction or TTL cleans up. Cache the generation locally for a second to save the extra round trip. Hazards: if the generation key itself is evicted and restarts at 0, old entries come back to life. Initialise it from a timestamp or random value and exempt it from eviction.

**Tags.** Keep a set `tag:author:5 -> {page:1, page:9}` updated at fill, and delete the members on change. The set grows with keys that have since expired, so prune it, and expect a large tag to be a big key. Lazier alternative: store tag versions in the envelope at fill time and compare them at read time, so nothing needs enumerating.

**Never `KEYS pattern*` in production.** It walks the whole keyspace on the main thread. Use `SCAN` with `UNLINK` in batches if you truly must.

## Invalidating at scale through a log

```
MySQL binlog / Postgres WAL -> connector -> topic keyed by primary key -> invalidator -> DEL / PURGE
```
- Partition by primary key so changes to one row stay in order.
- Map row to keys in the consumer. Joined views need a dependency lookup, or a tag.
- Delete is idempotent, so at-least-once delivery is fine.
- In multiple regions, run the consumer in each region **off that region's replica log**. The delete then happens after the local replica has the new row, which closes the replica-lag race (R4 in `patterns.md`).
- Alert on consumer lag as a user-facing staleness SLO. A stuck connector means the cache is silently wrong. If it stays stuck beyond the log retention, flush gradually and rebuild.

## Invalidating in-process caches

Every instance holds its own copy, so a delete in Redis does not reach them.

| Option | Behaviour | Caveat |
|---|---|---|
| Short TTL (1-10 s) | Simple, bounded | Instances briefly disagree |
| Redis Pub/Sub broadcast | Fast | Fire and forget: a disconnected subscriber misses messages for good |
| Redis client tracking (Redis 6+) | Server notifies clients of keys they read | See below |
| Kafka topic, one consumer group per instance | Replayable | Heavier; many groups |

After any subscription gap, **flush the local cache** on reconnect. Always keep a short local TTL.

**Redis client-side caching.** `CLIENT TRACKING ON` makes the server remember which keys each connection read and push an invalidation when one changes, expires or is evicted. `BCAST PREFIX user:` keeps no per-key memory but notifies on every matching write. `OPTIN` tracks only reads announced with `CLIENT CACHING YES`; `NOLOOP` suppresses notices for your own writes. If invalidations arrive on a separate connection, a notice can overtake the reply it refers to. Insert a placeholder before sending the `GET`, and store the reply only if the placeholder is still there. The tracking table holds 1,000,000 keys by default (`tracking-table-max-keys`); beyond that Redis evicts entries by sending spurious invalidations. Reference: [Redis client-side caching](https://redis.io/docs/latest/develop/reference/client-side-caching/).

## Negative caching

Cache "does not exist" with a distinct marker, never by confusing it with a miss. Keep the TTL short and **delete the marker when the entity is created**, or new sign-ups see "user not found". Never negative-cache a timeout or a 5xx as "not found". Caching errors for 1-5 s is useful to shed load, as long as they are labelled errors.

## Measuring consistency: Meta's Polaris

A stale entry looks like lost data to the user, and hit rate or latency will never show it. [Meta, retold in 2024](https://newsletter.systemdesign.one/p/cache-consistency) (public part), at about 10¹⁵ cache requests a day, built a separate service, Polaris, that only looks for disagreement. (At that size a 1% miss rate is already 10 trillion fills a day.)

- **It poses as a cache server.** It subscribes to the same invalidation events, then asks the real cache servers whether they show the change. Checking at the moment of change finds problems sooner than sampling random keys.
- **It has a second event path.** If the invalidation stream is cut, the checker would be as blind as the caches. A separate stream from the writers to Polaris removes that shared failure.
- **It waits before accusing.** A mismatch is queued and checked again, since many are only in flight.
- **It asks the database last and rarely**, at 1, 5 or 10 minutes. That protects the database and gives each figure a meaning: "still wrong after 5 minutes".

Finding *why* is a separate job. Logging every change would cost more than the cache itself, so a library inside each cache server records changes only during the short window in which the fill and the invalidation can race (R1 in `patterns.md`).

**Smaller version:** consume your CDC topic, wait 60 s, compare cached version with row version for 1% of changed keys, recheck mismatches after 5 minutes, and export `still_wrong / checked` per key family. One worker does it, and it also notices a stalled invalidator if it reads the log through its own consumer group.

The title's 99.99999999% needs care: the public part does not say what is counted (writes, reads or keys) or after how long. Any such figure is meaningless without both, so state them with yours.

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| One record stale until TTL, rarely reproducible | Stale fill race (R1) | Leases or versioned set |
| Stale after every write | Invalidate inside the transaction, or a key builder mismatch | After-commit hook; one key module |
| Different answer on each refresh | In-process copies disagree | Push plus short TTL; sticky routing hides it but does not fix it |
| Stale only after bulk scripts or manual SQL | Writes that bypass the application | CDC; a runbook step for manual changes |
| Load spike hourly on the hour | Synchronised TTLs | Jitter |
| Everything stale since 14:05 | CDC or Pub/Sub consumer down | Lag alert; flush in stages |
| Old value reappears after failover | Delete not replicated (R6) | TTL backstop; purge changed keys from the log for the failover window |

## What to monitor

Invalidations/s by source, invalidation lag (commit time to delete time) p50/p99, failed deletes, sampled mismatch rate against the primary, entry age at hit, expired against evicted counts, negative-hit ratio.

## Deeper

- Facebook's memcache paper covers regional invalidation from the MySQL log. For measurement, Meta's own engineering post on cache consistency is the primary source behind the Polaris section above; open it for the tracing details.
- "Adaptive TTL" (origin suggests a TTL from observed change rate) is an old web-proxy idea and still an active research area. A simple version: `ttl = clamp(0.1 * time_since_last_change, min, max)`, the same heuristic HTTP caches use.
