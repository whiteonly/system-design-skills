# OAuth 2.0, OAuth 2.1 and OpenID Connect

## OAuth in simple terms

A hotel key card: the front desk (authorization server) checks who you are, then issues a card that opens certain doors until checkout. The door (resource server) checks the card, not your passport, and a cleaner you lend a limited card to never gets your passport. OAuth lets an *application* get a limited card for a user's resources without learning the user's password.

Roles:

| Role | Example |
|---|---|
| Resource owner | The person whose calendar it is |
| Client | The scheduling app. *Confidential* if it can keep a secret (server), *public* if not (SPA, mobile, CLI) |
| Authorization server (AS) | Authenticates the user, gathers consent, issues tokens |
| Resource server (RS) | The calendar API, validates access tokens |

Artifacts: **authorization code** (single use, lives seconds to about a minute), **access token** (for the API, minutes), **refresh token** (for the AS, days to months), **scope** (what the app asks for, meaning defined by the API).

OAuth itself says nothing standard about *who* the user is. "Log in with X" needs OIDC, below.

> Source corrections: an OAuth token is not an identity, and OAuth alone is not SSO. OAuth is described in sources as lacking security features and standard implementations; the modern position is that the framework is flexible, and RFC 9700 fixes the secure subset to use.

## Authorization code flow with PKCE

```
1 App makes: verifier = 43-128 random chars; challenge = base64url(SHA256(verifier)); state; nonce
2 Browser -> AS /authorize?response_type=code&client_id&redirect_uri&scope&state
             &code_challenge&code_challenge_method=S256 (&nonce with OIDC)
3 AS authenticates the user, shows consent
4 AS -> Browser -> redirect_uri?code&state&iss
5 App checks state (and iss), then server-to-server:
  POST /token grant_type=authorization_code&code&redirect_uri&code_verifier + client auth
6 AS returns access_token, optional refresh_token, id_token with OIDC
7 App -> API  Authorization: Bearer <access_token>
```

The user authenticates at the AS; the client's secret appears only at step 5, on the back channel.

What each check stops:

| Check | Stops |
|---|---|
| Exact match of registered `redirect_uri` | Codes sent to an attacker's page |
| `state` bound to the browser session | Attacker's login completed in a victim's browser (CSRF) |
| PKCE | A stolen code being redeemed; also code injection |
| `iss` in the response (RFC 9207) | Mix-up when a client uses several servers |
| `nonce` in the ID token | Replay of an ID token |
| Single-use code; reuse revokes issued tokens | Code interception |

Tokens in URLs leak through history, logs and Referer. This is why the code, useless alone, travels in the redirect and the token does not.

## OAuth 2.0 flows and when to use them

| Grant | Who uses it | Status |
|---|---|---|
| Authorization code + PKCE | Web, SPA, mobile, desktop acting for a user | Use for every user-facing client, confidential ones too |
| Client credentials | A service acting as itself, no user present | Use. Prefer `private_key_jwt` or mTLS to a shared secret |
| Device authorization (RFC 8628) | TVs, CLIs | Use only without a browser: users can be tricked into approving an attacker's code |
| Refresh token | Any client needing longer access | Rotate or sender-constrain for public clients |
| Token exchange (RFC 8693) | Service calling downstream for a user | Use for delegation |
| CIBA | Approval on a separate device, banking | Niche |
| Implicit | Old SPAs | Do not use: token exposed in the redirect |
| Resource owner password | Legacy migration | Do not use: app sees the password, no MFA or federation |

> Source correction: one source gives Client Credentials the same description as Implicit (for single-page apps, token returned directly). Client credentials is a machine-to-machine grant with no user and must never run in a browser. Implicit and password grants, still listed there as options, are excluded by RFC 9700 guidance and by OAuth 2.1.

**OAuth 2.1** consolidates 2.0 plus later practice: PKCE for the code flow, exact redirect matching, no implicit or password grant, no bearer tokens in query strings, refresh tokens for public clients rotated or sender-constrained. As of December 2026 it was still an Internet-Draft (version 17); check the IETF datatracker. RFC 9700 is published and is the document to cite.

### Client specifics

- **Web server**: confidential client; tokens stay server-side, browser gets a session cookie.
- **SPA**: prefer a backend-for-frontend (BFF). A pure browser client cannot protect tokens from XSS.
- **Mobile and desktop** (RFC 8252): system browser or its secure tab, never an embedded web view, which can read the password. Claimed HTTPS links are better than custom schemes, which another app can register. A secret shipped in an app is not a secret.
- **CLI**: loopback redirect `http://127.0.0.1:<random port>` with PKCE beats the device flow when there is a browser.

## Scopes, audiences and consent

- Scope limits the *app*; it never enlarges the *user*. Effective permission = what the user may do AND what the scope allows. APIs that check only scope are a classic hole.
- Name scopes `resource:action` (`orders:read`). Tens, not hundreds. Object-level rules belong in `authorization.md`.
- One access token, one audience. Use the `resource` parameter (RFC 8707) so a token for API A is refused by B.
- Fine-grained, one-off approvals ("pay EUR 50 to X"): Rich Authorization Requests (RFC 9396).
- Ask for scopes when the feature is used, not all at signup.
- Consent phishing: a malicious app asks for mail access through the genuine consent page. Verify publishers, restrict risky scopes, let tenant admins allowlist apps, list and revoke grants.

**Case: consent phishing at work.** In May 2017 a fake "Google Docs" app asked for mail and contacts access and then mailed itself to each victim's contacts. No password was stolen, so password resets and MFA did not help; only revoking the grant did. Indeed answered with the [OAudit Toolbox](https://engineering.indeedblog.com/blog/2018/04/oaudit-toolbox/) (2018): collect every grant event from the Google admin API, score its scopes, then stay silent for approved apps, revoke banned ones, and send the user a plain explanation for unknown ones. Staff began asking for reviews before connecting apps.

- This is detection, not prevention. Grant logs ran up to 12 hours late during the attack and 1 to 10 minutes late afterwards, and a malicious app copies mail within seconds. Prefer an admin allowlist for high-risk scopes (mail, files, contacts).
- To reach an allowlist from an open culture: inventory the grants, group apps by purpose (mail merge, spreadsheet add-ons), approve one per group, block new unknown apps, then retire the rest.
- Alert on an app never seen before and on a burst of grants to one app.

## OpenID Connect

OIDC adds a standard login on top. The client includes scope `openid` and receives an **ID token**: a signed JWT that says *this user authenticated at this provider for this client at this time*.

- **OpenID Provider (OP)**: the authorization server that also authenticates users and issues ID tokens.
- **Relying Party (RP)**: your app.
- **UserInfo endpoint**: returns profile claims for an access token.
- **Discovery**: `/.well-known/openid-configuration` lists endpoints and the JWKS.
- Scopes `profile`, `email`, `address`, `phone`; parameters `prompt`, `max_age`, `acr_values`, `login_hint`.

| Token | Audience | Used for | Never |
|---|---|---|---|
| ID token | The client | Learning who logged in, once | Sending to APIs |
| Access token | The API | Calling the API | Parsed by the client, or taken as login proof |
| Refresh token | The AS | New tokens | Sent to an API |

**Validate the ID token**: signature from the OP's keys, `iss` exact, `aud` equals your `client_id`, `exp`, `nonce` equals the one you stored, `auth_time` or `acr` if you required fresh or strong login.

**Identify users by (`iss`, `sub`)**. Emails change and get reassigned. Auto-link to an existing account by email only if the provider is authoritative for that domain and `email_verified` is true; otherwise ask the user to log in to the existing account first.

> Source corrections: an OpenID Provider is an authorization server, not a one-time-code service. The token endpoint returns an ID token as well as an access token, whose lifetime is set by the provider rather than fixed at an hour; the ID token is what is required to be a JWT. OIDC is not rarely used: it is the default for new login integrations.

## Building or buying an authorization server

| Choose | When |
|---|---|
| Managed (Auth0, Okta, Cognito, Entra External ID, Google Identity Platform and similar) | Default. Check price per monthly active user, SAML pricing, export of password hashes, data residency |
| Self-hosted (Keycloak, Ory Hydra, Zitadel, authentik) | Data control, cost at large scale, custom flows, and a team to run tier-0 software |
| Library to embed (Spring Authorization Server, node-oidc-provider, OpenIddict) | The AS is part of your product |
| Written from scratch | Do not |

Lock-in sits in user IDs and password hashes. Own your internal user ID, map (`iss`, `sub`) to it, and confirm the hash export before signing.

Minimum server settings:

```yaml
access_token_ttl: 10m
code_ttl: 60s            # single use
refresh:
  rotation: true
  reuse_action: revoke_family
  idle_ttl: 30d
  absolute_ttl: 180d
pkce: required_s256
redirect_uri_match: exact
client_auth: [private_key_jwt, tls_client_auth]   # secrets only for legacy
par: required_for_high_value_clients              # RFC 9126
```

**PAR** (pushed authorization requests) sends parameters over the back channel first, so they cannot be read or altered in the browser. For open banking and health, FAPI 2.0 profiles combine PAR, sender-constrained tokens and strong client authentication.

**Being an API that others integrate with**: publish protected resource metadata (RFC 9728), return `401` with `WWW-Authenticate: Bearer` for missing or invalid tokens and `403` with `insufficient_scope` for lacking scope, and offer revocation (RFC 7009).

## OAuth failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| `redirect_uri_mismatch` | Trailing slash, scheme, port, proxy building `http` | Register exact values; honour forwarded proto from trusted proxy only |
| `invalid_grant` on code | Reused, expired, browser double submit, wrong verifier | Make callback idempotent; one exchange |
| `invalid_grant` on refresh | Rotated, revoked, password changed, idle expiry | Restart login; do not retry in a loop |
| `invalid state` for some users | Cookie lost: SameSite, several tabs, in-app browser | Store per-attempt state, keyed by its value |
| Login works, API gives 401 | ID token sent, or wrong audience | Request the API's audience; send the access token |
| Provider outage blocks login | Single IdP dependency | Keep existing sessions valid; second method |
| Rate limited by AS | Client credentials token fetched per request | Cache until about 80% of lifetime, single flight |

Monitor: authorize-to-token conversion by client and app version, token endpoint errors by code, code reuse, refresh reuse, new client registrations, grants to risky scopes, consent spikes for a new app.

Go further: RFC 6749 and 7636 for the base, [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) for security, OpenID Connect Core 1.0, and the conformance suite of the OpenID Foundation to test your own server.
