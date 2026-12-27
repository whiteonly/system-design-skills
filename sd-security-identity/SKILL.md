---
name: sd-security-identity
description: "Defensive security and identity design: threat models, login, sessions, JWT, passkeys, MFA, OAuth, OIDC, SAML SSO, permissions (RBAC, ABAC, ReBAC), TLS and mTLS, encryption, keys, secrets, PII, web risks, firewalls, VPN, zero trust, DevSecOps, audit. Use for 'how should users log in', 'where do I store the token', 'who can see what', 'service-to-service auth', 'customers want Okta', 'is this design secure', 'we leaked a key'. For API shape use sd-api-design; for PCI and payment rules use sd-payments-fintech."
---

# Security and identity design

Scope is defence: designing, reviewing and operating systems so that they resist and survive attack. Explain an attack only as far as needed to choose and test its mitigation.

## How to work a problem here

Work in this order. Most bad security designs come from starting at step 5.

1. **Name the assets and the worst outcomes.** "Attacker reads another tenant's invoices", "attacker moves money", "service is down for a day". Rank them. Controls without a ranked loss become a checklist nobody can prioritise.
2. **Draw the data flow and mark trust boundaries**: every place where data or control passes between parties with different privileges (browser to edge, edge to service, service to database, tenant to tenant, CI to production, vendor to you).
3. **At each boundary ask four questions**: Who is calling (authentication)? May they do this to this object (authorization)? Can anyone read or change it on the way or at rest (cryptography)? Would we know if it went wrong (audit)?
4. **Separate the kinds of identity.** Consumers, workforce, customers' workforce (B2B), services, devices and CI jobs need different mechanisms. One mechanism for all is usually wrong.
5. **Choose mechanisms** from the decision guide, preferring a managed identity provider, a mature library and platform defaults over custom code.
6. **Design the unhappy paths first-class**: lost device, stolen token, employee leaves, key leaked, IdP down, admin goes rogue. Give each a recovery time. "How fast can we revoke it?" is the best single question in this field.
7. **State residual risk** and who accepts it.

Ask the user when it changes the answer: who the users are, browser or native or machine clients, single or multi-tenant, regulatory scope, tolerated revocation delay, and what identity system already exists. If they cannot say, assume and write the assumption down.

## Decision guide

### Keeping a user logged in

| Situation | Recommend | Flips when |
|---|---|---|
| Web app, one domain family | Server-side session, random ID in a `__Host-` `HttpOnly; Secure; SameSite=Lax` cookie | Almost never; scale alone does not flip it (a session read is a sub-millisecond cache hit) |
| SPA calling your APIs | Backend-for-frontend holding tokens, session cookie to the browser | No backend possible: in-memory short-lived access token plus sender-constrained or rotated refresh token |
| Native mobile app | OAuth code + PKCE in the system browser, refresh token in Keychain/Keystore | First-party app with passkeys through a supported native flow |
| Many services behind one edge | Session or opaque token outside, short-lived signed token (JWT) inside, minted at the edge | Few services: just pass the session's user context over an authenticated channel |
| Need instant revocation | Session or opaque token with introspection | 5 to 15 minute delay is acceptable: short JWT plus revocable refresh |

### Proving who someone is

| Users | Recommend | Avoid |
|---|---|---|
| Consumers | Passkeys offered first, password plus breach check as fallback, federated login optional | SMS as the only second factor, security questions, forced rotation |
| Workforce | SSO with phishing-resistant MFA (FIDO2), device posture | Per-app passwords |
| B2B customers' staff | OIDC or SAML per tenant, plus SCIM for joiners and leavers | Trusting an email claim across tenants |
| Services | Workload identity (cloud IAM role, SPIFFE, Kubernetes service account token) | Long-lived shared API keys |
| Third-party developers | OAuth clients; scoped, hashed, expiring API keys for simple server use | Asking users for their password |
| CI jobs | OIDC federation to the cloud, no stored secret | Static cloud keys in CI variables |

### OAuth grant

| Client | Grant |
|---|---|
| Any app acting for a user | Authorization code + PKCE |
| Service acting as itself | Client credentials, ideally `private_key_jwt` or mTLS |
| TV or CLI with no usable browser | Device authorization |
| Service calling onward for a user | Token exchange |
| Implicit, password grant | Do not use |

### Permission model

| The rule sounds like | Model |
|---|---|
| "Admins can, viewers cannot" | RBAC, roles scoped to tenant |
| "Only in their region, under $10k, during business hours" | ABAC layered on RBAC |
| "Anyone the folder was shared with, including through groups" | ReBAC (Zanzibar style) |
| "Label secrecy must hold even against the owner" | MAC |
| "Owner decides who gets in" | DAC / ACL |

Start with tenant-scoped RBAC plus an ownership check on every object. Move to ReBAC when sharing or nesting appears, not before: it adds a stateful, latency-critical service.

### Protecting data

| Need | Use |
|---|---|
| Never need the original (passwords) | Slow salted hash: Argon2id |
| Look up or compare a high-entropy secret (API key) | SHA-256 or HMAC-SHA-256 |
| Need the original back in this system | Envelope encryption with AEAD |
| Need a stand-in through many systems | Tokenization with a vault |
| Prove origin and integrity between two parties sharing a secret | HMAC |
| Prove it to third parties | Digital signature (Ed25519, ECDSA) |
| Analytics without identities | Aggregation or pseudonymisation, with re-identification risk stated |

### Service-to-service

Encrypt all of it. Use mesh or platform mTLS for *which workload*, and a signed user-context token for *on whose behalf*. Never treat "inside the VPC" as an identity.

## Reference map

Read only what the question needs.

| File | Read it when |
|---|---|
| [threat-modelling.md](references/threat-modelling.md) | Starting or reviewing a design, "is this secure?", attack surface inventory, attack types by layer, full design checklist |
| [authentication.md](references/authentication.md) | Cookies, sessions, password storage, TOTP, passkeys, recovery, password managers, login abuse |
| [tokens.md](references/tokens.md) | JWT, PASETO, opaque tokens, revocation, key rotation, identity propagation between services |
| [oauth-oidc.md](references/oauth-oidc.md) | OAuth flows, PKCE, scopes, refresh tokens, OIDC login, building or integrating an authorization server |
| [sso-saml.md](references/sso-saml.md) | Enterprise SSO, SAML, SCIM, multi-tenant federation, logout, IdP outage |
| [authorization.md](references/authorization.md) | Permission models, policy engines, Zanzibar, caching decisions, tenant isolation, cloud IAM least privilege, expiry of unused access |
| [tls-pki.md](references/tls-pki.md) | HTTPS, handshake, certificates and expiry, mTLS, interception, post-quantum |
| [cryptography-keys.md](references/cryptography-keys.md) | Encryption, signatures, envelope encryption, KMS, customer-held keys, rotation, secrets management, running Vault |
| [sensitive-data.md](references/sensitive-data.md) | PII classification, tokenization, masking, anonymisation, retention, erasure |
| [web-risks.md](references/web-risks.md) | XSS, injection, CSRF, SSRF, broken access control, headers, uploads, abuse |
| [network-security.md](references/network-security.md) | Firewalls, VPN types, SSH, DDoS, segmentation, zero trust |
| [devsecops-audit.md](references/devsecops-audit.md) | Pipeline security, supply chain, containers, vulnerability handling, audit logs, detection, incident response |
| [sources.md](references/sources.md) | Finding a source link; search it by company or technology |

## Going deeper

| Level | What it holds here | Where |
|---|---|---|
| 1 Concept | What each mechanism proves and does not prove | Opening of each reference |
| 2 Mechanism | Message flows, checks, key hierarchy | Middle sections of each reference |
| 3 Implementation | Cookie flags, validation code, policies, configs | Code blocks in each reference |
| 4 Production | Revocation lag, expiry, rotation, IdP outage, sizing | Failure tables and "Monitor" sections |
| 5 Frontier | RFC 9700 (OAuth security), RFC 8725 (JWT practice), RFC 8446 (TLS 1.3), WebAuthn spec, NIST SP 800-63B-4 and 800-207, OWASP ASVS and Cheat Sheets, the Zanzibar paper; source of OpenFGA, SPIRE, Keycloak, Vault | Open the primary document |

When asked for more, drop one level at a time and stay on the user's system rather than reciting theory. Past what the files hold, open a primary source, then say which statements were verified there and which are recalled. Always re-check version-dependent facts: password hash parameters, certificate lifetimes, browser cookie defaults, draft status and provider quotas change yearly. Company cases that carry a year or "undated" were read in December 2026. Company links with no year, or marked "not opened", are pointers: open one before stating what it says.

## Common mistakes

- **Authenticating but not authorizing the object.** `GET /invoices/123` checks login but not that 123 belongs to the caller. This remains the most common serious flaw.
- **Choosing JWT "for scale" and then adding a revocation lookup on every request**, which is a session with more parts.
- **Accepting any valid token.** Signature is fine, but `aud`, `iss` or token type is unchecked, so a token for service A works on B, or an ID token works as an access token.
- **Using OAuth access tokens as proof of login.** Use an OIDC ID token addressed to your client.
- **Linking accounts by email** without verified ownership; key on (`iss`, `sub`).
- **Fast hashes for passwords**, or slow hashes for random API keys on every request.
- **Encryption at rest treated as access control.** Disk encryption does nothing against a query from a compromised app.
- **Key stored beside the data it protects**, or rotation that has never been rehearsed.
- **MFA on login, but recovery by email link alone.** Security equals the weakest path in.
- **SSO without deprovisioning**: the leaver's sessions and API keys keep working.
- **mTLS that verifies the chain but not the identity**: any certificate from the CA is accepted.
- **Authorization in the UI or gateway only**, with services trusting an unauthenticated `X-User-Id` header.
- **Secrets in environment dumps, logs, images or git history.** Deleting the commit is not a fix; rotate.
- **Audit logs that the audited admin can edit**, or that nobody reads.
- **Trusting MFA against consent phishing.** A user who grants a malicious app access hands over a token with no password involved; control the grants.
- **Failing open** when the policy service, revocation store or WAF times out, without having decided to.

## Related skills

- `sd-api-design`: endpoint shape, webhooks, API versioning, keys as a product surface
- `sd-payments-fintech`: PCI DSS scope, card tokenization compliance, fraud, ledgers
- `sd-networking`: protocols, DNS, HTTP versions beneath TLS
- `sd-traffic-management`: gateways, proxies, rate limiting algorithms
- `sd-architecture-microservices`: service mesh and service boundaries
- `sd-cloud-devops`: Kubernetes, IaC and pipelines in general
- `sd-observability`: log and alert pipelines
- `sd-reliability`: failover, disaster recovery, incident practice
- `sd-interview`: presenting a design in an interview
