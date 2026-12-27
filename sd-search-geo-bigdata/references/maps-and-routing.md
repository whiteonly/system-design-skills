# Maps and routing

## Design Google Maps

Scope to three parts, then add as time allows: **map rendering**, **location ingest**, **navigation** (geocode, route, ETA, reroute). Out of scope unless asked: Street View, reviews, transit, indoor.

> **Source correction.** One source credits Google Maps with a billion *daily* users in 2021. Google's public figure is over a billion *monthly* users. When sizing, state your own assumption.

```
sources (surveys, imagery, OSM, probes) → map build pipeline → tiles → object store → CDN → client
client GPS batches → ingest → stream → live traffic → edge speeds ─┐
address → geocoder → lat/lon → route planner → ETA service → ranker → turn-by-turn
```

## Map rendering

**Web Mercator tiles.** The world is a square at zoom 0, split 2×2 at each zoom, so zoom z has 4^z tiles, addressed `/{z}/{x}/{y}`.

```
x = floor( (lon + 180)/360 · 2^z )
y = floor( (1 − asinh(tan(lat))/π)/2 · 2^z )        (lat in radians, cut at ±85.0511°)
```

- Zoom 21 alone has 4^21 ≈ 4.4 trillion tiles. Zooms 0 to 15 together have about 1.43 billion. Most of the high-zoom tiles are ocean or empty: store one shared tile, or render on demand and cache.
- Ground resolution with 256-pixel tiles: 156,543 m per pixel at zoom 0 on the equator, 4.78 m at zoom 15.

| | Raster tiles | Vector tiles |
|---|---|---|
| Content | Rendered PNG or WebP | Geometry and attributes (Protobuf, MVT) |
| Client work | None | GPU rendering |
| Restyle, rotate, dark mode, languages | New tile set each | From the same data |
| Bandwidth | Higher | Usually much lower |
| Pick for | Satellite imagery, thin clients | Default for road maps |

**Serving**: tiles are nearly static, so object storage behind a CDN with versioned URLs (`/v2026-12/z/x/y`) and long cache lifetimes. A new version changes the URL prefix rather than purging. Split layers: base map (weeks), traffic (a minute or two), places (hours). Clients prefetch adjacent tiles and one zoom level, cancel off-screen requests, and keep an offline cache. PMTiles puts a whole tile pyramid in one file read with HTTP range requests, with no tile server.

**CDN load**: 100 M sessions a day × 30 tiles × 30 KB = 90 TB a day, about 8.3 Gbit/s average.

**Build pipeline**: ingest → conflate sources → validate topology → generalise by zoom → cut tiles. Incremental builds rebuild only tiles touched by changed features plus their parents.

## Location ingest

Uses: live traffic, detecting closed or new roads, correcting map geometry, ETA training.

- The client samples each second and uploads a batch every 10 to 30 s. That cuts requests by over 10× with an acceptable traffic delay.
- 10 M active navigators uploading every 15 s = 667,000 requests/s. Accept at the edge, write to a partitioned log, ack at once.
- **Map matching** snaps noisy points to roads. A hidden Markov model does this: emission probability from distance to the road, transition from how well the route distance matches the straight-line distance, solved by Viterbi. A Kalman filter is a different tool that often runs beside it: it smooths position and speed over time, for instance through a tunnel, and does not choose a road.
- Aggregate speed per road segment per minute with robust statistics; need a minimum number of distinct devices, both for quality and privacy. Fall back to the historical profile for that weekday and time.
- **Privacy**: rotate trip identifiers, trim starts and ends of trips, keep raw traces briefly.

## Geocoding

Forward (address → point) and reverse (point → address).

- Pipeline: normalise and parse into components, retrieve candidates (text index per component), score by component agreement and importance, return point *plus confidence and match level* (rooftop, street, city).
- Bias by viewport, language and country: "Springfield" is useless without it.
- House numbers missing from data are interpolated along a street segment.
- Reverse: nearest address point or containing polygons through a spatial index.
- Licences often restrict storing results. Check terms before caching.

## Route planning

Model roads as a directed weighted graph: nodes are junctions, edges are segments, weights are travel seconds. **Turn costs and restrictions** need an edge-based graph (states are edges), or routes will include banned turns. A continent has tens of millions of nodes.

| Algorithm | Preprocess | Query on a continent | Live traffic | Notes |
|---|---|---|---|---|
| Dijkstra | None | Seconds | Yes | Explores everything closer |
| A* / bidirectional | None | Faster by a constant | Yes | Needs an admissible heuristic: distance / max speed |
| ALT (landmarks) | Minutes | Tens of ms | Partly | Triangle inequality bounds |
| **Contraction hierarchies** | Minutes | About 1 ms or less | Reprocess on weight change | Shortcuts by node importance |
| **Customisable route planning / CCH** | Topology once, weights in seconds | A few ms | **Yes** | Partition into cells, precompute border-to-border |
| Hub labels | Hours, very large | Microseconds | No | Static matrices |

**Why not plain Dijkstra**: a cross-country query settles most of the graph. The structure to exploit is that long trips use few major roads.

Recommendation: contraction hierarchies for static weights, customisable planning when traffic updates every minute. Existing engines (OSRM, GraphHopper, Valhalla) are the practical start.

**Alternatives, not just k shortest.** The mathematical top k are nearly identical, differing by one block. Real systems use *plateau* or *via-node* methods and keep candidates that are at most about 25% longer, share less than about 80% with the best, and are locally optimal. Then rank by predicted time, tolls, simplicity, and user options such as avoiding tolls or ferries.

**Routing tiles**: split the graph into geographic tiles with several levels (local, arterial, highway). A server or offline device loads only the tiles a query touches.

**Sharding**: preprocessed regional graphs often fit in RAM on one machine. Shard by continent and replicate, rather than splitting one query across machines.

## ETA

`ETA = Σ segment time at the time you will reach it + turn and signal delays + model correction`

- Use *predicted* speed at arrival time, not current speed, for segments more than about 20 to 30 minutes ahead.
- Baseline: physical model on segment speeds. Then an ML residual corrects bias by region, hour, weather and event (sd-ml-systems).
- Evaluate with MAE and the share of trips within ±20%, plus bias. Users forgive early arrival more than late, so asymmetric loss is common.

**Case: Uber** ([December 2023 overview](https://newsletter.systemdesign.one/p/uber-eta)). One trip needs about 1,000 ETA requests, because ETA serves four purposes: the quote before booking, choosing a car, the pickup countdown, and updates on the way. With over 18 million trips a day that is about 208,000/s on average, consistent with the stated 500,000/s if peak is 2.4 times the mean. Two consequences for a design:
- **Size ETA from candidates and refreshes, not from trips.** Dispatch compares many cars per request, so a cheaper estimate for the first cut saves more than a faster router.
- **Precompute inside partitions, search only their borders.** The San Francisco Bay Area has around 500,000 junctions; the overview puts the reduced search at about 700. That is customisable route planning from the table above. Edge weights blend historical with live speeds, so only the partitions whose weights changed need recomputing.

> Source corrections: the 700 is roughly the square root of 500,000 and shows the order of magnitude, not a measured count. The overview also names the Kalman filter as the map-matching method; the matching is done by the Viterbi step.

## Navigation session

1. Client gets the route geometry and steps, and navigates locally, so it survives loss of signal.
2. Client detects leaving the route (map-matched distance and heading over several points) and asks for a new route.
3. Server keeps `session → route segments`. On a jam, it must find affected users: index `segment or cell → sessions`, or let clients poll every 1 to 2 minutes. Polling is simpler and usually enough. Push with WebSocket or SSE when seconds matter.
4. Offer a reroute only when it saves a meaningful amount (say 2 minutes and 5%), or drivers get thrashed. Sending everyone to the same alternative causes a new jam; spread load over alternatives.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Route through a closed road | Stale edge state | Fast closure overlay applied at query time |
| Snap to the parallel service road | Nearest-edge matching | HMM matching with heading |
| ETA wrong at peak only | Current speeds used for later segments | Time-dependent profiles |
| "No route" | Start snapped to an isolated component | Drop small components; try next-nearest edges |
| Mixed old and new tiles | Purge in progress | Versioned prefix, atomic manifest |
| Traffic shows jam on empty street | One parked phone, a bus or bikes | Minimum device count, mode classification |

**Monitor**: tile hit rate and p95, route latency by distance, no-route rate, reroute rate, ETA error by region and hour, probe coverage, age of traffic data and of the map build.

## Level 5 pointers

Bast et al., *Route Planning in Transportation Networks* (survey); Geisberger et al. (contraction hierarchies); Delling et al. (customisable route planning); Newson and Krumm (HMM map matching); Mapbox Vector Tile specification; source of OSRM, Valhalla and Planetiler. Open problems: system-optimal routing for whole cities, private traffic estimation, ETA under rare events.
