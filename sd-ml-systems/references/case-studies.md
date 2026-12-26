# Company cases: what to study in each

An index from problem to public write-up. Evidence level is marked:

- **Read**: the article was read; the lesson and its numbers are explained in the linked topic file.
- **"Source says"**: taken from the source repo's description, not from the article.
- Everything else: only the title was used. Open the article before citing details.

Links missing here because of length are in [sources](sources.md); search by company.

Contents: How to read a case · Read cases, by the question they answer · The twelve cases the source describes · By theme · Patterns that recur

## How to read a case

Extract the same facts from each, otherwise it stays an anecdote:

1. Decision being automated, and what was there before.
2. Label and how late it arrives.
3. Mode: batch, online, streaming, edge.
4. First model that shipped, and why it was replaced.
5. Offline metric, online metric, and whether they agreed.
6. What broke, and what they would do differently.
7. Date. Tooling from before 2020 is mostly history; framing, data and evaluation lessons last.
8. **What is missing.** Look for the baseline, the false-alarm rate, the size of the gain, and whether it launched at all.

## Read cases, by the question they answer

| Your question | Case (year) | Answer in short | Details |
|---|---|---|---|
| Where can ML pay back fast with little risk? | Dropbox Cannes (2021) | Predict which precomputed work nobody will use: an estimated $1.7M a year of cost for $9,000 a year of ML | [framing](framing-and-metrics.md) |
| Rules decide *when* to act; can ML do better? | Dropbox payments (2021) | Rank time slots, one model for all retries | [framing](framing-and-metrics.md) |
| Why did a better model bring nothing? | Booking.com (2019) | Saturation, too few changed decisions, wrong proxy, latency | [framing](framing-and-metrics.md), [evaluation](evaluation-and-experiments.md) |
| How do I speed up experiments? | Indeed recommendations (2016) | Ship parts, combine at request time | [evaluation](evaluation-and-experiments.md) |
| How do I check a launch without users seeing it? | Yelp wait times (2019) | Dark launch must reproduce offline predictions exactly | [evaluation](evaluation-and-experiments.md) |
| No labels, but we own a related table | Yelp popular dishes (2019) | Match the table to text for training labels; people judge precision | [data](data-and-features.md), [NLP](forecasting-vision-nlp.md) |
| Feature reads are the bottleneck | LinkedIn Concourse (2018) | Bring features to the scorer with matching partitions | [data](data-and-features.md) |
| "Recently active" signal at huge volume | Box Graph (undated in the text read) | Decayed counters updated per event | [data](data-and-features.md) |
| How complex should a price model be? | Skyscanner PricingNet (2017) | Inputs beat architecture; a thesis, not a launch | [forecasting](forecasting-vision-nlp.md) |
| Processing billions of files affordably | Dropbox image text (2018) | Measure the mix, gate, cap pages, fix thread settings | [vision](forecasting-vision-nlp.md) |
| Is deep learning needed for this vision task? | Zillow 3D Home (2018) | Mostly geometry; one small learned part | [vision](forecasting-vision-nlp.md) |
| Test screens for visual faults | eBay GUI testing (2018) | Train on deliberately broken mock-ups; a pilot | [vision](forecasting-vision-nlp.md) |
| Group a news stream | Flipboard (2017) | Few dimensions, neighbours, two radii | [clustering](forecasting-vision-nlp.md) |
| Find repeat offenders | Stripe (undated in the text read) | Learn pair similarity, then connected components | [fraud](fraud-and-moderation.md) |
| Stop fake sign-ups | LinkedIn (2018) | Funnel: registration, cluster, activity, people | [fraud](fraud-and-moderation.md) |
| Moderate photos and video with few reviewers | Yelp (2021, 2024) | Recall stage, precision stage, hide, review | [moderation](fraud-and-moderation.md) |
| Remove embarrassing suggestions | Indeed jobs filter (2019) | Rules plus a model of dislike | [recommendation](recommendation-and-ranking.md) |
| Many teams rebuild personalisation | Spotify (2016) | Serve user vectors, switch versions together | [recommendation](recommendation-and-ranking.md) |
| Replace keyword search with a neural one? | Zalando (2018) | Handles typos and languages; combine, don't replace | [recommendation](recommendation-and-ranking.md) |
| Similar items at a billion scale | eBay (2023), Flickr (2017) | Filter during the graph walk; compress vectors | [recommendation](recommendation-and-ranking.md), [serving](serving.md) |
| Click prediction outgrew one machine | Yelp ads (2018) | Boosted trees trained on a cluster | [recommendation](recommendation-and-ranking.md), [training](distributed-training.md) |
| What is special about ML in trading? | Jane Street (2017) | Weak signal, market reacts to you, own trades pollute data; an overview without system detail | [data](data-and-features.md) |
| Do we need a shared ML platform? | Yelp (2020), Zalando (2022), eBay PyKrylov (2020) | Thin wrappers, one strict path to production, unmodified user code | [training](distributed-training.md) |
| Same model, different scores in production | Yelp (2020) | 64-bit input to a 32-bit library: about 35% of rows near-random | [serving](serving.md) |
| Assistant over internal documents | Uber Genie (2024), eBay Altus Care (2018) | Grade the documents too; search plus page context is the baseline | [LLM applications](llm-applications.md) |
| Forecast for many countries | Spotify (2022) | Split mature, new and custom markets | [forecasting](forecasting-vision-nlp.md) |
| Count things without seeing anyone's data | Apple (2017) | Noise on the device; budget is per record | [responsible ML](responsible-ml.md) |
| Near-perfect scores | CERN (2016) | Label built from the inputs | [data](data-and-features.md) |
| Find similar code | Facebook Aroma (2019) | Match syntax-tree features to get 1,000 candidates, rerank by structure, cluster, show the common part | here |
| Let non-specialists reuse training pipelines | [Facebook FBLearner Flow](https://engineering.fb.com/2016/05/09/core-data/introducing-fblearner-flow-facebook-s-ai-backbone/) (2016) | Typed workflow inputs, a launch form generated from them, every run recorded; under 150 authors served over 25% of engineers | here |

## The twelve cases the source describes

| Case | What the source says it shows | Use it for |
|---|---|---|
| Airbnb home value (2017) | Whole workflow from features to production | Notebook-to-production path |
| Netflix streaming quality (2018) | Predicting network quality, device anomalies, predictive caching | ML inside infrastructure, not just content |
| [Booking.com, about 150 models](https://blog.acolyer.org/2019/10/07/150-successful-machine-learning-models/) (2019) | **Read**, as a summary by Adrian Colyer. The paper never lists its "six lessons"; he inferred them from its sections | Metric layers, experiment design |
| Chicisimo fashion app (2018) | Framing vague taste and collecting data for it | Cold start with no labels |
| Airbnb Experiences ranking (2019) | Staged growth of a ranker with boosted trees, personalisation, online scoring | Model answer to "design a ranker" |
| [Lyft fraud](https://eng.lyft.com/from-shallow-to-deep-learning-in-fraud-9dafcbcef743) (2018) | Logistic regression first, deeper later; interpretability against performance | Evolution under adversaries |
| [Instacart, space and time](https://tech.instacart.com/space-time-and-groceries-a315925acf3a) (2017) | Assigning shoppers and routing them | Prediction plus optimisation |
| [Uber big data platform](https://eng.uber.com/uber-big-data-platform/) (2018) | Warehouse to Hadoop to incremental processing with Hudi | Data layer below ML; see `sd-search-geo-bigdata` |
| Dropbox OCR (2017) | Word detector and recogniser as separate pipelines, in-house annotation | Multi-model pipelines, labelling tools |
| [Uber Michelangelo](https://eng.uber.com/scaling-michelangelo/) | Platform and team organisation | Platform scope |
| [Netflix recommender talk](https://bit.ly/2XXLEDV) (2018) | Deep learning for recommendation | Where deep models help |
| [Netflix reliability talk](https://bit.ly/2ONtXmp) (2017) | Reliable algorithms across many problem types | Monitoring, fallbacks |

## By theme

Cases marked **R** were read and appear in the table above.

**Platforms and infrastructure**: Yelp **R**, Zalando **R**, eBay PyKrylov **R**, Etsy, Uber, Lyft (LyftLearn, Flyte, feature serving, reinforcement learning), Horovod. Discussed in [distributed training](distributed-training.md). [Pivotal](http://engineering.pivotal.io/post/scaling-machine-learning-to-recommend-driving-routes/) covers moving a prototype to production. Links that no longer give the article, so take no lesson from them: Taboola's prototype-to-production post, DoorDash's real-time predictions talk (abstract only), and the Towards Data Science pipeline article.

**Recommendation, ranking, notifications**: Lyft, Etsy, Instagram, BBC, Quora, Booking.com's ranking platform are linked in [recommendation](recommendation-and-ranking.md). [Indeed jobs filter](https://engineering.indeedblog.com/blog/2019/09/jobs-filter/) **R**, [Indeed recommendations](http://engineering.indeedblog.com/blog/2016/04/building-a-large-scale-machine-learning-pipeline-for-job-recommendations/) **R**, [LinkedIn Concourse](https://engineering.linkedin.com/blog/2018/05/concourse--generating-personalized-content-notifications-in-near) **R**, [Spotify](https://labs.spotify.com/2016/08/07/commodity-music-ml-services/) **R**. Also [Hulu content relevance](https://medium.com/hulu-tech-blog/content-based-video-relevance-prediction-b2c448e14752), [TripAdvisor experiences](https://www.tripadvisor.com/engineering/personalized-recommendations-for-experiences-using-deep-learning/).

**Embeddings and similarity**: [eBay](https://tech.ebayinc.com/engineering/ebays-blazingly-fast-billion-scale-vector-similarity-engine/) **R**, [Flickr](https://code.flickr.net/2017/03/07/introducing-similarity-search-at-flickr/) **R**, [Pinterest PinText](https://medium.com/pinterest-engineering/pintext-a-multitask-text-embedding-system-in-pinterest-b80ece364555) and SearchSage, [Etsy user journeys](https://codeascraft.com/2018/07/12/modeling-user-journey-via-semantic-embeddings/). Question to ask each: how are embedding versions rolled out?

**Fraud, trust, moderation, payments**: [Stripe](https://stripe.com/blog/similarity-clustering) **R**, [LinkedIn](https://engineering.linkedin.com/blog/2018/09/automated-fake-account-detection-at-linkedin) **R**, Yelp photos and video **R**, [Dropbox payments](https://dropbox.tech/machine-learning/optimizing-payments-with-machine-learning) **R**; Lyft and Etsy, linked in [fraud](fraud-and-moderation.md).

**Forecasting, arrival times, pricing, matching**: Yelp **R**, Skyscanner **R**, Spotify **R**; Uber, Lyft, Instacart, Go-Jek, GoDaddy, linked in [forecasting](forecasting-vision-nlp.md).

**Vision and media**: [Zillow](https://www.zillow.com/engineering/behind-zillow-3d-home-backend-algorithms/) **R**, [Dropbox image text](https://dropbox.tech/machine-learning/using-machine-learning-to-index-text-from-billions-of-images) **R**, [Yelp popular dishes](https://engineeringblog.yelp.com/2019/10/discovering-popular-dishes-with-deep-learning.html) **R** (a text problem, despite the photos). Also Airbnb, YouTube, Netflix, Mercari (image classification; architecture search for prohibited items), [Allegro frame detection](https://allegro.tech/2016/12/deep-learning-for-frame-detection.html), [TripAdvisor photos](http://engineering.tripadvisor.com/improving-tripadvisor-photo-selection-deep-learning/), [Condé Nast handbags](https://technology.condenast.com/story/handbag-brand-and-color-detection), [iHeartRadio music mapping](https://tech.iheart.com/mapping-the-world-of-music-using-machine-learning-part-2-aa50b6a0304c).

**Text, topics, support**: [Flipboard](http://engineering.flipboard.com/2017/02/storyclustering) **R**; Uber Genie **R**, eBay Altus Care **R**, Uber COTA, [GitHub topics](https://githubengineering.com/topics/), [Medium tags](https://medium.engineering/mapping-mediums-tags-1b9a78d77cf0), Condé Nast content analysis.

**Cost saving and engineering tools**: [Dropbox Cannes](https://dropbox.tech/machine-learning/cannes--how-ml-saves-us--1-7m-a-year-on-document-previews) **R**, [eBay GUI testing](https://www.ebayinc.com/stories/blogs/tech/gui-testing-powered-by-deep-learning/) **R**, [Facebook Aroma](https://code.fb.com/developer-tools/aroma/) **R** code recommendation.

**Graphs, science, other**: [Box Graph](https://blog.box.com/blog/box-graph-how-we-built-spontaneous-social-network/) **R**, [Jane Street](https://blog.janestreet.com/real-world-machine-learning-part-1/) **R**, Airbnb knowledge graph, CERN (slides) **R**, Monsanto and Foursquare clustering.

## Patterns that recur

Where cases that were read support a pattern, they are named. The rest is general engineering observation.

- **Simple model first, on purpose.** Dropbox (Cannes), Stripe, Yelp (waits, ads) and Dropbox (payments) all shipped boosted trees. Cannes chose the simple model to get serving, metrics and reporting right before adding complexity.
- **Cheap gate, expensive model, person.** Yelp moderation, Dropbox image text and LinkedIn sign-ups share this shape. The gate's misses are invisible later, so sample them.
- **Approximate and fresh beats exact and late.** Indeed's 30% more clicks came from delivering the same recommendations sooner. Concourse replaced a pipeline that was 6 to 10 hours behind.
- **Move the last step to request time.** Indeed ships parts and Spotify ships vectors; both gained faster experiments and reuse.
- **Rules stay.** Indeed, Yelp and Stripe keep rules for certain cases, for speed of reaction, or to choose candidates.
- **Infrastructure settings can outweigh model work.** Dropbox tripled OCR throughput by turning off threads.
- Platforms follow the third or fourth team that rebuilds the same thing.
- Ranking and matching systems end up as prediction plus optimisation plus rules, with separate owners.
- Teams describe launches more readily than failures or retirements, so treat published gains as a biased sample. Several of these posts give no effect size (Dropbox payments, Zalando, Yelp moderation) or use an undefined metric (Indeed's match quality).
