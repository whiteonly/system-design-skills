# Handling sensitive data

## Managing sensitive data end to end

Data you do not hold cannot leak. Work through these in order:

1. **Know**: inventory and classify, per field.
2. **Minimise**: do not collect it, or collect a coarser form (birth year, not date).
3. **Isolate**: move the sensitive part to few places.
4. **Protect**: encrypt, restrict, mask.
5. **Observe**: log and review access.
6. **Expire**: delete on schedule and on request, everywhere.

### Classification

| Class | Examples | Default handling |
|---|---|---|
| Public | Marketing pages | Integrity only |
| Internal | Roadmaps, metrics | SSO |
| Confidential | Names, emails, contracts, source code | Need to know, encrypted, access logged |
| Restricted | Health, government ID, card numbers, biometrics, credentials, precise location | Field encryption or tokenization, just-in-time access, separate store |

Four levels suffice; people ignore seven. Record the class in the schema (column tags, protobuf options) so that tools can enforce it: block an untagged column in review, mask automatically in the warehouse, redact in logs.

Combinations matter. Postcode, birth date and sex together single out many individuals although none is a name.

### Legal ground, for design purposes

This is orientation, not legal advice; confirm with counsel.

| Regime | Design consequences |
|---|---|
| GDPR (EU, similar UK) | Purpose and lawful basis per use, minimisation, access/erasure/portability requests, processor contracts, 72-hour notice to the authority for qualifying breaches |
| CCPA/CPRA (California) | Know, delete, correct, opt out of sale or sharing |
| HIPAA (US health) | Business associate agreements, access audit, minimum necessary |
| PCI DSS (cards) | Scope reduction; see `sd-payments-fintech` |
| Residency laws | Storage or processing location; includes logs, backups, support access |

Requests under these laws need engineering: an index from person to every place holding their data. Build it early.

## Encoding, encryption, hashing and tokenization

| | Reversible by | Protects | Example |
|---|---|---|---|
| Encoding | Anyone | Nothing; transport format | Base64, URL encoding |
| Encryption | Key holder | Confidentiality | AES-GCM |
| Hashing | Nobody directly, but guessable inputs can be found | Comparison | SHA-256, Argon2id |
| Tokenization | Whoever may call the vault | Confidentiality with scope reduction | `tok_8f2k...` for a card |
| Masking | Nobody, from the masked view | Display | `**** 1111` |

Common confusions: Base64 credentials in a config file are plaintext. Hashing an email, phone or national ID is not anonymisation: a national ID space of 10^9 values can be tried exhaustively in seconds. Use a keyed HMAC, and even that is pseudonymous while the key exists.

### Tokenization

Replace the value with a surrogate; the mapping lives in a small hardened **vault**.

```
App -> Vault.tokenize("4111 1111 1111 1111", policy=card) -> tok_live_9f3a..._1111
App stores the token; analytics, CRM and logs only see the token
Payment worker -> Vault.detokenize(tok, purpose=charge) -> value, logged
```

| Style | How | Trade-off |
|---|---|---|
| Random, vaulted | Lookup table | Strongest: no mathematical link. Vault is a scaling and availability point |
| Deterministic | Same input, same token | Allows joins and dedupe; reveals equality |
| Format-preserving (FF1) | Keyed encryption with the same shape | Fits legacy columns; it is encryption, so the key matters. Check current NIST status of FPE modes |
| Vaultless | Keyed tables | Lower latency; key compromise exposes all |

> Source correction: a token does not always exclude every part of the original. Card tokens often keep the last four digits (and sometimes the leading ones) on purpose. That is safe only if the remaining space stays large.

Against field encryption: ciphertext is still the sensitive data for anyone who can get the key, and often still in regulatory scope; tokens take whole systems out of scope. Costs are a network call, a tier-0 service, and vault backup. Sizing: 100 million tokens x 200 bytes = 20 GB, small. Detokenise rate is what to limit: a normal worker needs 50/s, so alert at 200/s and hard-stop at 500/s. Bulk detokenisation is precisely the breach.

## Desensitization, masking and anonymisation

| Technique | Use | Remaining risk |
|---|---|---|
| Static masking | Copies for test and support | Rare values and relations still identify |
| Dynamic masking | Per-role view at query time | Inference by filtering on the hidden column |
| Pseudonymisation | Analytics with stable IDs | Reversible with the key; still personal data under GDPR |
| Generalisation, k-anonymity | Releases of tables | Fails when a group shares the sensitive value; linkage |
| Differential privacy | Published statistics | Noise; needs a budget |
| Synthetic data | Development, demos | Can memorise outliers |

Truly anonymous means nobody can single out a person using reasonably available means. Row-level behavioural data hardly ever meets it, so call it pseudonymised and keep protecting it.

Prefer synthetic data in development. If production copies are unavoidable, mask in the production account *before* export.

> Source correction: one source says GCM stores ciphertext and keys separately so attackers cannot read data. GCM is a mode giving encryption plus integrity and says nothing about key location. Separation comes from key management: a KMS or HSM under different access control (`cryptography-keys.md`). The same source speaks of SSL for transport; use TLS 1.2 or 1.3. Passwords are hashed, not encrypted.

## Access to data

- Roles by purpose, not job title: `fraud-investigation-read`, expiring.
- People query a governed warehouse with masked columns, not production.
- Developers building a data product get access while building; it lapses at launch, and the job runs under its own identity.
- Raw access needs reason, approval, time limit, and session recording for restricted data.
- Egress is the control people forget: limit export size, block unmanaged destinations, watermark downloads.
- AI features: prompts, embeddings and traces are copies of the data. Apply the same class, tenant filter and retention, and check the provider's retention terms.

## Lifecycle, retention and erasure

Every dataset has an owner, purpose, class, location, retention and deletion method. No retention period means forever, which is a decision nobody made.

**Erasure in a distributed system** is a workflow:

1. Verify the requester; open a case with a deadline.
2. Look up the person in the data map; publish `user.erasure_requested`.
3. Each owning service deletes or anonymises and acknowledges.
4. Track acknowledgements; retry; escalate missing ones.
5. Keep minimal proof plus records under legal hold (invoices).
6. Re-apply erasures after any restore from backup.

Places that get missed: search indexes, caches, analytics tables, event logs, ML features and training sets, support tickets, vendor systems, email tools, exported CSVs.

**Crypto-shredding**: encrypt each person's data with their own key; destroying the key erases every copy, including immutable logs and backups. Requirements: keys never copied into backups that outlive the erasure, derived plaintext still deleted normally, and a key service sized for the load: 50 million users x 100 bytes is 5 GB, easily cached. Ask counsel whether it counts as erasure in your jurisdiction.

**Case: Padlock at Spotify** ([2018](https://labs.spotify.com/2018/09/18/scalable-user-privacy/)). With over a thousand services and petabytes of immutable datasets, two other plans were rejected. A delete endpoint in every service cannot be proven complete and does not reach datasets. A central store with tokens elsewhere could not serve every payload size and access pattern. So personal data may be stored only encrypted, with keys from one service.

| Design point | Detail |
|---|---|
| Key per user *and* data category | Opting out of targeted ads removes one key, not the account |
| Key per calling service | Derived from the user's root key and a secret of the service, so one leaked service exposes only its own data. Root keys never leave |
| Load | Built for 1 million lookups/s, over 99.9% reads. Target p99 under 15 ms, normally under 5 ms |
| Storage | Cassandra behind memcached. Reads at `LOCAL_ONE`, retried at `LOCAL_QUORUM` if the key is missing, so new sign-ups work at once |
| Availability | Target 99.95%, which is about 22 minutes a month. Three regions, and two separate deployments with their own caches, which helped when one cache returned corrupt data |
| Retries | None inside the service; callers decide, because queues at busy callers fill quickly |

The price is a service whose outage stops everything that touches personal data. Below a few dozen services, the erasure workflow above is simpler and easier to prove. Also remember that caches of keys delay the erasure, and that services sharing a user's data must exchange it by API, since their keys differ.

## Keeping personal data out of logs

Logs are the most common accidental store: broad access, long retention, shipped to vendors.

- Structured logging with an *allowlist* of fields; wrap sensitive types so `toString()` prints `[redacted]`.
- Scrub at the collector as a second net (pattern matching misses things).
- No request bodies by default; no secrets or emails in URLs, because URLs land in access logs, browser history and Referer.
- Scan samples weekly. When found, fix the emitter and purge.

## Sensitive data failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| PII in the error tracker | Exceptions carry request objects | Client-side scrub, allowlist |
| Test environment breached, real customers affected | Unmasked copies | Synthetic or masked data; block prod-to-dev snapshots |
| Erasure done, user reappears | Restore or upstream re-sync | Suppression list, replay erasures |
| Analyst exports whole customer table | Broad role, no egress limit | Row caps, alert on volume |
| Vault down stops checkout | Synchronous detokenise in hot path | Detokenise only at the last hop; replicas |

Monitor: records read per person per day against baseline, detokenise rate by caller, share of columns classified, datasets past retention, age of open erasure cases, public or cross-account exposure of stores.
