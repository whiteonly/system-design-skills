# DNS in depth

Contents: [DNS as a system](#dns-as-a-system) · [How a lookup works](#how-a-lookup-works) · [Record types](#record-types) · [Zones, delegation and subdomains](#zones-delegation-and-subdomains) · [Caching and TTL](#caching-and-ttl) · [Clients and runtimes](#clients-and-runtimes) · [Kubernetes and internal DNS](#kubernetes-and-internal-dns) · [Changing records safely](#changing-records-safely) · [Outages and failure modes](#outages-and-failure-modes) · [Security](#security) · [What to monitor](#what-to-monitor) · [Level 5](#level-5)

Routing policies and failover are in [dns-routing-anycast.md](dns-routing-anycast.md).

## DNS as a system

DNS is a distributed, hierarchical, eventually consistent key-value store: the key is (name, type), the value a set of records with a TTL. It scales through delegation (each owner runs their part) and caching (almost no query reaches the owner). The price is that **you cannot recall an answer once given**.

It is also a dependency of everything, including the tools you use to fix it. Treat it as tier zero.

Costs and trade-offs: a cold lookup adds latency, stale data survives until TTL expiry, and concentrating on one provider makes that provider your availability ceiling. In October 2016 a large DDoS attack on the managed DNS provider Dyn made major sites unreachable although their own servers were healthy ([Dyn's summary](http://dyn.com/blog/dyn-analysis-summary-of-friday-october-21-attack/)).

## How a lookup works

For `www.example.com`, nothing cached:

1. The application calls the OS stub resolver (`getaddrinfo`), which checks its cache and `/etc/hosts`. Browsers have their own cache and may use DNS over HTTPS instead.
2. The stub sends one **recursive** query ("give me the final answer") to its configured resolver: ISP, `1.1.1.1`, `8.8.8.8`, or the VPC resolver.
3. The resolver sends **iterative** queries. A root server answers with a referral to the `.com` servers.
4. A `.com` server refers to the name servers of `example.com`, with their addresses attached ("glue") if they lie inside the zone.
5. An **authoritative** server for `example.com` gives the answer. If it is a CNAME to another zone, resolution starts again for the new name.
6. The resolver caches everything it learned and replies.

In practice steps 3 and 4 are nearly always cached: `.com` delegations carry a two-day TTL. A resolver hit costs one RTT to the resolver (1-20 ms). A miss usually costs one or two trips to authoritative servers, tens to a few hundred ms depending on distance. The often quoted 20-120 ms average is an old rule of thumb; measure your own users.

| Role | Holds | Operated by |
|---|---|---|
| Stub resolver | small cache | OS, browser |
| Recursive resolver | large shared cache | ISP, public service, cloud, you |
| Root (13 names, `a` to `m`) | referrals to TLDs | 12 independent organisations, well over a thousand anycast sites |
| TLD | referrals to domains | registries, such as Verisign for `.com` |
| Authoritative | the records | you or a managed service |

Query types: **recursive** (caller wants the final answer), **iterative** (caller accepts referrals), **non-recursive** (answered at once from cache or authority).

**Source corrections**
- "13 root servers" means 13 names and address pairs. ICANN runs one of them; IANA, an ICANN function, manages the root zone's contents and delegates TLDs to registries rather than running them.
- Introductions still say there are 13 root servers across the world, reached by distance, and that the ISP runs the resolver ([example, 2025](https://newsletter.systemdesign.one/p/what-is-a-dns-server-and-how-does-it-work)). The resolver may be anyone's, and it usually prefers the root address that has answered *fastest*; anycast routing then picks the site.
- A [2025 explainer](https://blog.algomaster.io/p/how-dns-actually-works) says traffic can be spread with multiple CNAMEs. A name holds **one** CNAME and no other data beside it (DNSSEC records aside), so providers with "weighted CNAMEs" return a single one per answer. Several A records are legal, but they spread *clients*, not load, and keep sending people to a dead server until something withdraws its address.
- `.test` is reserved for testing and does not exist in the root.

Transport: UDP 53 first. Classic replies are limited to 512 bytes; EDNS0 advertises more, and 1,232 bytes is the recommended size to avoid fragmentation. A truncated reply sets the TC flag and the client retries over TCP. Firewalls that allow only UDP 53 therefore break large answers (many records, DNSSEC) and nothing else, which makes the fault hard to spot.

## Record types

| Type | Holds | Notes |
|---|---|---|
| A / AAAA | IPv4 / IPv6 address | Several allowed; order is rotated, client chooses |
| CNAME | another name | Alone at its name, so **not at the zone apex**. Chains add lookups |
| ALIAS / ANAME / flattening | provider feature | Provider resolves the target and returns addresses. The apex solution |
| HTTPS / SVCB | ports, ALPN, address hints, ECH | RFC 9460. Lets browsers go straight to HTTP/3; also works as an apex alias |
| NS | authoritative servers of a zone | Exists in parent and child; keep them equal |
| SOA | primary server, serial, timers | Last field sets negative caching |
| MX | mail server and preference | Lowest number first; must not point to a CNAME |
| TXT | text | SPF, DKIM, DMARC, ownership checks. Strings up to 255 bytes, joined |
| SRV | priority, weight, port, target | Service discovery (SIP, LDAP, Kubernetes). Browsers ignore it |
| PTR | name for an address | Reverse DNS, controlled by whoever owns the **address block** |
| CAA | which CAs may issue | Set it; forgetting it when changing CA breaks renewal |
| DS, DNSKEY, RRSIG | DNSSEC chain | DS lives in the parent |
| CERT | certificates | Rarely used in practice |

**Source corrections:** a CNAME cannot send `example.com` itself elsewhere, since the apex already has SOA and NS records. `www.example.com` to another name is fine. A CNAME is also not a redirect: the browser still shows and sends the original hostname.

Reverse DNS uses `in-addr.arpa` with octets reversed: `10.2.0.192.in-addr.arpa` for `192.0.2.10`. Mail receivers check that PTR and forward records match. Set it before sending mail from your own addresses.

```
$ORIGIN example.com.
$TTL 3600
@     IN SOA  ns1.dnshost.net. ops.example.com. (2026122601 7200 900 1209600 300)
@     IN NS   ns1.dnshost.net.
@     IN NS   ns2.otherhost.org.        ; a second provider
@   60 IN A   203.0.113.10
www 60 IN CNAME edge.cdn.example.net.
@     IN MX 10 mail1.example.com.
@     IN TXT  "v=spf1 include:_spf.mailhost.example -all"
@     IN CAA  0 issue "letsencrypt.org"
_sip._tcp IN SRV 10 60 5060 sip1.example.com.
```

A trailing dot marks a complete name. Omitting it gives `ns1.dnshost.net.example.com`, a very common mistake in hand-written zones.

## Zones, delegation and subdomains

A **domain** is a subtree of names. A **zone** is the part of it that one set of servers is responsible for. `blog.example.com` can be a mere record in the parent zone or a zone of its own, delegated with NS records.

Delegate a subdomain (`dev.example.com`) when another team or account should manage it without touching production, or to limit the damage of a mistake. Costs: another referral on a cold lookup, and NS records in the parent that must stay correct.

**Dangling records.** A CNAME that points at a deleted bucket or app lets someone else claim that resource and serve content under your name, with a valid certificate and access to parent-domain cookies. Delete the DNS record **before** the resource, and scan for orphans.

Split-horizon DNS returns private answers internally and public ones outside. Handy, but every debugging session must then start with "asked from where?".

## Caching and TTL

A record can be cached by the browser, OS, local forwarder, and resolver. TTL counts down in the resolver's cache, so clients receive the remaining time. TTL is a permission, not a schedule: nobody refreshes at expiry, they fetch again on the next query.

**TTL trade-off.** Query load on authoritative servers is about `resolvers / TTL` for a popular name. For 50,000 active resolvers, 60 s gives about 833 queries/s and 3,600 s gives 14. The user cost of a short TTL is more cache misses. The gain is faster change. Stale time after a change is up to one TTL, plus badly behaved clients.

**Negative caching.** NXDOMAIN is cached for the smaller of the SOA record's TTL and its last field. Querying a name *before* creating it can therefore hide it for minutes or hours. Keep the value at 300 s or lower. NXDOMAIN (no such name) differs from NODATA (name exists, not this type).

**Serve-stale** (RFC 8767) lets resolvers use expired data when authority is unreachable. Good for outages. Expect old addresses to receive traffic long after a change.

## Clients and runtimes

| Client | Behaviour to know |
|---|---|
| JVM | Caches successes for 30 s by default without a security manager; historically **forever** with one. Set `networkaddress.cache.ttl` |
| glibc | No cache. 5 s timeout, 2 attempts, servers tried in order: a dead first resolver adds 5 s to **every** lookup. Use `options timeout:1 attempts:2 rotate`, or a local caching daemon |
| nginx | Resolves names in `proxy_pass` once at start, unless a `resolver` is set and a variable used, or `resolve` on the upstream server (check version) |
| Connection pools | Never re-resolve while connections live. Set a maximum connection age |
| musl (Alpine) | Queries all servers in parallel; older versions had no TCP fallback |
| Browsers | Cap or floor TTLs around a minute, and try other addresses when one fails |

## Kubernetes and internal DNS

Pods default to `ndots:5`: a name with fewer than five dots is tried with each search suffix first. `api.stripe.com` with three search domains costs 3 failed names plus the real one, for both A and AAAA: **8 queries** instead of 2.

Fixes: write external names with a trailing dot (`api.stripe.com.`), set `ndots: 2` in the pod's `dnsConfig`, and run NodeLocal DNSCache. The last also avoids a conntrack race between parallel A and AAAA packets, which shows up as lookups taking almost exactly 5 s.

Cloud resolvers have rate limits per network interface (AWS documents 1,024 packets per second). A busy CoreDNS pod on one node can hit it. Symptom: SERVFAIL or timeouts under load only. Scale CoreDNS across nodes and cache more.

For service discovery, DNS is simple and universal but slow to reflect change and blind to load. Use it to find a stable virtual address; use a registry or mesh when instances change in seconds (`sd-architecture-microservices`).

## Changing records safely

**Move a service to a new address**
1. Lower the TTL to 60 s, then wait one *old* TTL.
2. Run old and new together. Change the record.
3. Watch traffic on the old one fall. Expect a tail of hours to days from pinned clients.
4. Make the old side proxy or redirect, then retire it. Raise the TTL.

**Move name servers to a new provider**
1. Copy the zone. Compare every record by querying both providers directly.
2. If DNSSEC is on, either remove the DS record and wait for its TTL (a day is common), or do a multi-signer rollover. Skipping this makes the domain fail on all validating resolvers.
3. Change NS at the registrar. The parent's TTL (two days for `.com`) governs the switch.
4. Keep the old provider serving **identical** data for at least that time. Freeze edits meanwhile.

Automate changes through code review and OctoDNS, DNSControl or Terraform, with a guard that refuses mass deletion or an empty record set.

## Outages and failure modes

| Symptom | Cause | Response |
|---|---|---|
| Works for some, not others | Caches at different ages; split horizon; one name server out of date | Query each authoritative server directly |
| SERVFAIL on `8.8.8.8`, fine with `dig +cd` | DNSSEC validation failure | Fix the DS and keys; ask public resolvers to flush |
| New name says NXDOMAIN | Negative cache | Wait out the SOA minimum |
| Lookups take 5 s sometimes | Dropped UDP, dead first resolver, conntrack race | Timeouts, local cache |
| Whole domain gone | Expired registration, registrar lock or hold, all name servers unreachable | Registrar support; auto-renew and lock beforehand |
| Only big answers fail | TCP 53 blocked | Open it |

Public incidents worth knowing (recalled; confirm in each company's postmortem):

- **Facebook, October 2021.** A backbone fault led its DNS sites to withdraw their BGP routes. Names disappeared, and internal tools depended on the same DNS. Lesson: keep recovery access independent of what it repairs.
- **AWS us-east-1, October 2025.** A race in the automation that manages DynamoDB's DNS left the regional endpoint with an empty record. Lesson: automation needs an invariant such as "never publish zero addresses".

Resilience ladder: a provider with anycast and several name server names in different TLDs; then two providers fed from one source of truth; plus long TTLs on NS and stable records. Proprietary features (alias records, latency routing) do not copy across providers, so decide early whether you need two.

## Security

- **Cache poisoning:** off-path forgery is hindered by random source ports and query ids. DNSSEC signs the data and proves it. It does not encrypt, and operating it badly causes outages.
- **DNS over TLS and HTTPS** encrypt the client-to-resolver leg only.
- **Registrar account** is the real crown jewel: hardware-key MFA, registry lock.
- **DDoS:** random-subdomain floods bypass caches and reach authority. Use providers with capacity and response rate limiting. Never run an open resolver.
- **Rebinding and exfiltration:** validate resolved addresses in URL fetchers, and log outbound DNS.

## What to monitor

Resolution success and latency from several networks and resolvers; each authoritative server's SOA serial (equal everywhere); record values against the source of truth; NXDOMAIN and SERVFAIL rate; days to domain, DNSSEC signature and certificate expiry; CoreDNS cache hit ratio and upstream latency.

## Level 5

- RFC 1034 and 1035, 2308 (negative caching), 6891 (EDNS), 8767 (serve stale), 9460 (SVCB and HTTPS), 9520 (caching of resolution failures).
- "Development of the Domain Name System" by Mockapetris and Dunlap: a short, candid design retrospective.
- Source: Unbound and Knot Resolver for recursion, CoreDNS plugins for a readable server.
- Open problems: post-quantum DNSSEC signature sizes, concentration of public resolvers, and multi-provider DNS with signed zones.
