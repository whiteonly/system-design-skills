# Sources (112 links)

Every link the nine source repos list for this topic, grouped as they group them. Availability was not checked, and some are old. Search this file by company or technology instead of reading it whole.

## system-design-101

### cloud-distributed-systems (49)

- [A Cheat Sheet for Designing Fault-Tolerant Systems](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/a-cheat-sheet-for-designing-fault-tolerant-systems.md)
- [Cloud Disaster Recovery Strategies](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/cloud-disaster-recovery-strategies.md)
- [How to Design for High Availability](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/how-do-we-design-for-high-availability.md)
- [How to Detect Node Failures in Distributed Systems](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/how-do-we-detect-node-failures-in-distributed-systems.md)
- [How to Handle Web Request Errors](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/how-to-handle-web-request-error.md)
- [Resiliency Patterns](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/resiliency-patterns.md)
- [Retry Strategies for System Failures](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/how-do-we-retry-on-failures.md)
- [Top 6 Cases to Apply Idempotency](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/top-6-cases-to-apply-idempotency.md)

## system-design

###  > **Chapter I**

- [Availability](https://github.com/karanpratapsingh/system-design#availability)

###  > **Chapter IV**

- [Circuit breaker](https://github.com/karanpratapsingh/system-design#circuit-breaker)
- [Rate Limiting](https://github.com/karanpratapsingh/system-design#rate-limiting)
- [Idempotency](https://github.com/karanpratapsingh/system-design#idempotency)
- [SLA, SLO, SLI](https://github.com/karanpratapsingh/system-design#sla-slo-sli)
- [Disaster recovery](https://github.com/karanpratapsingh/system-design#disaster-recovery)

## system-design-resources

### Rate Limiting

- [Circuit Breaker Algorithm](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Uber Rate Limiter](https://github.com/uber-go/ratelimit/blob/master/ratelimit.go)

### Single Point of Failure

- [Avoiding Single Points of Failure](https://medium.com/the-cloud-architect/patterns-for-resilient-architecture-part-3-16e8601c488e)
- [Netflix Multi-Region Availability](https://netflixtechblog.com/active-active-for-multi-regional-resiliency-c47719f6685b)
- [Oracle Single Points of failure](https://docs.oracle.com/cd/E19693-01/819-0992/fjdch/index.html)
- [DNS single point of failure 2004](http://www.tenereillo.com/GSLBPageOfShame.htm)
- [DNS traffic management by Shopify](https://shopify.engineering/introduction-dns-traffic-management)
- [Sharding](https://medium.com/@jeeyoungk/how-sharding-works-b4dec46b3f6) (not found, December 2026)

### Testing Distributed Systems

- [Deterministic Testing](https://www.youtube.com/watch?v=4fFDFbi3toc)
- [TLA+ by Leslie Lamport](https://lamport.azurewebsites.net/tla/tla.html)
- [Jepsen](https://jenpsen.io)

## awesome-scalability

### Principle

- [Principles of Chaos Engineering](https://www.usenix.org/conference/srecon17americas/program/presentation/rosenthal)
- [Finding the Order in Chaos](https://www.usenix.org/conference/srecon16/program/presentation/lueder)
- [The Probability of Data Loss in Large Clusters](https://martin.kleppmann.com/2017/01/26/data-loss-in-large-clusters.html)
- [The Calculus of Service Availability](https://queue.acm.org/detail.cfm?id=3096459&__s=dnkxuaws9pogqdnxmx8i)
- [Breaking Things on Purpose](https://www.usenix.org/conference/srecon17americas/program/presentation/andrus)
- [Building Fast and Resilient Web Applications - Ilya Grigorik](https://www.igvita.com/2016/05/20/building-fast-and-resilient-web-applications/)
- [Accept Partial Failures, Minimize Service Loss](https://www.usenix.org/conference/srecon17asia/program/presentation/wang_daxin)
- [Design for Resiliency](http://highscalability.com/blog/2012/12/31/designing-for-resiliency-will-be-so-2013.html)
- [Design for Self-healing](https://docs.microsoft.com/en-us/azure/architecture/guide/design-principles/self-healing)

### Availability

- [Resilience Engineering: Learning to Embrace Failure](https://queue.acm.org/detail.cfm?id=2371297)
- [Failover](http://cloudpatterns.org/mechanisms/failover_system)
- [Rate Limiting](https://www.keycdn.com/support/rate-limiting/)
- [Availability in Globally Distributed Storage Systems at Google](http://static.googleusercontent.com/media/research.google.com/en/us/pubs/archive/36737.pdf)
- [NodeJS High Availability at Yahoo](https://yahooeng.tumblr.com/post/68823943185/nodejs-high-availability)
- [Operations (11 parts) at LinkedIn](https://www.linkedin.com/pulse/introduction-every-day-monday-operations-benjamin-purgason)
- [Monitoring Powers High Availability for LinkedIn Feed](https://www.usenix.org/conference/srecon17americas/program/presentation/barot)
- [Supporting Global Events at Facebook](https://code.facebook.com/posts/166966743929963/how-production-engineers-support-global-events-on-facebook/)
- [High Availability at BlaBlaCar](https://medium.com/blablacar-tech/the-expendables-backends-high-availability-at-blablacar-8cea3b95b26b)
- [High Availability at Netflix](https://medium.com/@NetflixTechBlog/tips-for-high-availability-be0472f2599c)
- [High Availability Cloud Infrastructure at Twilio](https://www.twilio.com/engineering/2011/12/12/scaling-high-availablity-infrastructure-in-cloud)
- [High Availability with Distributed DB on Kubernetes at Airbnb](https://airbnb.tech/infrastructure/achieving-high-availability-with-distributed-database-on-kubernetes-at-airbnb/)
- [Automating Datacenter Operations at Dropbox](https://dropbox.tech/infrastructure/automating-datacenter-operations-at-dropbox)
- [Globalizing Player Accounts at Riot Games](https://technology.riotgames.com/news/globalizing-player-accounts)

### Availability > Resilience Engineering: Learning to Embrace Failure

- [Resilience Engineering with Project Waterbear at LinkedIn](https://engineering.linkedin.com/blog/2017/11/resilience-engineering-at-linkedin-with-project-waterbear)
- [Resiliency against Traffic Oversaturation at iHeartRadio](https://tech.iheart.com/resiliency-against-traffic-oversaturation-77c5ed92a5fb)
- [Resiliency in Distributed Systems at GO-JEK](https://blog.gojekengineering.com/resiliency-in-distributed-systems-efd30f74baf4)
- [Practical NoSQL Resilience Design Pattern for the Enterprise at eBay](https://www.ebayinc.com/stories/blogs/tech/practical-nosql-resilience-design-pattern-for-the-enterprise/)
- [Ensuring Resilience to Disaster at Quora](https://quoraengineering.quora.com/Ensuring-Quoras-Resilience-to-Disaster)
- [Site Resiliency at Expedia](https://www.infoq.com/presentations/expedia-website-resiliency?utm_source=presentations_about_Case_Study&utm_medium=link&utm_campaign=Case_Study)
- [Resiliency and Disaster Recovery with Kafka at eBay](https://tech.ebayinc.com/engineering/resiliency-and-disaster-recovery-with-kafka/)
- [Disaster Recovery for Multi-Region Kafka at Uber](https://eng.uber.com/kafka/) (not found, December 2026)

### Availability > Failover

- [The Evolution of Global Traffic Routing and Failover](https://www.usenix.org/conference/srecon16/program/presentation/heady)
- [Testing for Disaster Recovery Failover Testing](https://www.usenix.org/conference/srecon17asia/program/presentation/liu_zehua)
- [Designing a Microservices Architecture for Failure](https://blog.risingstack.com/designing-microservices-architecture-for-failure/)
- [ELB for Automatic Failover at GoSquared](https://engineering.gosquared.com/use-elb-automatic-failover)
- [Eliminate the Database for Higher Availability at American Express](http://americanexpress.io/eliminate-the-database-for-higher-availability/)
- [Failover with Redis Sentinel at Vinted](http://engineering.vinted.com/2015/09/03/failover-with-redis-sentinel/)
- [High-availability SaaS Infrastructure at FreeAgent](http://engineering.freeagent.com/2017/02/06/ha-infrastructure-without-breaking-the-bank/)
- [MySQL High Availability at GitHub](https://github.blog/2018-06-20-mysql-high-availability-at-github/)
- [MySQL High Availability at Eventbrite](https://www.eventbrite.com/engineering/mysql-high-availability-at-eventbrite/) (not found, December 2026)
- [Business Continuity & Disaster Recovery at Walmart](https://medium.com/walmartlabs/business-continuity-disaster-recovery-in-the-microservices-world-ef2adca363df)

### Availability > Rate Limiting

- [Rate Limiting for Scaling to Millions of Domains at Cloudflare](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- [Cloud Bouncer: Distributed Rate Limiting at Yahoo](https://yahooeng.tumblr.com/post/111288877956/cloud-bouncer-distributed-rate-limiting-at-yahoo)
- [Scaling API with Rate Limiters at Stripe](https://stripe.com/blog/rate-limiters)
- [Distributed Rate Limiting at Allegro](https://allegro.tech/2017/04/hermes-max-rate.html)
- [Ratequeue: Core Queueing-And-Rate-Limiting System at Twilio](https://www.twilio.com/blog/2017/11/chaos-engineering-ratequeue-ha.html)
- [Quotas Service at Grab](https://engineering.grab.com/quotas-service)
- [Rate Limiting at Figma](https://medium.com/figma-design/an-alternative-approach-to-rate-limiting-f8a06cf7c94c)

### Stability

- [Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Timeouts](https://www.javaworld.com/article/2824163/application-performance/stability-patterns-applied-in-a-restful-architecture.html)
- [Crash-safe Replication for MySQL at Booking.com](https://medium.com/booking-com-infrastructure/better-crash-safe-replication-for-mysql-a336a69b317f)
- [Bulkheads: Partition and Tolerate Failure in One Part](https://skife.org/architecture/fault-tolerance/2009/12/31/bulkheads.html)
- [Steady State: Always Put Logs on Separate Disk](https://docs.microsoft.com/en-us/sql/relational-databases/policy-based-management/place-data-and-log-files-on-separate-drives)
- [Throttling: Maintain a Steady Pace](http://www.sosp.org/2001/papers/welsh.pdf)
- [Multi-Clustering: Improving Resiliency and Stability of a Large-scale Monolithic API Service at LinkedIn](https://engineering.linkedin.com/blog/2017/11/improving-resiliency-and-stability-of-a-large-scale-api)
- [Determinism (4 parts) in League of Legends Server](https://engineering.riotgames.com/news/determinism-league-legends-fixing-divergences)

### Stability > Circuit Breaker

- [Circuit Breaking in Distributed Systems](https://www.infoq.com/presentations/circuit-breaking-distributed-systems)
- [Circuit Breaker for Scaling Containers](https://f5.com/about-us/blog/articles/the-art-of-scaling-containers-circuit-breakers-28919) (not found, December 2026)
- [Lessons in Resilience at SoundCloud](https://developers.soundcloud.com/blog/lessons-in-resilience-at-SoundCloud)
- [Protector: Circuit Breaker for Time Series Databases at Trivago](http://tech.trivago.com/2016/02/23/protector/)
- [Improved Production Stability with Circuit Breakers at Heroku](https://blog.heroku.com/improved-production-stability-with-circuit-breakers)
- [Circuit Breaker at Zendesk](https://medium.com/zendesk-engineering/the-joys-of-circuit-breaking-ee6584acd687)
- [Circuit Breaker at Traveloka](https://medium.com/traveloka-engineering/circuit-breakers-dont-let-your-dependencies-bring-you-down-5ba1c5cf1eec)
- [Circuit Breaker at Shopify](https://shopify.engineering/circuit-breaker-misconfigured)

### Stability > Timeouts

- [Fault Tolerance (Timeouts and Retries, Thread Separation, Semaphores, Circuit Breakers) at Netflix](https://medium.com/netflix-techblog/fault-tolerance-in-a-high-volume-distributed-system-91ab4faae74a)
- [Enforce Timeout: A Reliability Methodology at DoorDash](https://doordash.engineering/2018/12/21/enforce-timeout-a-doordash-reliability-methodology/)
- [Troubleshooting a Connection Timeout Issue with tcp_tw_recycle Enabled at eBay](https://www.ebayinc.com/stories/blogs/tech/a-vip-connection-timeout-issue-caused-by-snat-and-tcp-tw-recycle/)

## Links inside the source text

Links the repos mention in passing: product pages, definitions and further reading.

- [Redis](https://redis.io)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html)

## system-design-academy

Articles from The System Design Newsletter, fetched on 2026-12-27. "Public part only" means the rest is behind a sign-up or paywall and was not read.


### System design case study

- [How Netflix Uses Chaos Engineering to Create Resilience Systems](https://newsletter.systemdesign.one/p/chaos-engineering)
- [This Is How Stripe Does Rate Limiting to Build Scalable APIs](https://newsletter.systemdesign.one/p/rate-limiter)
- [How Stripe Prevents Double Payment Using Idempotent API](https://newsletter.systemdesign.one/p/idempotent-api) (public part only)

### System design fundamentals

- [Gossip Protocol](https://systemdesign.one/gossip-protocol/)
- [Hinted Handoff](https://systemdesign.one/hinted-handoff/)
- [What Is High Availability](https://newsletter.systemdesign.one/p/what-is-high-availability) (public part only)
- [Rate Limiting Strategies Explained](https://newsletter.systemdesign.one/p/rate-limiting)

## awesome-system-design-resources

Links opened on 2026-12-29. A few repeat links listed above.

### Core Concepts

- [Availability](https://algomaster.io/learn/system-design/availability)
- [Reliability](https://algomaster.io/learn/system-design/reliability)
- [SPOF](https://algomaster.io/learn/system-design/single-point-of-failure-spof)
- [Failover](https://www.druva.com/glossary/what-is-a-failover-definition-and-related-faqs)
- [Fault Tolerance](https://www.cockroachlabs.com/blog/what-is-fault-tolerance/)

### API Fundamentals

- [Idempotency](https://algomaster.io/learn/system-design/idempotency)
- [Rate limiting](https://blog.algomaster.io/p/rate-limiting-algorithms-explained-with-code)

### Distributed System and Microservices

- [HeartBeats](https://blog.algomaster.io/p/heartbeats-in-distributed-systems)
- [Gossip Protocol](http://highscalability.com/blog/2023/7/16/gossip-protocol-explained.html)
- [Circuit Breaker](https://medium.com/geekculture/design-patterns-for-microservices-circuit-breaker-pattern-276249ffab33)
- [Disaster Recovery](https://cloud.google.com/learn/what-is-disaster-recovery)
