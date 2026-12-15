I'll read through the problem breakdowns on this page, then give you a learning order.

I went through all 32 problem breakdowns on Hello Interview. The site labels 4 as Easy, 16 as Medium and 12 as Hard, and each one is built around a few "patterns" such as Scaling Reads or Real-time Updates. Going straight down the sidebar is the wrong order for a beginner. A better approach is to learn one new pattern at a time, with each problem using what the previous ones taught.

**Phase 1: Foundations (Easy)**
Before starting, read the **Scaling Reads** and **Handling Large Blobs** pattern pages.
1. **Bitly**: the author wrote this one for beginners. It covers the interview framework, caching, indexing and ID generation.
2. **Yelp**: still about scaling reads, plus search and geospatial basics.
3. **Local Delivery Service (Gopuff)**: more geo-based reads, plus inventory.
4. **Dropbox**: storing large files (blob storage, presigned URLs, chunking).

**Phase 2: Core Medium problems, one new pattern each**
5. **FB News Feed**: fan-out on read vs. write, the classic feed problem.
6. **Instagram**: news feed plus media uploads.
7. **YouTube**: large blobs plus video processing.
8. **Ticketmaster**: first look at **Dealing with Contention** (locking, double-booking). It's asked very often.
9. **Online Auction**: contention again, now with live updates.
10. **WhatsApp**: **Real-time Updates** (WebSockets, presence).
11. **FB Live Comments**: real-time again, with pub/sub at scale.
12. **LeetCode**: **Managing Long Running Tasks** (queues, workers).
13. **Job Scheduler**: long-running tasks plus heavy writes.
14. **Strava**: **Scaling Writes** plus real-time.
15. **Tinder**: geo queries plus heavy write traffic from swipes.
16. **Rate Limiter**: an infrastructure building block.
17. **Distributed Cache**: infrastructure, and it deepens your caching knowledge.
18. **News Aggregator**
19. **Price Tracking Service**: crawling, scheduling and alerts.
20. **Notification System**: **Multi-step Processes**, retries, fan-out.

**Phase 3: Hard problems (mostly combine patterns you already know)**
21. **YouTube Top K**: stream processing and aggregation.
22. **Ad Click Aggregator**: very high write rates, and the counts must be exact.
23. **Metrics Monitoring**: time-series data, heavy writes and reads.
24. **Web Crawler**: distributed work queues, politeness rules.
25. **FB Post Search**: inverted indexes, search at scale.
26. **Uber**: geo + real-time + matching (builds on Gopuff and Tinder).
27. **Robinhood**: real-time price updates.
28. **Online Chess**: real-time plus contention.
29. **Flash Sale**: contention, write spikes and real-time all at once.
30. **Payment System**: idempotency, multi-step processes, consistency.
31. **Google Docs**: collaborative editing (OT/CRDT), the most specialised one.
32. **ChatGPT**: streaming responses and long-running inference.

**How to work through each problem**
- Read the matching pattern page *before* the first problem that uses it (the "Learn This Pattern" boxes).
- Try "Try it yourself first" or Guided Practice before reading the breakdown, then use the 15-question quiz at the end to find your gaps.
- At 2–3 problems a week, this takes about 3 months. If you have an interview soon, do this shortlist first: Bitly, Dropbox, News Feed, Ticketmaster, WhatsApp, YouTube, Rate Limiter, Uber, Top K, Payment System.
