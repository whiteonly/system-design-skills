# Search, crawling, ranking and counting

Designs: web crawler, search engine, search autocomplete, query result cache, sales rank, top-K, trending topics, recommendations.

Contents: [Crawler](#design-a-web-crawler) · [Search engine](#design-a-search-engine-like-google) · [Autocomplete](#design-search-autocomplete) · [Query cache](#design-a-query-result-cache-for-a-search-engine) · [Sales rank](#design-amazons-sales-rank-by-category) · [Top-K](#design-top-k-requests-in-a-time-window) · [Trending](#design-trending-topics) · [Recommendations](#design-a-recommendation-system)

## Design a web crawler

**Scope.** From seed URLs, fetch pages, extract links, store content for indexing, refresh on a schedule. Quality: polite to hosts, robust to traps, resumable, extensible by content type. Out: ranking.

**Estimates.** 1 billion pages refreshed about weekly, 4 billion fetches a month: 1,540/s (use 1,600). At 500 KB a page: 800 MB/s = 6.4 Gbps in, 2 PB a month raw; about 400-500 TB with 4-5x compression. Frontier: 1 billion URLs x 100 B = 100 GB. Seen-set for 10 billion URLs in a Bloom filter at 1% error: 12 GB. What you keep changes the bill: 10 billion pages of 2 MB with all images and scripts is 20 PB ([2026 walk-through](https://newsletter.systemdesign.one/p/web-crawler-system-design)), so store cleaned HTML unless you need the rest. With 1 s per fetch, only 1,600 connections are open at once, so the machines are few. **Politeness is the limit**: at one request per second per host, a site with 10M pages takes 116 days, and you need 1,600+ different hosts ready at all times.

**Data model.**

```
urls(url_hash PK, url, host, state, priority, last_fetch, next_fetch, etag, content_hash, change_rate, fails)
hosts(host PK, robots, robots_expires, crawl_delay, next_allowed_at, ips)
content(content_hash -> compressed page in object storage);   links(from_hash, to_hash, anchor)
```

**API (internal).** `lease(worker, n) -> urls`, `complete(url, result)`, `fail(url, reason)`, `add(urls)`.

**High-level design.**

```
seeds -> URL frontier -> fetchers -> content store -> parsers -> link filter -> dedupe -> frontier
             ^              |  \-> DNS cache, robots cache            |-> indexing queue
             \-- scheduler (refresh) <--------------------------------/
```

**Deep dive 1: the frontier.** Two layers. *Front queues* rank by priority (site quality, change rate). *Back queues* hold one host each, and a heap orders the hosts by `next_allowed_at`. A worker pops the earliest host, takes one URL, fetches, and pushes the host back with now + max(crawl delay, 10 x last response time). Partition the frontier by hash of host, so one node enforces the politeness of a host with no coordination. Keep the heads in memory and the tails on disk.

This is the Mercator layout. The [walk-through](https://newsletter.systemdesign.one/p/web-crawler-system-design) names what it lacks at web scale:

- *Limits per host are not enough.* Thousands of small sites share one address at a hosting company. Limit by IP too, for example one fetch per 10 s per host and 5 a second per address. This breaks the neat "one node per host" partition: partition by address or registered domain, or give each node a share of the address's budget.
- *Politeness must adapt.* 429 lowers the rate and waits; repeated 5xx means a long pause and lower priority; rising response time means slow down before errors appear. Feed latency and errors from fetchers back into the heap.
- *Disk queues.* Random disk access in the frontier becomes the bottleneck; the paper on the IRLbot crawler describes batch algorithms for it.

**Deep dive 2: duplicates.**

- *Same URL*: normalise first (lower-case host, resolve dots, drop fragments and tracking parameters), then check the seen-set. A Bloom filter false positive skips a page, so confirm important ones in the store.
- *Same content*: exact match with a hash of the cleaned text.
- *Near duplicate*: SimHash gives 64 bits; pages within 3 bits are near-identical. To search, split into 4 blocks of 16 bits: two hashes within distance 3 must agree on at least one block, so 4 lookup tables suffice. MinHash estimates Jaccard similarity if you need a graded measure.
- *Declared duplicates*: a page may name its preferred address with a canonical link. Follow it as a hint and verify that the content is similar, because it is often wrong and can be abused.

The seen-set answers "is this link new?" and must not block the *refresh* of known pages. Refreshes come from the scheduler and skip the check, or no page would ever be fetched twice.

> Source corrections: the sample batch job that "removes duplicates" keeps only URLs that appear exactly once, which throws away every URL seen twice. Emit each key once, whatever its count. The sample loop also compares a page signature before the page has been fetched. And switching to UDP is not an option for a crawler; HTTP/1.1 and HTTP/2 need TCP, and HTTP/3 (over QUIC on UDP) works only where the site offers it. The DMOZ directory suggested as a seed closed in 2017; use Common Crawl or sitemaps.

**Deep dive 3: traps.** Infinite calendars, session IDs in paths, link farms. Defences: a maximum depth and URL length, a page budget per host based on quality, and detection of many URLs that yield near-identical content.

**Deep dive 4: freshness.** Estimate the change rate from past fetches and revisit accordingly; use `ETag` and `If-Modified-Since` so unchanged pages cost little; read sitemaps. Pages that change on each visit are not worth chasing. Optimise expected freshness weighted by importance.

**Coordinating the steps.** Fetch, parse, filter and store can call each other, react to each other's events, or be driven by an orchestrator. The walk-through chooses the orchestrator, for its view of the whole run, retries and scheduled recrawls. Be careful with the unit: a workflow record per URL at 1,600 a second is itself a big database. Let the `state` column and leases in `urls` track single pages, and orchestrate at the level of batches and recrawl waves.

**Good behaviour.** Obey `robots.txt` (RFC 9309; cache up to 24 h), identify the agent with a contact page, honour `429` and `Retry-After`, back off on 5xx. Fetchers must refuse private address ranges, since a page can link to an internal service (check the address *after* DNS resolution).

**Bottlenecks and failures.** DNS (own caching resolver; a lookup can take 100 ms+), worker crash (leases expire, so another worker retries), slow hosts (tight timeouts, size cap), pages rendered by scripts (a separate pool of headless browsers, 10-100x cost, only where needed; cache shared scripts and styles across pages). Watch: fetch rate, frontier size, distinct active hosts, error classes, duplicate ratio, age of important pages. **Follow-ups.** Focused crawling, several regions (fetch from near the host), images and video.

## Design a search engine like Google

**Scope.** Index crawled pages; answer keyword queries with ranked results and snippets in under 300 ms p99. **Estimates.** 10 billion pages x 1,000 words x 6 B = 60 TB of text. Index: 300 distinct terms a page x 10 billion = 3 trillion postings; at about 2 B each compressed that is 6 TB, and roughly 20 TB with word positions. 100 billion queries a month: 38.6k/s, peak 100k/s.

**Data model.** Lexicon `term -> df, pointer`; postings `term -> [(doc_id delta, tf, positions)]`; forward index `doc_id -> length, quality scores, snippet source`; link graph.

**API.** `GET /v1/search?q=&page=&lang=` gives results, spelling correction and timing.

**High-level design.**

```
offline: pages -> parse -> language, dedupe -> tokens -> build index shards -> distribute
                    \-> link graph -> PageRank and quality signals
online:  query -> cache -> understand (spelling, synonyms, intent) -> root -> leaves (all shards)
            -> top 1,000 merged -> re-rank -> snippets -> page
```

**Deep dives.**

- *Partition by document, not by term.* With document shards each query goes to every shard, but intersections stay local and load is even. Term shards touch fewer machines, but common terms make hot spots and postings travel over the network. Use document partitioning, with tiers: a small high-quality tier answers most queries, and the big tier is consulted only when results are thin.
- *Evaluation.* Intersect from the rarest term with skip pointers; stop early with WAND or block-max bounds.
- *Ranking in stages.* BM25 plus static quality on millions, a learned model on thousands, a heavy neural model on the last tens to hundreds. BM25: sum over terms of idf x tf(k1+1) / (tf + k1(1 - b + b x len/avglen)), usually k1 around 1.2 and b = 0.75. PageRank is the long-run probability of a random surfer being on a page, with damping 0.85; it is one signal among hundreds.
- *Semantic retrieval.* Embed queries and pages, fetch nearest neighbours, and fuse with keyword results. It helps with paraphrase and hurts on exact names, so keep both.
- *Fresh content.* A small real-time index beside the main one, merged at query time.
- *Tail latency.* With 1,000 shards almost each query meets a slow leaf. Hedge to a replica after the p95, and return without the slowest 1%.

**Bottlenecks.** Fan-out tail, memory for hot postings, index rollout (build immutable versions, swap atomically, keep the previous one). Watch: p99 by stage, share of partial results, zero-result rate, click position. **Follow-ups.** Autocomplete (next design), personalisation, spam. The original description: [Anatomy of a large-scale web search engine](http://infolab.stanford.edu/~backrub/google.html); depth in `sd-search-geo-bigdata`.

## Design search autocomplete

**Scope.** While someone types, return up to 5 popular queries that start with the text so far. Rank by recent popularity, hide offensive or private ones. Out: personalisation, spelling, results. Quality: under 100 ms at the client, new queries visible within 2 h, and typing must keep working when suggestions do not. The hard part is that the most expensive prefixes (one or two letters, millions of matches) are also the most requested.

**Estimates.** Inputs from the [AlgoMaster lesson](https://algomaster.io/learn/system-design-interviews/design-search-autocomplete-system) (November 2026): 100M daily users x 10 searches = 1 billion searches a day, 11.6k/s.

| Client | Requests per search | Average | Peak (3x) |
|---|---|---|---|
| Sends every keystroke of 20 characters | 20 | 231k/s | 694k/s |
| Waits for a 150 ms pause | about 5 | 58k/s | 174k/s |

So the cheapest fourfold saving is a timer in the browser. Index: 100M kept queries x 20 B = 2 GB of text. A plain trie could need 2 billion nodes; merging single-child chains caps it at two nodes per query, 200M x about 100 B = 20 GB. A server that loads the next version beside the current one needs about twice that.

**Data model.** `query_scores(query PK, score, distinct_users)` in batch storage; a read-only snapshot `prefix node -> top query IDs` plus `query ID -> text`; a small `blocklist` and `trending` list. **API.** `GET /v1/suggest?q=how+to+t&limit=5`; an unknown prefix is `200` with an empty list. Normalise case and spaces in the *client* too, so that equal prefixes share one cache entry.

**High-level design.**

```
read:  client (pause, cancel, cache) -> CDN -> suggest service -> in-memory snapshot + trending - blocklist
write: search service -> log -> object storage -> hourly job: score, filter, build -> versioned snapshot -> servers swap
```

**Deep dives.**

- *Why not `LIKE 'how to t%'`.* A B-tree finds the range quickly, but it is ordered by text, so the database must read and sort every match by popularity. Fine for a long prefix, hopeless for `s`. Compute the answer ahead: store the top list at each node, built from the leaves up by merging the children's lists.
- *Store more than you show.* Keep the top 10-20 IDs for a list of 5. Otherwise each blocked entry leaves a hole that only the next build fills.
- *Replace, do not update.* One search could change the list at each of its 20 prefixes. An immutable snapshot, swapped by one pointer, needs no locks, and the previous version is the rollback.
- *Score with decay.* Each hour: `score = score x 0.9959 + searches this hour`. That factor halves a score in a week (0.5^(1/168)). Example: 100,000 searches four weeks ago now count 6,250, less than 20,000 made this week. One number per query is kept, no history. A fixed 30-day window would drop old events off a cliff.
- *Filter before building.* Require a minimum number of *distinct users*, counted with HyperLogLog. That removes most of the tail, private text that one person typed, and one bot repeating itself. Then patterns for emails and phone numbers, a blocklist, a classifier.
- *Take down one suggestion now.* A runtime blocklist reaches every server in seconds, but copies stay at the CDN under each prefix of that query. Purge all of them, for each `limit` in use. Browser copies cannot be purged, so their lifetime is your worst case.
- *Minutes instead of hours.* A stream job compares the last 10 minutes with the normal rate, and publishes a few thousand trending queries that servers merge in memory. Its scores are on another scale, so reserve a slot for them. Send them through the same filters, since spammers will aim at the fast path.
- *One copy or shards?* While 20 GB fits, give each server everything and add replicas. Later, split by prefix range with boundaries set by measured traffic, never by first letter. Hashing whole prefixes spreads load better but turns the trie into a key-value table (`sd-search-geo-bigdata`).
- *Late answers.* The reply for `ca` can arrive after the one for `cat`. Drop any reply whose prefix is not what the box now contains.

> Source correction: the lesson sends `max-age=300, s-maxage=900` and expects five minutes of browser caching. A CDN normally adds an `Age` header, and the browser counts it. A copy that has spent more than 300 s at the edge is already stale on arrival, so for two thirds of the edge lifetime the browser caches nothing. Make `s-maxage` the shorter one, or have the CDN reset the age.

**Bottlenecks and failures.** Pipeline down: old suggestions, nobody notices for hours, so alert on snapshot age. Bad build: before publishing compare its size with the last one and test a list of known prefixes. New server: loading takes minutes, so keep spare capacity. Shard slow: short timeout and show nothing. **Watch** the loop: accepted suggestions become searches and keep themselves on top; count a chosen suggestion for less than a typed query. **Follow-ups.** Personal history merged on the device, other languages, suggestions of products or people with permissions (edge n-grams in a search engine instead).

## Design a query result cache for a search engine

**Scope.** Store results of recent queries so repeats skip the index. Hits under 5 ms; bounded memory; staleness of minutes is acceptable.

**Estimates.** 10 billion queries a month: 3,860/s, peak 12k/s. One entry holds a *page* of 10 results: query 50 B + 10 x (title 60 B + snippet 200 B + URL 80 B) = 3.4 KB. Caching the top 10M queries: 34 GB. Query popularity is a power law, and the tail is unbounded (a large share of queries on a given day are new), so hit rate flattens around 30-60%: plan the backend for the misses.

> Source correction: 270 B per entry counts one title and snippet, but a results page has about ten. The sample cache code also takes `set(results, query)` while the caller passes `(query, results)`, and indexes a dict directly, so the first miss raises `KeyError`. A corrected cache is in `object-oriented-design.md`.

**Data model.** Key = hash of (normalised query, language, country, safe-search, page, index version). Value = compressed results, created time, TTL. **API.** `get(key)`, `set(key, value, ttl)`, inside the query service.

**High-level design.** Query service normalises (case, spaces, Unicode, safe term reordering), checks an in-process cache of the top few thousand, then the shared cache, then the index servers.

**Deep dives.**

- *Normalise carefully.* "new york" and "York new" may differ in meaning. Do not sort terms unless ranking ignores order. Correct spelling before the lookup, so typos share an entry.
- *Placement.* A private cache per server gives a low hit rate; a full copy on each wastes memory; sharding by consistent hash uses all memory once. Take the shard, with a tiny local layer for the hottest keys.
- *Expiry.* TTL by query type: news 1 min, general 1 h, navigational 1 day. Putting the index version in the key invalidates everything on a new index, so roll over gradually or the hit rate falls to zero at once.
- *Stampede.* Coalesce concurrent misses for one key, serve stale while refreshing, add jitter to TTLs.
- *Eviction.* LRU lets one-off queries flush useful ones. Use a frequency-aware admission policy such as TinyLFU.
- *Personalised results.* Cache the shared candidate set and apply personalisation after it.

**Bottlenecks.** Losing the cache multiplies backend load by 1 / (1 - hit rate): at a 50% hit rate, 2x. Keep replicas and shed low-value queries. **Follow-ups.** Cache postings intersections as a second level, precompute popular queries, negative caching. (`sd-caching`)

## Design Amazon's sales rank by category

**Scope.** Show each category's best sellers for the past week, refreshed hourly. **Estimates.** 1 billion sales a month: 386/s. 100 billion views a month: 38.6k/s. A week of sales is 233M rows x 40 B = 9.3 GB, which one machine can aggregate. The output is 1,000 categories x top 100 x 100 B = 10 MB, which fits in the memory of every web server. Knowing this turns a "big data" question into a small one.

**Data model.**

```
sales log: ts, order_id, product_id, qty, price, seller_id, buyer_id        -- object storage, by hour
hourly(category_id, product_id, hour, qty)
sales_rank(category_id, rank, product_id, units, computed_at)   PK (category_id, rank)
```

The natural primary key `(category_id, rank)` makes the page one range read. A surrogate `id` with separate indexes on each column does not.

**API.** `GET /v1/categories/{id}/bestsellers?limit=50` with `Cache-Control: max-age=300`.

**High-level design.** Order events go to a log and to object storage; an hourly job updates `hourly`, sums the last 168 hours per (category, product), ranks, and writes a new version; web servers load it and swap atomically.

```sql
INSERT INTO sales_rank
SELECT category_id, rnk, product_id, units, now() FROM (
  SELECT category_id, product_id, SUM(qty) AS units,
         ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY SUM(qty) DESC, product_id) AS rnk
  FROM hourly WHERE hour >= now() - interval '7 days'
  GROUP BY category_id, product_id) t
WHERE rnk <= 100;
```

In MapReduce terms: job one sums by (category, product); job two sorts by (category, units descending). The classic sample sorts ascending and keeps everything; add a descending comparator and a per-category heap of 100 in the reducer, so you never sort 10M products globally.

**Deep dives.** *Incremental window*: keep running sums, add the new hour, subtract the hour that leaves: 2 hours of data read instead of 168. *Decay*: exponentially weighted sales react faster and need no window. *Returns and fraud*: subtract refunds; ignore bursts from linked buyers. *Many categories per product*: explode at the hourly step. *Late events*: recompute the last few hours each run.

**Bottlenecks.** Peak days (reads come from memory or the edge, so nothing changes), a failed job (serve the previous version and show its time). **Follow-ups.** Real-time rank (stream processor plus a sorted set per category), rank per region, subcategories (roll up the tree).

## Design top-K requests in a time window

**Scope.** "The 100 most requested URLs in the last 5 minutes, hour and day." Clarify first: exact or approximate? Tumbling or sliding window? For a dashboard or for billing? And are we ranking keys by *how often* they occur, or single items by a *score they carry*? The second is a different problem (last deep dive).

**Estimates.** 1M events/s, 100M distinct keys an hour. An exact hash map: 100M x about 64 B = 6.4 GB per hour bucket, feasible on a few machines. So exact is an option, and sketches are for tight memory or many dimensions.

| Method | Memory | Error | Use |
|---|---|---|---|
| Hash map + heap | O(distinct) | None | Up to billions of keys when partitioned |
| Count-Min sketch + heap | e/ε x ln(1/δ) counters | Overcounts by at most εN with probability 1 - δ | Many windows or tenants |
| Space-Saving | m counters | Overcounts by at most N/m, never undercounts; knows the possible error per key | Top-K directly, skewed keys; mergeable |
| Misra-Gries ("Frequent") | m counters | Undercounts by at most about N/m, error per key unknown | Cheapest filter before a second, exact pass |
| Sampling | Tiny | Statistical | Dashboards |

Count-Min with ε = 10^-5 and δ = 0.001 is 271,829 columns x 7 rows x 4 B = 7.6 MB. With N = 60M events a minute, the error is at most 600 counts: fine for a key with 100,000 hits, useless for one with 50.

**Data model.** `minute_topk(window_start, partition, [(key, count)])`, `result(window, rank, key, count)`. **API.** `GET /v1/top?window=1h&k=100`.

**High-level design.**

```
events -> log partitioned by key hash -> counters (per partition, per minute) -> partial top lists -> merger -> store -> API
```

**Deep dives.**

- *Why partition by key.* Then each key is counted on one node, so the global top-K is contained in the union of the local top-Ks. If events are partitioned randomly, a key can be 101st everywhere and still be the global winner: you must merge full counts or sketches, not lists.
- *Hot keys.* The top key is by definition skewed. Pre-aggregate in the producers for 1 s, or salt the key and sum in a second step.
- *Sliding windows.* Keep one-minute buckets and combine 60 for an hour. Counts add; top lists do not, so keep more than K per bucket (for example 10K) or keep sketches.
- *Late events.* Use event time with a watermark, and correct closed buckets for a few minutes.
- *Exact later.* Run a batch job over the raw log for the billing number.

**Deep dive: Space-Saving in fixed memory.** Keep m counters. A key that has a counter is incremented. A new key takes over the smallest counter, adds one, and remembers the old value as its possible error. All counters add up to N, so the smallest is at most N/m, and any key seen more often than that must be present ([technical report](https://www.cs.ucsb.edu/sites/default/files/documents/2005-23.pdf), 2005; [shorter conference version](http://www.cse.ust.hk/~raywong/comp5331/References/EfficientComputationOfFrequentAndTop-kElementsInDataStreams.pdf)).

```python
class SpaceSaving:
    """m counters. For every monitored key: count - err <= true count <= count."""
    def __init__(self, m):
        self.m, self.n, self.c = m, 0, {}                    # key -> [count, err]

    def add(self, key):
        self.n += 1
        if key in self.c:
            self.c[key][0] += 1
        elif len(self.c) < self.m:
            self.c[key] = [1, 0]
        else:
            victim = min(self.c, key=lambda k: self.c[k][0])  # O(m) here; linked count buckets make it O(1)
            low = self.c.pop(victim)[0]
            self.c[key] = [low + 1, low]                      # the inherited count is the possible error

    def top(self, k):
        rows = sorted(((c, e, key) for key, (c, e) in self.c.items()), reverse=True)
        nxt = rows[k][0] if len(rows) > k else 0
        return [(key, c, c - e >= nxt) for c, e, key in rows[:k]]   # True: certainly in the top k
```

The third field is the useful part: a row is certainly in the top K when `count - err` is at least the next row's count. Publish it as exact, mark the others as estimates, and add counters when too few rows pass.

| Goal | Counters needed | Example |
|---|---|---|
| Every key above a share φ of traffic, error ε | 1/ε for any data | ε = 1%: 100. The bound of Lossy Counting gives 1,843 for 10^10 events |
| Exact top K in the right order, Zipf skew α > 1 | in the order of K x (K/α)^(1/α) | K = 100, α = 2: 700 to 1,900 |
| The same at α = 1 | in the order of K^2 x ln(distinct keys) | K = 100, 10M keys: about 160,000 |
| Exact top K on flat data | One per distinct key | Use a hash map |

On 25M real ad clicks with 4.2M distinct IDs the authors gave it only 100 x K counters. Precision was 0.84 to 1.0 for K from 10 to 100, and it could prove 80-100% of each list. Count-Sketch was about as accurate and used somewhat less memory, but ran some 25 times slower. Misra-Gries was the fastest in their tests, yet on skewed synthetic data only 5-16% of what it returned was truly frequent, because it cannot say how wrong each counter is. Space-Saving cannot subtract, so for a sliding window keep one summary per bucket and merge them; the errors add up.

> Source correction: the report's example of 708 counters for K = 100 and α = 2 leaves out the constant in its own proof (ζ(α) + 1). With it the requirement is about 1,900.

**Deep dive: top K by score.** "The 100 largest trades of the last 10 minutes" has nothing to count. The hard part is expiry: when a leader leaves the window, its replacement could be any item still inside, so the simple design stores the whole window and sometimes rescans it. [MinTopk](http://davis.wpi.edu/xmdv/docs/EDBT11-diyang.pdf) (2011) uses the fact that an item's expiry is known on arrival. Decide at once in which coming windows it could still rank; if K items that live at least as long already beat it, drop it for ever. The survivors sit in one list sorted by score, each with the first and last window in which it ranks. An insert costs a logarithm of the list length, and memory no longer depends on the window length. With a window of 1M trades that slides by 100K, the list held 2.4 x K items on average and 3.5 x K at most. It needs a score that is fixed on arrival, so it does not work for request counts.

> Source correction: the paper puts the average list at 2 x K whatever the slide. With random scores and at least K arrivals per slide it is K x (1 + 1/2 + ... + 1/C), where C is window / slide: 2.9 x K for C = 10 and 7.5 x K for C = 1,000 (our derivation, simulated up to C = 50). Its timing figures also contradict each other, so do not quote a speed-up.

**Bottlenecks.** State size in the stream processor, checkpoint time, reprocessing after a bug (replay the log). **Follow-ups.** Per-country or per-customer top-K, unique users (HyperLogLog).

## Design trending topics

Top-K finds what is *big*; trending finds what is *unusually big now*. "Good morning" is always popular and never trending.

**Scope.** Top 30 trends per place, updated each minute, without spam or duplicates. **Estimates.** 6,000 posts/s x 2 candidate terms x 3 places (city, country, world) = 36k increments/s.

**Data model.** `counts(place, term, minute)`, `baseline(place, term, hour_of_week, mean, variance)`, `trends(place, computed_at, items)`. **API.** `GET /v1/trends?place=`.

**High-level design.** Posts to a log; extraction (hashtags, named phrases, language); rolling counters keyed by (place, term); scorer each minute; filter (policy, spam, clusters); cache.

**Deep dives.**

- *Scoring.* Compare the current window with the expected: z = (observed - mean) / sqrt(variance + c), or the ratio of a fast to a slow exponential average. Require a minimum volume, or rare terms win by noise. Example: 900 mentions in 5 minutes against a mean of 100 and standard deviation of 50 gives z = 16.
- *Seasonality.* Use a baseline by hour of the week, so "Monday" does not trend on Mondays.
- *Rolling counts.* One small array per term, one slot per emit interval; the window is the sum of the slots. On each tick: emit the sums, move to the next slot, clear it, and forget terms whose sum is zero. A 5-minute window that emits each minute has 5 slots. A [Storm walk-through](http://www.michael-noll.com/blog/2013/01/18/implementing-real-time-trending-topics-in-storm/) (2013) wires it as counters partitioned by term, then partial rankings in parallel, then *one* final ranker, and gives lessons that hold in any stream processor:
  - Keep the clock out of the counter. The earlier version read system time from a background thread and corrupted counts through a write race. A counter that moves only when told to needs no locks and is easy to test.
  - Ticks wait in the same queue as data, so an overloaded worker ticks late. Emit the *actual* window length with every result; after a restart it is also shorter than configured.
  - That example ranks by plain count, so it is top-K. Put the scoring step above between the counters and the rankers to get trends.
- *Manipulation.* Count distinct accounts, weighted by reputation; damp repeated text and new accounts.
- *Merging.* Cluster `#WorldCupFinal` and "world cup final" by co-occurrence.

**Bottlenecks.** Event spikes are exactly when the feature matters: sample the input above a rate and scale counts back up. **Follow-ups.** Personalised trends, explanations, earlier detection.

**Case: predicting trends early (MIT, 2012).** Instead of a threshold on jumps, [Nikolov and Shah](http://snikolov.wordpress.com/2012/11/14/early-detection-of-twitter-trends/) stored the activity curves of past topics that did and did not trend. A new curve is compared with each stored one, which votes with weight exp(-γ x distance); if the "trend" votes outweigh the others, raise it. On 500 trending and 500 other topics from June 2012, half held out, it beat Twitter's own list in 79% of cases, by 1.43 hours on average, with 95% of trends found and 4% false alarms. The idea suits other signals, such as overload that builds up in a few typical ways. Before you copy it, do the base-rate sum: the test set was half trends. If 1 candidate term in 1,000 really trends, 95% and 4% mean that only about 2 alarms in 100 are right. So use it to rank terms that already passed a volume filter, and tune γ and the curve length towards fewer false alarms.

## Design a recommendation system

**Scope.** "Recommended for you" and "customers also bought". Clarify the objective (purchases, watch time, retention), the surface and the latency budget (100 ms).

**Estimates.** 100M users, 10M items, 50k requests/s at peak. Scoring everything is 10M x 50k = 5 x 10^11 scores/s, which is impossible, so use stages. Item embeddings: 10M x 128 dimensions x 4 B = 5 GB, one machine per replica.

**Data model.** `interactions(user, item, type, ts)` log; `item_neighbours(item, [(item, score)])`; embeddings in a vector index; online features `user -> recent items`. **API.** `GET /v1/recommendations?surface=&item=&limit=` returns items plus a tracking token.

**High-level design.**

```
request -> candidates (item-to-item, embeddings, popular, new; ~1,000) -> ranker (~1,000 scored) -> rules (stock, diversity, seen) -> page
events -> log -> features (stream) + training sets (batch) -> model registry -> gradual rollout
```

**Deep dives.**

- *Item-to-item collaborative filtering.* For each pair bought by the same people, similarity = co-purchases / sqrt(buyers A x buyers B). Precompute the neighbours offline; at request time combine those of the user's recent items. Cost depends on the user's history, not on the number of users, and new behaviour works at once. Cap very active users, who create quadratic numbers of pairs. The square root only softens popularity: a hit that everybody watched still looks related to everything, so lower its weight further.
- *Two-tower embeddings.* Learn user and item vectors, then fetch by approximate nearest neighbour. Better for the long tail and new items with content features.
- *Ranking.* Predict several outcomes and combine. Log features at serving time to train on the same values.
- *Cold start.* New user: popular by region plus an onboarding question. New item: content features plus an exploration budget.
- *Feedback loops.* The model trains on what it showed. Keep about 1% exploration traffic and correct for position.
- *Evaluation.* Offline recall and NDCG to filter ideas; online experiments to decide. Always include "most popular" as a baseline.

**Case: Hulu (2011).** [Hulu's system](https://web.archive.org/web/20170406065247/http://tech.hulu.com/blog/2011/09/19/recommendation-system.html) recommended shows, not episodes, by item-to-item filtering over behaviour logs plus a second similarity table from content (cast, tags, description). What its A/B tests taught:

- Recommendations based on recent viewing got 1.8 times the click rate of those based on old viewing. Weight by age.
- Ratings were few, but suggestions from 4-5 star votes were clicked more than those from watching or searching. Keep a place that collects explicit ratings.
- Demoting items a user had been shown many times without clicking raised clicks by 10%. Impressions are feedback, so log them.
- Novelty and diversity together added over 10%. The diversity rule was simple: vary the *reason* ("because you watched X") across the list. It helped people with 10 or more watched shows.

Click rate was the measure, so check retention or watch time before you copy the weights.

**Bottlenecks.** Feature lookup latency, stale models, popular-item bias. **Degrade**: ranker down, serve candidate order; all down, serve cached popular items. **Follow-ups.** Session models, explanations ("because you watched"), privacy opt-out. Depth in `sd-ml-systems`.
