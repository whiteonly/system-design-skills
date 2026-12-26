# Cloud network architecture (AWS-centred)

Protocol fundamentals are in `sd-networking`. This file is about building and debugging cloud networks. Prices are US regions; those marked * were checked in December 2026, others are recalled, so verify.

## Reference layout

```
Region, VPC 10.20.0.0/16
            AZ-a               AZ-b               AZ-c
public      10.20.0.0/24       10.20.1.0/24       10.20.2.0/24       ALB, NAT gateways
private-app 10.20.16.0/20      10.20.32.0/20      10.20.48.0/20      nodes, tasks, functions
private-db  10.20.8.0/24       10.20.9.0/24       10.20.10.0/24      databases, no internet route

public route:   0.0.0.0/0 -> IGW
app route:      0.0.0.0/0 -> NAT in the same AZ ; S3 and DynamoDB -> gateway endpoint
db route:       local only
```

A subnet is "public" only because its route table points at an internet gateway. Nothing else makes it so.

An Availability Zone is one or more data centres with separate power and networking, within roughly a millisecond or two of its siblings. AZ *names* map differently per account; compare AZ **IDs** (`use1-az1`) when coordinating.

## Connectivity options

| From / to | Component | Notes |
|---|---|---|
| Internet, both ways | **Internet gateway** | Horizontally scaled, no charge itself. The instance also needs a public IP |
| Private subnet outbound | **NAT gateway** | Zonal in the classic form: one per AZ, or an AZ failure cuts the others off. $0.045/h + $0.045/GB* |
| IPv6 outbound only | Egress-only IGW | No NAT charge |
| Laptops of staff | **Client VPN**, or identity-aware proxy (Verified Access, Session Manager) | Prefer per-app access to network-wide VPN |
| Data centre over internet | **Site-to-Site VPN** to a virtual private gateway or Transit Gateway | Two IPsec tunnels, about 1.25 Gbps each; use both |
| Data centre, steady bandwidth | **Direct Connect** | Not encrypted by default; needs a second line or VPN as backup |
| VPC to VPC, few | **Peering** | No bandwidth bottleneck, no hourly fee, **not transitive**, no overlapping CIDRs |
| Many VPCs, on-prem | **Transit Gateway** (Cloud WAN globally) | Hub with route tables per segment; hourly per attachment + about $0.02/GB |
| AWS service, privately | **Gateway endpoint** (S3, DynamoDB) or **interface endpoint** | See below |
| Someone else's service, or yours to others | **PrivateLink** | One-way, one service, overlapping CIDRs allowed |

Peering needs n(n-1)/2 links for a full mesh: 5 VPCs need 10, 20 need 190. Move to a Transit Gateway at around 5-10 VPCs.

### Gateway and interface endpoints
| | Gateway | Interface |
|---|---|---|
| Services | S3 and DynamoDB only | Most services, plus private and SaaS ones |
| Mechanism | A route-table entry | An ENI with a private IP in your subnet, reached by private DNS |
| Price | Free | About $0.01/h per AZ + $0.01/GB |
| From on-prem | No | Yes |

> **Source correction.** Gateway endpoints do not use PrivateLink; only interface endpoints do. The two are often described as if both were.

PrivateLink is the right answer when a consumer needs *one service* from a provider. Peering gives a network path to everything and leaves you to firewall it.

## IP address planning

The mistake that cannot be fixed cheaply: overlapping or undersized CIDRs.
- AWS reserves 5 addresses per subnet: a /24 gives 251, a /28 gives 11.
- Allocate a non-overlapping block per VPC from a company-wide plan (IPAM), including on-prem and acquisitions.
- With VPC-native pods, **each pod takes a VPC address**. 100 nodes x 30 pods = 3,000 pod IPs + 100, plus surge during rollouts and warm pools: plan for 6,000 or more, so /20 per AZ (4,091 usable each, 12,273 in total).
- EC2 pod density: `ENIs x (IPs per ENI - 1) + 2`. For an instance with 3 ENIs of 10 IPs: 3 x 9 + 2 = 29. Prefix delegation gives /28 blocks per slot and lifts that to the kubelet limit.
- When exhausted: add a secondary CIDR (100.64.0.0/10 is popular for pods), or move to IPv6 pods.

Symptoms of exhaustion: pods stuck in ContainerCreating, Lambda or RDS failing to create interfaces, load balancers refusing to scale.

## Security controls

| | Security group | Network ACL |
|---|---|---|
| Attached to | Network interface | Subnet |
| State | Stateful: replies allowed automatically | Stateless: must allow ephemeral ports back |
| Rules | Allow only | Allow and deny, in number order |
| Use | Main tool. Reference other *groups*, not IPs | Coarse block lists |

Chain by reference: `alb-sg` from the internet on 443; `app-sg` from `alb-sg` on 8080; `db-sg` from `app-sg` on 5432. Then scaling needs no rule edits. Egress is default-allow; restrict it for sensitive tiers, because data theft is outbound. Add WAF at the edge, and inspection VPCs only if required: they become a bottleneck and an asymmetric-routing hazard.

## NAT gateways: the usual surprise

- **Port exhaustion**: about 55,000 simultaneous connections per NAT IP to one destination (IP, port, protocol). 200 workers x 300 connections to one API = 60,000: over. Symptoms: random connect timeouts, `ErrorPortAllocation` > 0. Fix: connection reuse, more NAT IPs, an endpoint, or IPv6.
- **Idle timeout** of 350 s with a silent drop: enable TCP keepalive below that, or pooled connections fail on first use.
- **Cost**: 10 TB a month to S3 through NAT: 10,000 GB x $0.045 = $450, plus 3 gateways x 730 h x $0.045 = $99. Through a gateway endpoint the $450 becomes $0. Container image pulls are the second-largest offender: use ECR endpoints or a pull-through cache.

## Load balancing entry points
Route 53 to CloudFront/WAF to ALB to targets is the common HTTP path. Global Accelerator suits non-HTTP or static anycast IPs. Turn on cross-zone balancing when targets per AZ are uneven, knowing that cross-AZ traffic can be billed. Algorithms and health checks: `sd-traffic-management`.

**Zonal independence**: keep a request inside one AZ where possible. It cuts cost and latency, and allows a *zonal shift* away from a sick AZ. Each AZ must then hold enough capacity: with 3 AZs, run at no more than 2/3.

## Azure and GCP differences that matter
- **GCP**: VPC is global, subnets regional; private VMs in different regions talk with no peering. Firewall rules are on the network and select by tag or service account. Private Google Access replaces gateway endpoints. Private Service Connect is the PrivateLink equivalent.
- **Azure**: subnets span zones; NSGs apply to subnet or NIC and have allow, deny and priority. Private Endpoint is the PrivateLink equivalent. Hub-and-spoke with Azure Firewall, or Virtual WAN. Outbound SNAT port exhaustion on load balancers is a frequent incident: use NAT Gateway.

## Hybrid and multi-region
- DNS is the hard part: Route 53 Resolver inbound/outbound endpoints and shared rules, so both sides resolve private names.
- MTU: 9001 inside a VPC, 1500 over the internet gateway, about 1,400-1,450 through VPN. If ICMP is blocked, large packets vanish: small requests work and big ones hang.
- Inter-region latency follows distance: about 60-70 ms across the US, 70-80 ms US East to Ireland. Do not put synchronous chatty calls across it.
- Failover design is in `sd-reliability`.

## Debugging "cannot connect"

1. **Error type.** *Timeout*: dropped (security group, NACL, route, no public IP). *Refused*: reached the host, nothing listening or bound to localhost. *Name not resolved*: DNS. *Reset*: idle timeout, TLS or proxy.
2. Name resolves to the expected address, private or public?
3. Route table of the *source* subnet, then of the *destination* for the return path.
4. Security group: source egress and destination ingress. NACLs both ways, including 1024-65535.
5. Listener and target health.
6. Tools: VPC Reachability Analyzer (config analysis), flow logs (`REJECT` = a filter; `ACCEPT` one way and nothing back = stateless filter or host), `tcpdump`, `curl -v`, `nc -vz host port`.

Monitor: NAT port errors and bytes, ENI allowance-exceeded counters (`conntrack_allowance_exceeded`, `bw_out_allowance_exceeded` from ethtool), rejected flows, free IPs per subnet, VPN tunnel state, cross-AZ bytes by service.

## Going deeper
- AWS re:Invent "Advanced VPC design" sessions; the Hyperplane system behind NLB, NAT and PrivateLink.
- Google's Andromeda (NSDI 2018) and Azure's VFP (NSDI 2017) papers: how virtual networks are built.
- Exact prices and quotas: each provider's VPC pricing and quota pages.
