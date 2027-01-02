# Issues faced

windows vs linux case sensitivity issue; JobModal.tsx, jobModal.tsx, JOBMODAL.tsx are treated as same by windows but not linux

# CICD fundamentals

- CI: practice of frequently integrating code changes into a shared repository and automatically running builds and tests to detect bugs and integration issues early; 

- CD(contns deliver): means that after the code passes automated checks, it is packaged and kept ready for manual approval to trigger deployment to production; __contns deployment__ is where deployment is done w/o manual approval

# CICD pipeline

is the automated workflow that builds, tests, and delivers or deploys code changes from a repository to live environments; typical workflow looks like
1) code commit
2) build: this pipeline installs dependencies and checks whether the application can be compiled; this phase catches problems such as TypeScript compilation errors and missing dependencies;
3) automated testing: this pipeline runs diff tests like unit, integration, api, e2e, etc; if tests fail, pipeline should stop and prevent that change from progressing to deployment.
4) dockerization: packages the backend application and its dependencies into a container image; provides a consistent runtime environment
5) deploymt: once testing passes, app is deployed to an env(ec2/gcp, etc); (Common environments: Development: Developers test their changes, Staging: Production-like environment for final validation, Production: Actual environment used by customers)
6) monitoring: need to verify that the application is working correctly; eg. response time, latency, cpu and memory usage, service availability, etc; tools include grafana, prometheus; 

cicd tools for automating pipelines are github actions, jenkins

- Infrastructure as code: way to set up and manage computers, networks, and cloud tools by writing code instead of clicking menus by hand; Instead of logging into a cloud dashboard and creating servers one by one, teams save rules in text files (like YAML). eg. terraform

# Env var and secret management

never hardcode secrets inside source code or commit to GitHub; use environment variables and secret management systems(eg. github actions secret, AWS Secrets Manager)

# How do you handle database changes during deployment?

Instead of applying destructive changes all at once, break breaking changes(like renaming a column or changing a data type) into three separate deployments:
• Expand: Add the new schema elements (e.g., a new column or table) alongside the old ones without deleting anything. Update the application code to write to both the old and new structures, while still reading from the old one.
• Migrate (Backfill): Run a background job or script in small batches to copy and transform historical data from the old structure into the new one. Batching prevents table locks and performance spikes.
• Contract: Once the data is synced and verified, switch the application to read exclusively from the new structure. In a final deployment, remove the old write logic and drop the obsolete column or table.

# deployment strategies

1) rolling deploymt: Gradually replaces old instances with new ones
2) blue-green deploymt: Maintains two environments and switches traffic to the new one; considered safe to ensure zero downtime during deploymt
3) canary deploymt: Releases to a small percentage of users first, then gradually increases traffic

# application works locally but fails in production. What could be the reason?

possible reasons include environment configuration differences, missing environment variables, dependency version mismatches, database connectivity issues, network permissions or differences in runtime environments. inspect application logs, deployment logs and environment configuration to identify the root cause

# If any issue appears suddenly

store logs(collect evidence) -> perform rollback -> simulate issue in non production -> fix -> deploy and test

# data pipeline

sequence of processes that collects, transforms, and moves data from one system to another so that it can be used for analytics or other applications; eg. in e-commerce platform, can build a data pipeline that collects order information, processes it, calculates daily revenue, and stores the results in a data warehouse; steps involved are ingestion of data -> processing the data -> transforming(changing data format) -> storage(storing processed data) -> consumption; types include batch data pipeline(processed at fixed intervals), real-time data pipeline(processes data continuously as it arrives); technologies include apache kafka, amazon s3, etc; data pipelines are diff from ETL(extract, transform, load) which is a pattern used within the broader data pipeline concept;