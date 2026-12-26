# HTTP caching

Standards: RFC 9111 (caching), RFC 9110 (conditional requests), RFC 5861 (stale extensions), RFC 8246 (`immutable`), RFC 9211 (`Cache-Status`), RFC 9213 (targeted cache control). Friendly reference: [MDN HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching). Running a CDN (purging, shielding, routing, provider choice) belongs to sd-traffic-management; this file covers what the origin says and how caches interpret it.

## Recipes

| Content | Header |
|---|---|
| Fingerprinted asset (`app.3f9a1c.js`) | `Cache-Control: public, max-age=31536000, immutable` |
| HTML shell | `Cache-Control: no-cache` plus `ETag` |
| Public page or API, shared cache allowed | `Cache-Control: public, max-age=0, s-maxage=60, stale-while-revalidate=300, stale-if-error=86400` |
| Logged-in API response | `Cache-Control: private, no-cache` plus `ETag` |
| Secrets, one-time tokens, bank statements | `Cache-Control: no-store`. Not as a general default: it also disables the browser's back/forward cache |
| Anything you have not thought about | `Cache-Control: no-cache`, plus `private` if the site has logins. Set it globally, so nothing falls to the heuristic |
| Redirect you may change | `302` or `307`, or `301` with an explicit short `max-age` |

The basic web pattern: **immutable assets with hashed names, revalidated HTML that points to them.** A deploy changes the names, so nothing is purged. Keep the previous build's assets available for some days, because old HTML still refers to them.

## What the browser cache is worth

**Souders, 2012** ([Cache is King](https://www.stevesouders.com/blog/2012/10/11/cache-is-king/)): the Alexa top 1,000 sites loaded in IE9 over simulated DSL.

| Test | Median load | 95th percentile |
|---|---|---|
| Empty cache | 7.65 s | 24.88 s |
| JavaScript disabled | 4.74 s | 15.76 s |
| Fast network (20 Mbps, 4 ms) | 4.13 s | 13.28 s |
| **Primed cache** | **3.46 s** | **12.00 s** |

A warm cache beat a much faster network because requests fell from 90 to 32. It was a best case, since the repeat view ran at once: after one day about 19% of requests would have expired and needed revalidation. The page weights are dated; the reason (avoided round trips) is not.

**Facebook, 2015** ([cache efficiency exercise](https://code.facebook.com/posts/964122680272229/web-performance-cache-efficiency-exercise/)) asked whether two releases a day made browser caching pointless. It did not: the hit rate was about 84% once a browser that hid its hits was excluded. But 44.6% of *users* were seen with an empty cache, and half of all hits came from a cache filled at most 47 hours earlier on desktop, 12 hours on mobile.

So:
- Quote the rate per request and per user separately. Heavy users hide the cold ones.
- A one-year `max-age` is a permission, not a promise. Expect days on desktop and hours on mobile, and keep the first visit fast.
- Split bundles by rate of change, so that a daily code release does not discard a stable library.

**Measure your own:** serve a tiny image with `Cache-Control: private, no-cache` and an `ETag`, and log each request. A conditional request answered `304` means the browser had it; a plain `200` means it did not. Echo the original `Last-Modified` back, and now minus `If-Modified-Since` is the age of that user's cache. Check per browser: Firefox 32 changed its cache and made the method under-count hits.

## How a cache decides

1. **May it store?** Not with `no-store`. Shared caches also skip `private`, and skip responses to requests carrying `Authorization` unless the response has `public`, `s-maxage` or `must-revalidate`.
2. **Does a stored entry match?** Key = method + URL, plus request headers named in `Vary`.
3. **Is it fresh?** `freshness lifetime > current age`.
   - Lifetime, first that applies: `s-maxage` (shared only), `max-age`, `Expires - Date`, else a heuristic.
   - Age includes the `Age` header from upstream caches, so time already spent at the CDN counts.
4. **Fresh:** serve. **Stale:** revalidate, or serve stale if allowed.

**The heuristic trap.** With no explicit lifetime, a cache may invent one, typically 10% of the time since `Last-Modified`. A page last changed 100 days ago can be reused for 10 days. Always send `Cache-Control`.

## Directives that are misread

| Directive | Actually means | Not |
|---|---|---|
| `no-cache` | Store, but revalidate before each use | "Do not cache" |
| `no-store` | Do not store | Delete what is already stored |
| `private` | Only the user's own cache may store | Encrypted or secure |
| `must-revalidate` | Once stale, never serve without checking | Check every time |
| `max-age=0` | Immediately stale | Uncacheable |
| `s-maxage` | Overrides `max-age` in shared caches and forbids serving stale there | Applies to browsers |
| `immutable` | Do not revalidate, even on reload | Safe for URLs whose content changes |

Finer points, from [MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching):
- **`no-store` does not evict.** If a browser already holds a long-lived copy, a later `no-store` for that URL changes nothing. `no-cache` from the beginning is the setting that keeps you in control.
- **`public` is needed only to store responses to requests with `Authorization`.** `max-age` alone lets shared caches store the rest. Adding `public` everywhere can expose responses behind basic authentication.
- **A cookie does not make a response private.** Say `private`; do not rely on `Vary: Cookie`.
- **Back and forward navigation may show the old page even with `no-cache`**, because it restores history instead of making a request. For data that must be current, refetch on the `pageshow` event when `event.persisted` is true (recalled).
- **Collapsed requests share one response, even with `no-cache` or `max-age=0`.** A shared cache that merges simultaneous requests can hand one user's page to another unless the response says `private`.
- `no-cache` replaces the old `max-age=0, must-revalidate` pair. Long strings such as `no-store, no-cache, max-age=0, must-revalidate, proxy-revalidate` were for obsolete proxies.
- A cache you run (Varnish, CDN, service worker) may ignore these headers by configuration, so read its own rules.
- In `fetch`, `cache: "no-cache"` behaves like a normal reload (conditional request) and `cache: "reload"` like a forced one. The names mislead.

Subtlety: `s-maxage` implies `proxy-revalidate` semantics in the RFC, so whether `stale-while-revalidate` alongside it is honoured depends on the CDN. Check the provider, or use `CDN-Cache-Control` (RFC 9213) to give the CDN its own policy.

## Validation

- `ETag` + `If-None-Match`: the server replies `304 Not Modified` without a body. Saves transfer, **not** the round trip, and not server work unless the tag is cheap to compute. Derive it from a version column, not by hashing the rendered body.
- Strong tags mean byte-identical and are needed for range requests. Weak tags (`W/"…"`) mean equivalent. Compression at a proxy often weakens or strips a strong tag.
- `Last-Modified` has one-second resolution and lies when files are redeployed.
- In a server fleet, tags must match across servers. Tags built from inode numbers do not.
- `If-Match` with an ETag gives optimistic concurrency on writes: `412 Precondition Failed` prevents lost updates (sd-api-design).

## Cache key and Vary

- `Vary: Accept-Encoding` is normal. `Vary: User-Agent` or `Vary: Cookie` makes nearly every request unique.
- Normalise at the edge: map `Accept-Language` to your five supported languages before keying. Strip `utm_*` parameters. Sort query parameters.
- CORS: if you echo `Origin`, send `Vary: Origin`, or one site's response is served to another and fails.
- For A/B tests, key on the assigned bucket, not on the cookie.
- Judge an edge cache with timings from real users. In [Deliveroo's 2016 comparison of two CDNs](https://deliveroo.engineering/2016/09/19/ab-testing-cdns.html) synthetic probes favoured CloudFront, mostly because the probes themselves ran inside AWS; a split test over a million users favoured Fastly in most countries.
- Browsers partition caches by top-level site, so a shared public CDN copy of a library no longer gives cross-site hits.

## Stale serving

`stale-while-revalidate=300`: for 300 s after expiry, serve the old copy and refresh in the background. `stale-if-error=86400`: on a 5xx or no answer, serve a copy up to a day old. Together they hide most origin blips. Note that a low-traffic URL can serve content as old as the full window to its first visitor.

## Reverse proxy configuration

nginx with collapsing, stale serving and background refresh:
```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api:100m max_size=20g inactive=24h use_temp_path=off;

map $http_authorization $skip { default 1; "" 0; }

location /api/public/ {
    proxy_pass http://app;
    proxy_cache api;
    proxy_cache_key "$scheme$host$request_uri";
    proxy_cache_lock on;                 # one request fills, the rest wait
    proxy_cache_lock_timeout 5s;
    proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
    proxy_cache_background_update on;
    proxy_cache_revalidate on;           # conditional requests to the origin
    proxy_cache_bypass $skip;
    proxy_no_cache $skip;
    add_header X-Cache-Status $upstream_cache_status always;
}
```
By nginx documentation 1 MB of `keys_zone` holds about 8,000 keys, so 100 MB covers about 800,000. nginx honours origin `Cache-Control` and does not cache responses with `Set-Cookie`. `inactive` removes unread entries even while they are fresh.

[Varnish](https://www.varnish-cache.org/) adds VCL logic, request coalescing by default, *grace* (serve stale), *bans* (pattern invalidation) and *hit-for-miss* (remember that an object is uncacheable, so requests for it are not queued behind each other). By default it does not cache requests with cookies, which is why an unconfigured install often shows 0% hits.

Two CDN checks worth automating come from [Spotify, 2020](https://labs.spotify.com/2020/02/24/how-spotify-aligned-cdn-services-for-a-lightning-fast-streaming-experience/): after each deploy, fetch a known file over the internet through a path that is *never* cached, so that you test the origin and not yesterday's copy, and roll back automatically if the bytes are wrong; and make sure the CDN's origin credentials cannot write, or a `PUT` through the edge may overwrite your files.

Proxies for routing and overload rather than caching, such as [Dropbox Bandaid](https://dropbox.tech/infrastructure/meet-bandaid-the-dropbox-service-proxy) and [HAProxy at SoundCloud](https://developers.soundcloud.com/blog/how-soundcloud-uses-haproxy-with-kubernetes-for-user-facing-traffic), belong to sd-traffic-management. [AMP at Condé Nast](https://technology.condenast.com/story/the-why-and-how-of-google-amp-at-conde-nast) is a pre-rendered page model cached by a third party (listed, not opened).

## Dynamic and personalised pages

1. Split the page: cached public shell plus small `private` API calls for the cart and user name.
2. Edge Side Includes or edge compute to assemble fragments with different TTLs.
3. Micro-cache anonymous responses for 1-5 s. At 1,000 rps on one URL, a 1 s lifetime removes about 99.9% of origin hits.
4. GraphQL and other POST reads bypass HTTP caches. Use persisted queries over GET.

## Service workers

A script that intercepts fetches and owns a programmable cache. Strategies: cache first (versioned assets), network first with a timeout (HTML), stale while revalidate (avatars, feeds). Danger: a buggy worker can pin users to a broken release. Serve the worker script itself with `no-cache`, version its caches, delete old ones on activate, and keep a tested kill-switch worker that unregisters itself.
**Case: Slack desktop, 2019** ([source](https://slack.engineering/service-workers-at-slack-our-quest-for-faster-boot-times-and-offline-support-3492cf79c88)). All assets sit in the worker's cache and the client state in IndexedDB, so the app starts without the network and also works offline. Boot time fell about 50% against the old client; a warm start was only about 25% faster than a cold one, so much of the gain came from the rewrite. The design rules are the useful part:
- **One cache bucket per deploy**, with the deploy timestamp in every asset name, so HTML can never pair with scripts from another release.
- A build step embeds the hashed asset list in the worker file. The file therefore changes on each deploy, which is what triggers an update.
- **Users run one version behind**, because the new bucket serves the *next* start. People start Slack once a morning and it ships several times a day, so they check for a new worker on a jittered interval, not only at boot. That halved the average age of the assets used.
- **Cache the feature-flag API response in the same bucket.** Otherwise old code meets new flags.
- Delete buckets older than 7 days on `activate`. Your backend must support clients at least that old.

## Security failures

- **Private data in a shared cache.** A page with `Set-Cookie` or user data is stored under a public key and served to others. Default to `private` for any route behind login and opt *in* to shared caching. Test with two accounts through the real CDN.
- **Cache poisoning.** An input that changes the response but is not in the key (`X-Forwarded-Host`, an odd header) lets an attacker store a malicious page. Put it in the key, or do not use it.
- **Cache deception.** `/account/x.css` reaches the account page, and the CDN caches it for its extension. Make the CDN respect origin headers rather than file extensions, and return 404 for unknown sub-paths.
- **Poisoned errors.** An oversized header triggers a 400, which gets cached for everyone. Do not cache 4xx at the edge except short-lived 404 and 410.

## Debugging

```bash
curl -sI https://example.com/p | grep -iE 'cache-control|age|etag|vary|x-cache|cache-status|set-cookie|expires'
curl -s -o /dev/null -w '%{http_code}\n' -H 'If-None-Match: "abc"' https://example.com/p   # expect 304
```
`Age` above 0 means a shared cache served it. `Age` never rising means it is not being stored: look for `Set-Cookie`, `private`, `Vary: *`, or request cookies. A browser reload revalidates and a hard reload bypasses, so neither tests normal navigation.

You cannot purge browsers. After shipping a bad long `max-age`, your options are a new URL, or `Clear-Site-Data: "cache"` on a response that the user does fetch. The latter does not reach proxies and CDNs in between; purge those separately.

## Monitor

Edge hit ratio by requests **and** by bytes, by content type; origin rps and egress; `304` share; revalidation latency; share of responses without explicit `Cache-Control`; stale-served count during incidents.
