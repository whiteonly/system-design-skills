# Web and API risks with mitigations

## OWASP Top 10 mapped to design decisions

The 2025 list, with the decision that prevents most of each:

| 2025 category | Design-level answer |
|---|---|
| A01 Broken access control (now includes SSRF) | Object checks in the data layer, deny by default, egress control |
| A02 Security misconfiguration | Hardened templates, IaC policy, no defaults, no debug in production |
| A03 Software supply chain failures | Lockfiles, provenance, isolated builds; `devsecops-audit.md` |
| A04 Cryptographic failures | TLS everywhere, KMS, AEAD; `cryptography-keys.md` |
| A05 Injection (includes XSS) | Parameterisation, contextual output encoding |
| A06 Insecure design | Threat modelling, abuse cases, limits |
| A07 Authentication failures | Managed IdP, passkeys, throttling; `authentication.md` |
| A08 Software or data integrity failures | Signed artefacts, no unsafe deserialisation |
| A09 Security logging and alerting failures | Security events as a feature, tested alerts |
| A10 Mishandling of exceptional conditions | Fail closed, transactional rollback, generic errors |

The primer links an older edition; categories have moved since. APIs have their own OWASP API Security Top 10, headed by broken object-level authorization. To *verify* an application use ASVS, since a top ten is not a checklist.

## Injection

The cause is always the same: data crosses into an interpreter as code. Keep the two apart instead of trying to clean the data.

```python
# wrong: value becomes part of the SQL text
cur.execute(f"SELECT * FROM users WHERE email = '{email}'")
# right: sent separately from the statement
cur.execute("SELECT * FROM users WHERE email = %s", (email,))

# identifiers cannot be parameters: map from an allowlist
ORDER = {"name": "name", "created": "created_at"}
cur.execute(f"SELECT id, name FROM users ORDER BY {ORDER[sort_key]}")
```

| Interpreter | Fix |
|---|---|
| SQL, including inside ORMs' raw methods and stored procedures that concatenate | Bind parameters |
| Shell | Argument arrays without a shell; better, a library call. Use `--` before user arguments |
| NoSQL | Enforce types: a string field must not accept an object with operators |
| LDAP, XPath | Library escaping |
| Templates | Never build a template from user input; use a sandboxed logic-less engine |
| LLM prompts | No reliable separation exists. Limit what the model's tools can do and treat output as untrusted |

Layers behind: a database role without DDL, separate read-only role, statement timeouts, no detailed errors to clients. A WAF buys time to patch, nothing more.

## Cross-site scripting

Attacker-controlled content runs as script on your origin with the user's authority. *Stored*, *reflected*, and *DOM-based* differ only in where the data comes from.

1. **Encode on output for the exact context** (HTML body, attribute, URL, JS, CSS). React, Vue, Angular and modern templates do so by default, so audit the exits: `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `href` with `javascript:`.
2. **Rich text**: sanitise with a maintained allowlist library (DOMPurify) at render time.
3. **Content Security Policy** as a second layer:

```http
Content-Security-Policy: default-src 'self'; script-src 'nonce-{random}' 'strict-dynamic';
  object-src 'none'; base-uri 'none'; frame-ancestors 'none'; require-trusted-types-for 'script'
```

   Host allowlists are usually bypassable; nonces with `strict-dynamic` hold better. Roll out with `Content-Security-Policy-Report-Only` first.
4. **User content on a separate registrable domain**, so script there has no access to your session.

`HttpOnly` prevents stealing the cookie, but script can still act as the user while the page is open. So XSS defeats CSRF tokens and token-in-memory schemes alike.

## CSRF, clickjacking and cross-origin policy

**CSRF**: the browser attaches cookies to a request another site triggered. Only cookie-like, automatic credentials are affected; `Authorization` headers set by your script are not.

- `SameSite=Lax` or `Strict` cookies, *and*
- never change state on GET, *and*
- check `Sec-Fetch-Site` (accept `same-origin`; `none` for direct navigation) or `Origin`, or use synchroniser tokens. Reject if the evidence is missing on unsafe methods.

**CORS** relaxes the same-origin policy for reading responses; it is not a defence and does not stop requests being sent. Echoing any `Origin` with `Access-Control-Allow-Credentials: true` gives every website your users' data. Use an exact allowlist and `Vary: Origin`.

**Clickjacking**: `frame-ancestors 'none'` or a list of allowed embedders.

**Open redirects**: allow only relative paths or listed hosts for `next=`; they also turn into token leaks in OAuth.

## Broken access control in practice

Model and design are in `authorization.md`. Typical shapes to look for in review:

- `/users/{id}` without an ownership check (IDOR / BOLA).
- **Mass assignment**: binding a request body to a model lets the client set `role` or `tenant_id`. Use explicit input types.
- **Excess response data**: returning the entire record and hiding fields in the UI.
- Admin endpoints protected only by an unlinked URL.
- Different rules on REST, GraphQL, WebSocket, export and mobile endpoints for the same data. GraphQL needs checks at field or loader level, plus depth and cost limits.
- Checks made at connect time on a WebSocket and never again.

Random UUIDs make guessing harder but leak through links and logs, so they do not replace checks.

## Server-side request forgery

When your server fetches a user-supplied URL (webhooks, previews, importers, PDF rendering) it can be pointed at internal services or the cloud metadata endpoint.

1. Avoid it: accept an ID or upload instead of a URL.
2. Put fetching in a separate worker with **no credentials and no route to internal networks**; force all egress through a proxy (for example Smokescreen) that refuses private, loopback and link-local ranges in IPv4 and IPv6.
3. Resolve once, validate the address, connect to *that* address; otherwise DNS can change between check and use. Re-validate each redirect or refuse them.
4. Permit `https` only, limit size and time, do not return raw responses.
5. Require IMDSv2 with hop limit 1 on AWS, and give the role little.

Network isolation is the control that holds; URL parsing filters are regularly bypassed.

## Files, deserialisation and parsers

- Uploads: random server-side name, size cap, type detected from content against an allowlist, re-encode images, scan, store outside the web root, serve from another domain with `X-Content-Type-Options: nosniff` and `Content-Disposition: attachment`.
- Archives: limit expanded size, entry count and nesting; reject paths that leave the target directory.
- Never deserialise untrusted data with native object formats (Java serialisation, Python `pickle`, PHP `unserialize`). Use JSON or protobuf with a schema.
- XML: disable DTDs and external entities.
- Regular expressions on user input: use a linear-time engine (RE2) or a timeout.
- Run risky converters (ImageMagick, office, PDF, video) in a sandbox without network.

## Security headers

```http
Strict-Transport-Security: max-age=63072000; includeSubDomains
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
Cross-Origin-Opener-Policy: same-origin
Cache-Control: no-store          # on personalised responses
```

Missing `Cache-Control` on authenticated pages plus a CDN that caches by extension or path has shown one user's account to another. Cache only where a rule explicitly says so, and never cache a response that sets a cookie.

Set them once at the edge or in shared middleware, and test in CI.

## API protection checklist

| Area | Requirement |
|---|---|
| Identity | Every route declares its auth requirement; default is authenticated |
| Object access | Checked where data is loaded |
| Input | Schema validation, unknown fields rejected, size and depth limits |
| Output | Explicit response types |
| Limits | Per user, per tenant, per IP, and by *cost* for expensive calls; `429` with `Retry-After` |
| Business flows | Limits on invites, resets, exports, coupon tries |
| Errors | Generic to clients, correlation ID, detail in logs |
| Inventory | Known list of hosts and versions; old versions retired. Forgotten `v1` is a favourite entry |
| Third parties | Their responses validated as untrusted input |
| Response headers | Pure JSON APIs need no page resources: `Content-Security-Policy: default-src 'none'`, `nosniff`, a fixed `Content-Type`, no version banners |
| Content types | Reject an unexpected body `Content-Type` with `415`, an unsupported `Accept` with `406`, a wrong method with `405` |
| GraphQL | Limits on depth and query cost; in production, accept only stored queries if you own all clients |

Rate-limit algorithms are in `sd-traffic-management`; API shape in `sd-api-design`.

The community [API security checklist](https://github.com/shieldfy/API-Security-Checklist) (read December 2026) is good for a release review. Three of its items need care:

> Source correction: replacing sequential IDs with UUIDs, or `/user/654321/orders` with `/me/orders`, reduces guessing but does not replace the ownership check on each object. "Use only server-side encryption" is wrong as a general rule: end-to-end designs encrypt on the client on purpose. Switching off GraphQL introspection hides the schema and protects nothing by itself, since field-level checks and cost limits do the work.

## Error handling and business logic

- An exception in an authorization check must deny. Look for `catch` blocks that continue.
- Check-then-act races: two simultaneous redemptions of one coupon. Use a unique constraint, conditional update or lock, plus idempotency keys.
- Validate on the server what the client computed: price, discount, step order.
- Money and quantity: reject negatives, overflow and unexpected currencies.

## Finding and tracking web flaws

| Method | Finds | Misses |
|---|---|---|
| Review with a checklist | Logic, access control | Volume |
| SAST | Injection patterns | Business rules; noisy |
| DAST | Misconfiguration, reflected XSS | Anything behind complex state |
| Authorization matrix tests | Missing object checks | Unlisted routes, so generate from the router |
| Fuzzing | Parser crashes | Logic |
| Bug bounty, pentest | Creative chains | Cost; needs triage capacity |

**Give the scanner your functional tests' traffic.** The usual weakness of DAST is that a crawler never gets past login or a multi-step form. Indeed's scanner [AVA](https://engineering.indeedblog.com/blog/2018/09/application-scanning/) (2018) starts from recorded requests instead: a proxy captures what the browser tests do in QA, saves it as HAR files, and the scanner replays those requests with altered parameters, headers, cookies and JSON fields. So coverage grows with the test suite. The same tool scans public applications daily, using endpoint definitions built from other inventories, and also flags emails, card and ID numbers in responses. The article reports no finding counts. Limits: a route with no test and no inventory entry stays invisible; replay changes data, so use test accounts; and it still cannot see business rules or missing ownership checks. HAR files contain live cookies and tokens, so treat them as secrets.

Not opened: [Lyft's web vulnerability management](https://eng.lyft.com/improving-web-vulnerability-management-through-automation-2631570d8415).

Fix classes, not instances: after one injection bug, ban the unsafe API with a lint rule.

Monitor: 403 and 404 bursts by user (ID probing), sequential ID access, CSP reports, WAF hits that reached the origin with a 200, validation failures by route, response size outliers, outbound connections denied from fetch workers.

Go further: OWASP Cheat Sheet Series (per topic), ASVS, web.dev and MDN on CSP and Trusted Types, PortSwigger's Web Security Academy for legal practice labs.
