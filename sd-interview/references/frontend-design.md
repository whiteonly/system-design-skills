# Front-end system design

For rounds where the "system" is the client: rendering, state, network use and interaction. The backend of the same timeline is in `feeds-and-social.md`; rendering modes, Core Web Vitals and SEO in depth are in `sd-engineering-practice`.

## How this round differs

Two kinds of question ([Tay, 2025](https://newsletter.systemdesign.one/p/system-design-interview-twitter)):

| Kind | Example | What decides the score |
|---|---|---|
| Application | Timeline, booking site, video player, document editor | Layers, data flow, rendering choice, API use |
| Component | Autocomplete, image carousel, modal dialog | Keyboard and focus behaviour, accessibility, async races, a clean interface |

The hard part moves with the product: a feed is about lists and pagination, a shop about first load, SEO, forms and localisation, a player about streaming protocols, an editor about concurrent changes. Find it early, as in any round.

The article's order of work is called RADIO: requirements, architecture, data model, interface, optimisations. It is the eight parts from the main skill seen from the browser. Take the middle three in any order, and keep a good third of the time for the last. A common failure is spending twenty minutes on frameworks.

## Design a timeline front end like Twitter

**Scope.** Scroll a personal feed of text and image posts, like and repost, open a post with replies, compose. Quality targets to propose: first posts visible within 2.5 s on a mid-range phone, smooth scrolling, a like shown within 100 ms, no jumps in layout. Ask about slow devices and networks, languages, and accessibility level.

**Estimates that decide something** (assumptions). A page of 20 posts is 20-40 KB of JSON, while its images are 2-4 MB: media dominates the network. A user who scrolls 1,000 posts at 100 DOM nodes each would leave 100,000 nodes: the list must be windowed.

**Architecture.**

```
view (list, post, composer)  <--reads--  store (entities by ID, UI state)
        | user actions                         ^ normalised results
        v                                      |
      actions  -------------------->  data access (fetch, retry, dedupe, cursors, cache rules)  <-->  API
```

The view never calls the network, and the API can change without touching the view. In a single-page application the store lives across navigation, which is the real gain: opening a post from the feed is instant because its text is already there, and only the replies are fetched.

**Where to render.**

| Choice | Good | Cost | For this product |
|---|---|---|---|
| Client only | Simple servers, app-like | Blank until script and data arrive | Reasonable behind a login |
| Server, then hydrate | Early first paint, crawlable | Render servers; the page looks ready before it responds | Public post pages, which are shared and indexed |
| Hybrid | First screen from the server, the rest on the client | Two environments to keep equal | Default if the team already has such a framework |

A personal feed has no SEO value, so server rendering buys only speed there. The author suspects that is why Twitter renders on the client; it is an inference, not a published fact.

**Data model in the client.** Normalise: `posts[id]`, `users[id]`, `media[id]`, and `timelines[key] = {ids[], next_cursor, newest_id}`. A changed avatar or like count is then one write that shows everywhere, and pages merge and deduplicate by ID. Normalising costs CPU on weak phones, so the server may send the payload already split; the article says Twitter does this (2025).

**API.**

```
GET    /v1/timeline?cursor=&limit=20       -> {entities, ids[], next_cursor}
PUT    /v1/posts/{id}/like   DELETE same   -> 204       -- a state, so repeating is safe
POST   /v1/media                           -> {media_id, upload_url}
POST   /v1/posts {text, media_ids[]}  Idempotency-Key
```

Take the user from the session, never from a parameter. With cookie sessions also protect writes against cross-site request forgery.

**Deep dives.**

- *Windowed list.* Render only the posts near the viewport and keep the scroll height with spacers. Post heights vary, so estimate, measure after render, and correct above the viewport without moving what is being read. You lose the browser's find-in-page and simple screen-reader order: use the `feed` role with position attributes, and keep the focused item mounted.
- *Pagination.* Offsets duplicate or skip posts when new ones arrive at the top. Use a cursor. If the feed is ranked, the cursor is an opaque token that refers to the server's candidate list; "after post X" works only in time order.
- *New posts.* Do not push them in above the reader. Show a "12 new posts" control, and insert on click. Fetch newer items with the newest known ID.
- *Optimistic actions.* Change the store at once, send the request, undo on failure with a message. The trap is quick toggling: like, unlike, like. Send the *final* state, allow one request in flight per post, and ignore answers older than the last action. A server count that arrives meanwhile must not erase the local change.
- *Images.* Reserve space from known width and height; offer sizes with `srcset`; load lazily with a margin of a screen or so; show a blurred placeholder. Do not lazy-load the first visible image, because that delays the largest paint.
- *Script size.* Split by route (post page), by content type actually on screen (poll, video), and by interaction (emoji picker, hover card). Prefetch the likely next piece when idle.
- *States.* Skeletons that match the final layout, an inline retry at the point of failure, an empty state that differs from an error, and drafts kept locally so a failed post is not lost.
- *Safety.* Post text is untrusted input: render as text, linkify with a parser, and set a content security policy.

**Bottlenecks and failures.** Memory growth in a long session (evict entities no list refers to), a slow device (measure on one), a new release whose old script chunks have vanished (keep old files for some days, reload on a missing chunk). Watch from real users: largest paint, interaction delay, layout shift, dropped frames while scrolling, failed actions.

**Follow-ups.** Offline reading (service worker plus stored entities), several tabs (share one live connection), video that plays when visible, right-to-left languages, live updates over the platform in `live-interaction.md`.

> Source note: the article says that single-page applications rely on client rendering. One can also have its first screen rendered on the server, which is the hybrid that the article itself describes. Only its free part was read. The points on toggling, ranked cursors, new posts, accessibility and safety are ours.
