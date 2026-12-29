# HTTP: semantics, versions, headers, URLs

HTTP semantics (methods, status codes, headers: RFC 9110) are the same in every version. HTTP/1.1, 2 and 3 differ in how messages travel. Proxies can therefore speak one version on each side, and most do.

## Methods and their guarantees

| Method | Safe | Idempotent | Cacheable | Meaning |
|---|---|---|---|---|
| GET, HEAD | yes | yes | yes | read |
| POST | no | no | only with explicit freshness and `Content-Location`; rarely used | process this |
| PUT | no | yes | no | replace the state at this URL |
| PATCH | no | not by definition | rarely | apply this change |
| DELETE | no | yes | no | remove |
| OPTIONS | yes | yes | no | capabilities, CORS preflight |

**Idempotent is about the effect on the server, not the response.** A second DELETE may return 404 and is still idempotent. This is what makes automatic retry legitimate: proxies and browsers may resend idempotent requests when a reused connection dies. Every GET with side effects will eventually run twice. PATCH can be made safe to retry with `If-Match`, and POST with an idempotency key (`sd-api-design`).

**What the status code tells a retrying client.** The usual rule is "4xx: fix the request, 5xx: try again later" ([HTTP lesson, 2026](https://algomaster.io/learn/system-design/http-https), which names 429 as the exception). There are more (recalled from RFC 9110 and its extensions):

| Code | Treat as |
|---|---|
| 408, 425, 429 | retry: 408 on a new connection, 425 without early data, 429 after `Retry-After` |
| 421 | retry once on a separate connection |
| 501, 505 | permanent, although 5xx |
| 502, 504, or a client timeout | outcome **unknown**: the server may have done the work, so retry only what is idempotent |
| 500 | same doubt, and often a bug that will repeat; cap attempts |

**PUT or PATCH.** PUT carries the whole new state: a field left out is a field removed, and the client may create a resource at a URL it chose. PATCH carries changes, and the server must apply all of them or none. Choose by what the body *means*, not by which fields the user may edit. Practical notes from a [developer thread](https://laracasts.com/discuss/channels/general-discussion/whats-the-differences-between-put-and-patch?page=1):

- Frameworks such as Laravel route both to one handler, which often updates only the fields present. That is PATCH behaviour under a PUT label, and a client that relies on full replacement will leave stale fields behind.
- One poster's customer had a middlebox that turned PATCH into an unknown method. If only some networks fail, look at the method the server received.
- **Source correction:** posters call PATCH non-standard and say that server-set timestamps rule out PUT. PATCH is RFC 5789, and a server may maintain its own fields on a PUT (recalled from RFC 9110).

## HTTP/1.1, HTTP/2 and HTTP/3
| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Standard | 1997, now RFC 9112 | 2015, now RFC 9113 | 2022, RFC 9114 |
| Transport | TCP | TCP | QUIC over UDP |
| Framing | text | binary | binary |
| Concurrency | one request at a time per connection | many streams on one connection | many independent streams |
| Header compression | none | HPACK | QPACK |
| Blocked by one lost packet | that connection | **all** streams | streams with data in that packet |
| Encryption | optional | in practice always for browsers | always |

**Source corrections:** persistent connections by default and pipelining arrived with HTTP/1.1, not 1.0. Before both came HTTP/0.9 (1991).

### HTTP/1.1

Each connection handles one exchange at a time, so browsers open about six per host. Pipelining was meant to help but responses must return in order and many proxies broke, so it is off everywhere. Old workarounds (domain sharding, sprites, giant bundles) hurt under HTTP/2, since they defeat a single prioritised connection.

**Streaming with chunks.** `Transfer-Encoding: chunked` sends each piece with its size in hexadecimal and ends with a zero-length chunk, so a server can start before it knows the total. Over HTTP/1.1, server-sent events and token-by-token model output usually rely on it; HTTP/2 and 3 use DATA frames instead ([concept list, 2026](https://newsletter.systemdesign.one/p/http-concepts-explained)). If a stream arrives in one lump, look for a buffer before blaming the code: nginx `proxy_buffering` (switch it off for that location, or send `X-Accel-Buffering: no`), compression that waits for a full block, a CDN, or a framework that never flushes. Once the 200 has gone out you cannot change it, so report a late error inside the stream.

Body length comes from `Content-Length` or `Transfer-Encoding: chunked`. When two servers in a chain disagree about which applies, an attacker can hide a second request inside a body: **request smuggling**. Defences: reject messages with both, normalise at the edge, use HTTP/2 to the origin, keep proxies patched.

### Why HTTP/2 is faster

1. **Binary frames** tagged with a stream id let requests and responses interleave.
2. **Multiplexing** replaces six connections with one: one handshake, one warm congestion window, no request queue.
3. **HPACK** indexes repeated headers. Cookies and user agents of 1-2 KB shrink to a few bytes on later requests, which matters on slow uplinks.
4. **Prioritisation.** The original dependency tree was poorly implemented and is deprecated in RFC 9113. The replacement is the `Priority` header (RFC 9218): `Priority: u=1, i`. Urgency runs from 0 (first) to 7, default 3, and `i` marks a response that is useful in parts, such as a progressive image. In pages, set `fetchpriority` and let the browser translate. Server support varies, so test it.
5. **Server push** is dead: Chrome removed support in version 106 (2022) and other browsers followed. Use `103 Early Hints` with `Link: rel=preload`. It pays only when the server needs noticeable time to build the page. Use is still narrow: about 2.9% of desktop pages, some 90% of them on Shopify ([2026 article](https://newsletter.systemdesign.one/p/http2-vs-http3-explained)).

**Bundling after multiplexing.** The same article says many tiny files now beat one large one. **Source correction:** that holds for cache reuse, since one edit invalidates one file. Tiny files compress worse, each has a cost in browser and server, and imports discovered one after another cost a round trip each. Ship a moderate number of bundles split by how often they change, preload the first ones, and measure.

### Where HTTP/2 is slower

**Head-of-line blocking moved, it did not vanish.** HTTP/1.1 blocks at the request level. HTTP/2 blocks in TCP: one lost segment stalls every stream on the connection. With six HTTP/1.1 connections the same loss stalls one in six and only one congestion window shrinks. Above roughly 1-2% loss, HTTP/2 can lose to HTTP/1.1. HTTP/3 fixes this. A discussion with diagrams: [CRED engineering on HOL blocking](https://engineering.cred.club/head-of-line-hol-blocking-in-http-1-and-http-2-50b24e9e3372).

**Flow control defaults.** Each stream and the connection begin with a window of 65,535 bytes. At 80 ms RTT that caps an upload at 819 KB/s (6.6 Mbit/s) unless the server enlarges it. If uploads or gRPC streams are slow across regions, raise the initial window towards the BDP; many libraries offer automatic tuning.

**Balancing.** One long connection through a layer 4 balancer pins all requests to one server. Balance per request at layer 7, or do it in the client, or recycle connections with `GOAWAY` (gRPC `MAX_CONNECTION_AGE`).

**Concurrency caps.** Servers advertise `SETTINGS_MAX_CONCURRENT_STREAMS`, often 100-250. Past that clients queue silently, which looks like server latency but is absent from server metrics. High-rate gRPC clients need several connections.

**Stream numbers run out.** Client streams take odd identifiers that only increase, in 31 bits: about 1.07 billion requests per connection. At 5,000 requests/s that is 2.5 days, after which the client must open a new connection. Mature libraries handle it; check anything hand-written.

### Choosing and negotiating

Over TLS, ALPN selects `h2` or `http/1.1` during the handshake with no extra trip. HTTP/3 needs discovery through `Alt-Svc` or an HTTPS DNS record ([udp-quic.md](udp-quic.md)). Connection coalescing lets a browser reuse one HTTP/2 connection for several hostnames when the certificate covers them and the address matches. If those hosts live on different backends, return `421 Misdirected Request`.

## WebSocket: from HTTP to frames

Whether to use it at all belongs to `sd-api-design`. This is what the network sees, from [RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455) (2011).

1. The client sends an HTTP/1.1 `GET` with `Upgrade: websocket`, `Connection: Upgrade`, version 13 and a random `Sec-WebSocket-Key`.
2. The server answers `101` with `Sec-WebSocket-Accept`, a hash of that key and a fixed string. This proves that it understood the request. It is **not** authentication.
3. From then on the TCP connection carries frames. Anything but 101 is still ordinary HTTP, so 401 and 403 work before the upgrade.

| Payload | Header bytes, server to client | Header bytes, client to server |
|---|---|---|
| up to 125 bytes | 2 | 6 |
| up to 65,535 bytes | 4 | 8 |
| larger | 10 | 14 |

- **Check `Origin` during the handshake.** Browsers attach cookies to cross-site WebSocket requests (recalled; `SameSite` limits it), so a server that skips the check may accept another site's page acting as the logged-in user. Other clients can forge `Origin`, so it does not replace authentication.
- **Clients mask every frame with a fresh random 4-byte key,** also over TLS. Researchers had poisoned real caching proxies by sending bytes that looked like a GET after an upgrade. Masking stops a script from choosing the bytes on the wire. It is not encryption.
- **Set limits on frame size and on the reassembled message.** The length field allows almost 2^63 bytes, and an endless run of small fragments fills memory just as well.
- **Do not attach meaning to frame boundaries.** Intermediaries may split or merge frames; only messages are preserved.
- **Prefer `wss`.** The RFC already noted far better connection success on port 443 than on 80.
- **One connection is one ordered TCP stream.** A large message blocks smaller ones behind it. Control frames (at most 125 bytes) may go between fragments, so fragment big messages if pings must stay timely.

Closing, codes and reconnecting are in [connection-management.md](connection-management.md). Extensions (`permessage-deflate`, RFC 7692) and WebSocket over HTTP/2 (RFC 8441) came later (recalled).

## HTTP headers
Case-insensitive name and value pairs. HTTP/2 and 3 require lowercase on the wire, and move the request line into pseudo-headers (`:method`, `:path`, `:authority`, `:scheme`, `:status`).

| Purpose | Headers | Design points |
|---|---|---|
| Routing | `Host` / `:authority` | Many sites per address. Validate it, since it feeds link building and cache keys |
| Body | `Content-Type`, `Content-Length`, `Content-Encoding` | `Content-Encoding` changes the ETag's meaning; compress text, not images |
| Negotiation | `Accept`, `Accept-Encoding`, `Accept-Language` with `Vary` | Every `Vary` dimension multiplies cache entries |
| Caching, conditions | `Cache-Control`, `ETag`, `If-None-Match`, `If-Match` | `If-Match` gives optimistic concurrency. Rest in `sd-caching` |
| Identity | `Authorization`, `Cookie`, `Set-Cookie` | Cookies go with every request to the domain: 2 KB × 100 requests = 200 KB of upload |
| Proxy chain | `Forwarded`, `X-Forwarded-For`, `X-Forwarded-Proto`, `Via` | Client-supplied entries are forgeable. Count from the right past your trusted proxies |
| Tracing | `traceparent`, `X-Request-ID` | Create at the edge, pass everywhere |
| Load | `Retry-After`, `RateLimit-*` | Clients must honour with jitter |
| Redirect | `Location` with 301, 302, 303, 307, 308 | 307 and 308 keep the method. 301 and 308 are cached by default, so a wrong one is hard to recall. Build it from the forwarded scheme and host, or users land on `http` |
| Download | `Content-Disposition` | `attachment` stops user uploads from rendering as pages on your domain |
| Freshness | `Date`, `Age` | `Age` counts time already spent in shared caches. Remaining life = `max-age` - `Age`; a high `Age` explains "stale" reports |
| Browser security | `Strict-Transport-Security`, `Content-Security-Policy`, CORS set | See `sd-security-identity` |
| Range | `Range`, `Accept-Ranges`, `Content-Range` | Resumable and parallel downloads |

**Source corrections** to a [header guide (2025)](https://newsletter.systemdesign.one/p/http-headers), all of them common bugs:

- `Access-Control-Allow-Origin` takes one full origin such as `https://shop.example`, or `*`. A bare hostname never matches. To allow several, compare with a list, echo the match and add `Vary: Origin`.
- CORS controls which page may *read* the response. A simple request still reaches the server and takes effect, so CORS is no defence against forged writes.
- HSTS cannot protect the very first visit, since the browser has not yet seen the header. That needs the preload list. Begin with a short `max-age`: `includeSubDomains` for a year locks users out of any subdomain without HTTPS, and is slow to undo.
- `Vary: User-Agent` splits the cache into thousands of copies. Vary on a small normalised value, or serve one responsive page.
- An HTTP/1.1 request without `Host` must get 400; serving a default site breaks the standard.
- 401 means "not authenticated" and must carry `WWW-Authenticate`; 403 means "understood, but not allowed", so logging in again as the same user does not help.
- A missing `Content-Length` is normal for streamed bodies. It is an error only when nothing else marks the end.

**Hop-by-hop headers** (`Connection`, `Keep-Alive`, `Transfer-Encoding`, `Upgrade`, `TE`, `Proxy-*`) apply to one connection only. Proxies must strip them, and HTTP/2 forbids connection-specific ones. Forgetting to forward `Upgrade` explicitly is the classic reason WebSockets fail behind nginx.

**Size limits.** nginx rejects request lines or headers beyond `large_client_header_buffers` (4 × 8 KB by default); other servers and balancers have their own caps of 8-64 KB. Growing cookies or JWTs cause `400`, `414` or `431` for a few heavy users only. Alert on header size before you reach the cap.

**Expect: 100-continue** lets a client ask before sending a big body. If the server ignores it, clients such as curl pause about 1 s.

## URL, URI and URN

```
https://api.example.com:8443/v1/orders/42?expand=items&lang=en#total
\___/   \_____________/ \__/\___________/ \__________________/ \___/
scheme       host       port    path             query         fragment
        \__________________/
             authority  (may also hold user:pass@ — never use it)
```

| Term | Role | Example |
|---|---|---|
| URI | any identifier in the generic syntax | all below |
| URL | a URI that says how to reach the thing | `https://example.com/a` |
| URN | a URI in the `urn:` scheme, a lasting name with no location | `urn:isbn:9780134685991` |

**Source correction:** the port follows the host after a **colon**; dots separate labels inside the domain name. Strictly, `jdbc:postgresql://...` is a nested form that generic URL parsers read only in part.

Facts that cause real bugs:

- The **fragment never reaches the server**, so it is absent from logs, and single-page apps can keep state there.
- **Query strings leak** into logs, history and `Referer`. No tokens or personal data.
- **Encoding is per component.** `/` inside a path value must be `%2F`, and some proxies decode it before routing. In form encoding `+` means space; in a path it is a plus.
- Scheme and host are case-insensitive, the path is not. Normalise for cache keys: sort or allowlist query parameters.
- **Parser disagreement is a security hole.** If the validator and the fetcher read `http://good.com\@evil.com` differently, the allowlist is bypassed. Parse once, use the same parsed object, and check the resolved IP address at connect time.
- About 2,000 characters is a safe practical limit; move larger queries into a POST body.

## Proxy configuration that gets versions and reuse right

```nginx
upstream app {
    server 10.0.1.10:8080;
    server 10.0.1.11:8080;
    keepalive 64;              # idle connections kept per worker
    keepalive_timeout 50s;     # below the app's own idle timeout
}
server {
    listen 443 ssl;
    http2 on;
    http2_max_concurrent_streams 128;
    location / {
        proxy_pass http://app;
        proxy_http_version 1.1;           # needed before nginx 1.29.7, default since
        proxy_set_header Connection "";   # needed before nginx 1.29.7
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_connect_timeout 2s;
        proxy_read_timeout 15s;
        proxy_next_upstream error timeout;   # non-idempotent methods are not retried by default
    }
}
```

Before 1.29.7 nginx used HTTP/1.0 with a new upstream connection for each request unless configured, so check older deployments for this.

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Occasional 502 on a quiet service | Idle-close race | [connection-management.md](connection-management.md) |
| 431 or 400 for a few users | Cookie growth | Trim cookies, raise limits consistently across hops |
| One backend hot, new ones idle | HTTP/2 pinned by an L4 balancer | L7 balancing, connection age limit |
| CPU spike with few completed requests | HTTP/2 Rapid Reset (CVE-2023-44487) or a similar stream-reset attack | Patch, cap resets per connection, limit streams |
| Client latency high, server latency fine | Stream limit queueing | More connections, watch active streams |
| Slow uploads over distance | Flow-control window | Raise window |
| Responses mixed between users | Request smuggling, or a cache key missing `Vary` | Normalise at edge, fix key |

## What to monitor

Requests per connection (near 1 means no reuse), protocol share, active streams against the limit, time to first byte, 4xx split by 400, 408, 431 and 499, 5xx split by who generated it, header size p99, reset frames.

## Level 5

- RFC 9110 to 9114 and 9218. RFC 9110 rewards reading in full.
- "HTTP Desync Attacks" (PortSwigger) for smuggling, and the disclosure posts on Rapid Reset.
- Source: nghttp2 for HPACK and flow control, Envoy's codec layer.
- Open problems: priorities that work through CDN hops, and safe intermediaries for resumable uploads and WebTransport.
