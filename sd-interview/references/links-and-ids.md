# Links, pastes and IDs

Designs: URL shortener, Pastebin, unique ID generator. The family's question is always the same: how do you create short unique names without a global bottleneck, then resolve them fast?

## Design a URL shortener

**Scope.** Create a short link (optional custom alias and expiry); redirect; delete. Extended: click analytics, abuse control. Quality: redirect p99 under 50 ms at the server, 99.99% for redirects, 99.9% for creation. Redirects may keep working while creation is down.

**Estimates.** 100M new links a month, 100:1 reads. 38 writes/s, 3,860 reads/s, peak about 5x: 190 and 19k. 12 billion rows in ten years, 500 B each, 6 TB before replicas. Working in `estimation.md`.

**Data model.**

```
links(code PK, long_url, owner_id, created_at, expires_at NULL, status)
owner_links(owner_id PK, created_at SK desc, code)     -- "my links" page
clicks_hourly(code, hour, country, device, count)      -- derived, separate store
```

Access is by key, no joins, 12B rows: a partitioned key-value store (DynamoDB, Cassandra) partitioned on `code`. A sharded SQL store is also fine, and a single PostgreSQL node handles the first few hundred million rows. Say which stage you design for.

**API.**

```
POST /v1/links   {long_url, alias?, expires_at?}  Idempotency-Key  -> 201 {code, short_url} | 409 alias taken
GET  /{code}     -> 302 Location: long_url | 404 | 410 expired
DELETE /v1/links/{code} -> 204
```

The redirect is a public browser request, so it carries no API key; only management calls authenticate.

**High-level design.**

```
create:   client -> gateway (auth, quota) -> link service -> KV store
redirect: browser -> CDN/edge -> redirect service -> cache -> KV store
                                     \-> click event -> log -> aggregator -> analytics store
```

**Deep dive 1: generating the code.** 62^7 = 3.52 trillion codes.

| Approach | Uniqueness | Cost | Weakness |
|---|---|---|---|
| Hash the long URL, take 7 characters | Must check; same URL gives same code | One conditional write | Two owners share a code, so per-owner analytics and deletion break; needs a salt |
| Random 7 characters | Conditional insert, retry on conflict | At 12B used, 1 insert in 290 retries | Needs a strongly consistent conditional write |
| Counter with leased ranges | By construction | One lease per million codes | Guessable sequence unless permuted |
| Pre-generated key service | By construction | A key database, and a service to run | More moving parts for the same result |

Recommendation: random with "insert if absent". It has no extra component and the maths supports it. Use leased ranges if the store has no cheap conditional write. Each server takes a block of 1M from a strongly consistent store; a crash wastes the remainder, which is harmless (3.52 trillion / 1M = 3.5 million blocks). "Strongly consistent" matters: the AlgoMaster lesson linked in deep dive 2 hands out blocks from a Redis counter. Redis replicates asynchronously, so a failover can forget the last increment and give one block to two servers. Its conditional insert then turns duplicates into retries; without that insert they would overwrite links.

Sequential codes can be enumerated, so anyone can scrape every link. Permute the counter through a small Feistel network or a multiplicative step modulo 62^7 before encoding:

```python
ALPHABET = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
SPACE = 62 ** 7
MULT = 1_580_030_173            # coprime with 62, so this is a bijection on [0, SPACE)

def encode(counter: int) -> str:
    n = counter * MULT % SPACE
    out = []
    for _ in range(7):
        n, r = divmod(n, 62)
        out.append(ALPHABET[r])
    return "".join(reversed(out))
```

This hides order from a casual reader; it is not encryption. Private links need access checks or codes with 128 random bits.

If you do pre-generate: 56.8 billion 6-character keys x 6 B is 341 GB. Hand keys out in batches, mark the batch used *before* serving it, and accept that a crash loses the batch.

> Source corrections: one source gives that key store as 300 GB and then 390 GB; the product is 341 GB. Its claim that base62 encoding is "an approach" that may produce duplicates mixes two things: base62 is only a notation. Uniqueness depends on the number you encode.

**If the interviewer wants one code per long URL.** Some versions of the problem ask that everybody who submits the same address gets the same code. Ask whether they mean it: it rules out per-owner analytics and deletion. If so, keep a second table `by_url(url_hash PK, code)`, partitioned by the hash of the normalised URL, because the main table is partitioned by code. Insert the link row first, then claim the hash with "insert if absent". If somebody else won, delete your row and return theirs. The [Bitly article](https://systemdesign.one/url-shortening-system-design/) (2022) proposes the same second store, but protects it with a Bloom filter and a distributed lock. The conditional write already decides the race, and a lock with a timeout can expire in the middle.

> Source corrections to the article's comparison of generators. (1) It says SHA-256 collides more than MD5 because its output is longer. After cutting both to 7 characters the chance is the same: it depends only on the bits you keep. (2) It says Snowflake IDs collide more because bits overlap. With unique worker IDs they do not collide; the real objections are 11 characters and a visible timestamp. (3) It rejects random codes because checking is expensive. At its own scale, 100M links a day for 5 years, 5% of the 7-character space is used, so about 1 insert in 20 needs a second try at the very end. (4) It says most NoSQL stores lack put-if-absent; DynamoDB, which it recommends, has conditional writes.

**Deep dive 2: which redirect code.**

| Code | Browser caches | Use when |
|---|---|---|
| 301 | Yes, possibly for ever | Permanent, no analytics, no later edits |
| 302 or 307 | Not by default | You count clicks or allow the target to change |
| 302 plus `Cache-Control: private, max-age=60` | Briefly | A compromise for very hot links |

301 looks cheaper but gives up click counts and the ability to disable a malicious link. 307 differs from 302 in that the browser must repeat the original method and body, which matters only for links that receive a `POST`.

> Source correction: the [article](https://systemdesign.one/url-shortening-system-design/) picks 301 with `Cache-Control: public` "to prevent caching on the client". `public` *allows* shared caches; browsers cache too. To cache at the edge but not in the browser, send `max-age=0, s-maxage=60`, and then count clicks from edge logs, because your servers no longer see them all. Where the CDN supports it, a separate `CDN-Cache-Control: max-age=60` beside `Cache-Control: no-store` says the same thing more clearly ([AlgoMaster lesson](https://algomaster.io/learn/system-design-interviews/design-url-shortener), November 2026).

**Deep dive 3: hot links.** One link in an advert can get 500k requests/s, all on one key. Serve from the edge with a 30-60 s TTL; in the service keep a small in-process cache with request coalescing, so each server asks the shared cache once per TTL. Cache "not found" too, briefly, because scanners probe random codes. A Bloom filter of valid codes (12B x 9.6 bits = 14 GB) is an option, but negative caching is usually enough. If you do put a filter in front, add a new code to it *before* you return the link: a lagging filter answers 404 for a valid one.

The opposite pattern matters as much: if most links are opened once, caching each on first use fills the cache with items never asked for again. Admit a code only on its second request inside a window, remembered in a small Bloom filter that is replaced every few hours ([same article](https://systemdesign.one/url-shortening-system-design/)). The first repeat costs one more store read.

**Deep dive 4: click analytics.** Do not update a counter in the link row on each redirect; that turns a read path into a hot write. Emit an event to a log asynchronously, aggregate per minute, and write totals. Losing a few events when a server dies is acceptable for marketing counts, not for billing.

**Expiry.** Check `expires_at` on read (correctness), and use the store's TTL or a sweeper for space. Every cache, the edge included, must hold a link for `min(normal TTL, expires_at - now)`, or it outlives its own expiry. Never reuse a code: old copies live in emails and printed material.

**Abuse.** Shorteners hide phishing. Check targets against a reputation list at creation and again later, because content changes. Block private and internal addresses if you fetch previews (server-side request forgery). Add a quota per account, an interstitial for suspicious links, and fast takedown (purge the edge).

> Source correction: for a private link, an authenticated user without permission should get 403 (or 404 to hide its existence). 401 means "not authenticated".

**Bottlenecks and failures.**

| Failure | Effect | Response |
|---|---|---|
| Cache cluster lost | 19k reads/s reach the store. At a 95% hit rate that is 20 times its normal load, not merely "slower" | Size the store for the full peak, or admit misses at a fixed rate and refuse the rest; coalesce |
| Store partition lost | A share of links fail | Three replicas across zones; edge serves stale |
| Creation service lost | No new links | Redirects unaffected because the paths are separate |

**Follow-ups.** Custom aliases (same table, conditional write, reserved words, separate length so that they never clash with generated codes). Multi-region: reads are local; give each region its own code prefix or counter ranges, so creation needs no cross-region lock. Bulk creation. Link previews. QR codes. Editing a target: purge the edge and accept a TTL of staleness.

## Design Pastebin

Same skeleton as the shortener. What changes is that you store the content.

**Scope.** Anonymous user saves text and gets a link; anyone with the link reads it; optional expiry; monthly view counts, not real time. Cap a paste at 10 MB, say.

**Estimates.** 10M new pastes a month (3.9/s), 100M reads a month (39/s). At 1 KB of text plus about 270 B of metadata: 12.7 GB a month, 457 GB in three years, 360M codes. This is a *small* system. Two app servers, one primary with a replica, and object storage do the job. Saying that is worth more than a sharding diagram.

With 360M random codes in 3.52 trillion, the expected number of colliding pairs over the lifetime is n^2 / 2N = (3.6 x 10^8)^2 / (7.04 x 10^12) = about 18,400. So collisions *will* happen, and the unique constraint plus a retry is required, not optional.

**Data model.**

```
pastes(code CHAR(7) PK, object_key, size, sha256, syntax, created_at, expires_at NULL, delete_token_hash)
INDEX (expires_at) WHERE expires_at IS NOT NULL
```

Text goes to object storage; metadata to SQL. Pastes under about 8 KB can sit inline in the row, which saves a round trip. Then object storage only holds the large tail.

**Private pastes.** Add `visibility` and `permissions(paste_id, user_id)` for named readers, and `password_hash` for a shared password, as the [Pastebin article](https://systemdesign.one/system-design-pastebin/) (2022) does. Use a slow salted hash (Argon2id, scrypt or bcrypt) and limit attempts. Private content must never be cached at the edge under its public path.

**API.** `POST /v1/pastes {content, syntax?, expires_in?}` returns 201 with the code and a one-time delete token. `GET /v1/pastes/{code}` returns metadata and content; `GET /raw/{code}` returns plain text.

**High-level design.** Write: validate, store the object, *then* insert the row. If the insert fails, an orphan object remains and a sweeper removes it. The reverse order leaves a link to nothing. Read: edge cache, then app cache, then row, then object. Pastes are immutable, so they cache perfectly; the only invalidation is deletion.

**Deep dives.**

- *Code generation.* The classic answer hashes IP plus timestamp with MD5 and keeps 7 base62 characters. It works, because uniqueness comes from the constraint, but it adds nothing over 7 characters from a cryptographic random source, and it ties a public code to an address and time.
- *Expiry.* Reject on read once expired. Delete in small batches ordered by the partial index, so there are no table scans or long locks. Object-store lifecycle rules catch leftovers.
- *View counts.* Aggregate access logs with a daily batch job (group by month and code). A stream processor is unnecessary at 39 reads/s.
- *Large pastes.* Let the client upload straight to object storage with a presigned URL, then run checks from a queue: is it text, size, secrets, banned content. Keep the row in `PENDING` and readable only by its author until they pass. For small pastes this is slower than one request, so use it above a few hundred KB.
- *Share identical content?* A content hash can point many pastes to one object. It then needs a reference count, or one user's deletion or expiry breaks another's paste. The article concludes that separate copies are cheaper than that complexity; at 457 GB in three years we agree.
- *Expiry by the store.* With metadata in DynamoDB, its time-to-live feature deletes the row and the change stream triggers a function that deletes the object. Deletion may come days late, so the check on read stays. If you edit pastes, serve them with an `ETag` and answer `304`.
- *Safety.* Serve raw content as `text/plain` with `X-Content-Type-Options: nosniff` from a separate domain, or pasted HTML can attack your users. Scan for leaked credentials and malware. Rate-limit anonymous writes.

> Source corrections: the article forms the upload address by appending the paste ID to a presigned URL. The signature covers the object key, so that request is refused; choose the key first, then sign. It also uses CRC32 for integrity, which finds accidental damage only; use SHA-256 if somebody might tamper. Compress *before* encrypting, as it says: encrypted bytes do not compress.

**Bottlenecks.** A viral paste (edge cache solves it); abuse volume; object-store latency on the first read. **Follow-ups.** Private pastes, burn-after-reading (atomic delete on first read, and beware link previews that consume it), end-to-end encryption with the key in the URL fragment, editing with versions.

## Design a unique ID generator

**Scope.** Produce IDs unique across thousands of machines, 64-bit if possible, roughly ordered by time, 1M+ a second, no single point of failure.

| Scheme | Size | Ordered | Coordination | Watch out for |
|---|---|---|---|---|
| Database auto-increment | 64 | Strictly, on one node | Every ID | Single writer; reveals volume |
| Two databases with odd and even steps | 64 | Within one node only | Per node | Hard to add nodes |
| Range leases | 64 | Within a block | One per block | Gaps after crashes |
| Snowflake-type | 64 | By millisecond | Worker ID at start | Clock moving backwards |
| UUID v4 | 128 | No | None | Random inserts hurt B-tree locality |
| UUID v7 (RFC 9562), ULID | 128 | By millisecond | None | Exposes creation time |

**Layout and capacity (Snowflake).** 1 unused sign bit, 41 bits of milliseconds since a custom epoch, 10 bits of worker, 12 bits of sequence. 2^41 ms is 69.7 years; 1,024 workers; 4,096 IDs per worker per millisecond, which is 4.1M a second per worker.

```python
import threading, time

class Snowflake:
    EPOCH = 1_704_067_200_000                       # 2024-01-01T00:00:00Z

    def __init__(self, worker_id, clock=lambda: time.time_ns() // 1_000_000):
        if not 0 <= worker_id < 1024:
            raise ValueError("worker_id must fit in 10 bits")
        self.worker_id, self.clock = worker_id, clock
        self.last, self.seq, self.lock = -1, 0, threading.Lock()

    def next_id(self):
        with self.lock:
            now = self.clock()
            if now < self.last:
                if self.last - now > 5:
                    raise RuntimeError("clock moved backwards; take this node out of rotation")
                now = self.last                     # small step back: keep using the last tick
            if now == self.last:
                self.seq = (self.seq + 1) & 0xFFF
                if self.seq == 0:                   # 4,096 used in this tick: wait for the next
                    while now <= self.last:
                        now = self.clock()
            else:
                self.seq = 0
            self.last = now
            return ((now - self.EPOCH) << 22) | (self.worker_id << 12) | self.seq
```

**API.** Prefer a library in each service over a network call. If it must be a service: `GET /ids?count=100`, so clients batch.

**Deep dives.**

- *Assigning worker IDs.* Two live processes with one worker ID produce duplicates. Take a lease from etcd, ZooKeeper or a database row with an expiry; stop issuing when the lease cannot be renewed. A stable ordinal (for example a StatefulSet index) also works, if two copies can never overlap.
- *Clocks.* Slew instead of step the clock; monitor offset; refuse to issue on a large backward step; persist the last timestamp so a restart does not repeat a range.
- *Ordering claims.* IDs from different workers in the same millisecond, or with skewed clocks, are not in causal order. Do not use them for "last write wins" on money or for a gapless invoice number.
- *What the ID lets you find.* A public API that takes only the item's ID forces you to locate the item from that ID alone. Twitter's first API addressed a tweet by a bare 64-bit number; to store tweets by *user*, which timelines want, it would have needed a lookup service from tweet to user ([Hodges, 2013](https://www.somethingsimilar.com/2013/01/14/notes-on-distributed-systems-for-young-bloods/)). Cheap ways out, if chosen on day one: require the owner's ID in the call (`/users/{u}/items/{i}`), or put owner or shard bits inside the ID, which costs time order or bits. The more IDs a call carries, the freer you are to partition, and the clumsier it is for clients.
- *What the ID reveals.* Clients will read structure out of it: volume from a sequence, creation time from a timestamp, identity from an owner field. Treat every encoded field as published.
- *Reader caveat.* JavaScript numbers are exact only to 2^53, so send 64-bit IDs as strings in JSON.
- *Hot partitions.* Time-ordered keys put all new inserts in one range of a range-partitioned store. Partition by a hash or by entity ID, and use the time order inside it. (`sd-data-scaling`)

**Bottlenecks.** Sequence exhaustion in a burst (up to 1 ms wait), lease store outage at start-up (existing workers continue until lease expiry). **Follow-ups.** Multi-region (split the worker bits into 3 for region and 7 for machine: 8 regions of 128), gapless numbers (a transactional counter per tenant, which is slow by nature), non-guessable public IDs (keep the internal ID and add a random public one). Original: [Announcing Snowflake](https://blog.twitter.com/2010/announcing-snowflake).
