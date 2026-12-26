# Front-end rendering, web performance and SEO

CDN design is in sd-caching, protocols in sd-networking. JavaScript engine details are in `runtimes-and-gc.md`.

## How browsers render a page

1. **Navigate**: DNS, TCP, TLS, request; first byte arrives.
2. **Parse HTML → DOM**, incrementally as bytes arrive. A *preload scanner* looks ahead for resources so that a blocking script does not hide them.
3. **Parse CSS → CSSOM.** CSS blocks rendering. It also blocks any later script, because the script might read styles.
4. **Run JavaScript.** A plain `<script>` stops the parser. `defer` runs after parsing, in order; `async` runs whenever it lands; modules defer by default.
5. **Style**: DOM + CSSOM → computed styles and a render tree. `display:none` is excluded; `visibility:hidden` still takes space.
6. **Layout**: geometry of each box.
7. **Paint**: display lists per layer.
8. **Composite**: raster tiles, assemble on the GPU, on a separate thread.

Cost depends on where a change enters:

| Change | Work |
|---|---|
| `width`, `top`, font, inserting nodes | Layout + paint + composite |
| `color`, `box-shadow` | Paint + composite |
| `transform`, `opacity` | Composite only, so animate these |

At 60 Hz the frame budget is 16.7 ms, of which about 10 ms is yours. **Layout thrashing** is reading geometry after writing style in a loop, forcing synchronous layout each time:

```js
const h = items.map(el => el.offsetHeight);          // all reads
items.forEach((el, i) => { el.style.height = h[i] * 2 + 'px'; });  // then writes
```

`content-visibility: auto` skips off-screen work. Excess `will-change` layers eat GPU memory.

## CSS essentials for engineers

CSS separates presentation from content. **Source correction**: it is a style sheet language, not a markup language.

The **cascade** picks a winner in this order: origin and importance → context (shadow DOM) → inline styles → cascade layers (`@layer`) → specificity (ids, classes/attributes, elements) → scope proximity → source order. `!important` reverses layer order, a common surprise. Teams tame it with layers, low specificity, and scoped styles (CSS Modules, utility classes).

Layout: **Flexbox** for one dimension, **Grid** for two. Responsive: `min-width` media queries, `clamp()`, container queries for components, logical properties for right-to-left. Animations and transitions run without JS; honour `prefers-reduced-motion`. For consistency across products, expose colours and spacing as custom properties (design tokens). See Salesforce's [team model for scaling a design system](https://medium.com/salesforce-ux/the-salesforce-team-model-for-scaling-a-design-system-d89c2a2d404b) for the organisational half.

## Performance metrics

**Core Web Vitals**, judged at the 75th percentile of real visits, mobile and desktop separately:

| Metric | Measures | Good | Poor | Usual cause |
|---|---|---|---|---|
| LCP | Largest content visible | ≤ 2.5 s | > 4 s | Slow server, late-discovered image, blocking CSS |
| INP | Responsiveness across the visit | ≤ 200 ms | > 500 ms | Long JS tasks, big re-renders |
| CLS | Unexpected movement | ≤ 0.1 | > 0.25 | Images without size, injected banners, font swap |

INP replaced FID in March 2024.

Diagnostic metrics:

| Metric | Use | Note |
|---|---|---|
| TTFB | Server + network start | Aim ≤ 0.8 s; includes redirects |
| FCP | First text or image painted | Good ≤ 1.8 s |
| DOMContentLoaded | HTML parsed and deferred scripts done | **Source correction**: it can be delayed by CSS, when a script waits for it |
| Load time (`load` event) | All initial resources | Weak link to experience, especially in SPAs |
| Above-the-fold time | Idea behind LCP | Use LCP |
| Request count | Overhead | Matters less with HTTP/2 and 3; priorities and total bytes matter more |
| Page weight | Transfer cost | Split by type; 100 KB of JS costs far more than 100 KB of image |
| Round-trip time | Distance | TCP + TLS 1.3 + request = 3 RTT to the first byte: 450 ms at 150 ms RTT |
| Render-blocking resources | Directly delay FCP | Target: one small stylesheet |

**Lab versus field**: Lighthouse is one synthetic load for debugging and CI. Real-user data decides whether users are happy. They often disagree because real devices, caches and interactions differ.

```js
import { onLCP, onINP, onCLS } from 'web-vitals';
const send = m => navigator.sendBeacon('/rum', JSON.stringify(
  { name: m.name, value: m.value, id: m.id, page: routeTemplate(location) }));  // template, not raw URL
onLCP(send); onINP(send); onCLS(send);
```

## Optimising front-end performance

Work in this order; each step is useless if an earlier one dominates.

1. **Server and network**: cache HTML at the edge, avoid redirects, `preconnect` to the critical origin. The first TCP window is about 10 packets x 1,460 B ≈ 14 KB, so put what the first paint needs there.
2. **LCP resource**: discoverable in HTML, `fetchpriority="high"`, right size and format (AVIF/WebP, `srcset`), and *never* `loading="lazy"`.
3. **JavaScript**: ship less.
   - *Code splitting* per route and *dynamic `import()`* on interaction.
   - *Tree shaking* needs ES modules and `"sideEffects": false`; barrel files defeat it.
   - *Compression*: Brotli for static, zstd or gzip for dynamic. Minify as well.
4. **Main thread**: split tasks over 50 ms (`scheduler.yield()`), use workers, debounce, memoise costly components.
5. **Rendering volume**: *windowing*: render only visible rows of a long list (~30 rather than 10,000). It breaks in-page find and needs care for accessibility.
6. **Stability**: `width`/`height` or `aspect-ratio`, reserved ad slots, `font-display` with metric overrides.
7. **Third parties**: tag managers and chat widgets are often the largest cost. Give each an owner and a budget; load after interaction.

| Hint | Meaning | Danger |
|---|---|---|
| `preconnect` | Open connection now | Use for at most 2-4 origins |
| `preload` | Needed on *this* page, fetch now | Overuse steals bandwidth from the LCP image |
| `prefetch` | Likely needed on the *next* page, low priority | Wasted data |
| Speculation Rules | Prerender the next page | Side effects and analytics fire early; Chromium-based browsers |

**Budget worked example**: 300 KB of compressed JS at 1.6 Mbit/s takes 300 x 1,024 x 8 / 1.6M = 1.5 s to download, then perhaps 1 MB of source to parse and run on a slow phone. Enforce it in CI (`size-limit`, Lighthouse CI) and fail the build: performance regresses by default.

## Rendering architecture

| Mode | HTML made | Good for | Cost |
|---|---|---|---|
| CSR | In browser | Logged-in tools | Slow first view, weak SEO |
| SSR | Per request | Personalised public pages | Server CPU, TTFB, hydration |
| SSG | At build | Docs, marketing | Build time with page count |
| ISR / stale-while-revalidate | Built, refreshed in background | Large catalogues | Staleness |
| Streaming SSR | In chunks | Slow sections | Status code is already sent when a late error occurs |
| Islands / partial hydration | Static with live parts | Content sites | Framework choice |
| Server components | Server, zero client JS for that part | React apps heavy in data | Complexity, server/client boundary; patch promptly |

Default: content → SSG or cached SSR; app behind login → CSR or light SSR; shop → cached SSR/ISR for catalogue, client-side for cart. **Hydration** is SSR's hidden bill: the page looks ready but ignores taps until JS runs, which shows up as poor INP.

Micro-frontends solve team independence, not performance. Expect duplicated frameworks and inconsistent UI; adopt only when many teams truly need separate deploys.

## Front-end failure modes

| Symptom | Cause | Fix |
|---|---|---|
| `ChunkLoadError` after deploy | Old HTML asks for removed hashed files | Keep old assets for days; reload once on failure |
| Users stuck on an old version | HTML cached long or a service worker | HTML `no-cache`, hashed assets `immutable`; kill-switch worker |
| Private data shown to others | Personalised HTML cached at the edge | `private`/`no-store`; key by session only on purpose |
| Hydration mismatch | Time, locale or random values differ | Same inputs, render on the client only |
| Memory climbs in an SPA | Listeners, timers, detached DOM | Clean-up; heap snapshots |
| Blank page | One uncaught error | Error boundaries, error-rate alert per release |
| Slow only for some | Long tail of devices and networks | Segment RUM by device, country, connection |

## Search engine optimisation

**Pipeline**: crawl → render (JavaScript, possibly later) → index → rank and serve.

**Source corrections**: the source describes stop-word removal, keyword placement and removal of dynamic URLs. Modern engines interpret phrases and meaning, so stop words count. URLs with query parameters are crawlable; the trouble is *unbounded* parameter combinations. Core Web Vitals were announced in May 2020 and became a Google ranking signal in mid-2021, and a modest one: relevance comes first.

Engineering checklist:

| Area | Do | Mistake |
|---|---|---|
| Crawl | Real `<a href>` links, shallow hierarchy, XML sitemap (max 50,000 URLs or 50 MB each) | Links only through `onclick` |
| Control | `robots.txt` stops *crawling*; `noindex` stops *indexing* | Using both: a blocked page's `noindex` is never seen |
| Duplicates | One canonical URL; consistent host, slash, https | Faceted filters creating millions of URLs |
| Content | Unique title and description, headings, useful text | Keyword stuffing |
| URLs | Short, descriptive, hyphens rather than underscores | Changing them without 301s |
| Rendering | Main content and links in the server HTML | Relying on client rendering; many AI and social crawlers run no JS |
| Status | Real 404/410; 503 with `Retry-After` for maintenance | "Not found" with status 200 (soft 404) |
| Meaning | schema.org JSON-LD for products, articles, events | Markup that does not match the page |
| Languages | Reciprocal `hreflang` plus `x-default` | Forced redirect by IP |
| Links | Earn them with original, useful material | Buying links |

**Keyword choice**: match intent, value to the business and realistic competition. A specific phrase you can win beats a generic one.

**Site migration**: export all URLs with traffic and links, map each old URL to its closest new one with a single 301, keep redirects at least a year, submit new sitemaps, watch Search Console coverage and server logs daily. Launching with staging's `noindex` or `Disallow: /` still in place is the classic disaster: test for it in CI.

Monitor: indexed versus submitted pages, crawl errors, crawler hits by status code from logs, field CWV, organic clicks by template.

## Level 5

HTML Standard (event loop, script processing); Chromium's *RenderingNG* and *Life of a Pixel*; web.dev and the `web-vitals` source; HTTP Archive's yearly *Web Almanac* for data; Google Search Central docs. Open questions: hydration cost (resumability), attributing INP to code, visibility in AI-generated answers.
