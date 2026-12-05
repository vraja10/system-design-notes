# System Design Notes

A structured collection of study notes, architecture breakdowns, and design trade-offs covering large-scale distributed systems. The material is organized around concepts from [*System Design Interview – An Insider's Guide* (Vol. 1 & Vol. 2)](https://bytebytego.com/courses/system-design-interview) ([Goodreads reference](https://www.goodreads.com/book/show/54109255-system-design-interview-an-insider-s-guide)).

> **Status:** Ongoing reference repository — chapters and diagrams are continuously refined as notes expand.

---

## Table of Contents

### Volume 1 — Core Foundations & Classic Systems

1. [Scaling From Zero to Millions of Users](./01.%20Scaling/)
2. [Back-of-the-Envelope Estimation](./02.%20Back%20Of%20the%20Envelope%20Estimation/)
3. [A Structured Framework for System Design Interviews](./03.%20System%20Design%20Framework/)
4. [Designing a Rate Limiter](./04.%20Rate%20Limiter/)
5. [Consistent Hashing](./05.%20Consistent%20Hashing/)
6. [Designing a Distributed Key-Value Store](./06.%20Key-Value%20Store/)
7. [Unique ID Generator in Distributed Systems](./07.%20Unique-Id%20Generator/)
8. [Designing a URL Shortener](./08.%20URL%20Shortener/)
9. [Designing a Web Crawler](./09.%20Web%20Crawler/)
10. [Designing a Notification System](./10.%20Notification%20System/)
11. [Designing a News Feed System](./11.%20News%20Feed%20System/)
12. [Designing a Chat System](./12.%20Chat%20System/)
13. [Designing a Search Autocomplete System](./13.%20Search%20Autocomplete/)
14. [Designing YouTube](./14.%20Youtube/)
15. [Designing Google Drive](./15.%20Google%20Drive/)

### Volume 2 — Advanced & Specialized Architectures

16. [Proximity Service](./16.%20Proximity%20Service/)
17. [Nearby Friends](./17.%20Nearby%20Friends/)
18. [Designing Google Maps](./18.%20Google%20Maps/)
19. [Distributed Message Queue](./19.%20Distributed%20Message%20Queue/)
20. [Metrics Monitoring and Alerting System](./20.%20Metrics%20Monitoring%20and%20Alerting%20System/)
21. [Ad Click Event Aggregation](./21.%20Ad%20Click%20Event%20Aggregation/)
22. [Hotel Reservation System](./22.%20Hotel%20Reservation%20System/)
23. [Distributed Email Service](./23.%20Distributed%20Email%20Service/)
24. [S3-Like Object Storage](./24.%20S3-like%20Object%20Storage/)
25. [Real-Time Gaming Leaderboard](./25.%20Real-time%20Gaming%20Leaderboard/)
26. [Payment System](./26.%20Payment%20System/)
27. [Digital Wallet](./27.%20%20Digital%20Wallet/)
28. [Stock Exchange](./28.%20Stock%20Exchange/)

---

## Further Reading & Engineering References

### Rate Limiting & Resilience
- [Circuit Breaker Pattern — Martin Fowler](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Uber Go Rate Limiter Implementation](https://github.com/uber-go/ratelimit/blob/master/ratelimit.go)

### Consistent Hashing & Partitioning
- [Consistent Hashing Overview — Tom White](https://tom-e-white.com/2007/11/consistent-hashing.html)
- [CS168 Lecture Notes: Consistent Hashing](http://theory.stanford.edu/~tim/s16/l/l1.pdf)
- [Apache Cassandra: A Decentralized Structured Storage System](http://www.cs.cornell.edu/Projects/ladis2009/papers/Lakshman-ladis2009.PDF)
- [How Discord Scaled Elixir to 5,000,000 Concurrent Users](https://blog.discord.com/scaling-elixir-f9b8e1e7c29b)
- [Maglev: A Fast and Reliable Software Network Load Balancer](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/44824.pdf)

### Distributed Key-Value Stores
- [Dynamo: Amazon's Highly Available Key-Value Store (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Apache Cassandra Architecture Overview](https://docs.datastax.com/en/archived/cassandra/3.0/cassandra/architecture/archIntro.html)
- [Bigtable: A Distributed Storage System for Structured Data](https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf)
- [Amazon's Dynamo — All Things Distributed](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html)
- [Data Modeling & Design Patterns in Amazon DynamoDB (Video)](https://www.youtube.com/watch?v=HaEPXoXVf2k)
- [Under the Hood of Amazon DynamoDB (Video)](https://www.youtube.com/watch?v=yvBR71D0nAQ)

### Distributed Unique ID Generation
- [Ticket Servers: Distributed Unique Primary Keys on the Cheap — Flickr](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap)
- [Announcing Snowflake — Twitter Engineering](https://blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake.html)

### Web Crawling
- [Web Crawling Survey — Stanford InfoLab](http://infolab.stanford.edu/~olston/publications/crawling_survey.pdf)
- [Dynamic Rendering Guide — Google Search Central](https://developers.google.com/search/docs/guides/dynamic-rendering)

### Real-Time Chat Systems
- [How Discord Stores Billions of Messages](https://discord.com/blog/how-discord-stores-billions-of-messages)
- [Flannel: An Application-Level Edge Cache to Make Slack Scale](https://slack.engineering/flannel-an-application-level-edge-cache-to-make-slack-scale/)

### Search Autocomplete
- [How We Built Prefixy: A Scalable Prefix Search Service](https://medium.com/@prefixyteam/how-we-built-prefixy-a-scalable-prefix-search-service-for-powering-autocomplete-c20f98e2eff1)
- [Prefix Hash Tree: An Indexing Data Structure over Distributed Hash Tables](https://people.eecs.berkeley.edu/~sylvia/papers/pht.pdf)

### Video Streaming & Processing (YouTube)
- [YouTube Architecture — High Scalability](http://highscalability.com/youtube-architecture)
- [YouTube Scalability Talk (2012)](https://www.youtube.com/watch?v=w5WVu624fY8)
- [Transcoding Videos at Scale — Egnyte](https://www.egnyte.com/blog/2018/12/transcoding-how-we-serve-videos-at-scale/)
- [Under the Hood: Broadcasting Live Video to Millions — Meta Engineering](https://engineering.fb.com/ios/under-the-hood-broadcasting-live-video-to-millions/)
- [High-Quality Video Encoding at Scale — Netflix TechBlog](https://netflixtechblog.com/high-quality-video-encoding-at-scale-d159db052746)
- [Optimized Shot-Based Encodes Now Streaming — Netflix TechBlog](https://netflixtechblog.com/optimized-shot-based-encodes-now-streaming-4b9464204830)

### Cloud File Storage & Sync (Google Drive)
- [Differential Synchronization — Neil Fraser](https://neil.fraser.name/writing/sync/)
- [Differential Synchronization Explained (Video)](https://www.youtube.com/watch?v=S2Hp_1jqpY8)
- [How We've Scaled Dropbox (Video)](https://www.youtube.com/watch?v=PE4gwstWhmc&feature=youtu.be)
