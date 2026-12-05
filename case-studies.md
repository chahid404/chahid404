# Case studies

Short write-ups of the results listed on my profile.
Each one shows the problem, what I changed and the result.
Diagrams are simplified and leave out client-specific details. They are made with draw.io: open any `.drawio.svg` file in draw.io to edit it.

- [1. Scaling a domain-scanning platform from 8 to 1,000+ parallel scans](#1-scaling-a-domain-scanning-platform-from-8-to-1000-parallel-scans)
- [2. Cutting document search latency by 95%](#2-cutting-document-search-latency-by-95)
- [3. Cutting dashboard SQL time from 12 s to 1.8 s](#3-cutting-dashboard-sql-time-from-12-s-to-18-s)
- [4. Shrinking a DSpace Angular bundle from 22 MB to under 2 MB](#4-shrinking-a-dspace-angular-bundle-from-22-mb-to-under-2-mb)

---

## 1. Scaling a domain-scanning platform from 8 to 1,000+ parallel scans

**Venari Security** · Designed by me · Apache Kafka, AWS ECS on EC2, AWS SDK, CloudWatch

### Problem

The platform scans a large number of domains and subdomains.
The original design ran every scan on one server.
The number of parallel scans was tied to the CPU cores of that server, so the limit was **8 scans at a time**.
With so many targets, scans waited in line and full scan runs took a long time.

### Before

![Before: all scans run on one server with 8 CPU cores, so at most 8 scans run at a time](diagrams/scan-before.drawio.svg)

The server was the ceiling. More targets only meant a longer queue.

### What I changed

I designed an event-driven architecture where each scan runs as its own container task on **AWS ECS**, backed by EC2 instances.

- **Scan commands come from Kafka.** Each "scan this domain" request is a command event on a Kafka topic.
- **One scan = one ECS task.** Each scan runs in its own container, independent of the others.
  Capacity no longer depends on one machine.
- **An orchestrator service** consumes the commands and creates, supervises and removes the tasks through the **AWS SDK**.
- **CloudWatch** reports the status of every task, so the orchestrator follows each scan in real time.
- **Scaling follows demand.** The orchestrator starts as many tasks as there is work, and goes down to **zero tasks** when no scans are needed.

### After

![After: scan commands go through Kafka to an orchestrator, which runs up to 1,000+ scan tasks on Amazon ECS and follows their status through CloudWatch](diagrams/scan-after.drawio.svg)

### Result

| | Before | After |
|---|---|---|
| Parallel scans | 8 | **1,000+** |
| Limited by | CPU cores of one server | Demand |
| Tasks when idle | Server always running | Zero tasks |

Full scan runs finished much faster, and the platform stayed responsive under large scan loads.

### Failure handling: how I would harden it today

At 1,000+ parallel tasks, some scans will crash, hang or fail again and again.
This is the design I would build today to make every failure visible and safe:

![Failure handling: crashes and timeouts are retried with backoff up to 3 times, then sent to a dead-letter topic with an alert](diagrams/scan-failures.drawio.svg)

- **No lost scans.** The orchestrator commits the Kafka offset only after the task is started and recorded. If it crashes, the command is read again.
- **Safe retries.** Every command has a scan id. A repeated command for a scan that is already running or done is ignored, so a retry never scans twice.
- **Crashes.** The task's stop reason and exit code come from ECS and CloudWatch. A failed scan goes to a retry topic with backoff.
- **Hung scans.** Each task has a timeout. The orchestrator stops tasks that run too long and counts that as a failure.
- **Poison commands.** After 3 failed attempts, the command goes to a dead-letter topic and raises an alert, so one bad domain cannot block the rest.
- **Back-pressure.** A cap on running tasks protects the AWS account limits and the scanned targets. At the cap, the orchestrator pauses consuming from Kafka.

### What I learned

- Tie capacity to the workload, not to the machine.
- Keep the orchestrator small: it only decides *how many* tasks run and *watches* them. The scan logic stays in the task.

---

## 2. Cutting document search latency by 95%

**ZINKI AI** · Arabic-first AI document-processing SaaS · Elasticsearch, Java, Spring Boot

### Problem

Users search inside the text of their documents.

- Every search ran **two heavy Elasticsearch queries**.
- Each query returned **every match with every field**, with **no pagination**.
- The API sent **hundreds of rows** to the UI in one uncompressed response.

So the cost of a search grew with the number of matching documents, not with what the user could see on screen.

### Before

![Before: the search API runs two heavy Elasticsearch queries that return all fields with no limit, and sends hundreds of rows to the UI](diagrams/search-before.drawio.svg)

### What I changed

- **One query instead of two.** I merged both queries into a single Elasticsearch query.
  One query is one round-trip, and it made sorting and pagination possible on the whole result.
- **Sorting and cursor pagination in Elasticsearch.** The UI asks for one page with a sort order.
  Each response returns the page and a cursor for the next one, so Elasticsearch returns only that page, not every match.
  A cursor stays fast on deep pages and does not skip or repeat rows when new documents arrive, unlike offset pagination.
- **Compressed responses.** The API compresses the response before sending it to the client.

### After

![After: the UI sends a cursor and a sort order, the API runs one combined Elasticsearch query, and returns one compressed page with the next cursor](diagrams/search-after.drawio.svg)

### Result

| | Before | After |
|---|---|---|
| API response time | baseline | **95% lower** |
| Elasticsearch queries per search | 2 | **1** |
| Rows per response | hundreds | **one page** |
| Response body | uncompressed | **compressed** |

The fix was small. Finding the real cause was the work: the query shape, not the hardware.

### What I would add next

- **Return only the fields the UI shows** (`_source` filtering), and send highlighted snippets instead of full text.
- **A latency budget in CI.** A performance test on the search endpoint, so a heavy query cannot come back unnoticed.

### What I learned

- Make the cost of a request depend on the page the user sees, not on the size of the data.
- Before adding hardware or caching, read the query.

---

## 3. Cutting dashboard SQL time from 12 s to 1.8 s

**Venari Security** · encrypted-traffic analysis platform · PostgreSQL

### Problem

A dashboard lists traffic sessions, with filters.
Its query ran on a table that receives **millions of new rows every day**.

I used `EXPLAIN ANALYZE` to see where the time went:

- **Sequential scans.** There were no indexes that matched the dashboard filters, so PostgreSQL read every row and then filtered.
- **Costly joins.** The query joined other tables on every call.
- **One huge table.** All sessions lived in a single table with no partitioning. Every day added millions of rows, so the query got slower every day.

### Before

![Before: the dashboard query runs a sequential scan over one huge traffic_sessions table and joins two more tables](diagrams/sql-before.drawio.svg)

### What I changed

- **Partitioning by date.** I split the sessions table into partitions by date.
  The dashboard always filters on a date range, so PostgreSQL reads only the matching partitions and skips the rest (partition pruning).
- **Indexes for the filters.** I added indexes on the columns the dashboard filters on, so each partition is read with an index scan, not a full scan.
- **Denormalization: no joins on the hot path.** I copied the columns the dashboard needed from the joined tables into the session row.
  The query now reads one table. This costs a little more storage and write work, which is a good trade for a read-heavy dashboard.

I checked each change with `EXPLAIN ANALYZE` before and after.

### After

![After: the table is partitioned by date and denormalized; the query reads only the partitions in its date range with an index scan, and has no joins](diagrams/sql-after.drawio.svg)

### Result

| | Before | After |
|---|---|---|
| Average SQL execution time | 12 s | **1.8 s** (85% faster) |
| Plan | Sequential scan of the whole table | **Index scan on matching partitions only** |
| Joins per query | yes | **none (denormalized)** |
| Effect of data growth | slower every day | **only the date range matters** |

### What I would add next

- **Automatic partition management.** Create future partitions ahead of time, for example with `pg_partman`, so inserts never fail for a missing partition.
- **Cheap retention.** Drop old partitions instead of running large `DELETE`s. It is instant and leaves no table bloat.
- **Query monitoring.** Track slow queries with `pg_stat_statements`, so a regression shows up before users feel it.

### What I learned

- `EXPLAIN ANALYZE` first, changes second. Every fix here came from reading the plan.
- On a table that grows fast, design for the query's time window, not for the total size of the data.

---

## 4. Shrinking a DSpace Angular bundle from 22 MB to under 2 MB

**ZINKI AI** · [DSpace](https://dspace.lyrasis.org/) Angular front end · Angular, AOT, gzipper

### Problem

The DSpace Angular front end was slow to open.
The cause was simple: **production was running a development build**.

A development build is made for debugging, not for users:

- It ships the **Angular compiler** to the browser and compiles templates at runtime (JIT).
- The code is **not minified** and unused code is **not removed**.
- The files are sent **uncompressed**.

So every user downloaded about **22 MB** before the app could start.

### Before

![Before: a development build with the Angular compiler, no minification and no compression sends 22 MB to the browser](diagrams/bundle-before.drawio.svg)

### What I changed

- **Production build with AOT.** I switched the deployment to a production build with ahead-of-time (AOT) compilation.
  Templates are compiled at build time, so the Angular compiler is no longer shipped.
  The production build also minifies the code and removes unused code (tree shaking).
- **Pre-compressed files with gzipper.** I added [gzipper](https://github.com/gios/gzipper) to the build.
  It compresses the built files to `.gz` once, at build time, so the server sends small files without compressing on every request.

### After

![After: a production AOT build is minified and tree-shaken, gzipper pre-compresses it, and the browser downloads under 2 MB](diagrams/bundle-after.drawio.svg)

### Result

| | Before | After |
|---|---|---|
| Bundle size | 22 MB | **under 2 MB** |
| Compilation | in the browser (JIT) | **at build time (AOT)** |
| Code | not minified | **minified + tree-shaken** |
| Compression | none | **gzip, done at build time** |

Pages loaded much faster, because users downloaded over 90% less code.

### What I would add next

- **A bundle size budget in CI.** Angular `budgets` in `angular.json` fail the build when a bundle grows past a limit, so a development build cannot reach production again.
- **Brotli next to gzip.** Brotli files are usually smaller than gzip for JavaScript, and all modern browsers support it.
- **Lazy-loaded routes.** Load each feature's code only when the user opens it, to cut the first download further.

### What I learned

- Check the build before tuning the code. The biggest win was a configuration mistake, not an algorithm.
- Protect a fix with an automatic check, or it can come back with the next deployment.

