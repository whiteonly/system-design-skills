# CDN architecture: request path, push and pull, tiers, origin shielding

Headers, cache keys and purging are in `cdn-caching-and-invalidation.md`.

## What a CDN gives you

A CDN is a fleet of reverse proxies placed near users, run by someone else. Four separate gains, which apply in different cases:

1. **Lower latency for cached objects**: the round trips are short and the origin is not involved.
2. **Lower latency for uncached requests**: TCP and TLS end nearby, and the long leg uses warm connections and a better path. This is why dynamic, uncacheable APIs also benefit.
3. **Origin offload**: fewer requests and less egress.
4. **Absorbing attacks and spikes**: more network capacity than your origin, plus WAF and bot rules.

Where the delay comes from: distance is paid once per round trip, and a first HTTPS visit needs about three before any content arrives (TCP, TLS 1.3, request). With a 150 ms round trip to the origin that is 450 ms; with 20 ms to an edge that has the file, 60 ms. A [CDN introduction](https://newsletter.systemdesign.one/p/how-does-cdn-work) (2026) quotes 300 ms and more to the first byte for users far from a single origin, which would be two such trips. A faster server cannot remove any of it.

If your users are all within 20 ms of the origin, gains 1 and 2 are small. If the audience is in a country where the CDN has no sites, it can be slower than going direct. Some networks and countries block shared CDN addresses: measure from the user's network before committing.

## Request path

1. Browser resolves `www.shop.com`. The zone has a CNAME (or ALIAS at the apex) to the CDN's name.
2. The CDN's DNS returns an edge address chosen by resolver location, load and health, or a single anycast address, in which case BGP picks the site.
3. Browser connects to the edge; TLS ends there.
4. Edge builds a cache key and looks in memory, then disk, then sibling servers in the site (consistent hash on the key, so that the site stores one copy).
5. Miss: ask a regional tier or shield, then the origin.
6. The object streams back, is stored where policy allows, and reaches the user while still downloading.

Parts: origin, edge sites (PoPs), upper tiers, request routing (DNS or anycast), a control plane for config, certificates and purge, and a log pipeline. The control plane fails separately: a frozen one means you cannot purge or change rules while delivery goes on. Large providers peer at internet exchanges and place caches inside ISPs to shorten the last leg.

## Push vs pull

| | Pull | Push |
|---|---|---|
| Who fills the cache | the first request | you upload |
| First user in each site | slow (miss) | fast only if the file was placed at the edge; see below |
| Storage | only what is asked for | everything you upload, wanted or not |
| Staleness control | TTL and purge | you replace files |
| Operational work | little | upload pipeline, deletes, sync checks |
| Fits | web assets, APIs, large catalogues with a hot head | large files with known launch time, few changes, origins that cannot take a burst |

> Source correction: the sources tie the choice to traffic volume (small sites push, busy sites pull). The better test is predictability of demand and size of objects. Small sites nearly always use pull because it needs no pipeline. Push pays off for game patches, OS updates and video releases, whatever the site's size.

**"Push" usually means pushing to the CDN's storage, not to every edge.** The first request in a site may still fetch from that storage, as [this comparison](https://www.geeksforgeeks.org/system-design/pull-cdn-vs-push-cdn/) (updated 2026) notes. What you gain for certain is independence from your *application* origin. Ask the vendor whether an upload also fills edge caches. The upload can be automatic: a release job, or the app storing a user's photo straight into CDN storage.

Most systems are hybrids: pull from object storage that is itself pushed to, with **prewarming** before a launch. Prewarm the shield or regional tier, not every edge.

## Sizing: hit ratio is what matters

`origin requests = edge requests x (1 - hit ratio)`

At 100,000 req/s:

| Hit ratio | Origin req/s |
|---|---|
| 90% | 10,000 |
| 95% | 5,000 |
| 99% | 1,000 |

Going from 99% to 98% doubles origin load, so alert on miss rate, not on hit ratio. Track **request** hit ratio and **byte** hit ratio separately; small objects dominate the first, large ones the second (and your bill).

**A good total can hide a bad route.** Say images are 95,000 of those 100,000 req/s at 99%, and an API is 5,000 at 20%. Images send 950 to the origin, the API 4,000. The total is a healthy 95%, while 5% of the traffic makes 81% of the origin load. Break the ratio down by route and sort by misses per second, not by ratio ([CDN chapter, 2026](https://algomaster.io/learn/system-design/content-delivery-network-cdn), gives the same warning without numbers).

Hit ratio per object per site follows from its request rate r and TTL T: about `rT / (1 + rT)` for Poisson arrivals, where the TTL starts at the fetch. An object asked for once a minute in a site with a 60 s TTL hits 50%; with a 1 h TTL, 60/61 = 98.4%. Spreading traffic over more edge sites lowers r and thus the hit ratio. That is the case for tiers.

Average latency: `h x edge + (1 - h) x (edge + origin)`. With h = 0.95, edge 20 ms, origin leg 180 ms: 19 + 0.05 x 200 = 29 ms. But p99 is still a miss at 200 ms. A CDN fixes the median, and only origin speed and stale serving fix the tail.

## Tiered caching and origin shielding

Without a shield, each edge site fetches each object. With 200 sites and a 60 s TTL, one hot object causes 200 fetches per minute. A **shield** (one designated site or regional layer in front of the origin) turns that into one.

```
200 edges -> 10 regional tiers -> 1 shield -> origin
```

- Put the shield nearest to the **origin**. The long leg is then edge to shield on warm connections.
- The shield is a concentration point: provide a second one for failover, and check that it holds your miss traffic.
- An extra hop adds latency on uncacheable requests; exclude them from shielding.
- Multi-CDN multiplies origin misses, one set per vendor. Use a common shield or your own cache layer.
- Some vendors charge for shield requests; check current pricing.

**Request collapsing** (coalescing): many concurrent misses on one key become one origin fetch. It is per cache server or per tier, so shield plus collapsing gives close to one fetch overall. It fails for uncacheable responses: requests wait in line, then find that the answer cannot be shared and go one after another. Mark known-uncacheable routes as pass-through ("hit-for-miss" in Varnish and Fastly terms).

## Protecting the origin

- **Lock it down**, or attackers skip the CDN. Options in order of strength: private connectivity or tunnel, mTLS from the CDN (with *your own* client certificate; a shared vendor certificate proves only "some customer of this CDN"), signed origin requests (CloudFront Origin Access Control for S3), secret header, IP allow list (shared by all customers, so weak alone).
- Old DNS records, mail headers and certificate logs leak origin addresses. Change the IP after onboarding.
- Timeouts, connection limits and a load-shedding plan for a hit ratio collapse. Test the origin at 3-5x normal miss traffic.
- Serve stale on origin failure.

S3 behind CloudFront is the common static setup: private bucket, OAC, HTTPS only, long TTLs, hashed names. AWS's [S3 + CloudFront post](https://aws.amazon.com/blogs/networking-and-content-delivery/amazon-s3-amazon-cloudfront-a-match-made-in-the-cloud/) gives the cost reason: transfer from S3 to CloudFront is free, and CloudFront's price to the internet is often below S3's. In its small test (bucket in Virginia, four loads each from Stockholm, New York and Melbourne) the first request was only a little faster through the CDN and later ones much faster. So the gain you promise depends on the hit ratio at each site.

> Source correction: that post and its templates restrict the bucket with Origin Access *Identity*. AWS has since replaced it with Origin Access *Control*, the one to use for new work (recalled; check the CloudFront docs).

## Dynamic content and edge computing

| Level | What runs at the edge | Example |
|---|---|---|
| Acceleration | nothing, only transport | uncached APIs |
| Micro-caching | whole responses for 1-5 s | listings, scores: at 2,000 req/s one 1 s TTL gives at most 1 fetch/s per tier |
| Composition | cached shell plus personal fragments (ESI, client fetch) | home page |
| Edge functions | redirects, auth check, A/B split, header edits | Workers, CloudFront Functions, Compute |
| Edge data | replicated key-value, per-key coordinators | flags, sessions, rooms |

Edge code is good when it needs only the request and small, slowly changing data. If each run makes several calls to a database in one region, it is slower than running beside the database: 4 sequential queries at 140 ms are 560 ms. Limits on CPU time, memory and package size differ by vendor, so check current docs. Cloud gaming and similar real-time work use edge sites for compute close to the player; nothing is cacheable there, and distance is everything.

**Large files and video**: use range requests with fixed-size slices (for example 1-10 MB) so that a seek does not fetch the entire file. Live video means short segments requested by everyone at once: collapsing and shields are essential, manifests need a TTL below half a segment, segments can live long.

**Case: Zynga Geo Proxy, [2017](https://www.zynga.com/blogs/engineering/zynga-geo-proxy-reducing-mobile-game-latency).** Servers were in Oregon and players worldwide. Moving the game from HTTP to HTTPS brought complaints about slowness. Measured end to end, most time was connection set-up and transfer, not the server time the team had been watching. Thin proxies in five regions (Virginia, Frankfurt, São Paulo, Sydney, Singapore) with DNS steering ended the handshake near the player and forwarded over warm connections. An A/B test showed retention up 0.3 percentage points from day 1 to day 30 and about 1% more sessions; the gain inside the US was small. CloudFront was rejected because their API sent bodies with `GET`, Cloudflare because its default timeouts closed idle connections. Today first try client keep-alive, TLS 1.3 and HTTP/3, which remove round trips without new servers (recalled).

## Multi-CDN

Reasons: availability, regional performance, price leverage. Costs: lowest-common-denominator features, purge on all vendors, split caches (lower hit ratio on each), certificate and log duplication. Steer by DNS weights or by client choice (players do it well). Start only when one vendor's outage costs more than the permanent complexity, and keep the second one warm with at least 5-10% of traffic; a cold CDN at failover sends its misses to your origin.

**Choosing a CDN by experiment (Deliveroo, [2016](https://deliveroo.engineering/2016/09/19/ab-testing-cdns.html)).** One control on CloudFront and three Fastly set-ups, each with its own hostname, assigned per user across about 1,000,000 users in 12 countries.
- Synthetic probes said CloudFront was far ahead. Most probes ran inside AWS, so they measured Amazon's own network. Discard probes hosted by a candidate.
- Real-user timing favoured Fastly nearly everywhere, by up to 50% in some markets and 7% overall for assets. Exceptions were places where it had no or weaker presence, such as the UAE. The shielded variant was the best of the three.
- Conversion rose about 0.9% (±0.9, p = 0.02) for the best variant. Single countries gave contradictory results; one was hit by an unrelated product fault during the test. Decide on the global result and treat country splits as hints.
- Warm the new CDN first; they allowed a week.

## Running CDN as an internal platform

**Spotify, [2020](https://labs.spotify.com/2020/02/24/how-spotify-aligned-cdn-services-for-a-lightning-fast-streaming-experience/)** (reads partly as vendor promotion). Autonomous teams had made storage buckets public, reused endpoints built for other purposes, and inherited CDN set-ups nobody understood. A CDN team built a tool: a team submits a few lines of YAML (domain, origin, bucket, flags), which become a pull request the CDN team reviews, then vendor APIs create the service. Over 60 teams and 80 services moved. Rules they learned:
- Move your most critical service first, or the tool stays a toy.
- Origin credentials must be read-only, or a `PUT` through the edge may overwrite files.
- After each deploy fetch a known file through a never-cached path, and roll back automatically on failure.
- Keep secrets in the vendor's secret store, out of VCL, and redact them in logs.
- Plan for the vendor's API rate limits when deploying many services at once.
- HTTPS by default; plain HTTP only on request. Tag services that carry personal data.

## Cost

Cost = egress GB by region + requests + extras (functions, shield, logs, WAF). Reduce through compression (Brotli for text), image formats and resizing, higher byte hit ratio, and committed-use pricing. Example: 200 TB/month at an assumed $0.05/GB is 200,000 x 0.05 = $10,000; at a 95% byte hit ratio the origin sends 10 TB. Origin to CDN transfer inside one cloud is often free; check.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Origin overload after deploy | purge everything, all misses at once | versioned URLs, soft purge, shield |
| Good median, bad p99 | misses and long tail | tiering, stale-while-revalidate |
| Errors in one region only | edge site or peering fault | steer around it, second CDN |
| Attack reaches origin directly | exposed IP | lock down |
| Hit ratio low everywhere | cookies or query strings in key, `Vary` | see the caching file |
| Site down with CDN healthy | expired certificate, wrong origin host header | external checks on both layers |

## Monitoring

Hit ratio by content type and by tier, origin req/s and egress, edge and origin error rates separately, time to first byte at p50/p95/p99 by country from real users, purge delay, shield health, cost per TB. Use an external probe that tests both the CDN name and the origin path.
