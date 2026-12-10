# 3 tier architecture in web dev

software architectural pattern that divides an application into three independent tiers: Presentation, Application, and Data. each tier has a specific responsibiity; 
1) presentation(web tier): handles the user interface(display info to users, accept input, send req and display res from backend); html, css, js; issues faced are slow page loading(cdn, caching), too many api calls(debounce, batching), security vulnerabilities(i/p validn, csp, secure cookies)
2) application: executes business logic, processes requests, enforces rules, and routes data from db; issues include high incoming traffic(scaling), server failure(load balancer, multiple instances), slow api response(caching, async processg), too many db calls(batching, connection pooling), external api failure(timeout, circuit breaker), long running reqs(msg queue & background workers), uneven traffic distribn(load balancing)
3) data tier: responsible for storing and managing application data; issues include rep8d db queries(caching)

dividg the arch into 3 tiers helps in separation of concerns and thereby can scale each tier idpdtly as per situation;

# Web tier

- Stateful:

- Stateless:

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