# CDN caching rules and invalidation

Semantics follow RFC 9111 (HTTP caching), RFC 5861 (stale extensions) and RFC 9213 (targeted cache control). Application caches such as Redis are in `sd-caching`.

## Start with a policy per content class

| Class | Response headers | Purge method |
|---|---|---|
| Hashed assets (`app.3f9c1.js`) | `Cache-Control: public, max-age=31536000, immutable` | never; new name |
| HTML shell | `Cache-Control: no-cache` + `CDN-Cache-Control: max-age=60, stale-while-revalidate=600` | purge by tag on publish |
| Public API, tolerates 5 s | `Cache-Control: public, max-age=0, s-maxage=5, stale-while-revalidate=30, stale-if-error=600` | expiry |
| User uploads | long TTL, ID in the URL | purge on delete, plus signed URLs |
| Personal or authenticated | `Cache-Control: private, no-store` | none |
| Errors | 404: 10-60 s; 5xx: 0-5 s | expiry |

## Directives people confuse

- `no-cache`: may store, must revalidate before each use. `no-store`: must not store.
- `max-age` applies to all caches; `s-maxage` to shared caches only and overrides `max-age` there. `CDN-Cache-Control` reaches only CDNs and beats both where supported.
- `private`: only the browser may store it. `must-revalidate`: no stale serving after expiry.
- `stale-while-revalidate=N`: for N s after expiry, answer with the stale copy and refresh in the background. Users stop waiting on refreshes.
- `stale-if-error=N`: serve stale when the origin fails. Cheapest availability feature you can buy. Support differs per vendor.
- `Age` shows how long the object has been in shared caches. Browser freshness left = `max-age - Age`: a tier that holds an object for 50 s of a 60 s `max-age` leaves the browser 10 s.
- `s-maxage` alone says nothing to browsers. Published examples such as `public, s-maxage=86400` leave them free to guess a lifetime, and no purge reaches a browser. Add `max-age=0`, or the browser lifetime you want.
- **No header at all is not "do not cache"**: caches may use a heuristic, often 10% of the time since `Last-Modified`, and CDNs apply defaults of their own. Always be explicit.

> Source correction: the sources describe TTL as the thing that makes stale content expire. After expiry, an object is revalidated, and with an `ETag` or `Last-Modified` an unchanged one costs a 304 with no body, not a new transfer. Also, a CDN on your own hostname needs no URL rewriting.

## Cache key design

Default key: scheme, host, path, query. Anything in the key that does not change the response splits the cache; anything that changes the response but is missing from the key serves wrong content.

- Drop tracking parameters (`utm_*`, `gclid`); allow-list the ones that matter and sort them. Ten irrelevant values cut an object's request rate per key by ten.
- Do not put whole cookies or `User-Agent` in the key. Normalise first: device class (3 values), language (supported list), currency.
- `Vary: Accept-Encoding` is fine. `Vary: User-Agent` or `Vary: Cookie` makes caching useless.
- `Origin` matters for CORS: either answer `*`, or key on it. Otherwise one site's CORS header is served to another.
- Responses with `Set-Cookie`: strip the cookie or do not cache, or one user's session goes to everyone.

Combinations multiply: 3 devices x 20 languages x 4 experiments = 240 copies per URL.

## Security of cached content

- **Cache poisoning**: an input that is not in the key (such as `X-Forwarded-Host`) changes the response, and the attacker's version is stored. Fix: drop unknown headers at the edge or include them in the key.
- **Cache deception**: `/account/x.css` returns the account page, and the CDN caches it by extension. Fix: cache by origin headers, not by extension; answer 404 for unknown suffix paths; check that content type matches.
- **Authenticated content**: signed URLs or cookies, checked at the edge, with the object cached once under a key without the signature. Short expiry limits sharing.

## Invalidation strategies

| Method | How | Speed | Good for | Problem |
|---|---|---|---|---|
| Versioned URL | content hash in the name | instant, atomic | assets | needs a reference that itself updates |
| TTL expiry | wait | up to TTL | tolerant data | staleness window |
| Purge by URL | API | seconds, vendor-dependent | single objects | must know every variant |
| Purge by tag (surrogate key) | tag responses, purge the tag | same | an entity on many pages | tag discipline and limits |
| Wildcard or full purge | prefix or all | same | emergencies | miss storm |
| Soft purge | mark stale, keep the copy | same | almost always better | needs stale support |

**Versioning first.** It also fixes browsers, which no purge can reach: a file sent with `max-age=1 year` stays in that browser. Deploy order: upload new assets, then publish HTML that refers to them, keep old assets for at least the HTML TTL plus the longest open tab you support. Otherwise users with old HTML ask for deleted chunks.

**Purge by tag** example:

```
Surrogate-Key: product-123 category-9 template-pdp        # Fastly; Cloudflare: Cache-Tag
```

Changing product 123 purges `product-123` on the detail, listing and search pages alike. CloudFront supports tags now too, according to its docs (December 2026): opt in with `CacheTagConfig` and a header name, up to 50 tags and 8,192 header bytes per object, then:

```
aws cloudfront create-invalidation --distribution-id "$DIST" --paths "#product:123" "/index.html"
```

The first 1,000 paths a month per account are free; a wildcard or a tag counts as one path. AWS still recommends versioned names for frequent updates.

## The purge race

1. Writer updates the database.
2. Purge is sent.
3. An edge misses and reads from a **lagging replica or inner cache**: the old value.
4. The edge stores the old value for the whole TTL.

Fixes: purge inner layers before outer ones (app cache, then shield, then edge, then browser by design); delay or repeat the purge after the replica lag bound (for example now and again at 5 s); send a version with the event, and do not store older versions; always have a TTL as a backstop, so that a lost purge costs minutes and not months. Drive purges from committed changes (outbox or CDC), not from best-effort code in the request handler.

Tiers add the same race: if the edge is purged before the shield, it refills from the stale shield. Vendors usually order this inside one product; your own layers are your job.

## Avoiding miss storms

A full purge at 100,000 req/s with a 99% hit ratio turns 1,000 origin req/s into tens of thousands until hot objects return.

- Soft purge with `stale-while-revalidate`.
- Collapsing plus a shield.
- Jitter TTLs by ±10-20% so that objects cached together do not expire together.
- Refresh hot keys early in the background.
- Purge in batches by tag, with a rate limit and a guard on "purge all".

## Self-hosted edge cache in Nginx

```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=edge:100m
                 max_size=50g inactive=24h use_temp_path=off;

location /catalog/ {
  proxy_pass http://app;
  proxy_cache edge;
  proxy_cache_key $scheme$host$uri$is_args$args;
  proxy_cache_valid 200 60s;              # used only when the origin sends no headers
  proxy_cache_valid 404 10s;
  proxy_cache_lock on;                    # collapse misses; default off
  proxy_cache_lock_timeout 5s;            # then go to origin, uncached
  proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
  proxy_cache_background_update on;       # with "updating": serve stale while refreshing
  proxy_cache_revalidate on;              # conditional requests
  proxy_cache_bypass $http_authorization;
  proxy_no_cache $http_authorization;
  add_header X-Cache $upstream_cache_status always;
}
```

`keys_zone` holds about 8,000 keys per MB, so 100 MB is roughly 800,000 objects. `inactive` removes unread objects even when still fresh.

## Debugging a cache problem

```
curl -sD - -o /dev/null https://www.example.com/p/123 | grep -iE 'cache|age|etag|vary|set-cookie'
```

1. Is there a hit marker, and does `Age` grow between requests? `Age: 0` each time means it is not cached, or you alternate between servers.
2. Compare with the origin directly. Are the headers what you think?
3. Look for `Set-Cookie`, `private`, `Vary`, `Authorization`, and a rule in the CDN console that overrides headers.
4. Vary one input at a time (query, cookie, language) to find the key.
5. Stale content: which layer? Browser (try curl), edge (`Age`), shield, app cache, replica.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| User sees another user's data | personal response cached | `private, no-store` by default on authenticated routes; purge now, treat as a security incident |
| Old content after purge | race with replica, browser copy, other variant | second purge, versioned URL, tag |
| Outage page stays after recovery | 5xx or an error with status 200 cached | short error TTL, correct status codes |
| White page after deploy | old HTML with deleted assets | keep old assets |
| Hit ratio falls slowly | new marketing parameters | allow-list parameters |

## Monitoring

Miss rate by route and by cache status (HIT, MISS, EXPIRED, STALE, BYPASS), distinct keys per URL, share of responses served stale, purges per hour and time until effective (write a marker, purge, poll from several regions), cached responses that contain `Set-Cookie` (should be zero).
