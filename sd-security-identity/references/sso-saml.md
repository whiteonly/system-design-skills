# Single sign-on, SAML and provisioning

## Single sign-on concepts

SSO means applications delegate login to one **identity provider (IdP)** and trust its signed statements.

| Part | Role |
|---|---|
| Identity provider | Authenticates people, holds their attributes, signs assertions. Okta, Entra ID, Google Workspace, Ping, OneLogin, Keycloak |
| Service provider (SAML) or relying party (OIDC) | Your app. Keeps its own local account linked to the external identity |
| Identity broker | Speaks many protocols to many IdPs on one side, one protocol to your apps on the other |
| Directory | Where people and groups are mastered (HR system, Active Directory, LDAP) |

What it buys: one strong MFA policy, one place to disable a leaver, one log of logins, fewer passwords. What it costs: the IdP is a single point of failure *and* of compromise. Hence phishing-resistant MFA on it, few administrators, and break-glass accounts outside it.

> Source correction: one listed drawback is that each application must ask the SSO server to verify, making it slower. With signed assertions (SAML, OIDC) the app verifies locally and only first login per app involves redirects, usually invisible because the IdP session exists. Per-app back-channel validation is how CAS-style ticket systems work.

## How SSO works across applications

Each app has its own session, and the IdP has another. That is the key to all SSO behaviour.

1. User opens app A. No local session, so A redirects the browser to the IdP.
2. The IdP has no session either: user logs in, and the IdP sets a cookie **on its own domain** (the global session).
3. IdP redirects back with a signed response (OIDC code or SAML response). A validates it and creates a local session.
4. User opens app B on a different domain. B redirects to the IdP.
5. The browser sends the IdP cookie, so no prompt; the IdP issues a response addressed to B, and B creates its own session.

Apps on different domains never share cookies; the redirect through the common IdP domain does the work. In CAS the redirect carries a *service ticket* that the app validates by calling the server. Google properties and enterprise suites follow the same shape.

**Kerberos / Integrated Windows Authentication** solves this inside a Windows domain with tickets instead of redirects; you still meet it behind on-premises apps. Login gives the client a ticket for the ticket service; that buys a short-lived ticket per application, encrypted with the application's own key, so the application can verify it without calling anyone. Two consequences for design: the ticket service (the domain controller) holds every key, so its compromise is total; and tickets carry timestamps, so clock drift breaks login (the usual tolerance is 5 minutes, recalled). An archived [Microsoft textbook chapter](https://msdn.microsoft.com/en-us/library/cc767123.aspx) from about 1998 walks through the exchange. Use it for Kerberos only:

> Source correction: that chapter recommends DES with a 56-bit key and 40-bit SSL, both long broken. It also describes one secret-key message digest as hashing the key followed by the message, which is open to length extension with common hashes. Use AES-GCM, TLS 1.3 and HMAC (`cryptography-keys.md`, `tls-pki.md`).

## SAML 2.0

XML protocol from 2005, still required by many enterprises. SP-initiated flow:

1. SP sends an `AuthnRequest` through the browser (HTTP-Redirect), remembering its ID.
2. User authenticates at the IdP.
3. IdP returns an HTML form that auto-posts a `SAMLResponse` to the SP's **Assertion Consumer Service (ACS)** URL.
4. SP validates and creates a session.

The assertion holds a `Subject` (`NameID`), `Conditions` (time window, audience), an `AuthnStatement`, and `AttributeStatement` (email, groups). Setup exchanges **metadata**: entity IDs, ACS URL, signing certificates.

Validation, all required:

- Signature by the certificate configured *for this tenant*, not whichever certificate is embedded in the message.
- The element you read is the element that was signed. XML signature wrapping puts a forged assertion beside a valid signed one; parser differences have caused repeated library vulnerabilities. Read claims only from the verified node.
- `Audience` is your entity ID; `Recipient` and `Destination` are your ACS URL.
- `NotBefore` / `NotOnOrAfter` with small skew (a minute or two).
- `InResponseTo` matches an outstanding request; assertion ID not seen before (cache until expiry).
- Disable DTDs and external entities; ignore comments inside `NameID` text safely.

Never write a SAML parser. Use a maintained library, patch it quickly, or put a broker in front.

**IdP-initiated login** (user clicks a tile; an unsolicited response arrives) has no `InResponseTo`, so it is open to login CSRF. Better: the tile links to your login-start URL, giving an SP-initiated flow. Accept IdP-initiated per tenant only if demanded.

The ACS receives a cross-site POST, so `SameSite=Lax` cookies are missing on that request. Keep the pending request in a short-lived `SameSite=None; Secure` cookie or in server state keyed by `RelayState`.

## SAML compared with OIDC

| | SAML 2.0 | OIDC |
|---|---|---|
| Format | XML, XML signatures | JSON, JWT |
| Transport | Browser form post | Redirect plus back channel |
| Clients | Web apps | Web, mobile, SPA, CLI |
| API authorization | Not covered | Same framework (OAuth) |
| Key rotation | Certificate swapped by hand or via metadata | Automatic through JWKS |
| Effort | High | Moderate, discovery helps |
| Pick when | The customer's IdP or auditor insists, or legacy apps | Everything new |

OAuth is a third thing: delegated API access. Both SAML and OIDC result in the app setting its own session cookie. Consent screens are an OAuth/OIDC concept; in workforce SSO an administrator decides instead.

## Enterprise SSO in a multi-tenant SaaS

Typical request: "our customers want Okta."

**Data model**

```sql
organization(id, name)
org_domain(org_id, domain UNIQUE, verified_at)           -- DNS TXT proof
idp_connection(id, org_id, protocol, issuer, config, enforced)
app_user(id, primary_email)
external_identity(connection_id, subject, user_id, UNIQUE(connection_id, subject))
membership(org_id, user_id, role)
```

**Rules**

1. Home-realm discovery: user types an email; domain maps to a connection. Do not reveal more than "continue with SSO".
2. An assertion from connection X may only create or log in members of X's organisation. A tenant admin controls their IdP and can assert *any* email, so without this rule tenant A can log in as tenant B's user.
3. Require domain verification before enforcing SSO or auto-joining users.
4. Key on connection plus stable subject (`oid`, persistent `NameID`), not email.
5. When enforcing, disable password login for that domain and decide what happens to existing sessions, personal API keys and guests. Keep one break-glass owner.
6. Map IdP groups to your roles in tenant configuration; do not hard-code names.
7. Give a self-serve setup page with test mode and readable errors: SSO setup is otherwise a permanent support load.

**Build or buy**: with more than a handful of IdPs, use a broker (WorkOS, Auth0, Keycloak, Ory Polis and similar). Each IdP has quirks.

## Provisioning and deprovisioning with SCIM

SSO answers "may this person log in now". It does nothing for someone who left but still has a session or API key.

- **Just-in-time provisioning**: create the user at first login. Simple, but no removal.
- **SCIM 2.0** (RFC 7643, 7644): the IdP calls your `/scim/v2/Users` and `/Groups` to create, update and deactivate.

SCIM practice:

- Handle `active: false` as: block login, revoke sessions, refresh tokens and personal keys, reassign owned resources. This is the point of the exercise.
- IdPs differ in PATCH shapes; test with Okta and Entra. Support `filter=userName eq "..."` and paging.
- Make operations idempotent; expect bursts of thousands during first sync.
- Scope the bearer token to one tenant, store it hashed, allow two during rotation.
- Soft delete, because people return and re-syncs happen.

Target: access gone in minutes for terminations. Test it monthly with a real account. People who stay but change jobs need a different control: removal of unused privileges, see `authorization.md`.

## Session length and logout

| Logout kind | Behaviour | Reality |
|---|---|---|
| Local | Ends the app's session | Next visit silently logs in again through the IdP |
| RP-initiated (OIDC) / SP-initiated SLO | Also ends the IdP session | Other apps keep theirs |
| Front-channel | IdP loads each app's logout URL in the browser | Fragile, third-party cookies blocked |
| Back-channel (OIDC) | IdP posts a signed logout token to each app | Best available; needs session lookup by `sid` or `sub` |
| Shared Signals / CAEP | Continuous events: session revoked, credential changed, device non-compliant | Growing support |

Tell users plainly whether "log out" means this app or everything. Set app session length assuming no logout event ever arrives, with step-up for sensitive actions.

## Cloud and workforce access

For many cloud accounts: IdP -> federated, short-lived roles per account; no local users, no static keys. Permission sets by job, extra privilege just in time with approval and expiry, break-glass stored offline and alarmed. [Segment's 100 AWS accounts](https://segment.com/blog/secure-access-to-100-aws-accounts/) is a public example of the problem.

## SSO failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| All of one tenant fails at once | Their signing certificate expired or rotated | Store two certificates; warn at 30, 14, 7 days; poll metadata URL |
| "Assertion not yet valid" | Clock skew | NTP, 1 to 2 minute allowance |
| Redirect loop | App session cookie not set, or role denied treated as logged out | Separate 401 from 403 pages |
| Duplicate accounts after email change | Keyed by email | Key by subject, merge tool |
| User in 300 groups cannot log in | Attribute overflow; Entra sends a link instead of a list above its limit | Filter groups at the IdP or fetch by API |
| IdP down, nobody can work | Single dependency | Existing sessions outlive short outages; tested break-glass |
| Tenant admins locked out | SSO enforced with bad config | Test login before enforcing; recovery path with proofing |

Monitor per connection: success rate, error reason, last success, certificate expiry, SCIM lag and failures, time from deactivation to last accepted request. For the IdP itself, alert on new administrators, new federation trusts, MFA policy changes and resets of admin factors: these are how a tenant takeover looks.
