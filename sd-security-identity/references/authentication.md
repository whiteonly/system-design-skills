# Authentication

Contents: [Vocabulary](#how-the-identity-terms-fit-together) · [Mechanisms](#comparing-authentication-mechanisms) · [Cookies](#cookies) · [Sessions](#server-side-sessions) · [Sessions or tokens](#sessions-compared-with-tokens) · [Passwords](#password-storage) · [Login abuse](#login-abuse-and-throttling) · [TOTP](#totp-and-authenticator-apps) · [Passkeys](#passkeys-and-webauthn) · [Recovery](#recovery-step-up-and-qr-login) · [Password managers](#password-managers) · [Operations](#failure-modes-and-monitoring)

## How the identity terms fit together

*Identification* claims an identity, *authentication* proves it, *authorization* decides what it may do. The words people mix up sit on different axes:

| Term | What it is | Question it answers |
|---|---|---|
| Cookie | Browser storage and automatic transport | How does the credential travel? |
| Session | State about a login, kept by the server | Where does login state live? |
| Token | Any credential string: opaque or self-contained | What is presented? |
| JWT, PASETO | Formats for self-contained tokens | How is it encoded and protected? |
| SSO | One login serving many apps | Who runs the login? |
| OAuth 2.0 | Delegated access to an API | What may this app do for me? |
| OIDC, SAML | Protocols that tell an app who logged in | How does the app learn the identity? |

They combine. A normal web login: OIDC at the IdP (SSO), the app validates a JWT ID token once, then creates a *session* referenced by a *cookie*. Asking "cookies or JWT?" is a category error, since a JWT can sit in a cookie.

> Source corrections: tokens are generally *signed*, so servers verify them; they are not normally encrypted and decrypted. An OAuth access token conveys permission to call an API and is not proof of a user's identity to the client. Cookies are stored by the browser, not on the server, and are usable by native apps too, though they are less convenient there.

## Comparing authentication mechanisms

| Mechanism | Proves | Good for | Weak point |
|---|---|---|---|
| Password | Knowledge | Universal fallback | Phishing, reuse |
| HTTP Basic (`WWW-Authenticate: Basic`) | Password on each request | Internal tools over TLS | No logout or MFA, password sent constantly |
| Session cookie | Earlier login | Browsers | CSRF, theft from the endpoint |
| Bearer or OAuth token | Possession | APIs | Whoever steals it can use it |
| SSH key or certificate | Private key | Host access | Key sprawl |
| TLS client certificate | Private key | Services, devices | Issuance and expiry |
| TOTP | Shared secret on a device | Second factor | Can be phished in real time |
| Passkey | Private key bound to the site | People | Recovery design |
| Workload identity | Platform attestation | Services, CI | Needs platform support |

`WWW-Authenticate` is the general challenge header that names schemes (Basic, Bearer, Negotiate); Basic is one of them. None of these secrets belongs in a git repository; see `cryptography-keys.md`.

## Cookies

The server sends `Set-Cookie`; the browser stores it and attaches it to matching requests. HTTP itself carries no memory between requests, so the cookie provides it.

```http
Set-Cookie: __Host-sid=Yk3v...; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1209600
```

| Attribute | Effect | Guidance |
|---|---|---|
| `HttpOnly` | Script cannot read it | Always for credentials. XSS can still *send requests* as the user |
| `Secure` | HTTPS only | Always |
| `SameSite=Strict` | Not sent on any cross-site request | Admin actions; breaks login state on inbound links |
| `SameSite=Lax` | Sent on top-level GET navigation only | Default choice |
| `SameSite=None` | Sent everywhere, needs `Secure` | Embedded or cross-site use; needs CSRF tokens |
| `Domain` | Omitted: this host only. Set: all subdomains too | Omit it. A weak subdomain otherwise receives your session |
| `Path` | Scoping convenience | Not a security boundary |
| `Max-Age` / `Expires` | Persistence | Without either it is a session cookie, which browsers may restore after restart |
| `Partitioned` | Separate jar per top-level site | Embedded widgets |

- `__Host-` prefix makes the browser enforce `Secure`, `Path=/` and no `Domain`. This blocks a subdomain from overwriting the cookie.
- Browsers must support roughly 4 KB per cookie. Large cookies also ride on every request: 3 KB on 10,000 requests/s is 30 MB/s inbound.
- "Site" means registrable domain plus scheme. `a.example.com` and `b.example.com` are same-site, so `SameSite` does not protect you from a compromised sibling.
- Chromium treats a missing `SameSite` as `Lax`; other browsers differ. Set it explicitly.
- Never put trusted plaintext (`role=admin`) in a cookie unless it is signed; preferences are fine unsigned.
- Third-party cookies are blocked or partitioned in several browsers, which breaks iframe-based silent login.

## Server-side sessions

1. User authenticates.
2. Server generates an ID with at least 128 bits from a cryptographic generator. It is just random; it is not derived from a secret key.
3. Store `hash(ID) -> {user, tenant, created, last_seen, auth_level, device}`.
4. Send the ID in a cookie. Each request looks it up.

Rules:

- **Issue a new ID at login and privilege change.** Otherwise an ID planted before login stays valid after it (session fixation).
- **Two timeouts**: idle (for example 30 minutes for admin, 14 days for consumer) and absolute (12 hours, 90 days). Choose from risk.
- **Store a SHA-256 of the ID** so a leaked session table is not a set of live logins.
- **Update `last_seen` at most once a minute** or every read becomes a write.
- **Index by user** so "log out everywhere" works, and show active sessions to the user.
- Delete server state on logout; clearing the cookie alone is not logout.

Sizing: 10 million live sessions x 500 bytes = 5 GB before overhead and replicas. 20,000 requests/s with one lookup each fits a small Redis cluster. That is why "sessions do not scale" is rarely a real objection.

| Placement | Survives node loss | Revocation | Note |
|---|---|---|---|
| App memory + sticky routing | No | Hard | Prototype only |
| Shared cache (Redis) | With replicas | Immediate | Default |
| Database + cache | Yes | Immediate if invalidated | When losing all logins is unacceptable |
| Encrypted cookie holding state | Yes | Only by expiry or a version check | Small state, simple operations |

If the store goes down, everyone is logged out. Decide: fail closed (normal) or honour a short-lived signed copy for low-risk reads. Multi-region: home the session in one region and replicate asynchronously; a user moved mid-login may need a retry.

## Sessions compared with tokens

| | Server session | Self-contained token |
|---|---|---|
| Request check | Lookup | Signature and claims |
| Revoke | Instant | At expiry, unless you add state |
| Role change visible | Next request | Next token |
| Size on the wire | ~40 bytes | 0.5 to 2 KB |
| Many verifiers in different trust domains | Awkward | Natural |
| Operational burden | Store | Signing keys and rotation |

Use sessions between a browser and one application. Use tokens when the verifier cannot or should not share the issuer's store. Token details are in `tokens.md`.

## Password storage

Assume the table leaks. The goal is to make each guess expensive.

| Stored form | Result after a leak |
|---|---|
| Plaintext or reversible encryption | All exposed, at once or when the key leaks |
| Fast hash (MD5, SHA-256) | Precomputed tables, billions of guesses per second on a GPU |
| Fast hash + salt | Tables useless, but each password still falls quickly |
| Slow, memory-hard hash + salt | Weak passwords fall slowly, good ones hold |

> Source correction: the [2026 glossary](https://newsletter.systemdesign.one/p/cybersecurity-fundamentals) rejects MD5 and SHA-1 for passwords because their output shows patterns that attackers crack. The actual problem is speed, so SHA-256 is just as wrong here. It also calls stored hashes safe after a leak if the function is strong. Weak and reused passwords still fall, only later: after a leak force a reset and end sessions.

Interviewers like this topic, and [one newsletter issue (2024)](https://newsletter.systemdesign.one/p/how-to-store-passwords-in-database) opens with a candidate who failed on exactly this question (its answer is not in the free part). A complete short answer: a unique salt and a slow, memory-hard function; parameters stored with the hash; rehash at login; rate limiting before hashing; breached-password check; optional pepper in a KMS.

> Source correction: a source describes storing `hash(password + salt)`. With a general-purpose hash that is not enough. Use a password hashing function, which takes the salt and a cost.

Baselines from the OWASP Password Storage Cheat Sheet (checked December 2026):

| Algorithm | Minimum | Note |
|---|---|---|
| Argon2id | 19 MiB, t=2, p=1, or 46 MiB, t=1, p=1 | First choice |
| scrypt | N=2^17, r=8, p=1 (128 MiB) | If Argon2 is unavailable |
| bcrypt | cost 10 or more | Legacy; most implementations use only the first 72 bytes |
| PBKDF2-HMAC-SHA-256 | 600,000 iterations | When FIPS validation is needed |

```python
from argon2 import PasswordHasher            # argon2-cffi
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(time_cost=2, memory_cost=19456, parallelism=1)
DUMMY = ph.hash("not-a-real-password")

def login(user, supplied):
    stored = user.pw_hash if user else DUMMY  # similar time for unknown users
    try:
        ph.verify(stored, supplied)
    except VerifyMismatchError:
        return None
    if user and ph.check_needs_rehash(stored):
        user.pw_hash = ph.hash(supplied)      # upgrade parameters at login
    return user
```

The encoded string holds algorithm, parameters and salt, so no separate salt column is needed. A salt is unique and public. A **pepper** is one secret shared by all rows, kept in a KMS or HSM; apply it as HMAC over the hash, and store a key version, because it cannot be replaced without the password or keeping the old one.

Sizing: if one hash takes 50 ms of a core, a core does 20/s; 200 logins/s needs 10 cores and about 190 MiB for 10 concurrent hashes at 19 MiB. This makes login a cheap denial-of-service target: rate limit *before* hashing, cap input length, and run hashing in a bounded pool.

**Migrating a legacy table** without waiting for logins: wrap it, `argon2id(old_md5_hex)`, mark the scheme, and replace it with a direct hash on next login.

**Policy** (NIST SP 800-63B-4, checked December 2026): at least 15 characters if the password is the only factor, at least 8 with MFA; permit at least 64; no composition rules; no scheduled rotation, change only on evidence of compromise; check against breached and common lists; permit paste and password managers. Breach checks can use k-anonymity range queries (send the first 5 hex characters of the SHA-1, compare locally).

**Breach checks in Active Directory.** [Yelp](https://engineeringblog.yelp.com/2018/04/ad-password-blacklisting.html) (2018) added one with a password filter DLL. Such a DLL runs inside the security process of the domain controller, where a crash reboots the controller. So the DLL only forwards the candidate password over loopback to a separate service, which looks up its hash in a database of about 1 million known-bad passwords. If the service fails, the change is *allowed* and logged. That is a reasonable place to fail open, since a weak password is a smaller loss than no logins. A reset took about 116 ms on a test domain and 416 ms in the lab; no baseline without the filter is printed. Alert when the service is down, recheck passwords set in that period, and install the filter on every domain controller. Existing passwords are not checked until they change. Look at Microsoft Entra Password Protection before building your own (recalled).

## Login abuse and throttling

- Limit on several keys at once: account, IP or subnet, device, and global failure rate. Stuffing spreads over many IPs at one try per account, so per-account limits alone miss it; a jump in the *global failure ratio* catches it.
- Prefer increasing delay and challenges over hard lockout, which lets anyone lock out a victim.
- Same message and similar timing whether or not the account exists, including on signup and reset ("if that address is registered, we sent a link").
- Risk signals (new device, impossible travel, known-bad network) should trigger step-up, not a silent block.
- Notify the user on new-device login and factor changes.

## TOTP and authenticator apps

Google Authenticator and similar apps implement RFC 6238.

**Enrolment**: server creates a random secret (160 bits is usual), stores it encrypted, and shows a QR code of `otpauth://totp/Acme:bob?secret=BASE32&issuer=Acme`. The app stores it. Require one correct code before enabling.

**Use**: both sides compute, with no network needed on the phone:

```
T    = floor(unix_time / 30)
mac  = HMAC-SHA1(secret, T as 8-byte big-endian)
code = dynamic_truncate(mac) mod 10^6
```

Verify the current step and usually one either side for clock drift, compare in constant time, and record the last accepted step so a code works once.

**Guessing.** There are 10^6 codes. Accepting 3 steps makes each guess right with probability 3 x 10^-6. At an unthrottled 10 guesses/s that is 300 guesses per step, about 0.0009 per 30 s, and 50% success after about 770 steps, or 6.4 hours. So throttling is essential: 5 failures then a delay makes it negligible.

> Source correction: a source argues that guessing is impossible since an attacker would need about 30,000 tries per second (the exact figure is 33,333). That is the rate for *certain* success within one window. An attacker can keep trying over many windows, so the protection comes from rate limiting.

**Limits**: phishing proxies relay codes in real time; the server holds a recoverable secret; app backup may put it in a cloud account. HMAC-SHA-1 here is not broken by SHA-1 collisions.

Ranking of second factors: passkey or security key > number-matching push > TOTP > SMS. SMS falls to SIM swap and interception; NIST classes phone-network delivery as *restricted*. It still beats no second factor for consumers. Plain "approve?" push suffers from fatigue attacks; use number matching and limits.

## Passkeys and WebAuthn

A passkey is a key pair per site and account. The server stores only a public key, so its database holds nothing reusable.

**Register**: server sends a random challenge, relying-party ID (`example.com`) and user handle. The authenticator asks for local verification (biometric or PIN), *generates its own key pair*, and returns the public key and credential ID.

**Sign in**: server sends a fresh challenge; the authenticator signs the authenticator data plus the hash of client data, which includes challenge and origin. Server checks challenge, origin, RP ID hash, user-present and user-verified flags, and the signature.

> Source correction: one source says the private key is generated from a public key the site supplies. The site supplies a challenge; both keys originate on the user's device. Biometrics stay on the device and are not the credential.

**Why it resists phishing**: the browser only offers the credential on the matching domain and signs the true origin, so a lookalike site gets nothing usable.

| | Synced passkey | Device-bound (security key, some platforms) |
|---|---|---|
| Loss of device | Restored from provider account | Gone; need a second key |
| Trust | Also the sync provider's account security | The hardware |
| Use | Consumers | Admins, high assurance (NIST AAL3) |

Implementation notes:

- Use a server library; the binary formats are easy to get wrong.
- Choose the RP ID carefully. It is the registrable domain or a subdomain, and changing it invalidates every credential. Related Origin Requests can cover several domains where supported.
- Allow many passkeys per account, with names and last-used dates.
- Signature counters are often zero for synced passkeys; do not reject on that.
- Use conditional UI (`autocomplete="username webauthn"`) so passkeys appear in autofill, and offer creation right after a successful login.
- Passkeys protect login only. Session theft by endpoint malware still works, and an unchanged email-only recovery path removes most of the gain.

## Recovery, step-up and QR login

**Recovery** is an alternative login, so rate it by the same standard. Offer: a second passkey, single-use recovery codes (stored hashed), verified email *plus* a waiting period with notification for valuable accounts, and support with identity proofing for the rest. Help-desk social engineering is a leading route into companies, so require a callback or manager approval for admin resets.

Reset links: 128+ random bits, stored hashed, single use, under an hour, revoke other sessions after the change, and use a configured hostname rather than the request `Host` header.

**Step-up**: record when and how the user authenticated (`auth_time`, method). Require a fresh strong factor for payout changes, key creation, MFA changes and exports.

**QR login** (signing in on a desktop using a phone that is already logged in): the desktop shows a random, 1 to 2 minute, single-use login ID; the logged-in phone scans, shows the requesting device and place, and confirms; the desktop, polling with a *separate* secret, gets its session. The ID in the code must not itself be a credential. Attackers can send their own QR to a victim, so the confirm screen matters, and passkey cross-device login (which checks Bluetooth proximity) is stronger.

**Edge scale**: [Twitch](https://blog.twitch.tv/en/2019/03/15/how-twitch-addresses-scalability-and-authentication/) (2019, a short recap of a talk) gives two lessons.

- *Validate once at the edge.* The browser holds a long-lived opaque token in a cookie. The API exchanges it for a short-lived JWT with user ID and scopes, and downstream services check that signature locally. So the token service gets about one call per request instead of one per service touched. This is the "opaque outside, JWT inside" design in `tokens.md`.
- *The login form is part of login performance.* It needed five round trips and over 150 KB, up to 10 s in some Asia-Pacific countries. Building the form into the main page and lazy loading heavy assets cut median load from 4.1 s to 0.2 s.

## Password managers

A good manager is an end-to-end encrypted key-value store: the server never has what is needed to read vaults.

1Password-style design, in outline:

1. The user has an account password; the client generates a random 128-bit **Secret Key** that never goes to the server.
2. Two-secret key derivation (2SKD) stretches the password with a slow KDF and mixes in the Secret Key, giving an **unlock key** and separate authentication material.
3. The authentication material runs a password-authenticated exchange (**SRP**), so the server verifies without receiving the password.
4. The unlock key decrypts the user's **private key**, stored on the server only in encrypted form.
5. The private key opens **vault keys** (each random, encrypted to the user's public key), and a vault key encrypts items.

Sharing a vault means encrypting its key to another user's public key. Changing the password rewraps a few keys, not every item.

> Source correction: a source says the private key is generated from the unlock key and in turn generates vault keys. Each key is random; the upper key *encrypts* the lower one. This is envelope encryption, see `cryptography-keys.md`.

The Secret Key matters: without it, a stolen server copy can be guessed offline at the speed of the KDF, so weak master passwords fall. Remaining risks are endpoint malware, phishing the unlock, a malicious client update, unencrypted metadata, and forgetting the password with no recovery. Enterprises add group recovery keys, SSO unlock and offboarding.

**Syncing without a readable server.** Because the server cannot decrypt, clients must merge changes themselves. [Dropbox Passwords](https://dropbox.tech/application/dropbox-passwords-clock-skew-payload-sync-merge) (2022) first kept whichever item had the later timestamp, and a device with a slow clock lost newer edits. The fix is a three-way merge: each client also stores the *base*, the last payload it synced, and compares both sides with it. An item changed on one side only is taken with no look at the clock. Timestamps decide only when both sides changed the same item, where a wrong clock can still pick the loser. For passwords, keep the losing value in the item's history: overwriting the only copy locks the user out.

## Failure modes and monitoring

| Symptom | Likely cause | Fix |
|---|---|---|
| Random logouts after deploy | In-memory sessions or changed cookie signing key | Shared store; accept old and new key during rotation |
| Login loop | Cookie rejected: `Secure` over HTTP, `SameSite`, wrong domain, over 4 KB | Inspect browser cookie warnings |
| Login latency spike, CPU full | Hash cost plus attack traffic | Limit before hashing, bounded pool |
| Codes always "invalid" for some users | Clock drift | NTP on server, one-step tolerance, resync help |
| Passkeys unusable after domain move | RP ID changed | Keep the old RP ID, enrol again after fallback login |
| MFA on, accounts still taken | Session theft or weak recovery | Audit recovery, shorter admin sessions, device binding |

Monitor: login success ratio by method and client version, failures by reason, distinct accounts attempted per network, MFA enrolment and bypass rate, recovery volume, session store latency and evictions (an eviction is a logout), password hash p99.
