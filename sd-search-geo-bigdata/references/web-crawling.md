# Web crawling and URL dedupe

## Scoping questions

What is it for (search index, price monitoring, archive, ML corpus)? How many pages, how fresh? HTML only or rendered JavaScript, PDFs, images? One site you have permission for, or the open web? Is the output raw pages, links or extracted records?

Legal and ethical limits are design inputs: robots.txt, site terms, copyright, personal data. Use a stable, honest user agent with a contact page. Never design around logins or blocks you are not entitled to pass.

## Sizing

Target 5 billion pages a month at 100 KB average:

- 5×10^9 / 2.592×10^6 s ≈ **1,930 pages/s** average; plan for about 2× peak.
- Bandwidth: 1,930 × 100 KB × 8 ≈ **1.5 Gbit/s** average.
- Raw storage: 5×10^9 × 100 KB = **500 TB** a month before compression; HTML often compresses 4 to 5×.
- Concurrency (Little's law): at 2 s per fetch, about 3,900 open connections on average. A few async machines suffice. **The limits are politeness, DNS, and state lookups, not CPU.**

## Architecture

```
seeds, sitemaps → URL frontier → fetcher (DNS cache, robots cache) → raw store (WARC)
       ↑                                             ↓
  URL filter + dedupe ← canonicalise ← link extractor ← parser → content dedupe → index pipeline
       ↑                                             ↓
  recrawl scheduler ←──── page metadata store (last fetch, hash, change rate, status)
```

### URL frontier

It must answer two questions at once: *what is most valuable* and *whom may I contact now*. The Mercator design uses two sets of queues:

- **Front queues** by priority (link authority, change rate, depth, business value). A biased selector drains high-priority queues more often.
- **Back queues**, each holding one host only. A heap stores `(next_allowed_time, queue)`. A worker pops the earliest, fetches one URL, and pushes the host back with `now + delay`.

Set the delay adaptively, for example 10 × last response time with a floor of 1 s, and honour `Retry-After` and 429/503. Mercator suggested about 3 back queues per worker thread.

**Partition by hash of the host** (or registered domain). Then politeness, robots and DNS state are local to one node, with no global lock. Use consistent hashing so a lost node moves few hosts. Giant hosts create skew: give them an agreed higher rate and split by path across dedicated workers sharing a token bucket.

Keep the frontier mostly on disk (RocksDB or a log per queue) with heads in memory. It will hold tens of billions of URLs.

### Robots and politeness

- RFC 9309 (2022) standardises robots.txt. Cache up to 24 hours. A 4xx for the file means crawl allowed; 5xx means assume disallowed.
- `Crawl-delay` is non-standard; Google ignores it, but honouring it is courteous.
- Rate-limit by IP as well as host: thousands of small sites share a server.
- Sitemaps find pages that no known page links to, so seed from them as well as from links.

### Fetching

- DNS is often a hidden bottleneck: run a caching resolver, prefetch, respect TTLs.
- Limits on everything: size (for example 10 MB), total time, redirects (5), decompression ratio.
- Conditional GET (`If-None-Match`, `If-Modified-Since`) makes recrawls cheap.
- **SSRF risk**: block private and link-local ranges *after* DNS resolution and on every redirect.
- Rendering JavaScript costs one to two orders of magnitude more. Render only when plain HTML has little text, and look for embedded JSON first.

## How to avoid crawling duplicate URLs

First **canonicalise**, or the best filter still sees different strings:

1. Lowercase scheme and host, punycode the host, drop default ports and fragments.
2. Resolve `.` and `..`, normalise percent-encoding.
3. Remove tracking parameters (`utm_*`, `gclid`, session IDs), sort the rest.
4. Apply learned per-site rules, such as "`sort` does not change content".
5. After fetching, honour redirects and `rel=canonical` as hints.

Then test membership:

| Option | Memory for 10 B URLs | Exact | Notes |
|---|---|---|---|
| In-memory set of 8-byte fingerprints | 80 GB plus table overhead (~1.5 to 2×) | Almost | Shard over a few nodes; stores more than a yes or no |
| Database with unique key | Disk | Yes | Millions of lookups a second hurt; batch them |
| **Bloom filter**, 0.1% error | 18.0 GB | No false "not seen" | Cannot delete or list; must size ahead |
| Bloom filter in front of an on-disk store | 12 GB at 1% plus disk | Yes | Best general answer |

### Bloom filter mechanics

An array of m bits and k hash functions. Insert sets k bits. Lookup reports "maybe present" if all k are set and "definitely absent" if any is zero.

```
m = −n·ln(p) / (ln 2)²        k = (m/n)·ln 2        p ≈ (1 − e^(−kn/m))^k
```

| Error rate | Bits per item | k | 1 B items |
|---|---|---|---|
| 1% | 9.6 | 7 | 1.20 GB |
| 0.1% | 14.4 | 10 | 1.80 GB |

Item length does not matter. **Overfilling is the main failure**: a filter sized for 1 B items at 1% gives about 16% errors at 2 B and 44% at 3 B. Track the insert count and fill ratio; use scalable filters or rotate by generation.

- **What an error means here**: a false positive skips a page that was never fetched. At 1% that is 1% of new pages lost, permanently, unless the store confirms. So use the filter to avoid lookups for *new* URLs and confirm "maybe" answers on disk, or accept the loss knowingly.
- **Hashing**: derive all k from two 64-bit hashes, `h_i = h1 + i·h2`. MurmurHash3 and xxHash are fast and well mixed. They are not safe against attackers who choose inputs; use a keyed hash (SipHash) when crafted collisions matter.
- **Variants**: counting Bloom (deletes, about 4× size), cuckoo filter (deletes, smaller below ~3% error), blocked Bloom (one cache line per lookup, slightly worse error), xor or ribbon filters (smallest, static).
- **Concurrency**: check-then-add from two workers can fetch twice. Harmless; partition by host to avoid it.

```python
import math, mmh3
class Bloom:
    def __init__(self, n, p):
        self.m = math.ceil(-n * math.log(p) / math.log(2) ** 2)
        self.k = max(1, round(self.m / n * math.log(2)))
        self.bits = bytearray((self.m + 7) // 8)
    def _pos(self, s):
        h1, h2 = mmh3.hash64(s, signed=False)
        h2 |= 1
        return [(h1 + i * h2) % self.m for i in range(self.k)]
    def add(self, s):
        for p in self._pos(s): self.bits[p >> 3] |= 1 << (p & 7)
    def __contains__(self, s):
        return all(self.bits[p >> 3] >> (p & 7) & 1 for p in self._pos(s))
```

## Content dedupe

Different URLs often serve the same page.

- **Exact**: hash of extracted main text.
- **SimHash**: 64-bit fingerprint; near-duplicates differ in few bits (Google's published work used up to 3). To search fast, split into 4 blocks of 16 bits: two fingerprints within distance 3 must share at least one block, so index by each block.
- **MinHash with LSH**: estimates Jaccard similarity of shingles. With b bands of r rows, the match probability is `1 − (1 − s^r)^b`; 20 bands of 5 give a threshold near (1/20)^(1/5) ≈ 0.55. Better for partial overlap and corpus cleaning.

Strip navigation and ads first, or boilerplate makes all pages of a site look alike.

## Traps

| Trap | Defence |
|---|---|
| Endless calendars, faceted filters | Cap URLs per host and per pattern; stop when new pages add no new content |
| Session IDs in paths | Learn patterns whose content hash repeats |
| Soft 404 (200 with "not found") | Compare with a known random path on that host |
| Link farms | Authority-based budgets per registered domain |
| Slow-drip responses | Total deadline, minimum throughput |

## Recrawl scheduling

Estimate each page's change rate λ from past visits (Poisson assumption). Uniform revisiting beats visiting in proportion to change rate when the goal is average freshness, a counter-intuitive result by Cho and Garcia-Molina: pages that change faster than you can visit waste budget. Practical policy: weight by importance, shorten the interval after a change, lengthen it otherwise, and clamp between a minimum and maximum. Use sitemaps' `lastmod` where it proves reliable, plus feeds or IndexNow pushes.

## Failure handling and monitoring

- Lease URLs with a timeout; a crashed worker's URLs return to the queue. Fetches are idempotent.
- Classify errors: DNS, timeout, 4xx (drop after N), 5xx (exponential backoff per host).
- Checkpoint the frontier and filters. Rebuild a filter from the metadata store if lost.
- Watch: pages/s, share of duplicate fetches, robots-denied share, per-host error spikes (you may be hurting a site), frontier growth by priority, filter fill ratio, freshness of important pages, complaints received.

## Level 5 pointers

Heydon and Najork (Mercator); Manku et al. on SimHash at Google; Cho and Garcia-Molina on freshness; Broder on MinHash; RFC 9309; source of Apache Nutch, Heritrix and StormCrawler; Common Crawl's public data. In sources.md, see [the crawl dedupe guide](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/how-to-avoid-crawling-duplicate-urls-at-google-scale.md).
