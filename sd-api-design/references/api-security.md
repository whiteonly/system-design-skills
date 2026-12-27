# API security design

Scope: decisions in the API contract and at its edge. OAuth flows, JWT internals and key management are in sd-security-identity; rate-limit algorithms are in sd-reliability.

## Threat-first checklist

The OWASP API Security Top 10 (2023) with the design answer:

| Risk | Example | Design answer |
|---|---|---|
| 1 Broken object-level authorisation (BOLA) | change `/orders/42` to `/orders/43` | check ownership on **every** object access, in the query itself |
| 2 Broken authentication | no limit on login or token refresh | strict limits, standard protocols, short tokens |
| 3 Broken object property-level authorisation | PATCH accepts `"role":"admin"`; response includes internal fields | separate input and output schemas, allow-lists |
| 4 Unrestricted resource consumption | `limit=1000000`, SMS endpoint abuse | caps on size, time, cost and spend |
| 5 Broken function-level authorisation | normal user calls an admin route | deny by default, test role × route |
| 6 Unrestricted access to sensitive business flows | bots buying all tickets | per-flow friction and detection |
| 7 SSRF | webhook URL pointing at cloud metadata | egress allow-list, block private ranges ([webhooks.md](webhooks.md)) |
| 8 Misconfiguration | open CORS, verbose errors | hardened defaults as code |
| 9 Improper inventory | forgotten v1 or staging host | registry of APIs, sunset dates |
| 10 Unsafe consumption of APIs | trusting partner responses | validate, time out and limit what you consume |

BOLA is the most common serious flaw, and gateways cannot fix it since they lack ownership data. Make it structural: `SELECT … WHERE id = $1 AND tenant_id = $2`, row-level security, or a policy call in the repository layer, so forgetting is hard. Random IDs help, but do not replace the check. Return 404, not 403, for objects the caller may not know about.

## Choosing API authentication

| Caller | Use | Avoid |
|---|---|---|
| Third-party app acting for a user | OAuth 2 authorization code + PKCE, scoped tokens | sharing passwords or API keys |
| Your own web app | session cookie via BFF, or OIDC | tokens in localStorage |
| Partner server | client credentials, mTLS, or signed requests | long-lived bearer keys for high-value actions |
| Developer script, low risk | API key | keys in URLs (they land in logs) |
| Service to service | mTLS or workload identity | shared static secrets |
| End-user login | OIDC, passkeys (WebAuthn) | home-grown passwords |

*Source corrections:* "use JWT instead of basic auth" mixes categories. JWT is a token format, not a login method, and a signed JWT cannot be revoked before it expires without extra state. Basic auth over TLS is weak because it sends a reusable secret each time, not because it is unencrypted. OAuth is delegated authorisation; login on top of it is OIDC. Sources also list HMAC with MD5: use SHA-256 or better.

### Token versus HMAC request signing

| | Bearer token | HMAC signature |
|---|---|---|
| Proves | possession of the token | possession of a secret, for **this exact** request |
| If a request leaks | attacker reuses it until expiry | attacker can only replay it within the window |
| Protects the body end to end | no | yes, even through proxies |
| Client effort | trivial | canonicalisation bugs |
| Server holds | public key or introspection | the shared secret itself, so encrypt it (hashing is impossible) |

Use bearer by default; sign requests for payments, webhooks and cloud-control APIs. Sender-constrained tokens (mTLS-bound or DPoP) sit between.

## API key design

- Format: `prefix_environment_random_checksum`, e.g. `acme_live_…`. The prefix lets secret scanners find leaks; the checksum rejects typos without a database call.
- At least 128 bits of randomness. Store only a hash plus the last four characters; show the key once. A fast hash (SHA-256) is fine for high-entropy keys.
- An app or account ID identifies the client; give it several credentials with different scopes (read-only, read-write) and environments.
- Two active keys at a time, so rotation needs no downtime. Record last use, expiry and allowed IPs.
- A key identifies an application, not a person. Anything shipped in a mobile app or web page is public.

## Request signature generation

```
canonical = METHOD \n PATH \n SORTED_QUERY \n sha256hex(body) \n timestamp \n nonce
signature = hex(HMAC_SHA256(secret, canonical))

Authorization: ACME1 key=ak_1, ts=1767225600, nonce=5d1f, sig=…
```

Server verification:
1. Look up the secret by key ID; reject unknown keys with the same error as a bad signature.
2. Reject if |now − ts| > 300 s.
3. Recompute over the **raw** body bytes and compare in constant time.
4. Only then store the nonce (`SET nonce:ak_1:5d1f 1 NX EX 600`); if it existed, it is a replay. 600 s covers the ±300 s window.

Memory for nonces: 1,000 requests/s × 600 s = 600,000 entries; at about 100 bytes each, 60 MB.

Frequent bugs: proxies rewriting the path or query, `+` versus `%20`, middleware parsing and re-serialising JSON, clock drift. Prefer an existing scheme: RFC 9421 (HTTP Message Signatures) with RFC 9530 (`Content-Digest`), or AWS SigV4's design. A nonce protects against attackers' replays; an idempotency key protects against your own client's retries. You may need both.

## Input validation and output control

- Validate against the schema at the edge: types, lengths, ranges, patterns, array sizes, nesting depth. Reject unknown fields in requests.
- Validation is not injection defence. Parameterise SQL, and encode output for its context.
- Limits: body size, decompressed size (zip bombs), JSON depth, multipart count, regex time.
- Separate DTOs for input and output. Never bind requests to ORM entities or serialise entities out.
- Errors: a generic message outside, details in logs under the request ID. Keep login, reset and signup responses identical for known and unknown accounts.

## Authorisation model in the contract

Scopes limit what the *app* may do; roles or relationships limit what the *user* may do; both must pass. Name scopes `resource:action` and document them per operation. RBAC handles job functions, ownership and tenant checks handle data, and relationship-based systems handle sharing graphs (sd-security-identity).

## Limits and abuse

Layers: per IP before auth, per credential, per tenant, per expensive operation, and a global concurrency cap. Rate limiting provides fairness; it does not stop a distributed DoS, which needs CDN or network scrubbing. Tell callers where they stand: 429 with `Retry-After`. The `RateLimit` and `RateLimit-Policy` headers are still an IETF draft whose syntax has changed between revisions, so check it before copying.

- **The older convention** is `X-RateLimit-Limit`, `-Remaining` and `-Reset` ([overview](https://newsletter.systemdesign.one/p/best-practices-for-api-design)). It was never standardised, and `Reset` is the trap: some APIs send a Unix timestamp, others the seconds left. State the unit in your docs, and let clients prefer `Retry-After`.
- **Count per key, not per address**, once the caller is known: offices and mobile carriers put many people behind one IP. Keep the IP limit only for traffic before authentication.
- **Rejecting and slowing down are different promises.** A rate limiter answers 429 at once. A throttle accepts the call and delays it, which keeps simple clients working but holds a connection for every waiting call. So bound the queue and the wait, and alert on *queueing delay*: a throttled service produces no errors and just looks sluggish ([concepts, part 2](https://newsletter.systemdesign.one/p/api-concepts-for-software-engineers)). Document which of the two callers will meet. *Source correction:* that article counts "answer with `Retry-After`" as throttling. The work was refused, so for the caller it is a rejection.

## Transport and browser concerns

- HTTPS only. Do not redirect plain-HTTP API calls, since the secret has already leaked; refuse them (and revoke keys seen in clear). TLS 1.2 minimum, 1.3 preferred. `Strict-Transport-Security` is worth sending for browsers, but SDKs, scripts and servers mostly ignore it, so it does not replace refusing plain HTTP.
- **CORS** relaxes the browser's same-origin rule; it is not access control and does nothing for non-browser callers. Echo only allow-listed origins; never combine reflected origins with credentials.
- CSRF matters whenever auth is a cookie: SameSite plus a token or a required custom header.
- Network allow-lists are a useful second factor for partners, weak alone.

## Dependencies and audits

A correct contract still falls to a vulnerable library or a forgotten setting. A [best-practice list](https://newsletter.systemdesign.one/p/api-security-best-practices) (2025) ranks regular audits and dependency care beside authentication and limits. Both need an owner and a rhythm; this one is a starting point:

| Check | When | Rule that makes it work |
|---|---|---|
| Known-vulnerable packages (Dependabot, Snyk, `npm audit`) | every build and daily | a deadline per severity; triage by whether the code is reachable |
| Unused dependencies | quarterly | remove them: no code, no patching |
| TLS, headers, open ports | every deploy | scan the public host name, not the internal one |
| Fuzz and overload runs | nightly / per release | [api-testing.md](api-testing.md) |
| Manual penetration test | yearly and before big launches | retest the fixes |

Send auth decisions and admin actions to the security log platform (SIEM) as structured events, or nobody can search them during an incident. *Source correction:* the list presents validating and sanitising requests as what prevents SQL injection. They only narrow the input. Parameterised queries prevent it, because `O'Brien` is a valid name.

More on pipelines and audits: sd-security-identity.

## Monitoring and response

Log who, what object, decision and request ID; never tokens, passwords, card numbers or full bodies. Alert on: 401/403 rate per credential, sequential ID access, one credential from many networks, large exports, traffic to deprecated versions, nonce replays, first use of a dormant key. Have a tested path to revoke one key in under a minute.

## The short list of API security tips

TLS everywhere · standard OAuth/OIDC · passkeys for people · scoped, rotatable keys · object-level authorisation · limits per identity and cost · versions retired on schedule · IP allow-lists for partners · OWASP API list as a review template · gateway for uniform checks · quiet errors · strict input schemas.
