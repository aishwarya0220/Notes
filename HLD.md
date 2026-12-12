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