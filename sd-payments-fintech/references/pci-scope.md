# PCI DSS scope reduction

Not legal or audit advice: the acquirer and a QSA decide what applies. Current version at writing: v4.0.1, with the once future-dated requirements in force since 31 March 2025.

## What puts a system in scope

Any system that **stores, processes or transmits** cardholder data, plus anything **connected to it or able to affect its security** (identity provider, CI/CD, monitoring agents, jump hosts). The surest control is not touching card data.

| Data | Store after authorisation? |
|---|---|
| PAN | Yes, if needed and rendered unreadable |
| Name, expiry, service code | Yes, protected with the PAN |
| CVV/CVC, full track or chip-equivalent, PIN block | **Never**, even encrypted (issuers have limited exceptions) |
| First 6-8 + last 4 | Display truncation is allowed within brand rules; do not combine with a hash of the same PAN |
| PSP token | Generally out of scope if it cannot be turned back into a PAN in your environment |

An unkeyed hash of a PAN is not protection. Knowing the BIN (6 digits) and last 4 of a 16-digit number leaves 6 digits, and the Luhn check cuts 1,000,000 candidates to 100,000: instantly searchable. v4 requires keyed hashing for this use.

## Integration options and scope

| Option | Card data path | Typical self-assessment | Trade-off |
|---|---|---|---|
| Redirect to hosted page | Customer -> PSP | SAQ A | Least control over look and flow |
| PSP iframes / hosted fields | iframe -> PSP | SAQ A if eligibility criteria are met | Best default for most sites |
| Your form, JavaScript posts direct to PSP | Your page -> PSP | SAQ A-EP | Your page's scripts can steal data |
| Your server receives the PAN | You | SAQ D | Hundreds of requirements; needs a strong reason |
| Validated P2PE terminals (in store) | Encrypted at the reader | SAQ P2PE | Terminal inventory duties |

Service providers and the largest merchants (commonly above 6 million transactions a year per brand) need a formal assessment and report.

**Mobile apps** follow the same idea. In [Uber's case](https://newsletter.systemdesign.one/p/payment-system-design) (2026, public part; the title gives 30 million transactions a day, about 347/s on average) the provider's SDK inside the app collects the card and sends it straight to the provider together with context such as the account. The app and Uber's servers only see a reusable token tied to that merchant. Do not log SDK screens, block screenshots of the card form, and keep the SDK current.

**Source correction**: the article calls a stolen token useless. It is useless to *another* merchant. Someone who also has your API key, or has taken over the customer's account in your app, can charge it. So protect provider keys as you would card data, bind each token to its customer on the server, and ask for step-up on a new device or an unusual amount.

**Scripts on payment pages.** Skimming code injected through a tag manager or third party (Magecart) is the main threat to e-commerce. Requirements 6.4.3 (authorise, justify and verify the integrity of scripts) and 11.6.1 (detect changes to headers and scripts) address it. SAQ A no longer lists them but instead requires confirming that the site is not susceptible to script attacks affecting the payment; [FAQ 1588](https://www.pcisecuritystandards.org/faqs/1588/) explains ways to meet that, and related guidance was reported revised in August 2026, so check the text. Practical: a separate minimal checkout page, no marketing tags, strict Content Security Policy, subresource integrity where the script is stable, and change alerts.

## Building a card vault

Justified when you need PSP portability, multi-PSP routing without network tokens, or you are the PSP. Otherwise use a vendor vault or network tokens.

```
browser iframe (vault origin) -> tokenisation API -> [vault: isolated account + network]
                                                      | KMS/HSM: KEK wraps DEKs
app services see only tok_...                         | detokenise proxy -> PSP (egress allowlist)
```

- Separate cloud account, separate network, separate deployment pipeline and on-call access. No shared admin plane if you can avoid it.
- Tokens are random, not derived from the PAN. For "is this the same card?" use HMAC-SHA-256 with a key held in an HSM/KMS, in a dedicated fingerprint column.
- Envelope encryption: a data key per record or small group, wrapped by a KMS key. Bind token ID as associated data (AES-GCM) so ciphertexts cannot be swapped between rows. Rotating the wrapping key rewraps data keys without re-encrypting everything.
- **Proxy instead of detokenise**: services send a request template with the token, and the vault inserts the PAN on the way to an allow-listed PSP host. No application ever receives a PAN.
- Per-caller rate limits and anomaly alerts on token use: bulk detokenisation is what a breach looks like.
- CVV lives in memory only, with a short time limit, deleted after authorisation; never in queues, logs or dumps.
- Availability: the vault is on the critical path of every card payment, so replicate it across zones and rehearse key-service failure.

## Accidental scope

PANs leak into: request logs, APM traces, error trackers, support chat and email, call recordings, analytics events, database backups, screenshots and spreadsheets.

- Log allow-listed fields rather than redacting deny-listed ones.
- Scan logs, buckets and tickets for 13-19 digit runs that pass Luhn (one random number in ten passes, so also check the BIN).
- Reject PAN-like input in free-text fields at the edge.
- When found: treat as an incident, purge including backups within policy, fix the source.
- Test with published test card numbers only. Never copy production data to staging.

## PCI operations and monitoring

Evidence that auditors want is continuous: quarterly external scans by an approved vendor, penetration and segmentation tests, access reviews, key inventory and rotation, 12 months of logs with 3 readily available, a data-flow diagram that matches reality. Alert on: new egress destinations from the vault, detokenise rate per caller, script or header changes on checkout, any new asset in the cardholder network, Luhn hits in logs.

Mistakes: believing that using a PSP removes PCI obligations (it reduces them; you still validate yearly); treating encryption alone as taking data out of scope while you hold the keys; an in-scope laptop used for "just one" manual card entry; forgetting that phone orders put the call centre in scope. General security controls: `sd-security-identity`.
