# Network security: firewalls, VPN, SSH, zero trust

Network controls reduce what is *reachable*. Identity controls decide what is *allowed*. You need both; reachability alone must never count as permission.

## Firewalls and their types

A firewall is a doorman with a list. Simple ones check the address on the envelope; smarter ones remember who went out and is expected back; the smartest open the parcel. It filters traffic between zones of differing trust.

| Type | Looks at | Strength | Limit |
|---|---|---|---|
| Packet filter (stateless) | Addresses, ports, protocol, per packet | Very fast, simple. AWS network ACLs | Return traffic must be permitted explicitly |
| Stateful inspection | The same plus connection table | Return traffic automatic. Security groups, nftables conntrack | Table can fill up |
| Circuit-level gateway | Validity of the TCP or session setup, relays it. SOCKS | Hides internal hosts | Blind to content |
| Application proxy | Full application protocol | Deep rules, caching, authentication | Latency; per-protocol support |
| Next generation (NGFW) | Application, user, IPS signatures, often TLS inspection | Consolidated | Cost; decrypting TLS creates a sensitive point |
| WAF | HTTP requests | Virtual patching, bot rules | Bypasses, false positives |
| Host firewall, eBPF policy | Per host or workload identity | Controls east-west traffic | Needs fleet management |

Hardware against software matters less today: cloud firewalls are software in the provider's fabric. The useful question is *where* it enforces: perimeter, subnet or workload.

## Firewall rule design and use cases

| Use | Example | Caution |
|---|---|---|
| Port | Public 443 only | A port does not guarantee the protocol inside |
| IP address | Partner range to partner API | IPs change, are shared, and prove little; combine with mTLS or tokens |
| Protocol | UDP 443 for HTTP/3; SSH is TCP 22 | Do not block all ICMP: "fragmentation needed" messages keep path MTU working, and IPv6 needs ICMPv6 |
| Time | Contractor access in office hours, maintenance windows | Time zones; prefer expiring access |
| Stateful | Allow established replies | Asymmetric routes break it |
| Application | Permit the video-call app, block peer-to-peer | Encrypted protocols hinder detection |

Principles: default deny inbound *and outbound*; refer to groups or identities rather than addresses; each rule has owner, reason and expiry; managed as code.

```hcl
resource "aws_vpc_security_group_ingress_rule" "db_from_app" {
  security_group_id            = aws_security_group.db.id
  referenced_security_group_id = aws_security_group.app.id   # identity, not CIDR
  from_port = 5432
  to_port   = 5432
  ip_protocol = "tcp"
  description = "orders app to orders db"
}
```

**Egress filtering** is the most neglected high-value rule: it breaks data theft and command channels after a compromise. Send outbound traffic through a proxy with an allowlist of domains. DNS is itself an exfiltration path, so use your resolver and block others.

**Connection tracking**: a table of 262,144 entries with 120 s of retained closed connections supports only about 2,184 new connections/s before drops (262,144 / 120). Raise limits, shorten timeouts, reuse connections.

## Segmentation

Layers: internet -> edge (CDN, WAF, load balancer) -> application (private) -> data (private, no internet route). Then split by environment, sensitivity and tenant where needed. Accounts or projects make stronger walls than subnets.

**Microsegmentation** applies policy per workload so that one compromised service cannot reach the others:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: orders-db, namespace: shop}
spec:
  podSelector: {matchLabels: {app: orders-db}}
  policyTypes: [Ingress, Egress]
  ingress:
  - from: [{podSelector: {matchLabels: {app: orders}}}]
    ports: [{port: 5432, protocol: TCP}]
  egress: []
```

NetworkPolicy does nothing unless the CNI enforces it, and Kubernetes permits everything until a policy selects the pod. Add a default-deny per namespace, remembering DNS egress for normal apps. Rollout: observe flows, generate policy, audit mode, enforce.

**Case: a firewall on every host.** [LinkedIn's distributed firewall](https://www.slideshare.net/MikeSvoboda/2017-lisa-linkedins-distributed-firewall-dfw) (conference slides, 2017) replaced the idea of moving machines into a DMZ. A flat leaf-spine network has no single point where all traffic passes, and central switches held tens of thousands of rules in limited hardware tables. So each Linux host builds its own small inbound rule set from the deployment inventory: a port opens only if a registered application owns it, and traffic between zones needs a rule in a central database. No blocked-attack figures are given. What is worth copying, on iptables or on eBPF:

| Choice | Why |
|---|---|
| Recompute the full rule set each run and converge to it | Manual changes and reboots repair themselves; no history to debug |
| Stable rules that refer to address sets, swapped atomically | A change of 100 addresses applies all at once or not at all |
| Reject with an ICMP error instead of dropping | The caller sees an immediate failure rather than a timeout |
| Empty "emergency" sets already present in the rules | On-call can open a port or isolate an application at once, without switching the firewall off |
| Canary per host, heartbeat from each agent, safeguards against mass lockout | A bad central push could cut off the whole fleet |

Two limits. It filters inbound only, to keep debugging on one machine, so it does not stop data leaving; you still need the egress control above. And host rules fall if the attacker gains root on that host, though the other hosts' rules still hold.

Not opened: [Palantir's use of Cilium](https://blog.palantir.com/hardening-palantirs-kubernetes-infrastructure-with-cilium-1c40d4c7ef0).

## How a VPN works

A VPN encapsulates packets, encrypts them, and sends them to a gateway that unwraps and forwards.

1. Client and gateway authenticate and agree keys.
2. A virtual interface receives packets by routing rule.
3. Each inner packet is encrypted into an outer packet addressed to the gateway.
4. The gateway decrypts, applies policy, forwards; for internet traffic it substitutes its own address (NAT).

**Protects** the path between you and the gateway, for example on hotel Wi-Fi or across the internet between sites. **Does not** give anonymity: the provider sees what the ISP saw, sites still identify you by login, cookies and fingerprint, and traffic past the gateway relies on TLS as usual.

> Source correction: anonymity is listed as an advantage. A VPN moves trust from the local network to the operator; it masks your IP from the destination, which is not anonymity.

Costs: added latency (detour), lower MTU, gateway capacity, blocking by some services.

## VPN types

By purpose:

| Type | Connects | Notes |
|---|---|---|
| Remote access | A person's device to a network | Full or split tunnel; require MFA and device checks |
| Site-to-site | Two networks | Static or BGP routes; build two tunnels |
| Cloud VPN | Data centre to VPC | Backup or alternative to a private circuit |
| Mesh overlay (Tailscale, Nebula, Netmaker) | Every node to every node | Direct peer paths, identity-based rules |
| Consumer | You to the internet through a provider | Privacy from local network, location change |
| MPLS / carrier VPN | Branches over a carrier | Separation, *not encryption* |

By protocol:

| Protocol | Layer | Character |
|---|---|---|
| IPsec/IKEv2 | L3 | Interoperable, hardware support; many knobs, NAT needs UDP 4500 |
| WireGuard | L3 | Small code, fixed modern cryptography, fast, UDP only; no user management built in |
| OpenVPN | L3/L2 over TLS | Flexible, can use TCP 443; slower |
| SSL VPN portals | App | Clientless; appliances of this class have had frequent serious vulnerabilities, so patch at once or replace |
| L2TP | L2 | No encryption itself, needs IPsec |
| PPTP | L2 | Broken, do not use |

```ini
# WireGuard peer, hub side
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <from secret store>
[Peer]
PublicKey = <laptop key>
AllowedIPs = 10.8.0.10/32     # both routing and source filter
```

MTU: WireGuard adds 60 bytes on IPv4 and 80 on IPv6, so 1500 - 80 = 1420 is the usual tunnel MTU. Symptom of a wrong value: small requests work, large ones hang. Clamp TCP MSS.

**Split tunnel** sends only corporate routes in, saving capacity; the machine is then on two networks at once. **Full tunnel** allows inspection at the cost of latency.

Weak point of remote access VPN: once inside, users can often reach everything. That leads to zero trust.

## How SSH works

SSH-2 (RFC 4251 to 4254) has three layers; SSH-1 is insecure and obsolete.

1. **Transport**: version exchange, algorithm negotiation, key agreement (Curve25519, or hybrid post-quantum in current OpenSSH). Server proves itself with its **host key**. Yields encryption and integrity.
2. **User authentication**: public key, certificate, password or keyboard-interactive. With a key, the client signs data that includes the session identifier, so the signature cannot be replayed elsewhere.
3. **Connection**: multiplexes channels (shell, exec, SFTP, port forwards) with per-channel flow control.

The first-connection prompt ("authenticity of host can't be established") is trust on first use. Accepting blindly forgoes protection against interception, and a later "host key changed" warning means rebuild or attack: check, do not just delete the line.

### SSH at scale

Copying public keys to servers fails: nobody removes them. Better, in rising order:

| Approach | Effect |
|---|---|
| Central key distribution | Removal possible |
| **SSH certificates**: a CA signs the user's key for hours, with principals and options; hosts trust the CA | No key copying, expiry solves offboarding, host certificates remove first-use prompts |
| Identity-aware access (AWS SSM Session Manager, Teleport, Google IAP, Tailscale SSH) | SSO, no inbound port, session recording |
| No SSH: immutable hosts, debug tooling, logs | Smallest surface |

```
# sshd_config
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
TrustedUserCAKeys /etc/ssh/user_ca.pub
AuthorizedPrincipalsFile /etc/ssh/principals/%u
AllowTcpForwarding no
MaxAuthTries 3
```

```bash
ssh-keygen -s user_ca -I ana@example.com -n deploy -V +8h id_ed25519.pub
```

- Prefer `ed25519` or hardware-backed `ed25519-sk` keys, with a passphrase.
- Use `ProxyJump` rather than agent forwarding: root on the middle host can use a forwarded agent.
- Moving to another port cuts log noise, not risk.
- Test new `sshd` config with `sshd -t` while keeping a session open.
- Keep the CA key in an HSM or KMS; its loss equals root everywhere.

## DDoS protection

| Class | Example | Defence |
|---|---|---|
| Volumetric | UDP reflection, hundreds of Gbps | Anycast CDN or provider scrubbing. You cannot filter what already fills your link |
| Protocol | SYN flood | SYN cookies, provider L4 protection |
| Application | Expensive search requests, slow requests | Caching, per-client cost limits, timeouts, challenges |

Hide the origin address, keep static content served when the origin is down, have a pre-agreed runbook with the provider, and set spending caps: autoscaling turns an attack into a bill.

## Zero trust

Principles (NIST SP 800-207): no trust from network location; every request authenticated and authorized by identity, device and context; access per session, least privilege; everything measured.

```
User + device -> identity-aware proxy (policy: user, group, device posture, risk) -> one application
Service -> mTLS workload identity + policy -> service
```

Adoption path that delivers value at each step:

1. SSO with phishing-resistant MFA everywhere.
2. Device inventory and posture (managed, patched, encrypted disk).
3. Put internal web apps behind an identity-aware proxy; retire VPN for them.
4. Workload identity and mTLS between services; default-deny network policy.
5. Just-in-time privileged access with recording.
6. Continuous evaluation: revoke when device or user risk changes.

It is an architecture rather than a product. Leave a tested emergency path, since the policy engine and IdP are now on every request. Pair with **endpoint (terminal) security**: disk encryption, automatic patching, EDR, no daily admin rights, remote wipe, and USB policy where the data class requires it.

| | VPN | Zero trust access |
|---|---|---|
| Grants | Network | One application |
| Checked | At connect | Each request or session |
| Non-web protocols | Easy | Needs connector or client |
| Lateral movement | Possible | Limited |

## Network failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| Timeout rather than refusal | Rule silently drops | Check flow logs for rejects on both sides |
| Works one way only | Stateless ACL lacks ephemeral return ports; asymmetric routing | Allow 1024-65535 return; fix routes |
| Drops only under load | Conntrack or NAT port exhaustion | Reuse connections, more NAT addresses |
| VPN up, large transfers hang | MTU | Lower MTU, clamp MSS |
| Nobody knows why a rule exists | No ownership | Hit counters, expiry, remove unused |
| Locked out after change | Rule or `sshd` error | Timed rollback, out-of-band console |

Monitor: denied egress from servers (high signal), new listening ports exposed to the internet (scan yourself daily), rule hit counts, conntrack and NAT usage, VPN logins by geography and device, SSH sessions not tied to a ticket, share of services under default-deny.
