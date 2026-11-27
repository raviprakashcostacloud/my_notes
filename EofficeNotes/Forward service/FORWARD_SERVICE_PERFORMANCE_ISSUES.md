# Forward Service: Performance Issues

Branch: `refactor/forward-service` (same code as `navy-latest-branch`, commit `7d70863`)

This document lists the problems in forward-service that make it slow,
especially under load. Security issues are out of scope here and are tracked
separately.

Each item has an **evidence level**:

- **Proven**: seen in the production logs.
- **Likely**: strongly suggested by the logs or the configuration, not yet measured.
- **Possible**: follows from the code; needs a measurement to know if it matters.

The code references are to the current branch.

---

## 1. What we know from the logs

| Observation | Source |
|---|---|
| External send took **37.6 s**. Sender/receiver lookups took 0.13 s; about **37 s** passed between the first MinIO copy and the end of the request. | `logs.txt`, 2026-11-03 12:54:44 to 12:55:22 |
| First external send after startup took **227 s** (cold start). | `logs.txt`, 2026-11-03 12:54:19 |
| A double click waited **55 s** before getting "File is in process!". | `logs.txt`, 2026-11-03 12:52:35 |
| Startup takes **~160 s**; the Spring context alone takes 49 s. | `logs.txt`, 12:42:41 |
| Internal sends (no MinIO work at all) stall for **~24.5 s** in production. | Production observation |
| 20 concurrent internal sends on a local 1-CPU container with empty data: max **4.3 s**. The production stall was not reproduced. | Local load test (`local-dev/load-internal-send.sh`) |

The last two rows matter most. An internal send does no MinIO work, so the
slowness is not only MinIO. Something that every send uses is also slow in
production, and it depends on the production environment or data size.

---

## 2. Issues, ranked by expected impact

### P1. Pod is short on CPU (Likely, affects every send)

**What:** the pod starts in ~160 s, where a healthy pod of this size starts in
20–40 s. The service runs up to 200 Tomcat threads, 64 MinIO copy threads,
32–64 background threads, Kafka client threads and the Elastic APM agent.

**Why it is slow under load:**
- When the container uses its CPU quota, the kernel pauses the whole JVM until
  the next period (CFS throttling). Under load this happens repeatedly and
  shows up as random multi-second stalls on all endpoints.
- With 1 CPU, Java 8 picks the Serial GC. Every collection stops all threads.
  Large part case documents make collections more frequent.

**How to confirm:** pod metric `container_cpu_cfs_throttled_periods_total`
during a slow period; GC logging (`-XX:+PrintGCDetails -XX:+PrintGCDateStamps`).

---

### P2. MinIO copy phase of external sends (Proven)

**What:** for every noting, the external send makes a chain of MinIO calls:
1. `listVersions` on the object,
2. `getObjectMetadata` for **each version**, newest first, until a DOCX
   version is found,
3. copy of the DOCX version,
4. copy of the latest version.

Enclosures are one copy each. Notings are processed in parallel, but each
noting's chain is sequential.

- Version scan: [RetrievalServiceImpl.java:1609](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1609) (`copyLastDocxVersion`)
- Noting loop: [RetrievalServiceImpl.java:349-413](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L349-L413)

**Why it is slow:**
- The metadata scan grows with the number of versions of each noting (every
  edit and every signature adds a version).
- A server-side `copyObject` is not free on MinIO: on a versioned bucket with
  object lock it reads and rewrites the whole object.
- All users share the 64-thread copy pool and the same MinIO disks, so
  concurrent external sends wait for each other.

**How to confirm:** `mc admin trace` on MinIO during one send; a direct
`mc cp` between two department buckets, timed from inside the pod. If the
direct copy is also slow, the problem is MinIO or its storage, not this code.

---

### P3. S3 client configuration (Possible)

**What:** [AWSClientConfigService.java:151-158](../src/main/java/com/eoffice/forward/awsconfig/AWSClientConfigService.java#L151-L158)
builds the client with default settings:
- no path-style access,
- default timeouts: 10 s connect, 50 s socket read, 3 retries with backoff.

**Why it can be slow:** if `minio.rest-url` in production is a hostname
rather than an IP address, the AWS SDK v1 uses virtual-host addressing
(`<bucket>.<host>`). That needs a DNS name for every bucket. A failing DNS
lookup or a connect timeout, followed by retries, produces silent gaps of tens
of seconds, which fits the 37 s gap with no log lines.

**How to confirm:** check the production value of `minio.rest-url`; check
`mc admin trace` for the request host; look for retries in a thread dump.

---

### P4. One S3 client per user (Likely)

**What:** MinIO is accessed with each user's own STS credentials. Every user
gets a separate S3 client with its own HTTP connection pool (cache of up to
2,000 clients per instance).

**Why it is slow:** connections are not shared between users. Each new client
pays an STS login plus new TCP connections to MinIO, and MinIO sees many more
open connections than necessary. Copies cannot be retried later, because the
user's token expires.

---

### P5. Kafka transactions on every request (Likely, affects every send)

**What:**
- Every send endpoint is `@Transactional`. Because
  `spring.kafka.producer.transaction-id-prefix` is set, this opens a **Kafka**
  transaction, not a Mongo one.
- The external send publishes `deleteNotification` inside that transaction,
  so the commit happens before the response
  ([RetrievalServiceImpl.java:656](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L656)).
- In the background every send publishes 4–5 more messages, **each in its own
  transaction** (`executeInTransaction`): deleteNotification, notification,
  audit, elasticCabinet ×1–2
  ([RetrievalServiceImpl.java:1662-1674](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1662-L1674),
  [RetrievalServiceImpl.java:929-947](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L929-L947),
  [EsearchProducer.java:19-23](../src/main/java/com/eoffice/forward/serviceImpl/EsearchProducer.java#L19-L23)).

**Why it is slow:**
- Each transaction is several broker round trips (add partition, produce,
  end transaction) with `acks=all`.
- When concurrency rises, Spring creates new transactional producers. Each one
  must register with the broker (`InitProducerId`) and can block for up to
  `max.block.ms = 60000`.
- If the broker's transaction log (`__transaction_state`) is under-replicated
  or slow, every send pays for it. In a local setup with a misconfigured
  transaction log, every send hung for 60 s.

**How to confirm:** thread dump showing threads in Kafka `TransactionManager`
or `awaitFlushCompletion`; broker settings `transaction.state.log.*`; broker
request latency metrics.

---

### P6. The whole send runs on the request thread (Proven by design)

**What:** the user's request waits for every MinIO copy, about 30–40 Mongo
calls and the Kafka commit. Nothing is handed off to a queue.

**Why it is slow under load:** if one send takes `T` seconds, an instance with
200 Tomcat threads can finish at most `200 / T` sends per second, and less
once MinIO, Mongo and Kafka start queueing. With `T = 37 s` that is about
5 sends per second per instance at best. Above that, requests queue and the
response time grows with the load.

This is the only item that needs a change of design (accept the send, do the
work in the background, report the result). It should be done only if P1–P5
do not already explain the slowness.

**How to confirm:** load test at 1, 5, 10 and 20 concurrent users and plot the
response time against concurrency.

---

### P7. More MongoDB calls than needed (Proven from the code)

Counted for a typical send (file in an inbox, mailroom on, sender in a sub
department, no comment, no monitor). `U` = users that hold a role,
`Y` = yellow notes changed, `D` = departments the file has visited.

| API | Calls before the response | Calls in the background | Total (U=1, D=3) |
|---|---|---|---|
| `sendFilesSection` (external) | ~38 + Y | ~6 | **~45 + Y** |
| `sendFilesServiceNumber` | ~35 + Y | ~6 | ~42 + Y |
| `sendFilesInternalServiceNumber` | ~15 + Y | ~5 | **~20 + Y** |
| `sendAsServiceLetter` | ~14 | 0 | ~14 |
| `sendMultipleFilesInternally` (N items) | 5 + N | 0 | 5 + N |
| `sendToCoord` | 12 | 0 | 12 |

Every request also makes one call for the session check in `IncomingFilter`.

#### 7a. Calls that can be removed without changing behaviour

| # | Where | Problem | Saves |
|---|---|---|---|
| 1 | [ForwardServiceImpl.java:321](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L321), [:619](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L619) | Internal send looks up the sender user, but `sendFilesInternally` never reads it (`fromDept` is unused). Also runs on the Kafka-queued path. | 1 + U |
| 2 | [ForwardServiceImpl.java:198](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L198) | Receiver user is looked up only for a log line; `usernameReceiver` is never used in `sendFiles`. If the "role not assigned" check is wanted, an `exists` query is enough. | 1 + U |
| 3 | [RetrievalServiceImpl.java:562](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L562) | Receiver department is read again, although it is already the `receiverDept` parameter. | 1 |
| 4 | [RetrievalServiceImpl.java:538](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L538), [:569](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L569) | Originator and sender mailroom department are usually the department already read at line 225. | 1–2 |
| 5 | [RetrievalServiceImpl.java:1035](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1035) | Service letter saves the whole part case without changing it, only to get its id. | 1 large write |
| 6 | [RetrievalServiceImpl.java:1441](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1441) | `propagateDeptTrail` re-reads and re-saves the sender and receiver events written just before. | 4 |
| 7 | `ForwardServiceImpl` remark check, then `sendFiles` | The part case is read twice when the request has a comment. | 1 |

#### 7b. Writes that look batched but are not

In Spring Data MongoDB 3.4 (Spring Boot 2.7.5), `saveAll()` does one bulk
insert only when **all** documents are new. Otherwise it calls `save()` once
per document.

| Where | Real cost | Better |
|---|---|---|
| `updateYellowNotes` [RetrievalServiceImpl.java:1206](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1206) | 1 read + Y writes | One `updateMany` with `$addToSet`, no read |
| Bulk internal send [ForwardServiceImpl.java:441](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L441) | N writes | One `bulkWrite` |
| Mailroom registers | 2 writes | See 7c |

#### 7c. Read-modify-write that should be one atomic call

These also cause wrong data under concurrency (duplicate register numbers,
lost counter updates).

| Where | Now | Better |
|---|---|---|
| `incrementUtilization` ×2 [RetrievalServiceImpl.java:1331](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1331) | 4 calls | 2 upserts with `$inc` / `$push` |
| Registers, external send [RetrievalServiceImpl.java:599-611](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L599-L611) and `sendToCoord` [ForwardServiceImpl.java:496-499](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L496-L499) | read now, write later in the background | `findAndModify` with `$inc`, `upsert`, return new value |
| `ensureCcFile` [RetrievalServiceImpl.java:1191](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1191) | read + insert | 1 upsert with `$setOnInsert` |
| `markReadReceiptAsAction` [RetrievalServiceImpl.java:1252](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1252) | read + write | 1 `findAndModify` sorted by date |

**Expected result of 7a–7c:** external send ~45 → ~22–25 calls, internal send
~20 → ~12, bulk send 5 + N → 5.

At 1–3 ms per call this saves tens of milliseconds per send, not seconds. The
gain is mainly lower load on MongoDB when many users send at the same time.

---

### P8. Documents that grow and are saved whole (Possible, gets worse over time)

| What | Why it costs more over time |
|---|---|
| **Part case** (`File_inventory`) | Noting list, enclosure list, department list and route lists are embedded and keep growing. Every send uses `save()`, which replaces the whole document. |
| **Events timeline** | `propagateDeptTrail` does 1 read + 1 write **per department the file has visited**, on every external send ([RetrievalServiceImpl.java:1441](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1441)). |
| **Utilization statistics** | `referenceIds` gets one more entry on every send, so the daily document grows all day. |
| **User → roles** (`@DBRef`, [DeptConfigT.java:104-106](../src/main/java/com/eoffice/forward/models/DeptConfigT.java#L104-L106)) | A role lookup returns every user with that role, and the roles of each of those users are loaded too. |

Fix direction: `$set` only the fields that changed; one `bulkWrite` for the
event trail; stop growing `referenceIds` (or move it to its own collection);
read users with a projection.

**How to confirm:** Mongo profiler with `slowms=50` during a load test; size
of the largest `File_inventory` and `Events` documents in production.

---

### P9. Default MongoDB connection pools (Possible)

**What:** the two Mongo clients (`Eoffice_PA`, `Eoffice_PA_2`) use the driver
defaults: up to 100 connections each, a thread waits up to **2 minutes** for
a free connection, and the pool starts empty (`minSize=0`).

**Why it can be slow:** more than 300 threads can need a connection at the
same time. If Mongo is slow, threads queue for a connection, and that shows up
as long stalls with no error.

**How to confirm:** thread dump showing threads in
`DefaultConnectionPool.get`; Mongo connection metrics.

---

### P10. Index on the user-by-role query (Possible)

**What:** `findByDeptRoleRoleName` queries a `@DBRef` field, so the real query
is on `dept_role.$id`. Two index definitions exist: `dept_role` (from
`MongoService`) and `deptRole.roleName` (from `MongoIndexInitializer`). It is
not certain that either one is used by the query.

**How to confirm:** run `explain()` on the generated query in production.
This query runs 2–3 times on every send.

---

### P11. Elastic APM agent attached at runtime (Possible)

**What:** the agent is attached when the application starts
(`elastic.apm.enabled=true`) and instruments every Mongo, Kafka and HTTP call.

**Why it can be slow:** on a pod with about one CPU the overhead is not small,
and runtime attach makes startup and the first requests slower.

**How to confirm:** on staging, run the same load test with
`elastic.apm.enabled=false` and compare.

---

### P12. Cold start (Proven, one time per restart)

The first send after a restart took 227 s: first Kafka producer, first MinIO
client, first query on each repository, class loading and APM
instrumentation. `StartupWarmUp` now covers most of this. It is not the cause
of the steady slowness, but a readiness probe should wait until the warm-up
has finished.

---

## 3. Not causes of the slowness

| Item | Why not |
|---|---|
| Large classes (`RetrievalServiceImpl` 1,700 lines) | Makes the code hard to change and test, not slow. |
| Logging | Fluentd already goes through `AsyncAppender`. |
| Read-receipt "non unique result" error | Fixed in the current code; it was noise, not a delay. |
| Missing indexes on the send queries | All 15 indexes reported "present" at startup in the logged environment. |

---

## 4. Next steps to find the real cause

1. **Thread dump during a slow send.** Run `jstack <pid>` three times, 5 s
   apart, while a send is stuck, and see where the `http-nio-*` threads wait:

   | Threads waiting in | Points to |
   |---|---|
   | `AmazonS3Client` / socket read | P2, P3 |
   | Kafka `TransactionManager` / `awaitFlushCompletion` | P5 |
   | Mongo `DefaultConnectionPool.get` / socket read | P7–P9 |
   | Runnable but no progress, with CPU throttling | P1 |

2. **CPU throttling graph** of the pod for the same period.
3. **Step timings from the logs.** Each finished send logs one line with the
   time of every step (`External send completed ... [departments=..ms,
   minioClient=..ms, notingCopies(n)=..ms, ...]`). Collect a week of them and
   compute p50 / p95 per step. First check that production runs the version
   that has this line.
4. **Direct MinIO test** (`mc cp`) from inside the pod.
5. **Load test on staging** at 1, 5, 10 and 20 concurrent users with realistic
   files (5–20 notings).

Fix the items the measurements point to first. Only if the target response
time is still missed after that is a redesign of the send path (P6) needed.
