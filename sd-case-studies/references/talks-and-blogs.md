# Talks, engineering blogs and finding primary sources

No talk listed here was watched. Descriptions follow from titles unless marked [R] (recalled) or [V] (the abstract or a written account was read, December 2026). Attribute a claim to a talk only where a [V] line supports it.

## Talks by theme

| Theme | Talk |
|---|---|
| Fundamentals | [Distributed Systems in One Lesson](https://www.youtube.com/watch?v=Y6Ev8GIlbxc), Tim Berglund, Confluent |
| Tail latency | [Achieving Rapid Response Times in Large Online Services](https://www.youtube.com/watch?v=1-3Ahy7Fxsc), Jeff Dean, Google. Hedged requests and fan-out [R] |
| Microservices | [Netflix Guide to Microservices](https://www.youtube.com/watch?v=CZ3wIuvmHeM&t=2837s), Josh Evans |
| Growth stories | [Facebook](https://www.youtube.com/watch?v=QCHiNEw73AU), [Facebook performance](https://atscaleconference.com/videos/performance-scale-2018-opening-remarks/), [Instagram](https://www.youtube.com/watch?v=hnpzNAPiC0E), [Pinterest](https://www.youtube.com/watch?v=jQNCuD_hxdQ&list=RDhnpzNAPiC0E&index=11), [Dropbox](https://www.youtube.com/watch?v=PE4gwstWhmc), [Slack](https://www.infoq.com/presentations/slack-scalability), [Uber](https://www.youtube.com/watch?v=nuiLcWE8sPA), [Etsy](https://www.youtube.com/watch?v=LfqyhM1LeIU), [Twitter caching and infrastructure](https://www.youtube.com/watch?v=6OvrFkLSoZ0) |
| Databases | [YouTube backend](https://www.youtube.com/watch?v=5yDO-tmIoXY&feature=youtu.be), Sugu Sougoumarane, a creator of Vitess [R] |
| Flash sales, tenancy | Shopify: [80K RPS](https://www.youtube.com/watch?v=N8NWDHgWA28), [multi-data-centre](https://www.youtube.com/watch?v=F-f0-k46WVk) |
| Load balancing, CDN | [Facebook load balancing](https://www.youtube.com/watch?v=bxhYNfFeVF4), [Netflix CDN](https://www.youtube.com/watch?v=tbqcsHg-Q_o) |
| Live and media | [Facebook Live](https://www.youtube.com/watch?v=IO4teCbHvZw), [GIPHY](https://vimeo.com/252367076), [MindGeek](https://www.youtube.com/watch?v=RlkCdM_f3p4) |
| Real time and data | [Facebook real-time](https://www.usenix.org/conference/srecon17americas/program/presentation/erlich), [Alibaba](https://atscaleconference.com/videos/scaling-alibabas-real-time-infrastructure-for-global-shopping-holiday/), [Quora counters](https://www.infoq.com/presentations/quora-analytics), [Spotify data](https://www.youtube.com/watch?v=cdsfRXr9pJU) |
| SRE | [Google social](https://www.usenix.org/conference/srecon16/program/presentation/alvidrez), [Dropbox](https://www.youtube.com/watch?v=ggizCjUCCqE), [Google planet-scale](https://www.youtube.com/watch?v=H4vMcD7zKM0) |
| Networking | [Alibaba packet processing](https://www.youtube.com/watch?v=wzsxJqeVIhY&list=PLMu8-hpCxIVENuAue7bd0eCAglLGY_8AW&index=7), [Equinix interconnection](https://atscaleconference.com/videos/solving-large-scale-data-center-and-cloud-interconnection-problems/), [Salesforce in Greater China](https://www.salesforce.com/video/1757880/) |
| Builds and Git | [Google builds](https://www.youtube.com/watch?v=K8YuavUy6Qc), [Git at Microsoft](https://www.youtube.com/watch?v=g_MPGU_m01s) |

### Read in writing

| Talk | What was read | What it says |
|---|---|---|
| [Building Real Time Infrastructure at Facebook](https://www.usenix.org/conference/srecon17americas/program/presentation/erlich), Jeff Barber and Shie Erlich, SREcon17 Americas, March 2017 | Abstract only [V] | One shared set of systems carries device messaging, presence, push notifications, and live comments and reactions for Facebook, Messenger and Instagram, with over 1 billion daily users. Focus: low latency, lower risk of failure, easier recovery. The abstract gives no mechanism |
| [Building Reliable Social Infrastructure for Google](https://www.usenix.org/conference/srecon16/program/presentation/alvidrez), Marc Alvidrez, SREcon16, April 2016 | Abstract only [V] | Social products *require* what reviewers call anti-patterns: global mutable data with many updates and ACID needs, no natural shard key, hot spots, and interactive latency worldwide. The solutions are in the recording, not the abstract |
| What I Wish I Had Known Before Scaling Uber to 1000 Services, Matt Ranney, 2016 | Third-party write-up [V] | Summarised in [marketplaces-commerce.md](marketplaces-commerce.md) |
| Scaling Uber's Real-time Market Platform, Matt Ranney, 2015 | Third-party write-up [V] | Same file, under dispatch |
| Architecture at Scale at ESPN, Manny Pelarinos, InfoQ | Third-party write-up, 2013 [V] | Summarised in [web-scale-classics.md](web-scale-classics.md) |

The Google abstract doubles as a checklist. If a design has all four properties, sharding advice written for tenant-shaped data will not fit; look at Spanner, TAO and Memcache in [classic-papers.md](classic-papers.md).

First three to watch: Jeff Dean for why averages mislead, Josh Evans for failure in service graphs, Pinterest for cutting technology.

**Getting value from a talk**: find the slides or transcript first (InfoQ has transcripts); note the *date*; write the six parts from [using-cases.md](using-cases.md); go to the questions at the end, where costs are admitted.

## Top engineering blogs

One guide's nine favourites are Netflix, Uber, Cloudflare, Meta, LinkedIn, Discord, AWS Architecture, Slack and Stripe. What each is best for [R]:

| Blog | Strongest on |
|---|---|
| Cloudflare | Postmortems with real detail; networking, DNS, attacks |
| Netflix | Resilience, streaming, data platform |
| Uber | Storage, geospatial, large service estates |
| Meta | Caching, very large fleets, hardware |
| LinkedIn | Kafka, data infrastructure |
| Discord | Few posts, each deep; storage, Elixir, Rust |
| Slack | Real-time delivery, zones, database migration |
| Stripe | APIs, idempotency, correctness in payments |
| AWS Architecture | Patterns on AWS services. Vendor view; the Builders' Library is more neutral on practice |

Worth adding: Figma, Shopify, Dropbox, GitHub, Datadog, Jane Street, Zerodha.

## Company engineering blogs

The complete lists (about 87 links) are in [sources.md](sources.md) under "Company engineering blogs". Grouped for finding a precedent by domain:

| Domain | Blogs in the list |
|---|---|
| Social, content | Facebook, Instagram, Twitter, Pinterest, Reddit, Quora, Flickr, Yelp, Foursquare, Nextdoor, Yammer, SoundCloud, Bandcamp, Spotify, Songkick |
| Marketplace, travel, delivery | Airbnb, Uber, Lyft, DoorDash, Booking.com, eBay, Etsy, Groupon, Wish, Myntra, Oyster |
| Payments, finance | Stripe, Square, PayPal, Simple, Jane Street |
| Infrastructure, cloud | AWS, Google, Microsoft, Heroku, Cloudera, Fastly, GitHub, Snowflake, Splunk, Scalyr, GoDaddy, Intel |
| Productivity, SaaS | Slack, Dropbox, Box, Evernote, Atlassian, Salesforce, HubSpot, Twilio, WebEngage, Palantir, Bitly |
| Media, learning, games | Netflix, Coursera, Zynga |
| Aggregator | High Scalability, best for 2008-2016 architectures. Old `highscalability.com/blog/...` links redirect to new addresses without the date, so note the date from the old URL |

Many of these moved or closed: several are Tumblr or Medium sites, `techblog.netflix.com` became `netflixtechblog.com`, Instagram's Tumblr moved, and Simple shut down [R]. A dead link in the list does not mean the article is gone.

## Finding the primary source

1. Search `sources.md` for the company.
2. Search the web for the *internal project name* plus the company ("Magic Pocket Dropbox"). Names are more precise than topics.
3. Prefer the company's own domain, the paper at the conference site, or the speaker's slides, over newsletters.
4. If the page is gone or refuses loading: try the new blog domain with the same title, the Internet Archive, the InfoQ write-up of that date, or the Hacker News thread, where authors often answer questions.
5. PDFs may come back as binary. Extract the text with `pdftotext -layout file.pdf` before quoting.
6. Look forward in time: "company + system + 2025", "deprecated", "migrating from", "lessons learned".
7. Record title, date, URL, and whether it was opened or only seen in results.

Useful query shapes: `"moving away from" cassandra engineering blog`, `site:usenix.org <topic> production`, `<system> postmortem`, `<company> <system> "p99"`.

If only a secondary source can be reached, say so and lower the confidence of the numbers, keeping the mechanism if several sources agree.
