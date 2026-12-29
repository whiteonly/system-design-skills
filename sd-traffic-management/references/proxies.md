# Forward and reverse proxies

## Which side does it represent?

| | Forward proxy | Reverse proxy |
|---|---|---|
| Acts for | clients | servers |
| Configured by | client or its network | service owner |
| Hides | client address from sites | servers from clients |
| Client knows? | usually (or it is intercepted) | no, it looks like the origin |
| Uses | egress policy, filtering, audit, caching, anonymity, geo access | TLS, routing, balancing, caching, WAF, buffering |
| Products | Squid, Envoy, cloud secure web gateways | Nginx, HAProxy, Envoy, Traefik, Caddy |

A mesh sidecar is both: reverse for inbound traffic, forward for outbound.

## Forward proxy

**Mechanics.** For plain HTTP the client sends an absolute URI (`GET http://example.com/ HTTP/1.1`) to the proxy. For HTTPS it sends `CONNECT example.com:443`, and the proxy opens a TCP tunnel and relays bytes. It sees the hostname, sizes and timing, not the content. To inspect content it must intercept TLS with a private CA that clients trust, which breaks certificate pinning and makes the proxy a very sensitive asset.

- **Explicit**: `HTTPS_PROXY`, PAC file. **Transparent**: network redirection (TPROXY, policy routing); the app is unaware and fails in confusing ways.
- **NAT gateway vs egress proxy**: NAT gives address sharing, no names. A proxy gives allow-listing by domain, logs and identity. For data-exfiltration control you want default-deny egress plus a proxy allow list.
- **Anonymity is relative**: sites do not see the client, but the operator sees everything. Many proxies also add `X-Forwarded-For` or `Via`, which give the client away.
- **Proxy or VPN?** A proxy serves the applications that are set to use it. A VPN moves the whole network layer, so all traffic goes through unless split tunnelling is on. A VPN encrypts only as far as the VPN server, not to the site. A proxy adds no encryption of its own, but HTTPS through `CONNECT` stays encrypted end to end ([introduction, 2024](https://blog.algomaster.io/p/proxy-vs-reverse-proxy-explained), which puts it as "VPN encrypts, proxy does not").
- **Caching no longer sells a forward proxy.** Introductions still list it first ([example](https://newsletter.systemdesign.one/p/forward-proxy-vs-reverse-proxy)). *Source correction:* inside a `CONNECT` tunnel the proxy sees only encrypted bytes, so without TLS interception it can cache almost nothing on today's web. It pays off where you control the client: a mirror for packages or container images. Policy and audit are the reasons to run one now.

```
# squid.conf: allow only named hosts over 443
acl CONNECT method CONNECT
acl tls port 443
acl partners dstdomain .stripe.com .amazonaws.com
http_access deny CONNECT !tls
http_access allow partners
http_access deny all
```

Broad suffixes such as `.amazonaws.com` allow anyone's bucket, so narrow them. Any server feature that fetches user-supplied URLs should go through an egress proxy that refuses private and link-local ranges after DNS resolution (SSRF; see `sd-security-identity`).

**Egress failure modes**: source port exhaustion to one busy destination (a NAT IP has about 64k ports per destination tuple: add IPs, reuse connections); shared egress IP blocked by a partner; the proxy as a hidden single point of failure for all outbound calls; `NO_PROXY` missing internal ranges, so internal calls loop through it.

## Reverse proxy

Useful with even one server, because it:

- terminates TLS and speaks HTTP/2 and HTTP/3 outward, plain HTTP/1.1 or HTTP/2 inward;
- absorbs slow clients by buffering;
- compresses, caches, serves static files;
- gives one place for request IDs, access logs, limits and headers;
- lets you change, move and split backends behind a stable name;
- sends a share of users to a new version for canaries and A/B tests. Hash a user ID or set a cookie, or one person flips between versions;
- keeps backends off the public network. This is worth something only if they *refuse* direct traffic (security groups, mTLS). Hiding an address is not a control.

Costs: a hop (typically well under 1 ms in the same zone), another config to break, a shared failure point that needs redundancy, and a layer that hides the real client and the real error.

## TLS: where to end it

| Mode | Proxy sees | Use |
|---|---|---|
| Terminate, plaintext inside | everything | trusted private network, lowest effort |
| Terminate and re-encrypt | everything | default for zero trust or compliance; verify the backend's certificate, which many proxies skip by default |
| Passthrough (SNI) | hostname only | end-to-end requirement; no L7 features |

Automate certificates and alert on days left. Share session ticket keys across proxy nodes and rotate them, or resumption fails whenever a client lands elsewhere. TLS 1.3 early data can be replayed: allow it only for safe methods, forward `Early-Data: 1`, and let apps answer `425 Too Early`.

## Client identity: X-Forwarded-For

Each proxy appends the address it saw. `X-Forwarded-For: a, b, c` means c spoke to the last proxy; anything left of your own hops is text the client may have invented.

**Rule: count from the right.** With exactly two trusted hops, take the second entry from the right, or strip trusted CIDRs from the right and use the first untrusted address. At your outermost edge, overwrite the header instead of appending, unless a CDN is in front.

```nginx
set_real_ip_from 10.0.0.0/8;          # only our own proxies
real_ip_header X-Forwarded-For;
real_ip_recursive on;                 # walk right to left past trusted hops
```

Taking the leftmost value lets anyone bypass IP limits and allow lists. The same goes for `X-Forwarded-Proto`, `X-Forwarded-Host` and any internal identity header: delete them on entry. `Forwarded` (RFC 7239) is the standard form with less support.

For TCP, use **PROXY protocol** (v1 text, v2 binary), a header sent before the payload. Both ends must agree: a sender without a receiver gives garbage requests; a receiver open to the public lets clients forge addresses.

## Request smuggling

If the proxy and the backend disagree on where a request ends, leftover bytes become the start of the next user's request on a shared connection. Classic causes are conflicting `Content-Length` and `Transfer-Encoding`, and HTTP/2 to HTTP/1.1 downgrade with unvalidated lengths or header values.

Defences: patched proxies; reject ambiguous requests instead of repairing them; HTTP/2 end to end; do not mix parsers needlessly; ALB `desync_mitigation_mode` is `defensive` by default, `strictest` is available. Related: path confusion, where the proxy matches `/admin` but the backend decodes `/%61dmin` or `/x/..;/admin`. Normalise once at the edge, and enforce authorisation in the service too.

## Hop-by-hop and streaming details

- `Connection`, `Keep-Alive`, `TE`, `Transfer-Encoding`, `Upgrade` apply to one hop. WebSocket upgrades must be re-created by the proxy explicitly.
- Streaming (SSE, gRPC, token streams): disable response buffering, raise read timeouts above the heartbeat interval, send heartbeats every 15-30 s.
- `Expect: 100-continue`, large uploads: buffering at the proxy protects the app but doubles latency and uses disk; streaming passes slow clients through.

## Timeouts and retries

Deadlines should shrink inward: client > edge > proxy > service > database. If the client gives up at 10 s, a proxy timeout of 60 s means the backend spends 50 s on abandoned work.

Retry only when (a) the request surely did not run (connect failure, refused stream, reset on a reused idle connection), or (b) it is idempotent. Retry at **one layer**: three layers with 3 attempts each make 27 calls for one request. Cap with a budget, about 10-20% of live requests. See `sd-reliability`.

## Which component returned the error?

| Code from proxy | Meaning | First look |
|---|---|---|
| 502 | backend refused, reset or sent invalid HTTP | process crash, idle timeout order, header size |
| 503 | no healthy backend, or a local limit hit | health checks, circuit breaker |
| 504 | backend accepted but did not answer in time | slow dependency, pool exhaustion |
| 499 (Nginx) | client left first | latency, client timeout |
| 460 (ALB) | client closed before the target answered | same |

Always log who produced the status: Nginx `$upstream_status` against `$status`; HAProxy termination state (`sH--`, `cD--`); Envoy `%RESPONSE_FLAGS%` (`UH` no healthy upstream, `UF` connect failure, `UO` overflow, `UT` timeout, `NR` no route, `URX` retry limit).

## Monitoring

Requests, errors by origin (proxy or upstream), proxy-added latency (`request_time - upstream_response_time`; large values mean slow clients), active connections, buffer spills to disk, retries as a share of requests, certificate days left, config reload result.
