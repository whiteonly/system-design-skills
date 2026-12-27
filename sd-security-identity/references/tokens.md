# Tokens: JWT, PASETO, opaque

## JWT in plain terms

A JWT is a sealed postcard. Anyone holding it can read the message (who you are, what you may do, until when), but only the issuer can make the seal, and changing one letter breaks it. So a service can trust the contents without phoning the issuer. Two consequences: never write a secret on it, and once handed out it cannot be recalled before its printed expiry.

## JWT structure and signatures

`base64url(header).base64url(payload).base64url(signature)`, the signed form (JWS, compact serialisation).

```json
{"alg":"ES256","typ":"at+jwt","kid":"2026-11-a"}
{"iss":"https://auth.example.com","sub":"u_81f3","aud":"https://api.example.com",
 "exp":1798300900,"iat":1798300000,"jti":"01JG8...","client_id":"web","scope":"orders:read"}
```

The signature covers the ASCII bytes `header.payload`. Claims are *registered* (`iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`), *public* (collision-resistant names) or *private* (agreed between parties). JWE is the encrypted variant; use it only when the bearer must not read the content.

| Algorithm | Type | Signature bytes | Choose when |
|---|---|---|---|
| HS256 | Shared secret (MAC) | 32 | Issuer and verifier are the same service |
| RS256 | RSA | 256 (2048-bit key) | Widest compatibility; fast verify, slow sign, big |
| ES256 | ECDSA P-256 | 64 | Good default across services |
| EdDSA (Ed25519) | Ed25519 | 64 | Where every library supports it |

With HS256 every verifier can also mint tokens. With ten services that is ten places to steal the power to become anyone, so cross-service tokens should be asymmetric. Encoded sizes: RS256 signature 342 characters, ES256 86.

> Source corrections: verification of an asymmetrically signed JWT uses the *public* key, not the private one. The payload is only encoded, so it is readable by anyone who has the token. And a JWT should carry a few claims, not "all user data".

## Validating a JWT

Most JWT incidents are validation gaps. Do all of this (RFC 8725):

1. **Pin the algorithm** on the server. Never take `alg` from the token as the choice; reject `none`; bind each key to one algorithm so an RSA public key can never be used as an HMAC secret.
2. Take keys only from the configured issuer's JWKS. Ignore `jku`, `x5u` and embedded `jwk` headers. Treat `kid` as a lookup key in a known set, never a path or query fragment.
3. Verify the signature before reading claims.
4. Check `iss` exactly, `aud` contains *this* service, `exp` and `nbf` with at most about 60 s leeway.
5. Check token kind (`typ: at+jwt`, RFC 9068), so an ID token or a reset token is not taken as an access token.
6. Then authorize: scope, tenant, object.

```python
import jwt
from jwt import PyJWKClient

ISSUER, AUDIENCE = "https://auth.example.com", "https://api.example.com"
jwks = PyJWKClient(f"{ISSUER}/.well-known/jwks.json", cache_keys=True, lifespan=600)

def authenticate(token: str) -> dict:
    if jwt.get_unverified_header(token).get("typ", "").lower() != "at+jwt":
        raise PermissionError("wrong token type")
    key = jwks.get_signing_key_from_jwt(token).key
    return jwt.decode(token, key, algorithms=["ES256"], audience=AUDIENCE,
                      issuer=ISSUER, leeway=30,
                      options={"require": ["exp", "iat", "sub", "aud", "iss"]})
```

## PASETO and other formats

JOSE lets the token name its algorithm, which has caused real vulnerabilities. PASETO removes the choice: a version fixes the cryptography.

- `v4.public.` Ed25519 signature: readable, verifiable with a public key.
- `v4.local.` symmetric authenticated encryption (XChaCha20 with a keyed BLAKE2b tag): opaque to the bearer.
- Footer (authenticated, unencrypted, often a key ID) and *implicit assertions* (bound to the tag but not transmitted, for example the tenant).
- v3 offers NIST algorithms for regulated settings.

It fixes algorithm confusion, not theft, revocation, or missing audience checks. Those remain yours.

| Format | Use when | Cost |
|---|---|---|
| JWT, strict validation | OAuth/OIDC, gateways, cloud products expect it | Must configure well |
| PASETO | You control both ends | Few off-the-shelf integrations, no OIDC |
| Opaque random string | Token leaves your trust zone, or needs instant revocation | Lookup or introspection |
| Macaroons, Biscuit | Holder should be able to narrow a token offline | Unusual, more design work |

## Cookie, session, JWT or PASETO

Browser to your own app: session in a cookie. API called by third parties: opaque or short JWT access token through OAuth. Between internal services: short JWT (or PASETO if closed). One-time action links: random string stored hashed; signing buys nothing because you need state for single use.

### Do you need JWT to scale out?

The usual story, told for example in [How JWT Works (2025)](https://newsletter.systemdesign.one/p/how-jwt-works) (public part), has four steps: sessions in one server's memory; several servers, so sticky routing; uneven load, so a shared session store; then JWT, because the store couples everything and is a single point of failure.

> Source correction: the last step does not follow. A replicated store is not a single point of failure, and the app already depends on a database that is harder to scale. Dropping the store also gives up instant logout and immediate role changes, and most teams then add a revocation store, which is the same dependency again. Stop at the shared store for one application. Go on to JWT when verifiers *cannot* share it: other teams, regions, companies.

### Where a browser keeps a token

| Place | Script can read | Sent automatically (CSRF) | Verdict |
|---|---|---|---|
| `localStorage` | Yes, and persists | No | Avoid |
| JS memory | Yes while the page lives | No | Acceptable, short tokens |
| `HttpOnly` cookie | No | Yes | Best, with SameSite and CSRF defence |
| Not in the browser (BFF) | No | Session cookie only | Preferred |

## Lifetime, refresh and revocation

A self-contained token cannot be recalled. Options, cheapest first:

1. **Short access token (5 to 15 min) plus stored refresh token.** Revoking the refresh token caps exposure at the access lifetime. Default.
2. **Denylist by `jti`** until expiry. Entries live only as long as tokens: 50 revocations/s x 900 s = 45,000 entries, about 4.5 MB at 100 bytes. Push it to verifiers rather than querying per request.
3. **Per-user epoch**: token carries `ver`; reject if lower than the current value. One number per user kills all their tokens, but needs a lookup or pushed updates.
4. **Introspection** (RFC 7662): ask the issuer, cache for seconds. Accurate, but issuer load and availability now matter.
5. **Rotate the signing key**: revokes everyone. Emergency only.

**Refresh token rotation**: each use returns a new one and invalidates the old. If an old one appears, revoke the whole family, since either the user or a thief holds a copy. Give a grace window of a few seconds or make refresh idempotent, otherwise two browser tabs or a lost response log out honest users.

**Sender-constrained tokens** make theft less useful: mTLS binding (RFC 8705, certificate thumbprint in `cnf`) or DPoP (RFC 9449, client signs method, URL and time with its own key). Use for refresh tokens in public clients and high-value APIs.

Refresh load: 1 million active users with 15-minute tokens is 1,000,000 / 900 = about 1,111 refreshes/s. Add jitter so that they do not align after an outage.

## Signing key rotation

Publish keys at a JWKS endpoint. Order matters:

1. Generate the new key; publish its public half; keep signing with the old.
2. Wait longer than the longest JWKS cache time.
3. Switch signing.
4. Wait longer than the longest token lifetime plus leeway.
5. Remove the old public key.

Verifiers cache JWKS (10 minutes to 1 hour), refetch on an unknown `kid` *at most once per interval* (else random `kid` values flood the issuer), and keep serving from the last good copy if the issuer is down. Keep the private key in a KMS or HSM; check signing throughput limits, or sign with a short-lived local key certified by it.

## Identity propagation between services

Requests cross many services; each needs both the workload identity and the end user.

| Pattern | Good | Bad |
|---|---|---|
| Trusted header `X-User` | Simple | Anyone inside can forge it; only acceptable over authenticated mTLS from a pinned proxy |
| Forward the external token | Nothing to build | Every service can replay it anywhere; external format leaks inward |
| Edge exchanges for an internal token | One format, hides external schemes, short life | Edge is critical |
| Token exchange per hop (RFC 8693) | Narrow audience at each hop, records the actor | Latency and issuer load; cache by (subject, audience, scope) |

A strong default: the edge authenticates whatever arrives (cookie, OAuth, partner key), then mints a 1 to 5 minute internal signed token with user, tenant, auth level, and strips any inbound copy of the internal header. Services verify it locally. Netflix describes this approach in [Edge Authentication and Token-Agnostic Identity Propagation](https://netflixtechblog.com/edge-authentication-and-token-agnostic-identity-propagation-514e47e0b602).

Asynchronous work outlives tokens. Put the *subject and the authorization decision or intent* in the message, sign it if the queue is not trusted, and let the worker act with its own identity while recording "on behalf of". Do not mint day-long user tokens for jobs.

## Token failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| All requests 401 after rotation | Signed with a key verifiers had not cached | Publish first, wait, then sign |
| 401 on a few hosts | Clock skew | NTP; leeway up to 60 s |
| `431` or `400` at the proxy | Token grew with group lists | Send IDs, resolve roles server-side |
| Fired employee still active | Long token, no revocation | Short life plus revoke refresh |
| Token for service A accepted by B | `aud` not checked | Require it in the shared library |
| Users logged out at random | Refresh race under rotation | Grace window, single-flight refresh |
| Issuer melts after an outage | Synchronised refresh | Jitter, backoff, refresh early |

Monitor: validation failures by reason (`expired`, `bad_aud`, `unknown_kid`, `bad_sig`), refresh reuse detections, token size p99, JWKS fetch errors, signing latency. A rise in `bad_sig` or `alg` mismatch is either a broken deploy or someone probing. Never log whole tokens; log `jti` or a hash.

Go further: RFC 7519 (JWT), 7515 (JWS), 8725 (practice), 9068 (access token profile), the PASETO specification repository.
