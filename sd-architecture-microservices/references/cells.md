# Cell-based architecture

Contents: what a cell is · when it pays · placing customers · the router · cell size and cost · releasing by cell · moving a customer · cross-cell work · adopting it · failure modes.

## What a cell is

A cell is a complete, independent copy of a system (services, balancers, queues, databases) that serves a fixed share of the customers. A thin router sends each request to its owner's cell. Cells share no state, so a bad release, a corrupt table, a full queue or a request that crashes every server it touches stays with one share of the customers ([overview, 2024](https://newsletter.systemdesign.one/p/cell-based-architecture), which names Slack, DoorDash and Amazon as users).

| | Splits by | When one part fails |
|---|---|---|
| Microservices | Function | Everybody loses that function, and whatever depends on it |
| Shards | Data only | One share of the data; the application tier is still common |
| Zones and regions | Location | Capacity drops; the same bad code still runs everywhere |
| Cells | Customers, through the whole stack | One share of the customers loses everything |

The rows combine. The inside of a cell may be a monolith, microservices or functions, and a cell normally spans several zones.

**Two meanings of the word.** In one, cells are identical and differ only in which customers they hold. In the other, a cell is a bounded context: a group of related services behind one gateway, owned by one team. The second is a way of grouping services ([boundaries-and-ddd.md](boundaries-and-ddd.md)) and gives no customer isolation, because every customer still passes through every context. The overview above uses both without separating them. Ask which one is meant; this file covers the first.

Source corrections to the overview: (1) it says that cells prevent single points of failure. They limit how far a failure spreads. For its own customers a failed cell is a total outage, and the router is a new shared component. (2) It lists corruption and operator errors as prevented; they are contained. Backups are still needed in every cell.

## When it pays

Good reasons: an outage for everybody is unacceptable; releases keep causing incidents that tests did not catch; a single resource (a primary database, an account quota) is near its ceiling; customers need separate regions or compliance zones; customers rarely interact.

Poor fit: one shared data set that all users read and write (a public social graph, a marketplace with one stock pool); a small product; a team that cannot yet build an environment from code. If ten copies are made by hand, they become ten different systems.

Cheaper steps to try first: progressive delivery, per-tenant limits, bulkheads, separate fleets per workload, shuffle sharding (sd-reliability, `redundancy-and-failover.md`).

## Placing customers

Choose the key so that nearly every request carries it and nearly all work stays inside it: usually customer or tenant ID, sometimes region plus tenant.

| Mapping | Good | Bad |
|---|---|---|
| Hash or consistent hash of the key | No lookup, no table to lose | Adding a cell reassigns customers whose data must then move; a huge tenant cannot be placed by hand |
| Range | Easy to read | Uneven; new customers pile up at one end |
| Explicit table (tenant → cell) | Move or isolate any tenant; new tenants go to the emptiest cell | The table is critical state: replicate it, cache it, version it |

Default: an explicit table. Hashing looks simpler, but going from 10 to 11 cells with consistent hashing still reassigns about 1 in 11 customers, each with a data migration. With a table, adding a cell moves nobody.

Put large tenants in their own cell. Give free or trial tenants a separate one, since abuse often starts there.

## The router

Everything shared is where a total outage can still happen, so the router does one thing: key → cell address.

- **Options**: a DNS name per tenant (`acme.example.test`) is the simplest and needs no extra hop, but a move waits for resolver caches. A gateway with a key-value lookup handles tokens and paths. A client that receives its cell address at login avoids the hop too.
- **Static stability**: each router instance holds the full map in memory and on disk, and goes on with the old copy if the map store is down. 1 million tenants × about 50 bytes = 50 MB, so this is affordable.
- **No business logic**, no joins across cells. Change it rarely and roll it out more slowly than anything else.
- **The cell checks ownership too.** If a request arrives for a tenant that it does not hold, it answers "wrong cell" with the map version, and the router refreshes and retries once. This closes the gap while a map change spreads.

```python
def route(tenant, req):
    cell, version = MAP.get(tenant)                 # in memory, refreshed in the background
    res = send(cell, req, map_version=version)
    if res.status == 421:                           # cell says: not mine
        MAP.refresh_at_least(res.headers["x-map-version"])
        cell, version = MAP.get(tenant)
        res = send(cell, req, map_version=version)  # once; safe, the first cell did nothing
    return res
```

## Cell size and cost

Set a **maximum size**, load-test one cell at that size, and grow by adding cells. Production then never runs a larger unit than the one tested. It also keeps the number of hosts involved in a release or a diagnosis small.

Small cells cut the impact, large cells use capacity better:

| Cells for a load of 100 units | Customers hit by one cell failure | Capacity bought at 30% headroom + 1 fixed unit per cell |
|---|---|---|
| 4 | 25% | 130 + 4 = 134 |
| 10 | 10% | 130 + 10 = 140 |
| 50 | 2% | 130 + 50 = 180 |

The fixed unit stands for whatever exists per cell regardless of load: minimum replicas, control planes, NAT gateways, database standbys. The numbers are illustrative; put in your own. In small cells one tenant's spike is also a larger part of the load, so headroom has to rise. Start with a few cells and split when the impact of losing one is no longer acceptable.

Limits to check before choosing a count: accounts or clusters per region, IP ranges, database instances, and dashboards per cell. Every metric, log and trace needs a `cell` label.

## Releasing by cell

Never change all cells together. Example with 20 cells: 1 internal or trial cell, then 1, 3, 5 and 10 more. Exposure after each step is 5%, 10%, 25%, 50%, 100%. Between steps, compare the changed cells with unchanged ones over the same hour, and stop automatically when they differ.

The rule covers configuration, schema changes, certificates, infrastructure templates and feature flags. One flag service switched for everybody makes the cells irrelevant.

## Moving a customer

Needed for rebalancing, oversized tenants and retiring a cell. Build it before the second cell is full.

1. Copy the tenant's data to the target, then stream changes.
2. When lag is near zero, block writes for this tenant in the source (seconds).
3. Drain the last changes and queued jobs; compare counts and checksums.
4. Update the map with a new version; the source now answers "wrong cell".
5. Unblock in the target. Keep the source copy read-only for a set time, then delete it.

Scheduled jobs, webhooks, stored file paths and search indexes are what gets forgotten. IDs must be unique over all cells, or a move causes collisions.

## Cross-cell work

Every call between cells brings back the shared failure. If it cannot be avoided:

- **Global data that all cells read** (plans, prices, feature definitions): publish to every cell as a local copy with a staleness bound.
- **Reports over all customers**: export to an analytics store; never query cells live.
- **Customer A acts on customer B in another cell**: asynchronous message through the other cell's public, versioned API, idempotent, with a retry queue.
- **Login by e-mail before the tenant is known**: a small directory, treated with the same care as the router.

If a large part of traffic crosses cells, the key is wrong or the product does not divide.

## Adopting it

1. Name today's system **cell zero** and put the router in front with a map that has one entry. Nothing else changes, and this is reversible.
2. Build cell one entirely from code. Whatever has to be done by hand is the work list.
3. Send new customers to cell one, which needs no migration.
4. Build and rehearse the move, starting with internal accounts, then small customers.
5. Shrink cell zero until it is an ordinary cell.

The overview advises starting with more than one cell on day one, to get used to it. That suits a product where isolation is a selling point. For most young products, keep only the preparations: a tenant ID on every row and message, no global sequences, and an environment that builds from code.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| All cells fail together | Shared dependency: identity, flags, DNS zone, one database, a global config push | List what is shared; copy per cell, or make it statically stable |
| One cell always hot | Hash placement or a huge tenant | Table placement; own cell for that tenant |
| Cells behave differently | Manual changes | Same template for all; drift check |
| Cell grows past its tested size | No enforced limit | Alert at 70%, stop placing new tenants there |
| Router outage | Logic or a live lookup in the path | In-memory map, last known copy, slow rollout |
| Failover to another cell overloads it | Another cell treated as standby | Redundancy lives inside the cell (zones); do not move customers in an emergency |

Monitor per cell: fill against the maximum, error rate and latency next to the median of all cells, version skew, count of cross-cell calls, map age in each router.

Go deeper: AWS's guidance on reducing the scope of impact with cells, and Slack's and DoorDash's own reports (named by the overview, not opened for this file). A payments case that chose cells over sharding each database: Nubank in [choosing-architecture.md](choosing-architecture.md).
