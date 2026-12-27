# Threat modelling and secure design

## Security basics and principles

Security preserves **confidentiality** (only the right parties read), **integrity** (only the right parties change) and **availability** (it works when needed). Two more matter in practice: **authenticity** (who did it) and **accountability** (we can show who did it).

The three goals trade against each other. Failing closed protects confidentiality and harms availability; more replicas help availability and widen the exposure of data. Say which one wins per asset: a payments ledger favours integrity, a status page availability.

Principles that decide real arguments:

| Principle | What it means in a design |
|---|---|
| Least privilege | Each identity gets only the actions and objects it needs, for only as long as it needs them |
| Defence in depth | Assume one control fails; the next must be of a different kind (query parameterisation *and* a database role that cannot drop tables) |
| Complete mediation | Every access is checked, including internal, batch and admin paths |
| Fail safe | An error in a check means deny, unless you decided otherwise in writing |
| Separation of duties | The person who writes the change does not solely approve it; the admin cannot erase the log |
| Economy of mechanism | One auth library, one policy point. Each duplicate drifts |
| Open design | Secrecy lives in keys, not in the algorithm or URL |
| Assume breach | Design for how far an attacker gets after the first foothold (blast radius) |

The minimum any system needs: encrypted transport and storage, parameterised queries, context-aware output encoding, least privilege, patched dependencies, MFA for anyone with power, and logs that leave the machine.

> Source correction: the primer suggests sanitising inputs to stop XSS and SQL injection. Input validation helps, but the actual fixes are output encoding for the target context and parameterised queries. See `web-risks.md`.

## Running a threat model

Four questions: What are we building? What can go wrong? What will we do about it? Did we do a good job?

A useful session takes 60 to 90 minutes with an engineer who knows the system, someone who will argue, and a diagram.

1. **Diagram** external entities, processes, data stores, flows. Draw trust boundaries as lines across flows.
2. **Enumerate** with STRIDE at each boundary crossing.
3. **Rank** by impact and likelihood. High/medium/low with a one-line reason is enough; false precision wastes the meeting.
4. **Decide** for each: mitigate, remove the feature, transfer, accept (named owner, review date).
5. **Turn mitigations into tickets and tests.** A threat model that does not change the backlog did nothing.
6. **Revisit on change**: new boundary, new data class, new third party, new admin capability.

| STRIDE | Violates | Typical control |
|---|---|---|
| Spoofing | Authenticity | MFA, mTLS, signed tokens with audience checks |
| Tampering | Integrity | AEAD, signatures, constraints, immutable storage |
| Repudiation | Accountability | Append-only audit log, signed actions |
| Information disclosure | Confidentiality | Object-level authorization, encryption, redaction |
| Denial of service | Availability | Quotas, rate limits, timeouts, autoscale with a cost cap |
| Elevation of privilege | Authorization | Least privilege, sandboxing, separate admin plane |

Alternatives: **LINDDUN** for privacy threats, **attack trees** for one valuable goal ("withdraw funds without the owner"), **PASTA** for a heavier risk-led process, **MITRE ATT&CK** to check detection coverage rather than design.

### Inventory the attack surface first

A threat model covers only what is on the diagram, and teams draw the login page and the public API. A [2026 glossary for engineers](https://newsletter.systemdesign.one/p/cybersecurity-fundamentals) (public part) lists what they forget: webhooks and third-party callbacks, upload flows, background jobs, message queues, and old features that nobody remembers. The surface grows a little each sprint, so no single review sees it happen.

Keep a list with one line per entry point: route or topic, who can reach it, authentication, data touched, owner, last used. Generate it where you can (gateway routes, DNS zone, load balancer listeners, queue subscriptions, OAuth clients), and compare it monthly with traffic logs.
- **In the logs but not on the list**: an unknown door. Find an owner this week.
- **On the list, no traffic for 90 days**: delete it. Removal is the only control that needs no maintenance.
- **New line in a release**: the trigger for a short threat model.

### Worked example: file upload and share

Flow: browser -> API -> object store -> scanner -> share link -> anonymous viewer.

| Boundary | Threat | Decision |
|---|---|---|
| Browser to API | User A requests B's file ID | Ownership or share check on every read; random IDs are a second layer only |
| Browser to object store | Presigned URL leaks through logs or Referer | 5 minute expiry, single object, `Referrer-Policy: no-referrer` |
| Upload content | HTML file runs script on our origin | Serve from a separate registrable domain, `Content-Disposition: attachment`, `nosniff` |
| Scanner | Malformed file exploits the parser | No network, no credentials, read-only root, disposable container |
| Share link | Guessing | 128 random bits, optional password, expiry, revocation |
| Admin console | Staff read private files | Break-glass role, reason required, alert and customer-visible log |

[BinaryAlert at Airbnb](https://medium.com/airbnb-engineering/binaryalert-real-time-serverless-malware-detection-ca44370c1b90) is a real system in the scanning part of such a flow.

### Abuse cases

Threats also come through features working as designed: referral fraud, invite spam, scraping, card testing, using your exporter to exfiltrate. For each feature write "as a dishonest user I want to..." and give it a limit, friction or detection.

## Common threats and first defences

| Threat | How it usually succeeds | First defences |
|---|---|---|
| Phishing | User approves or types secrets on a fake site | Passkeys or FIDO2 keys, which are bound to the origin |
| Credential stuffing | Reused passwords from other breaches | Breached password check, MFA, per-account and per-network limits |
| Malware and ransomware | Endpoint foothold, then over-broad access | EDR, patching, segmentation, offline or immutable backups |
| Insider misuse | Legitimate access, no review | Just-in-time access, separation of duties, audit |
| Supply chain | Malicious dependency or build step | Pinning, provenance, isolated builds |
| Cloud misconfiguration | Public bucket, wildcard role | Organisation-level deny policies, IaC checks |
| Leaked secret | Repo, log, laptop | Short-lived credentials, scanning, rehearsed rotation |
| Injection and broken access control | Application flaws | `web-risks.md` |
| DDoS | Volume or expensive requests | Upstream scrubbing, caching, cost-based limits |

Antivirus alone is signature matching; endpoint detection and response (EDR) adds behaviour and containment. Treat firewalls, antivirus and encryption as layers, none as the answer.

### Frameworks and what each is for

| Framework | Use it for |
|---|---|
| NIST CSF 2.0 (Govern, Identify, Protect, Detect, Respond, Recover) | Structuring a programme, talking to executives |
| CIS Controls | Prioritised practical list for a small team |
| ISO/IEC 27001 | Certifiable management system |
| SOC 2 | Attestation B2B customers ask for |
| OWASP Top 10 | Awareness only; too coarse to verify against |
| OWASP ASVS | Testable application requirements, pick level 1, 2 or 3 |
| NIST SSDF (SP 800-218) | Secure development practices |

Compliance shows that controls exist, not that they work against your threats.

## Network attacks by layer

Layer names help cover ground; attacks and fixes often span layers.

| OSI layer | Attacks | Mitigation |
|---|---|---|
| 7 Application | Phishing, injection, HTTP floods, malicious uploads | Secure code, WAF, per-user limits, phishing-resistant MFA |
| 6 Presentation | Parser bugs, unsafe deserialisation, format-string flaws, decompression bombs | Memory-safe parsers, schemas, size and depth limits |
| 5 Session | Hijacking, fixation, online guessing | Rotate session ID at login, TLS, cookie flags, throttling |
| 4 Transport | SYN floods, interception of plain protocols | SYN cookies, upstream scrubbing, TLS |
| 3 Network | IP spoofing, route hijack, reflection floods | Ingress filtering (BCP 38), RPKI route validation, anycast |
| 2 Data link | ARP spoofing, MAC flooding, VLAN hopping, rogue Wi-Fi | Dynamic ARP inspection, port security, 802.1X, no native VLAN on trunks |
| 1 Physical | Tapping, theft, tampering | Locked racks, disk encryption, tamper evidence |

In public cloud the provider covers layers 1 and 2 (ARP spoofing between tenants does not work on a virtual network). You still own identity, configuration, application code and data. TLS makes most layer 2 and 3 interception useless except for denial of service and traffic analysis, which is why "encrypt everything" pays so well.

## Secure system design checklist

Each line is a design question plus the reference that goes deeper.

| Area | Must be answered | File |
|---|---|---|
| Authentication | Which identities exist, how each proves itself, how each recovers | `authentication.md` |
| Authorization | Where is the decision, does it see the object, who can grant | `authorization.md` |
| Encryption | In transit on every hop, at rest, who holds keys | `cryptography-keys.md`, `tls-pki.md` |
| Vulnerability | How a flaw is found, ranked, fixed, by when | `devsecops-audit.md` |
| Audit and compliance | Which actions are logged, tamper resistance, retention | `devsecops-audit.md` |
| Network | What is reachable from where, egress included | `network-security.md` |
| Terminals (endpoints) | Managed device, disk encryption, patch level, admin rights | `network-security.md` |
| Emergency response | Who is called, how to revoke, preserve evidence | `devsecops-audit.md` |
| Containers | Non-root, minimal image, admission policy, isolation | `devsecops-audit.md` |
| API | Object checks, limits, schema validation, inventory of endpoints | `web-risks.md` |
| Third-party vendors | What data and access, how to cut off, breach notice terms | below |
| Disaster recovery | Backups isolated from production credentials, restore tested | below |

**Vendors.** Tier by data and access, not by spend. For the top tier: scoped credentials, SSO, a documented kill switch, exit plan. The common failure is an OAuth grant or API key to a vendor nobody remembers; for collecting and judging such grants see the Indeed case in `oauth-oidc.md`.

**Disaster recovery.** Attackers who hold production credentials also delete backups. Keep a copy in another account with separate administrators and object lock (retention even administrators cannot shorten), and include encryption keys and the IdP configuration in restore tests. A backup whose KMS key was deleted is random bytes.

## Distributed security at scale

What changes with hundreds of services, accounts and engineers:

- **Manual review does not keep up**, so security becomes paved roads (secure templates, libraries) plus automated detection of departure. Slack's self-service risk questionnaire and checklists are described in `devsecops-audit.md`.
- **Permissions only accumulate** unless something removes them. Usage-based removal: [Aardvark and Repokid at Netflix](https://medium.com/netflix-techblog/introducing-aardvark-and-repokid-53b081bf3a7e) (not opened) for AWS, and Yelp's expiry of unused access for any system with usage logs (`authorization.md`).
- **Perimeters dissolve**, so enforcement moves to each host or workload: LinkedIn's host firewall in `network-security.md`.
- **Accounts become the blast-radius unit**: [100 AWS accounts at Segment](https://segment.com/blog/secure-access-to-100-aws-accounts/).
- **High-value assets get their own regime**: [Coinbase's infrastructure for storing bitcoin](https://engineering.coinbase.com/how-coinbase-builds-secure-infrastructure-to-store-bitcoin-in-the-cloud-30a6504e40ba).

Central systems you now depend on (IdP, KMS, policy service, CA) become tier-0: their compromise is total and their outage is global. Give them the strictest access and a defined degraded mode.

## Failure modes of threat modelling itself

| Symptom | Cause | Fix |
|---|---|---|
| Hundreds of threats, none fixed | No ranking or owner | Take the top five, ticket them |
| Only outside attackers considered | Diagram stops at the edge | Add CI, admins, vendors, support tools |
| Out of date in months | One-off document | Trigger on design-change template, keep beside code |
| Reviews block delivery | Every change gets full review | Self-serve questionnaire, security joins only for new boundaries or data classes |

Monitor the practice with: share of new designs with a model, age of open high-risk items, and incidents whose cause was absent from the model (the most useful number).
