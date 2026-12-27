# Geospatial indexing and proximity services

## Contents
- Location services: the two problems
- Distance and coordinates
- Geohash / Quadtree / S2 / H3 / R-tree
- Choosing
- Proximity service (static places)
- Nearby moving objects
- Geofencing
- Failure modes

## Location services: the two problems

| | Static points (restaurants) | Moving points (drivers, friends) |
|---|---|---|
| Writes | Rare | Each object every few seconds |
| Reads | Heavy | Heavy |
| Index | Durable, read-optimised, cacheable | In memory, replaceable, short TTL |
| Staleness | Hours acceptable | Seconds |
| Loss | Not acceptable | Next update repairs it |

Ask which one it is first. Then: radius or k nearest? Straight-line distance or travel time? What filters (open now, category)? Density range?

Why an index is needed: two B-tree indexes on latitude and longitude each select a band around the globe and the intersection is large. A spatial index keeps nearby points together.

## Distance and coordinates

- Use WGS84 (EPSG:4326). **Order trap**: GeoJSON, PostGIS and many APIs take `lon, lat`; people say "lat, lon".
- **Haversine** is accurate to about 0.5%. Treating degrees as a plane is wrong: a degree of longitude is 111.3 km at the equator and half that at 60° latitude.
- Search pattern: cheap bounding box, then exact distance. `dLat = r/111.2`, `dLon = r/(111.3·cos(lat))`. Handle the antimeridian (split the box in two) and poles.

## Geohash

Interleave bits of longitude and latitude (longitude first), halving the range each time: 0 for the lower half, 1 for the upper. Every 5 bits become one base-32 character (alphabet without a, i, l, o). The bit interleaving is a Z-order (Morton) curve, so a string prefix is a containing cell.

`37.7564, −122.4016` → `9q8yy9mf`.

Cell sizes at the equator (width × height):

| Length | Size | Length | Size |
|---|---|---|---|
| 1 | 5,009 × 5,001 km | 5 | 4.89 × 4.88 km |
| 2 | 1,252 × 625 km | 6 | 1.22 × 0.61 km |
| 3 | 157 × 156 km | 7 | 153 × 153 m |
| 4 | 39.1 × 19.5 km | 8 | 38.2 × 19.1 m |

Width shrinks with cos(latitude): half at 60°. Odd lengths are near square and even lengths are 2:1 at the equator.

> **Source corrections.** (1) A source table gives length 2 as 1,250 × 1,250 km; the height is about 625 km. (2) It also says a longer shared prefix guarantees points are closer. It does not. A shared prefix only bounds the distance by that cell's size. Points either side of a boundary may share nothing: (51.5, −0.0005) is `gcpuzzr9` and (51.5, 0.0005) is `u10hbp23`, 69 m apart. In San Francisco, `9q8yy9mf` has a point 210 m away sharing 5 characters and another 524 m away sharing 6.

**Correct radius query**

1. Pick the longest length whose cell sides are both at least r. For 500 m: length 6 (1.22 × 0.61 km at the equator; check width at your latitude).
2. Query that cell **and its 8 neighbours**.
3. Filter by exact distance, sort, limit.
4. If too few results, drop one character and repeat.

```sql
SELECT id, lat, lon FROM place
WHERE geohash >= '9q8yy9' AND geohash < '9q8yyb'   -- half-open prefix range
   -- OR the 8 neighbour ranges
```

`LIKE '9q8yy9%'` uses a B-tree in Postgres only with C collation or `text_pattern_ops`; the range form also needs a byte-order collation. The successor of `9` in this alphabet is `b`.

**Where it fits**: any store with range scans (DynamoDB, Cassandra, Firestore, MySQL). Redis `GEOADD`/`GEOSEARCH` stores a 52-bit interleaved integer as a sorted-set score, not the text form. For wide-column stores, partition by a short prefix and sort by the full hash; dense cities then need a suffix to avoid hot partitions.

**Privacy**: truncating gives a coarse location but is weak anonymity. Repeated points reveal home and work.

## Quadtree

Each internal node covers a square with four children; a leaf splits when it holds more than a set number of points. Depth adapts to density, which fixed grids do not do.

Types: *point* quadtree (splits at data points, order dependent), *PR* (point-region, splits at midpoints, the usual one), *edge* and *PM* for lines and polygons, *compressed* (skips single-child chains, bounding depth).

**Sizing**: 200 M places, up to 100 per leaf, about 50 on average → 4 M leaves and about 1.33 M internal nodes (leaves = 3 × internal + 1). At 24 bytes per place (ID and two doubles) that is 4.8 GB, plus a few hundred MB of nodes. It fits on one server, so **replicate instead of sharding**.

**k nearest**: best-first search. Keep a priority queue of nodes by minimum possible distance; expand the nearest; stop when the k-th best result is closer than the next node. The simplification "take the leaf, then its neighbours until you have enough" can miss a closer point just over the border.

**Operating an in-memory tree**
- Building takes minutes at this size, and the process cannot serve until ready. Gate with a readiness probe, roll out a few servers at a time, or load a prebuilt snapshot by memory map.
- Updates: nightly rebuild plus a small overlay for changes, or live updates with per-node locks or copy-on-write.
- Split and merge thresholds should differ (split above 100, merge below 50) to avoid flapping.

> **Source note.** Quadtrees are called strictly in-memory structures in one source. The common LBS design is in memory, but disk-based forms exist: PostGIS and Postgres offer SP-GiST quadtree indexes, and linear quadtrees store cell codes in a B-tree.

Uses beyond places: image compression, collision detection in games, adaptive meshes, sparse grids. The 3D version is the octree.

## S2

Projects the sphere onto six cube faces, then subdivides each as a quadtree to level 30, numbering cells along a **Hilbert curve**. A cell ID is a 64-bit integer.

- Level 12 averages 5.07 km², level 13 1.27 km², level 14 0.32 km², level 16 about 19,800 m², level 30 0.74 cm² (S2 docs). At one level the largest cell is about twice the smallest, with no polar collapse.
- Children are exactly contained in parents, so "in region" is an integer range check.
- **Region covering**: approximate any polygon by mixed-level cells, with a `max_cells` budget (8 to 20). More cells mean fewer false candidates and more range scans.
- Hilbert order never jumps between consecutive cells, unlike Z-order, so a region needs fewer ranges.

**Reading a cell ID** ([Perone, 2015](https://blog.christianperone.com/2015/08/googles-s2-geometry-on-the-sphere-cells-and-hilbert-curve/)): 3 bits for the cube face, then 2 bits per level for the position on the curve, then a single `1` bit. Where that last `1` sits gives the level. So one integer column and an ordinary B-tree are enough:

```
lsb   = id & -id                             # lowest set bit
range = [id - (lsb - 1), id + (lsb - 1)]     # all descendants, points included
```

Store points at level 30, cover the search area, run one range scan per covering cell, then check exact distance. Example from the article: point `0x951977d377e723ab` (level 30) has the parent `...ac` (level 29), and the parent's range contains it.

**Choosing levels for a covering**: equal minimum and maximum levels give cells of similar size, good for features and heat maps. A wide gap (8 to 15 in the article) puts large cells inside and small ones on the border, so far fewer cells are needed.

**Closeness works one way only.** Neighbouring IDs are near each other on the ground, but two nearby points can have distant IDs. Never answer "what is near" by scanning IDs around a point; use a covering.

> **Source note.** The article's code is for Python 2 and old bindings. Its plot passes `lat, lon` to Shapely, which expects `x, y`, as readers point out in the comments. Google announced a newly maintained S2 release in December 2017.

Used by Google systems (Spanner and BigQuery geography) and MongoDB `2dsphere`.

## H3

Uber's hexagon grid on an icosahedron, 16 resolutions, aperture 7 (each step divides area by about 7).

| Resolution | Average area | Average edge |
|---|---|---|
| 5 | 252.9 km² | 9.85 km |
| 7 | 5.16 km² | 1.41 km |
| 8 | 0.737 km² | 531 m |
| 9 | 0.105 km² | 201 m |
| 10 | 0.0150 km² | 76 m |

- Every neighbour is at about the same distance, which suits movement, demand smoothing and heat maps. Squares have edge and corner neighbours.
- `gridDisk(cell, k)` returns 1 + 3k(k+1) cells: 7 for k = 1, 19 for k = 2.
- **Containment is approximate**: seven children do not tile the parent exactly. Do not use rolled-up H3 for legal boundaries.
- **The parent is read off the ID** by dropping digits, with no geometry. So index at a fine resolution and aggregate to coarser ones in one bit operation.
- **Compaction**: replace seven full siblings by their parent. A city becomes large cells inside and small ones along the edge, which shrinks fence and region tables.
- Resolution 15, the finest, is about 1 m² per cell. The function for a disk of cells was called `kRing` before version 4.
- Twelve pentagons per resolution, mostly in oceans; code must tolerate them.

## R-tree

Groups nearby objects into minimum bounding rectangles in a balanced tree. Indexes **polygons and lines**, not only points. Overlapping rectangles force several paths; R*-tree and bulk loading (STR, Hilbert) reduce overlap. Behind PostGIS GiST, Oracle Spatial, SQLite, MySQL spatial. Heavy random updates degrade it. Lucene uses the related **BKD tree** for `geo_point` and triangulated `geo_shape`.

```sql
CREATE INDEX ON place USING gist (geog);
SELECT id, ST_Distance(geog, :p) d FROM place
WHERE ST_DWithin(geog, :p, 500) AND category = 'cafe'   -- metres; uses the index
ORDER BY geog <-> :p LIMIT 20;                          -- index-assisted kNN
```

`ST_Distance(...) < 500` in the `WHERE` clause does not use the index.

## Choosing

| Situation | Use |
|---|---|
| Under ~10 M places, need rich filters and polygons | PostGIS |
| Text search plus geo | Elasticsearch `geo_point` |
| KV or wide-column store only | Geohash or S2 cell as the key |
| Moving objects, seconds of life | Cells in memory (Redis GEO, or H3/S2 → set) |
| Demand, pricing, movement analytics | H3 |
| Region membership, global coverage, exact hierarchy | S2 |
| Extreme read rate, very uneven density | In-memory quadtree per server |

## Proximity service

*Find places within r of me.* Split it into two services:

- **Business service**: create, edit, view details. Low writes. Relational primary with replicas and a cache by ID.
- **Location service (LBS)**: `GET /nearby?lat&lon&radius&category` → IDs. Read only, stateless apart from its index, scales by replicas.

**Numbers**: 100 M daily users × 5 searches / 86,400 = about 5,800 QPS average. 200 M rows of `(geohash, id)` at ~24 bytes is about 5 GB. It fits in the memory of one machine, so add read replicas before thinking of shards.

**Flow**: LBS picks precision → 9 cell lookups (cached as `cell → [ids]`) → hydrate from the business cache → exact distance and filters → rank by distance, rating, open now → page.

**Caching**: raw coordinates never repeat, so key by cell and category. Edits lag up to the agreed time (often a day), so invalidate by event or TTL. Round the client's position only for the cache key, not for the final distance.

**Schema**: `geo_index(geohash, business_id)` as a compound primary key beats one row per geohash holding a JSON list, which needs locking on updates.

**Region split** by geography gives latency and data residency, but density is uneven; allocate capacity by traffic, not area.

## Nearby moving objects

*Drivers near a rider.* 1 M drivers reporting each 4 s = 250,000 updates/s.

```
driver app → gateway (WebSocket/gRPC) → location stream → partition by cell or city
   → in-memory index: driver → (cell, pos, ts), cell → set(driver)   [TTL ~30 s]
   → stream archive (analytics, trip trace)
rider request → cells in disk k → candidates → ETA from routing → match → lock driver
```

- Update sets only when the cell changes; otherwise just overwrite the position. This removes most set writes.
- Hold state in memory with a replica. Losing it costs one reporting interval, so do not write each ping to a durable database synchronously.
- **Match on ETA, not distance**: a driver 300 m away across a river may be 15 minutes off. Take about 20 to 50 by distance, then call routing.
- Assignment needs exclusivity: a short lease or compare-and-set on driver state.
- Hot cells (stadium, airport): finer cells there, or split a cell's set by hash.
- **Uber as described in [January 2024](https://newsletter.systemdesign.one/p/how-does-uber-find-nearby-drivers)** (free part only; 1 million requests/s in its title): H3 cell as shard key, candidates from the covering cells sorted by ETA. Raw positions go to Cassandra, which suits constant writes. Redis in front holds each driver's recent points, serves reads, and gives map matching the short run of points it needs; matched positions go to a separate Cassandra schema. The part to copy is keeping *raw* and *matched* tracks apart, so better matching can be rerun on old data. For a shard key choose a coarse resolution: fine cells send every search to many shards.

- **Adaptive reporting**: faster when moving or on a trip, slower when parked. Saves battery and load.
- **Nearby friends** differs: push updates only to online friends through pub/sub channels per user, compute distance at the receiver's server, and drop far ones.

## Geofencing

Point in polygon for many fences: cover each fence with S2 or H3 cells, store `cell → fence IDs`; on a point, look up its cell and ancestors, then run exact ray casting only for border cells (interior cells are certain).

**Bulk version, a spatial join**: "which city did each trip start in?" written as `JOIN ... ON contains(shape, point)` compares every trip with every city. Uber (2016) replaced it with a function that builds a quadtree or R-tree of the city shapes on the fly and looks up each trip ([slides](https://cdn.oreillystatic.com/en/assets/1/event/160/Big%20data%20processing%20with%20Hadoop%20and%20Spark%2C%20the%20Uber%20way%20Presentation.pdf)). The same works in any engine: broadcast the few polygons with an index, or join on cell ID and then test exactly.

Debounce entry and exit with hysteresis or dwell time, since GPS error of 5 to 50 m causes flapping.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Nearby place missing at some spots | Neighbour cells not queried | Query all 9, or a proper covering |
| Results in the ocean near (0,0) | Missing coordinates stored as zero | Validate; use null |
| Points in the wrong country | Lat and lon swapped | Typed coordinates; range check cannot always catch it |
| Slow downtown, fast elsewhere | Fixed cell size | Adaptive precision, per-cell caps |
| Errors near Fiji | Antimeridian not handled | Split boxes; use S2 or geography types |
| Ghost drivers | No expiry | TTL and timestamp check at read |

**Monitor**: candidates scanned per result returned (above ~10 means cells are too coarse), result count distribution by region, share of queries that widened, update lag, share of stale positions.

## Level 5 pointers

Samet, *Foundations of Multidimensional and Metric Data Structures*; Guttman (R-tree) and Beckmann et al. (R*-tree); Morton 1966 for Z-order, which geohash (Niemeyer, 2008) made popular; S2 and H3 documentation and source; learned spatial indexes as an open area.
