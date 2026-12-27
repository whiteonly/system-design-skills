# Cryptography, keys and secrets

## Choosing a primitive

| Goal | Use | Not |
|---|---|---|
| Encrypt data | AES-256-GCM, ChaCha20-Poly1305, XChaCha20-Poly1305 | ECB, CBC without a MAC, home-made combinations |
| Encrypt many messages without nonce worry | XChaCha20-Poly1305 or AES-GCM-SIV | Random 96-bit nonces beyond the limit below |
| Integrity between parties sharing a key | HMAC-SHA-256 | `SHA256(key + msg)`, open to length extension |
| Signature | Ed25519, ECDSA P-256, RSA-PSS | RSA PKCS#1 v1.5 in new designs |
| Encrypt to a public key | HPKE, libsodium sealed box, age | Raw RSA |
| Key agreement | X25519, hybrid with ML-KEM | Static keys without forward secrecy |
| Password storage | Argon2id | Any fast hash |
| Key from a strong secret | HKDF | Argon2 is unnecessary |
| Random values | OS generator (`secrets`, `crypto.randomBytes`) | `Math.random`, timestamps |

Use a library that hides choices (libsodium, Google Tink, AWS Encryption SDK). Compare secrets with a constant-time function.

## Symmetric and asymmetric encryption

**Symmetric**: one key encrypts and decrypts. Gigabytes per second, any size. The problem is getting the key to both sides: `n` parties needing pairwise secrecy require `n(n-1)/2` keys, so 100 parties need 4,950.

**Asymmetric**: a public key anyone may have, a private key that stays put. Solves distribution and enables signatures, needs 100 pairs for those 100 parties, but is slow and handles only small inputs.

Real systems are **hybrid**: public-key cryptography establishes or wraps a random symmetric key, which encrypts the data. TLS, SSH, PGP, age and envelope encryption all do this.

> Source correction: asymmetric encryption is not "more secure" than symmetric. They solve different problems. A 256-bit symmetric key is stronger than a 2048-bit RSA key (about 112-bit strength), and large quantum computers would break RSA and elliptic curves while only weakening AES. What asymmetric gives is easier key distribution. "Public key encrypts, private key decrypts" is also only half: for signatures the private key signs and the public key verifies.

### Authenticated encryption and nonces

AEAD returns ciphertext plus a tag; decryption fails if anything changed. It also takes **associated data** (AAD): not encrypted, but bound. Put the tenant, record ID and column in AAD so a ciphertext copied to another row fails to decrypt.

With GCM, repeating a nonce under one key reveals relations between plaintexts and permits forgery. NIST limits random 96-bit nonces to 2^32 messages per key. At 10,000 encryptions/s that is 4.29 x 10^9 / 10^4 = 429,000 s, or about 5 days. So use many data keys, not one.

## Digital signatures

A signature proves that the holder of a private key approved exactly these bytes, to anyone with the public key.

1. Alice generates a key pair and gets her public key to John by a trusted route (certificate, known directory).
2. She runs `sig = Sign(private_key, document)`. Internally the document is hashed and the hash goes through the signature mathematics.
3. She sends the document and `sig`.
4. John *recomputes* the hash himself, inside `Verify(public_key, document, sig)`, which returns true or false.

> Source correction: sources describe signing as encrypting the hash with the private key and the recipient extracting the original hash. That loosely fits textbook RSA only; ECDSA and Ed25519 have no such decryption step. The recipient never trusts a transmitted hash: it always computes its own. Signatures also do not identify a person by themselves; the binding of key to person comes from a certificate or registration.

| | MAC (HMAC) | Signature |
|---|---|---|
| Keys | Shared | Private / public |
| Who can verify | Key holders, who can also create | Anyone |
| Non-repudiation | No | Supports it, if key custody is sound |
| Speed | Very fast | Slower |

Practice: sign the raw bytes you send, not re-serialised JSON (or use a canonical form such as RFC 8785). Include purpose, timestamp and audience to prevent replay and cross-protocol reuse. Verify before parsing. Use separate keys for signing and encryption. For long-lived documents add a trusted timestamp, so the signature stays meaningful after the certificate expires.

In e-signature law, a digital signature is the technical mechanism; legal weight depends on jurisdiction and identity proofing (for example qualified signatures under eIDAS in the EU).

### Webhook signing example

```python
import hmac, hashlib, time

def verify(secret: bytes, body: bytes, ts: str, sig_hex: str) -> bool:
    if abs(time.time() - int(ts)) > 300:
        return False
    want = hmac.new(secret, ts.encode() + b"." + body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(want, sig_hex)
```

Accept two secrets at once so rotation needs no downtime, and deduplicate by event ID within the window.

## Encryption at rest: which layer

| Layer | Defends against | Does not defend against |
|---|---|---|
| Disk or volume | Stolen or discarded media | Anyone with a running system |
| Database TDE, bucket encryption | Stolen files and backups | Database users, the app, SQL injection |
| Application or field level | Database admins, leaked dumps, over-broad queries | Compromised application |
| Client-side / end-to-end | The operator too | Endpoint compromise; you lose search and recovery |

Turn on the first two everywhere since they are nearly free; add field level for the small set of truly sensitive columns.

**Searching encrypted fields**: store a *blind index*, `HMAC(index_key, normalise(value))`, for equality. It reveals equal values and, for low-entropy data, frequency. Ranges and substrings need specialised schemes with more leakage; often tokenization or a separate restricted store is simpler.

## Envelope encryption and KMS

```
Root key (HSM, never leaves)
  -> KEK / customer master key (in KMS)
     -> DEK, random per object, tenant or file, stored encrypted beside the data
        -> data
```

Encrypt: get a random DEK (plaintext and wrapped), encrypt locally, store `{wrapped_dek, kek_id, nonce, ciphertext, tag}`, wipe the DEK. Decrypt: ask KMS to unwrap, decrypt locally.

Why: bulk data never goes to the KMS; rotating the KEK rewraps small keys; access is a KMS policy with a log entry; deleting a DEK destroys its data.

**DEK granularity**

| Per | Rotation and blast radius | KMS load |
|---|---|---|
| Table | Poor | Tiny |
| Tenant | Good; enables customer-managed keys and crypto-shredding | Low |
| Object or row | Best | High, needs caching |

**Sizing**: 5,000 reads/s each calling KMS is 1.296 x 10^10 calls in 30 days. At $0.03 per 10,000 (AWS KMS symmetric list price, check current) that is $38,880 a month, and may hit the regional request quota. Cache DEKs in memory for 5 minutes: 50 hosts x 1,000 active tenants / 300 s = 167 calls/s, about $1,296 a month. The trade: a revoked key keeps working for up to 5 minutes, and plaintext DEKs live in memory.

**KMS outage** means no uncached decryption. Use multi-region keys, a bounded cache, and test it. Key deletion is irreversible data loss: enforce a waiting period and alarms, and deny deletion organisation-wide.

**Customer-managed keys (BYOK/EKM)**: enterprise customers hold the KEK in their own KMS and can revoke. Plan for revocation as a normal state: caches expire, background jobs and search indexes stop, errors are clear.

**Case: customer-held keys at Slack** ([2019](https://slack.engineering/engineering-dive-into-slack-enterprise-key-management-1fce471b178c)). End-to-end encryption would have cost features such as search; keys held by Slack would not give customers control. So the customer's key stays in the customer's AWS KMS, and an isolated service that nobody can log in to does all encryption.

- **Data keys follow the business scope.** A message key is bound to organisation, workspace, channel and *hour* through the KMS encryption context. The customer can therefore revoke one channel for one day by policy, and data keys change hourly by design. Files use organisation and file.
- **Scope becomes part of the data model.** Moving a channel to another workspace means decrypting and re-encrypting its messages.
- **Cache of five minutes, in memory only.** It keeps latency and KMS quotas in check, and is also the revocation delay.
- **Search**: each customer's index sits on its own filesystem encrypted at organisation scope, and access is rechecked every five minutes. So revoking one channel does not by itself remove its text from the index (my inference; the article does not discuss it).
- **Two logs**: the customer's CloudTrail shows KMS calls only, so Slack also sends its own log of cache hits with the reason for each use.
- Cache the negative answer too ("this workspace has no customer key"), since every message asks.

What it does not do: while access is granted, the provider can still read the data. It gives control and evidence, not secrecy from the provider.

## Key lifecycle and rotation

Generate -> distribute -> use -> rotate -> retire (decrypt only) -> destroy. Each key has an owner, purpose, algorithm, location and rotation date in an inventory.

Rotation that works, for any key type:

1. Give every ciphertext or token a **key version**.
2. Readers accept old and new.
3. Writers switch to new.
4. Re-encrypt or wait for expiry.
5. Confirm zero use of the old version *by metric*, then disable, then delete later.

KMS automatic rotation changes key material for new wraps; it does not re-encrypt existing data. If a DEK or plaintext leaked, you must re-encrypt.

**Split control for the most valuable keys.** Require several people: *M-of-N* quorum in an HSM, or Shamir secret sharing, where any 3 of 5 shares rebuild the key and 2 reveal nothing. Separate roles, such as requester, key custodian and auditor. Prefer M-of-N over needing *all* holders, since one lost share would be permanent loss. Threshold signatures (MPC) sign without ever assembling the key, used in cryptocurrency custody; compare [Coinbase's infrastructure](https://engineering.coinbase.com/how-coinbase-builds-secure-infrastructure-to-store-bitcoin-in-the-cloud-30a6504e40ba).

## Secrets management

Best secret: none. Order of preference:

1. **Workload identity**: cloud role, Kubernetes projected token, SPIFFE. CI uses OIDC federation.
2. **Dynamic secrets**: Vault or similar creates a database user for an hour, then removes it.
3. **Static secret in a manager** (Vault, AWS/GCP/Azure services) with automatic rotation.
4. Encrypted in git (SOPS, Sealed Secrets) for small teams.

Never: plaintext in git, images, tickets, chat, or CI logs.

| Delivery | Note |
|---|---|
| Fetched at runtime by SDK | Rotates without restart; app depends on the manager at start, so cache |
| File on tmpfs from sidecar or CSI driver | Good default; app must watch the file |
| Environment variable | Easy, but inherited by child processes, shown in crash dumps, fixed until restart |

Kubernetes `Secret` objects are only base64 in the API. Enable etcd encryption with a KMS provider and restrict `get`/`list` on secrets; anyone who can create pods in a namespace can read its secrets.

### Inside a secrets manager: Vault

Why move beyond config files, environment variables and Kubernetes Secrets? Mainly because of **shared credentials**. When five services use one database password, a leak in one exposes all, rotation needs five coordinated deploys, and the database log cannot say which service ran a query. Give each service its own identity first; the tool comes second. The outline below follows a [December 2026 guide to HashiCorp Vault](https://newsletter.systemdesign.one/p/hashicorp-vault-explained) (public part); the operating advice is mine.

| Part | Job | Design consequence |
|---|---|---|
| Auth method | proves the caller: Kubernetes service account token, AWS identity, or AppRole (RoleID + SecretID) | prefer platform identity; an AppRole SecretID is itself a secret you must deliver |
| Token and policy | the proven caller gets a token limited to certain paths | one policy per service; no wildcard paths |
| Secrets engine | mounted at a path; stores (KV) or generates (database) | the path decides who may ask for what |
| Lease | lifetime of a generated secret | renew before expiry; revoke by lease in an incident |
| Barrier | encrypts everything before it reaches storage | a stolen storage backup is useless without the keys |
| Seal | after a restart Vault cannot decrypt until unsealed | see below |

**Unsealing** is the part that causes outages. *Manual*: operators enter Shamir shares until the threshold is met, so a restart at 03:00 needs several people. *Auto-unseal*: a cloud KMS or HSM does it, which suits most teams but makes that KMS a hard dependency of every restart. Rehearse a full cold start either way. Unsealed does not mean open: callers still need identity and policy.

**Static or generated:**
- *KV v1* overwrites. *KV v2* keeps versions, so a bad update can be undone. Neither changes the key at the provider: updating an API key in Vault rotates nothing by itself.
- *Database engine*: each request creates a new database user with the role's permissions and an expiry. Leaks age out and every query has a name on it.

Before using generated database users, check:
- **Pools**: a connection may outlive the lease that made its user, or be cut when the user is dropped. Set the pool's maximum connection age below the lease lifetime, and fetch new credentials before the old end.
- **Outage length**: with a 1 h lease renewed at half time, Vault can be away for about 30 minutes before the first service loses its database. Choose the lease with that in mind.
- **Restart storms**: 300 pods starting together means 300 logins and 300 `CREATE USER` statements.

> Source correction: the guide calls Vault open source. Since August 2023 new versions are under the Business Source License, and OpenBao is the open-source fork (recalled; check the terms if you build a product on it).

For scale, the guide counts over 543,000 working credentials exposed in public GitHub repositories in 2026, and says the US agency CISA had cloud credentials sitting in one for months. Assume leaks happen, and design for quick revocation.

**API keys you issue**: `prefix_live_<random 32 bytes>_<checksum>`; show once; store SHA-256; keep scopes, expiry, last used. The prefix lets scanners recognise leaks. A fast hash is right here since 256 random bits cannot be guessed.

**Database password rotation without downtime**: two users alternate. Change the idle one, deploy it, verify that the old has no connections, then change the old.

### When a secret leaks

1. **Revoke or rotate first.** Do not begin with rewriting git history; clones and scanners already have it.
2. If rotation takes long, restrict: source IPs, scopes.
3. Search logs for use since the leak date, not since discovery.
4. Check what the secret could *create* (users, keys, forwarding rules) and remove it.
5. Fix the cause: pre-commit and server-side scanning, and replace with workload identity.

Detection example: credentials issued to a cloud instance being used from elsewhere, the subject of [Netflix's post on credential compromise](https://medium.com/netflix-techblog/netflix-cloud-security-detecting-credential-compromise-in-aws-9493d6fd373a).

## Cryptography failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| Decryption failures after deploy | AAD or encoding changed; wrong key version | Version the envelope format |
| Old backups unreadable | Key destroyed early | Tie key retention to backup retention |
| Latency spike everywhere | KMS throttling | DEK cache, jitter, quota increase |
| Connection storms at rotation | All clients restart together | Two-user rotation, gradual reload |
| Outage at boot | Secret manager unreachable | Last-good encrypted cache, break dependency loops (the manager must not need itself) |
| Rotation never done | Fear | Rehearse quarterly in production |

Monitor: KMS calls, throttles and denies by principal; decrypts outside normal hours or volume; keys and secrets past rotation date; use of retired versions; secret scanner findings and time to revoke.

Go further: NIST SP 800-57 (key management), 800-38D (GCM); "Cryptographic Right Answers" style guides for choices; Tink and Vault source.
