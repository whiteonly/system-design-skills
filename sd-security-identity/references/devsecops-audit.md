# DevSecOps, supply chain, audit and response

## What DevSecOps means in practice

Security work is done by the delivery team, continuously, with automation; the security team builds paved roads and handles what is hard. Buying scanners is not it: a tool that produces 4,000 findings nobody owns makes things worse.

| Concept | Concrete form |
|---|---|
| Threat modelling | Short model in the design doc when a boundary changes |
| Automated checks | Fast, few, blocking only on high confidence |
| CI/CD automation | Same path for all changes, including emergency ones |
| Infrastructure as code | Policy tests on plans; drift detection |
| Container security | Minimal images, admission rules, runtime detection |
| Secret management | Workload identity, scanning |
| Vulnerability management | Risk-based deadlines, owners, exceptions that expire |
| QA integration | Security cases in the normal test suite |
| Continuous monitoring | Security events with on-call response |
| Collaboration | Security champion per team; blameless reviews |

**Case: self-service security review.** [Slack](https://slack.engineering/moving-fast-and-securing-things-540e6c5ae58a) (2018) deployed about 100 times a day with engineering growing faster than security. Its open-source tool goSDL starts from a chat command:

1. The team answers a few risk questions (does this touch login, permissions, sensitive data?) and gets a risk level.
2. It ticks the components it uses, and receives a checklist for those only.
3. Two tickets open: the checklist for the team, and a review for security with the design, contacts and pull request. The risk level decides how deep security goes.

Finishing it is a launch requirement. Questions from developers and bug bounty reports feed back into the checklists. Valid bounty reports per month stayed about flat while features grew, though the article itself says other factors play a part. Limits: teams rate their own risk, so sample some "low" ratings; and a checklist does not find a flaw nobody thought to list. Turn an item into a lint rule or safe default as soon as you can.

## Pipeline controls by stage

| Stage | Control | Block? |
|---|---|---|
| Editor, pre-commit | Secret scan, linters | Yes for secrets |
| Pull request | Review by another person, SAST on the diff, dependency review, IaC policy | Yes for new critical, high-confidence issues |
| Build | Isolated ephemeral runner, pinned dependencies, SBOM, provenance, signing | Yes |
| Registry | Image scan, continuous rescan as new CVEs appear | Deploy gate by policy |
| Deploy | Admission verifies signature and policy | Yes |
| Staging | DAST, authorization matrix tests | Yes on regressions |
| Production | CSPM, runtime detection, bug bounty | Alerts |

Keep added pull-request time under about five minutes and false positives under roughly 10%, or people will route around the checks. Start new rules in warn mode; block only on *newly introduced* problems and burn down the backlog separately.

```yaml
permissions: {contents: read}          # default for the workflow
jobs:
  deploy:
    environment: production            # required reviewers
    permissions: {contents: read, id-token: write}
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@<full-commit-sha>        # tags can be moved
      with: {persist-credentials: false}
    - uses: aws-actions/configure-aws-credentials@<full-commit-sha>
      with:
        role-to-assume: arn:aws:iam::111122223333:role/deploy-orders
        aws-region: eu-west-1
    - run: ./deploy.sh
```

The cloud role's trust policy must check the token's `sub` (repository *and* environment or branch) and `aud`. A wildcard there lets any repository deploy.

**CI is production.** It holds the power to change production, yet often runs code from strangers. Never give secrets to workflows triggered by forks; avoid checking out untrusted code in privileged triggers; do not interpolate titles or branch names into shell; separate build runners from deploy runners.

## Software supply chain

| Risk | Control |
|---|---|
| Known-vulnerable dependency | Automated update PRs, reachability-based priority |
| Malicious new release | Lockfiles with hashes, a cooldown of some days before taking new versions, install scripts off |
| Dependency confusion | Scoped names, internal registry that never falls through to public for internal names |
| Typosquatting | Allowlist proxy, review of new dependencies |
| Compromised maintainer or CI action | Pin to digests, provenance verification |
| Tampered build | SLSA-style provenance, hermetic builds, sign with Sigstore/cosign |
| "Are we affected?" | SBOM per artefact (SPDX, CycloneDX), stored and searchable |

An SBOM is only useful if you can query it: the target is answering "which running services include library X below version Y" in minutes.

## Container and host security

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities: {drop: ["ALL"]}
  seccompProfile: {type: RuntimeDefault}
automountServiceAccountToken: false
```

- Distroless or minimal base; rebuild weekly to take patches, even with no code change.
- Enforce Kubernetes Pod Security Standards `restricted` with admission; no privileged pods, host paths or host network outside system namespaces.
- Mounting the Docker socket gives root on the host. Build images without it: rootless BuildKit or similar. See "Building images without root" below.
- Containers share a kernel. For untrusted code use gVisor, Kata or Firecracker microVMs.
- Runtime detection: a shell spawned in a web container, writes to binaries, unexpected outbound connections. See "Fleet-wide process and connection records" below.

### Building images without root

An image is only an archive, but `RUN` steps need a container, and starting one needs mounts and namespaces that normally belong to root. [Kinvolk](https://kinvolk.io/blog/2018/04/towards-unprivileged-container-builds/) (2018) explains the way out: an ordinary user may create a *user namespace*, is root only inside it, and can then create the other namespaces. Being root there gives no rights over the host.

Two obstacles matter when builds run inside Kubernetes. Container runtimes hide parts of `/proc`, and the kernel then refuses a fresh `/proc` mount in the nested container. And the default seccomp profile may block creating namespaces. That is why rootless builders often ask for relaxed settings on the build pod (recalled).

> Source correction: the article lists overlay filesystems as impossible without root. Kernels from 5.11 allow that mount inside a user namespace (recalled, check your distribution).

Unprivileged user namespaces also expose more kernel code to attackers, and some distributions restrict them. So for builds submitted by strangers, use a throwaway VM per build and treat rootless as a second layer.

### Fleet-wide process and connection records

The useful question is "which process and user opened this connection?". Network taps cannot answer it; the kernel can. [Slack](https://slack.engineering/syscall-auditing-at-scale-e6a3ca8ac1b8) (2016) used the Linux audit subsystem with its own reader, go-audit, which turns the multi-line events into JSON and ships them off the host at once. About 5,500 instances produced hundreds of gigabytes a day; at 300 GB that is roughly 55 MB per host.

- **Filter centrally, not on the host.** Rules on the machine tell an intruder what you watch, and a rule for `curl` misses every other way to download. Central data also lets you test a new rule on history.
- Start with `execve` and `connect`. Add file watches on a few sensitive paths.
- Spool to disk when the collector is away, and leave spare capacity, because flooding the log pipeline is a way to hide.
- Treat silence as an alarm: generate a known event on each host and page if it does not arrive.
- Command lines contain secrets and personal data. Restrict access and set retention.

Today the same data usually comes from eBPF agents such as Falco or Tetragon (recalled), which add container and pod identity. The article's objection that Sysdig needs a kernel module dates from before that.

## Vulnerability management

CVSS alone ranks badly, since most high scores are never exploited. Combine: known exploitation (CISA KEV list), exploit likelihood (EPSS), exposure to the internet, reachability of the code, and asset value.

| Priority | Example rule | Fix within |
|---|---|---|
| P0 | Exploited in the wild and internet-facing | 24 to 48 hours |
| P1 | Critical, reachable, sensitive data | 7 days |
| P2 | High, internal | 30 days |
| P3 | Rest | 90 days, or by routine rebuild |

These periods are typical starting points; contracts and regulators may set stricter ones. Exceptions need owner, compensating control and expiry. Best leverage: make the update cheap (tests, canary, rollback) so patching becomes routine. Publish `security.txt` and a disclosure policy so that finders can reach you. [Lyft's automation](https://eng.lyft.com/improving-web-vulnerability-management-through-automation-2631570d8415) addresses the web side.

## Audit logging

Audit logs answer *who did what to which object, when, from where, on whose behalf, and was it allowed*. They differ from debug logs: complete rather than sampled, immutable, long-lived, access controlled.

```json
{"id":"01JG...","time":"2026-12-26T10:15:03.120Z","tenant":"t_42",
 "actor":{"type":"user","id":"u_7","session":"s_h91","impersonator":null},
 "action":"invoice.refund","target":{"type":"invoice","id":"inv_881"},
 "result":"allowed","policy_version":"p118","ip":"203.0.113.9",
 "request_id":"r_5c","changes":{"status":["paid","refunded"]},"reason":"ticket 5512"}
```

**Must log**: logins and failures, factor and password changes, permission grants, key and token creation, admin and support actions, reads of restricted data, exports, policy and configuration changes, and any change to logging itself. **Never log**: secrets, tokens, full card numbers, passwords (including failed ones, which are often the right one mistyped).

**Delivery**: if losing an event is unacceptable, write it in the same transaction as the change through an outbox. If the audit sink fails, decide per action: block (money, admin) or queue durably (the rest).

**Tamper resistance**: ship at once to a separate account; append-only credentials; object lock with a retention period; hash chain with periodic signed checkpoints if you must prove integrity:

```
h[i] = SHA256(h[i-1] || canonical(event[i]))      publish h[n] hourly elsewhere
```

A chain in the same database, writable by the same admin, proves nothing, since it can be recomputed; the external checkpoint is what counts.

**Sizing**: 2,000 events/s x 1 KB = 2 MB/s = 173 GB/day, or 63 TB/year raw. Keep 90 days hot and the rest compressed in object storage.

Customers will want their own audit view and an export (SIEM stream); design the tenant ID in from the beginning.

## Compliance evidence

Map one control to many frameworks (SOC 2, ISO 27001, PCI, HIPAA), and gather evidence from systems instead of screenshots: branch protection from the API, access reviews from the IdP, encryption from cloud config. Treat failed evidence checks as alerts. Policies must describe what you do; a stricter paper rule you do not follow is itself a finding.

## Detection

Begin from a small set of high-signal alerts, each with a runbook:

- Break-glass or root account used; new administrator; MFA removed from an administrator.
- Audit logging stopped or retention changed.
- Workload credentials used from outside your network ([Netflix's method](https://medium.com/netflix-techblog/netflix-cloud-security-detecting-credential-compromise-in-aws-9493d6fd373a)).
- Honeytokens touched: fake keys, records or hostnames with no legitimate use, thus almost no false positives.
- Bulk reads or exports beyond a person's baseline.
- Refresh token reuse; one session from two continents.
- Bucket or database made public.

Write detections as code with tests and replayed samples. Track precision: an alert that is false 95% of the time is off, whatever the dashboard says. Test the full chain quarterly by performing the action and timing the page.

## Incident response

Prepare: roles (incident lead, technical lead, communications, legal), out-of-band chat, contact list, retained forensics help, rehearsed key rotation.

1. **Detect and declare** early. Record a timeline from the first minute.
2. **Scope** before you act, if damage is not ongoing: evicting one foothold warns the intruder about the rest. If data is leaving now, contain at once.
3. **Contain**: isolate the host by network policy *without powering it off* (memory is evidence), revoke sessions and keys, block egress.
4. **Preserve**: snapshots, logs copied to locked storage, chain of custody.
5. **Eradicate**: rebuild from known-good images rather than cleaning. Rotate every secret the attacker could have reached.
6. **Recover** in stages with heightened watch.
7. **Notify**: legal deadlines may start at awareness (72 hours to the authority under GDPR for qualifying breaches). Involve counsel on day one.
8. **Learn**: blameless review, tracked actions, new detection.

Finding which of thousands of instances differs from its peers is the idea behind [Diffy at Netflix](https://medium.com/netflix-techblog/netflix-sirt-releases-diffy-a-differencing-engine-for-digital-forensics-in-the-cloud-37b71abd2698). General incident practice is in `sd-reliability`.

### Containment levers to have ready

| Lever | Target time |
|---|---|
| Kill all sessions of a user | Seconds |
| Kill all sessions of everyone | Minutes, tested for the login surge that follows |
| Disable a vendor or OAuth client | Minutes |
| Rotate a signing key | Under an hour |
| Rotate all secrets of one service | Hours |
| Isolate a workload | Minutes |

If a lever has never been pulled in a drill, assume it does not work.

## Programme failure modes and metrics

| Symptom | Cause | Fix |
|---|---|---|
| Same bug class returns | Instances fixed, not classes | Safe API plus lint ban |
| Scanner backlog grows | No owners, no prioritisation | Route by code owner, KEV/EPSS, close by age policy |
| Teams bypass the pipeline | Slow or noisy gates | Measure gate time; demote noisy rules |
| Breach found by a customer | Logs exist, nobody alerted | Detection tests |
| Logs gone when needed | Short retention or attacker deleted them | Separate account, object lock |

Useful numbers: time to remediate by priority, share of services on the paved road, percentage of workloads with static credentials (drive to zero), time to revoke in drills, mean time to detect, standing privileged users. Avoid counting raw vulnerabilities; it rewards less scanning.

Go further: NIST SP 800-61r3 (incident response), SP 800-218 (SSDF), SLSA and Sigstore documentation, MITRE ATT&CK for coverage, Google's free book "Building Secure and Reliable Systems".
