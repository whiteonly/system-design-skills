# Clustering and high availability of the traffic tier

## Clustering vs load balancing

A **cluster** is a set of nodes that know about each other and act as one system: they share membership, and often state and leadership. **Load balancing** spreads work over nodes that need not know the others exist. They combine: a balancer in front of a cluster, or a cluster of balancers.

| Cluster type | Goal | Examples |
|---|---|---|
| Failover (HA) | survive node loss | VRRP pair, Patroni, Pacemaker |
| Load-balancing | throughput | web tier, Envoy fleet |
| High-performance computing | split one job | MPI, Spark, GPU training |

Coordination costs: membership (gossip or a consensus store), agreement on a leader (quorum), and state replication. A leader is needed only when some decision must be made once. A stateless proxy tier needs no leader at all, so do not add one. The product pages of [Kubernetes, Cassandra, MongoDB, Redis](https://github.com/karanpratapsingh/system-design#clustering) clusters differ mainly in which of these they need.

Common extra burdens: patching and config drift on each node, mixed hardware skewing load, combined logs and metrics, and storage. Shared disks need fencing so that two nodes never write at once; replicated stores need conflict handling.

## Active-passive

One node serves, the other waits.

- **Cold** standby: start and restore, minutes to hours. **Warm**: running and replicating, needs promotion. **Hot**: ready to take traffic in seconds.
- Failover time = detection + decision + takeover + client reconnect.
- Pros: simple state, full capacity after failover. Cons: idle spend, and a standby that nobody has proven works. Swap roles on a schedule.

## Active-active

All nodes serve.

- Failure removes a share of capacity, not the service. Run each of N nodes below (N-1)/N: 50% for two, 80% for five. **Two active nodes at 70% each are not redundant**; the survivor would need 140%.
- Stateless tiers get this almost free. For stateful tiers it means multi-writer conflicts; see `sd-consistency-transactions`.
- Bad input or a bad config hits every node, since all run it. Active-active protects against hardware loss, not against poison requests or pushes.

| | Active-passive | Active-active |
|---|---|---|
| Useful capacity, 2 nodes | 50% | 50% if it must survive one loss |
| Failure impact | full blip for all | partial blip |
| Proof that it works | only by drills | continuous |
| State | single writer | partitioned or conflict-resolved |
| Best for | appliances, databases, singletons | proxies, web, caches |

For N nodes with one spare, waste falls to 1/N, which is why large proxy tiers use N+1 or N+2 instead of pairs.

## Availability arithmetic

Independent redundancy: `1 - (1 - a)^n`. Two nodes at 99.9% give 99.9999% on paper. Real pairs do worse because failures are correlated (same rack, software, config push) and failover itself fails. If switchover works 95% of the time, unavailability is about `0.001 x 0.05 = 0.00005`, or 99.995%, 50 times worse than the paper number. Test failover before adding nodes. A balancer is in series with everything behind it: 99.99% x 99.9% = 99.89%.

## VRRP pair with keepalived

A virtual IP floats between two proxies. The master multicasts adverts; when they stop, the backup claims the VIP and sends gratuitous ARP.

```
# lb1; lb2 is the same with priority 100
vrrp_script chk_proxy {
    script "/usr/bin/curl -fsS -m 1 http://127.0.0.1:8404/health"
    interval 2
    fall 2
    rise 3
    # no weight: a failed check puts this node in FAULT and releases the VIP
}
vrrp_instance VI_1 {
    state BACKUP               # both BACKUP plus nopreempt avoids flip-back
    nopreempt
    interface eth0
    virtual_router_id 51       # unique on the L2 segment
    priority 110
    advert_int 1
    unicast_src_ip 10.0.0.2
    unicast_peer { 10.0.0.3 }
    virtual_ipaddress { 10.0.0.100/24 }
    track_script { chk_proxy }
}
```

- Takeover on host death: `3 x advert_int + (256 - priority)/256` = 3 + 156/256 = 3.6 s for priority 100 (VRRPv2 timing).
- Only the master sends. Backups listen, never answer, and take over on silence. Guides that describe a standby pinging the master and awaiting replies have it backwards. This matters for firewalls (allow adverts *from* either node *to* the other) and for split brain: the master cannot know that nobody hears it.
- The alternative to FAULT is `weight -30` on the script, which lowers priority from 110 to 80 so that lb2 at 100 takes over. That relies on preemption, so it does not combine with `nopreempt`. Pick one style and test both host death and proxy death.
- Clouds usually block multicast and ARP takeover: use unicast peers plus an API call to move the IP, or a managed balancer. API-based takeover depends on the cloud control plane.
- TCP connections die at failover unless state is synced (`conntrackd`, HAProxy `peers` for stick tables, IPVS sync daemon). Most HTTP systems accept the reset. "An open connection cannot move" is true for a proxy that ends TCP. It is not true for an L4 forwarder, where the connection ends at the backend: any other node that picks the same backend for the same 5-tuple can carry on (see "Building an L4 tier" in `load-balancer-layers.md`).

**Both active**: two VIPs, each node master for one, both in DNS. Each must still be able to carry the full load.

**Split brain**: if adverts are lost but both hosts live, both claim the VIP and ARP flaps. For a stateless proxy this is a nuisance. For anything with a writer it corrupts data: use a quorum of three plus fencing.

## Beyond pairs: ECMP

Announce the VIP from every proxy with BGP (BIRD, FRR, ExaBGP), let the router spread flows. All nodes active, N+1 spare, no takeover protocol. Limits: router ECMP width, rehash when members change (use resilient hashing), and BGP hold timers (default 90 s in RFC 4271 terms, commonly set to 9 s; add BFD for sub-second detection). Tie the announcement to local proxy health, and stop a mass withdrawal: keep announcing if the checker thinks everyone is dead.

## Quorum-based clusters

When one node must hold a role, use a consensus store (etcd, ZooKeeper, Consul) with leases. 2f+1 members survive f losses: 3 for 1, 5 for 2. Two nodes cannot safely elect. Spread members over three failure domains; two domains always leave one whose loss kills the quorum. A lease holder must stop acting *before* its lease ends by its own clock, and storage should reject old holders with fencing tokens.

For a cluster scheduler such as Kubernetes, keep the data plane working when the control plane is down: proxies should serve from last known endpoints.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| VIP moves, clients still fail | stale ARP on router, gratuitous ARP dropped | repeat GARP (`vrrp_garp_master_refresh`), check switch policy |
| Both nodes overloaded after one dies | ran above (N-1)/N | capacity alerts on N-1, not on current use |
| Repeated failover ping-pong | flapping check and preemption | `nopreempt`, higher `rise`, hold-down |
| Standby fails when promoted | drifted config, expired cert, cold cache | identical config from one source, regular role swaps |
| All proxies down together | same bad config pushed | staged rollout, config validation, canary node |

## Monitoring

Current VIP owner and changes, two nodes claiming one VIP, load as a percentage of N-1 capacity, config hash per node, certificate expiry per node, last successful failover drill.
