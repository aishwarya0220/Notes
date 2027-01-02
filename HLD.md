# 3 tier architecture in web dev

software architectural pattern that divides an application into three independent tiers: Presentation, Application, and Data. each tier has a specific responsibiity; 
1) presentation(web tier): handles the user interface(display info to users, accept input, handles incoming requests from browsers and display res from backend); html, css, js; issues faced are slow page loading(cdn, caching), too many api calls(debounce, batching), security vulnerabilities(i/p validn, csp, secure cookies)
2) application: executes business logic, processes requests, enforces rules, and routes data from db; issues include high incoming traffic(scaling), server failure(load balancer, multiple instances), slow api response(caching, async processg), too many db calls(batching, connection pooling), external api failure(timeout, circuit breaker), long running reqs(msg queue & background workers), uneven traffic distribn(load balancing)
3) data tier: responsible for storing and managing application data; issues include rep8d db queries(caching)

dividg the arch into 3 tiers helps in separation of concerns and thereby can scale each tier idpdtly as per situation;

# Web tier

- Stateful: called stateful when an individual web server maintains client-specific session information(identity, session lifecycle, permissions, etc) locally(in its ram or disk storage) between requests; however req must be routed thru that same server since others dont store the data about the session; thus must configure load balancer to always route a particular user's requests to the same server(sticky session routing); issues: if sv1 crash, all session data lost. few sv may become overloaded. scaling/replacing becomes complicated. 

- Stateless: do not maintain client-specific session state locally between requests rather the session data is moved out of web tier and stored in a data store accessible to every server; due to its centralized nature must be scaled or replicated to avoid becoming spof; tokens are commonly used to enable a stateless tier as they contain user claims(such as user_id, roles, permissions); ez horizontal scaling, better resilience to individual web sv failures; issues: token validation overhead, revocation and expiration requires careful design

- hybrid(stateless web tier + external session store): store sessions in an external shared system like Redis; browser receives a session id and sv use this id to fetch the session from Redis; issues: Redis becomes an additional dependency, Every session lookup introduces network overhead, Redis availability and scalability must be managed

- Scaling the web tier: make the tier stateless; add a load balancer in front of servers to distribute traffic; use cdn for static assets(html, image, js)

# CDN

is a n/w of geographically distributed servers; speeds up content delivery and takes load off your origin server by caching copies of files on edge servers across Points of Presence(geographically distributed locations containing edge servers) closer to users. achieves it by using routing(directs user requests to suitable edge locations), caching, and control-plane systems(centralized decision-making brain that configures rules, maps traffic routes, and coordinates edge servers) designed; can deliver static(pre-built digital asset whose content stays identical for every user) as well as dynamic content(any digital asset which a server generates on the fly based on who is logged in or what they clicked); popular providers: cloudflare, akamai, amazon cloudfront, fastly

user flow is similar to cache-aside: A user requests a resource from a website. The CDN routes the request to a suitable edge server. The edge server checks whether a valid cached copy exists. On a cache hit, the edge server returns the cached content directly. On a cache miss, the CDN retrieves the content from the origin server. The edge server stores the response if permitted by the caching policy. The requested content is returned to the user.

push cdn: strategy where content is proactively uploaded or distributed to CDN infrastructure before users request it; 
pull cdn: content is retrieved from the origin on demand and cached when eligible for subsequent requests

- tradeoffs: Popular uncached items can trigger many simultaneous misses; Short TTLs keep data fresh but increase origin requests; longer TTLs boost hit rates and cut bandwidth costs but make invalidation trickier. TTL is required even for static data(CSS files, JS bundles, logos, and product images still get updated during deployments); potential data inconsistency across different edge servers;

- why not store everything on cdn: feels practical if look at it as a single server but across 300 servers it starts to get expensive considering only small fraction of files gets 80–90% of requests (hot data)

- what if cdn fails? clients should be able to detect the cdn outage and req content from origin

# Data tier

- vertical scaling: increase cpu cores, ram, hdd -> NVMe ssd; spof

- horizontal scaling: approaches include db replication and db sharding

1) db replication: maintaining copies of the same database data on multiple database servers; generally used to when data reads outnumber writes; strategies include master-slave/primary-replica architecture wherein master supports only writes and slaves support only reads; if only one slave present and it goes down, read ops be directed to master temporarily until fixed. if master db goes down, a slave is promoted to be new master; replication can be a/synchronous. sync(higher write latency, stronger consistency guarantees; Replica/network failure can affect write availability), async(lower write latency; read from a replica might return stale data) however this distributed design brings in inconsistency challenges like replication lag(delay between a write on master and that change appearing on a replica making the user sometimes see the old data despite them just updating it) and must be fixed by data recovery scripts or enabling parallel replication

2) db sharding: splitting a large database into smaller databases, where each db(a shard) stores a subset of the overall data; join ops are expensive; sharding strategies: range based sharding(data divided based on a range like id 1-10000 in shard 1. efficient range queries; new entries might overload a shard), hash-based sharding(runs a shard key(fields in a database that determine how records are split and distributed across shards. eg. user id) through a hash function and mapping the res to a shard. eg. hash(12345) % 4 = 2(maps to shard 2); resharding breaks symmetric distribution, celebrity problem may req further sharding), 
- consistent hashing: used to overcome limitations of resharding in prev strategies; it distributes keys across nodes using a logical hash ring(logical structure formed by taking the output space of a standard hash function and wrapping its ends(start and max possible value) together into a circle. in actual code, this is rather represented as a tree that maps hash numbers to servers); for placing servers onto this ring, we run exact same hash function on identifier for each sv(eg. IP address) and the output integers are sv's permanent position on the ring; when a req arrives for a data key(eg. user_99), the key is hashed and server positioned next or equal to the output derived receives the req; since hash functions are deterministic(exact same input will always produce the exact same output) same key will always route req to their specific sv; however this doesnt mean that a sequence of keys(1,2,3) will point towards same sv as slight change in hash function scrambles the o/p completely; for adding sv, Only keys that sit between the new server and the previous clockwise server move to the new node. Everything else stays put; for removing sv, Only the keys owned by that departing server shift to the next server clockwise; with a small number of servers (e.g., 3 to 10), random hashing rarely spaces them out evenly. One server might end up owning 60% of the ring while another gets only 5%, causing one machine to run out of disk or memory while others sit nearly idle. if mighty sv crash, all traffic redirected to next potentially cascading failures. thus we use virtual nodes(are labels assigned to a single physical server so that one machine appears at many different spots around the hash ring). By giving every physical server 100 to 200 positions scattered across the circle, every sv owns a fair share and load is balanced evenly; however introduces tradeoff of increasing memory of ring and search tasks

partitioning is diff from sharding in that it splits/organizes a large dataset into smaller chunks within a single database instance. eg. we have 500 million records, instead of keeping everything in one large partition, we partition it by year and thus db can eliminate irrelevant partitions when querying

# Cache layer

practice of saving copies of frequently used data or files in a fast, temporary storage spot (called a cache) so future requests get answered much faster; common patterns: cache-aside(lazy-loading): app checks the cache first. On a miss, it reads from the database, writes the result to the cache, and returns it; write-through: writes go to the cache and the database synchronously before succeeding. keeps the cache fresh and consistent, though writes take longer; write-behind(write-back): writes hit the cache first and flush to the database asynchronously in batches. very fast for heavy writes, but you risk losing recent writes if the cache node crashes before flushing;

- caching problems: 

cache-invalidation: process of marking, removing, or updating outdated data in a cache so users and systems get fresh information from the original source instead of stale copies; strategies: ttl(entries automatically expire after ttl. data can stay stale until the timer runs out. can add random jitter to avoid cache stampede), delete-on-write(app updates the database first and then deletes the affected cache key instead of overwriting it. The next read sees a cache miss, fetches the fresh value from the database, and ;repopulates the cache. this is often paired with cache-aside); eviction policies based on capacity include lru, lfu, etc

cache stampede: happens when a popular cache entry expires or goes missing, and many concurrent requests miss the cache at once—all trying to rebuild the same data from the backend simultaneously; that sudden spike of identical queries can slow down or crash  database or downstream services; causes: uniform ttl, cold start; solutions: cache-locking/mutex(Only one worker acquires a lock to recompute the value and update the cache. accompanied by lock timeout so a crashed worker doesn't block traffic); request coalescing(merging multiple identical, concurrent requests for the same resource or key into a single backend call; first request executes the work—such as a database query or API call—while other concurrent requests wait and share the resulting output once it finishes); stale-while-revalidate(Serve slightly stale cached data immediately so users don't wait, while one background task refreshes the key); TTL Jitter & pre-populate hot keys before traffic spikes or deployments;

cache penetration:

# Rate limiting

429; control how many requests a client can make to a server within a given time period

1) fixed window counter: divides time into fixed static time blocks(such as 1 second, 1 minute, or 1 hour). each block/window gets a counter initialized to zero and a maximum allowed request limit (e.g., 100 requests per minute). incoming req are evaluated against current counter's window and allowed if below limit and counter incremented else req is dropped until next window begins; merits: low memory, fast execn(only increment and expire ops performed); cons: traffic spikes at the boundaries can cause slowdowns(all req at 12:00:59 and 12:01:00)

2) sliding window log: fixes boundary spike of above by adding timestamp of req. eg. limit already reached and new req arrives at 10:00:55, we count req in last 60sec of the incoming req and if count less than limit then allowed; pros: high accuracy; cons: high memory overhead, expensive at high traffic

3) sliding window counter: low memory footprint along with boundary spike protection; estimates the request rate by taking a weighted average of the current time window's count and the previous time window's count; working: maintains a int counter for current and previous windows. determines overlap of current window with previous. calculates estimated req count using formula: (prev window count * overlap %(eg. 0.75)) + current window count. if est count is less than limit, accept and incr curr windows counter else reject. eg. Previous Window (12:00 – 12:01): 8 requests were made. Current Window (12:01 – 12:02): 3 requests have been made so far. Current Time: 12:01:15 (we are 25% of the way into the current minute). Because we are 25% into the current minute, the rolling 60-second window (12:00:15 to 12:01:15) overlaps with 75% of the previous minute. thus est req = (8 * 0.75)+3 = 9 thus allowed if limit = 10

4) token bucket: controls traffic by adding tokens to a fixed-capacity bucket at a steady rate and requiring each incoming request to consume a token before it can proceed; entire algo relies on bucket capacity and token refill rate(usually a timer); if bucket is empty, req is dropped or queued until new tokens arrive; allows short burst of traffic(if tokens already present in bucket), ctrls avg req rate; in prodcn, lazy refills are widely used(optimization in the token bucket algorithm where we do not run a background timer or thread to trickle tokens into the bucket every millisecond or second. Instead, we calculate and add accumulated tokens on demand—only when a request arrives. when a new request arrives, the system calculates (current_time - last_timestamp when bucket was updated) * refill_rate to add the earned tokens on the fly); in a distributed env, buckets are stored in centralized cache to share rate-limit state across servers; to prevent concurrency, checking and deducting tokens must be executed atomically (for example, via a Redis Lua script) so two concurrent requests don't read the same available token and bypass the limit.(Lua itself is just a scripting language and does not provide atomicity on its own; the atomicity comes from how Redis executes Lua scripts on the server-- Redis executes Lua scripts synchronously and atomically on its single main thread thus prevents concurrent req). however issues include: no automatic rollback mechanism unlike sql, since execn is sync large scripts may cause delays

5) leaky bucket: controls traffic by forcing incoming requests into a fixed-size queue(FIFO) and processing them at a steady, constant rate thus preventing burst traffic; If the queue is empty, the leak/drain step has nothing to pull out, so no work happens while idle. When items are in the queue, they leak out at the fixed output rate (for example, 1 request every 200 ms) until the queue is empty again; 

# Web crawler

aka web spider/bot; is an automated program that visits web pages, reads their content(crawl) and discovers links to other pages(from the page) to discover more pages; google crawls websites 24hrs a day however priorities are set and crawled accordingly for websites

use cases: search engines

add later after studying more

# DB choices

1) postgres(unique features(not available in mysql)): is an object relational dbms(is a database system built on a relational engine (tables, rows, columns, and SQL) that adds object-oriented features such as user-defined composite types, nested/array/JSON structures, and table inheritance); this helps it natively support data types like arrays, geometric shapes, network addresses, and JSONB(json binary. stores JSON data in a decomposed binary format rather than plain text. optimizes data for faster querying, indexing, and processing); complex queries execute significantly faster than mysql; postgis(spatial database extension for PostgreSQL that adds support for storing, indexing, and querying geographic and location-based data(mysql has basic spatial support but cant compete with postgres)); handles high concurrency read-write ops gracefully(though mysql is at par in reads, it falls behind in writes)

2) mysql(when better than postgres): high speed on read-heavy workload(bcoz simpler architecture and thus less overhead); lower memory footprint(it uses thread-per-conncn model which uses very less ram unlike postgres(spawns a separate os process for every conncn)); simpler storage and update mechanics(updates data in-place whereas postgres creates a brand-new row copy every time a row is updated(referred as table bloat)); widespead hosting and tooling support(since has been part of lamp stack, massive ecosystem)
default storage engine(underlying software component responsible for how data is actually written to disk, read back, and managed in memory) of mysql is innoDB

- scalability issues assctd with both: while vertical scaling works well, both hit bottlenecks in distributed env; 
- - postgres(process-per-connection overhead and cpu context switching thus need external pooler like pgBouncer); table bloat; no built in distributed support(req app lvl sharding, declarative partitioning)
- - mysql(innodb stores data ordered by primary key. secondary idxs store pk value thus if pk large, every secondary idx also large thus delays; high traffic can cause lock/mutex contentions; no native horizontal sharding support; lacks advanced join algorithms)

When organizations outgrow a single node, they rarely abandon Postgres or MySQL entirely. Instead, they adopt Vitess (for MySQL) or Citus (for Postgres) to automate sharding, offload analytical queries to dedicated data warehouses (like Snowflake or BigQuery), and introduce aggressive caching layers (like Redis) in front of the database

why uber switched from postgres to mysql?

3) dynamoDB

4) cassandra

# circuit breakers

circuit breaker in microservices is a safety rule that stops your app from calling a broken or slow service again and again, so one bad service does not crash the rest of the system; eg. in paymt gateways if a card processor times out, show a "try again later" message or queue the order instead of freezing checkout