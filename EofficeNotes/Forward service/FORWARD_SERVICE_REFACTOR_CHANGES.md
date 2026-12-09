# Forward Service: Change Log for `refactor/forward-service`

| | |
|---|---|
| Branch | `refactor/forward-service` |
| Compared against | commit `7d70863` (same code as `navy-latest-branch`, the code running in production) |
| Status (2026-11-27) | All changes are **uncommitted** in the working copy. Nothing has been pushed. |
| Exact diff | `git diff 7d70863 -- src/` (see section 9.4) |
| Files changed | `serviceImpl/RetrievalServiceImpl.java`, `awsconfig/AWSClientConfigService.java`, `resources/application.properties` |

This document lists every change made on top of `7d70863`, why it was made, what
it changes, how it was tested, and how to undo it. Section 9 explains how to
revert all or part of it.

---

## 1. Summary

| # | Change | Type | Behaviour change | Affects other services | Tested |
|---|---|---|---|---|---|
| C1 | Cheaper DOCX version check before copying a noting | Performance | None (same version copied) | No | Against real MinIO, 8 scenarios |
| C2 | Timing of every MinIO call | Diagnostics | Extra log lines only | No | Compiled; runs inside C1 test |
| C3 | Configurable S3 client (path-style, timeouts, pool, retries) | Performance / config | Path-style on (see note); other values unchanged | No | Local startup |
| C4 | Per-call timing inside the slow database steps | Diagnostics | Extra log lines only | No | Local internal send |
| C5 | Kafka transactional id unique per pod | Bug fix (production incident) | Producer id now contains the pod name | No | Local startup + internal send |
| C6 | Mailroom register rows written for sub-department senders | Bug fix (production incident) | Register rows now saved instead of failing | Positive: mailroom screens get their rows | Compiled only; needs staging |

Normal sends get slightly faster (C1), two production bugs are fixed (C5, C6), and
the next slow send names the exact call that was stuck (C2, C4). These changes do
**not** remove the ~26 s stalls seen in production: the measurements (section 2)
show those happen inside MongoDB.

---

## 2. Why: what the production data showed

Source: Elastic APM / Kibana ("eOffice incident console"), 26 Nov 2026.

| Fact | Value |
|---|---|
| Slow external send (`sendFilesSection`, 16:43:28) | 26.5 s total |
| Step timing of that send (log line written by forward-service) | `departments=9ms, minioClient=51ms, loadFile=26207ms, notingCopies(2)=16ms, enclosureCopies(0)=0ms, partCase=2ms, mailroom=32ms, inboxSave=28ms, deleteNotification=0ms, events=37ms, outbox=7ms` |
| Kafka time in that request (APM) | 18 ms |
| MinIO STS login (APM) | 31 ms |
| Request total vs. send total | 26,434 ms vs. 26,395 ms (39 ms outside the send) |
| External sends in that hour | 7 calls, average 8.03 s, max 27.2 s: 5 fast (~0.5 s), 2 stuck (~27 s) |
| Internal sends in that hour | 4 calls, average 109 ms, max 116 ms |
| Other services slow at the same moments | util-service 26.2 s (16:42), partcase-service 24.9 s (16:44), retrieval-service 18–25 s |

Conclusions:
- MinIO, Kafka and the number of database calls were **not** the cause of that send.
- 99% of the time was in `loadFile`, which only reads and writes MongoDB.
- The pattern (some requests, ~26 s each, several services at once) points to
  MongoDB pausing for everyone. It is not a forward-service code problem.
- APM agent 1.32 does not record MongoDB calls, so the exact call was invisible.
  That is what C4 fixes.

The same console reported two forward-service bugs (incident analysis, 25 Nov):
- **#4** `ProducerFencedException`: two pods shared one Kafka transactional id, and a
  `deleteNotification` was lost. Fixed by C5.
- **#6** "Cannot create a reference to an object with a NULL id": mailroom register
  rows not written. Fixed by C6.

---

## 3. C1: Cheaper DOCX version check

**File:** `RetrievalServiceImpl.java`, method `copyLastDocxVersion` (around line 1686);
new helpers `currentVersionMetadata`, `versionMetadata`, `isPdf`.

**Background.** A noting is one MinIO key with several versions. The sign service
uploads the signed DOCX and then, asynchronously, a PDF to the same key. On an
external send the receiver must get the newest DOCX *below* the PDF first, then the
PDF, so that the PDF stays the latest version.

**Before:**
```java
VersionListing versions = awsClient.listVersions(sourceBucket, sourceKey);   // always
for (S3VersionSummary version : versions.getVersionSummaries()) {
    ObjectMetadata meta = awsClient.getObjectMetadata(                         // one per version
            new GetObjectMetadataRequest(sourceBucket, sourceKey, version.getVersionId()));
    ... first version not PDF -> return; else find first older DOCX ...
}
```

**After:**
```java
ObjectMetadata current = currentVersionMetadata(awsClient, sourceBucket, sourceKey); // 1 call
if (current != null && !isPdf(current)) {
    return;                       // latest is a DOCX: nothing extra to copy (same as before)
}
VersionListing versions = awsClient.listVersions(sourceBucket, sourceKey);
for (...) {
    ObjectMetadata meta = version.getVersionId().equals(current.getVersionId())
            ? current                                                // reuse, no second call
            : versionMetadata(awsClient, sourceBucket, sourceKey, version.getVersionId());
    ... unchanged scan ...
}
```

| Case | Calls before | Calls after | Copied version |
|---|---|---|---|
| Unsigned noting (latest is DOCX) | 2 | **1** | Same (nothing extra) |
| Signed noting (latest is PDF) | 4 | 4 | Same (newest DOCX below the PDF) |
| Deleted object (delete marker) | 2 | 3 | Same (nothing) |

**Why not further?**
- `FileDetails.prevVersionId` was considered as a shortcut and **rejected**. In the
  sign service it holds the version *before* signing (the unsigned DOCX); it is the
  undo-sign list (partcase-service removes from it, forward-service clears it). Using
  it would copy the unsigned DOCX. Checked in `SignController.java:798-945` and
  `PartCaseController.java:689, 835`.
- Capping the scan was rejected: for a noting signed twice it would copy no DOCX.
- The scan matches the sign service's own rule (`SignController.resolveDocxObject`).

**Test:** old and new code run side by side against a real MinIO, 8 scenarios
(DOCX only; DOCX→PDF; signed twice; edited then signed; signature undone; PDF only;
deleted; signed then deleted). **Identical copy result in all 8.**

**Other services:** none. The same objects and versions end up in the same keys.

---

## 4. C2: Timing of every MinIO call

**File:** `RetrievalServiceImpl.java`: `logCallTime` (around line 1780), and timing
inside `copyLastDocxVersion`.

**What:** the version listing, each metadata read and the DOCX copy are timed.
A call slower than `forward.minio.slow-copy-ms` (default 2000 ms) is logged:
```
WARN Slow MinIO list versions: dir-dit/Files/IT-1/abc took 2350 ms
WARN Slow MinIO version metadata: …
WARN Slow MinIO DOCX version copy: …
```
Faster calls are logged at DEBUG only.

**Why:** when a send is slow in the copy phase, this names the exact MinIO call.

**Behaviour / other services:** none (logging only).

---

## 5. C3: Configurable S3 client

**File:** `AWSClientConfigService.java`: new method `clientBuilder()`, new
properties, a settings line at startup. Used for both the per-user clients and the
startup warm-up client.

**Before:** every client was built with SDK defaults and **no path-style access**.

**After:**
```java
ClientConfiguration c = new ClientConfiguration();
c.setSignerOverride("AWSS3V4SignerType");
c.setConnectionTimeout(connectionTimeoutMs);   // default 10000 (SDK default)
c.setSocketTimeout(socketTimeoutMs);           // default 50000 (SDK default)
c.setMaxConnections(maxConnections);           // default 50    (SDK default)
if (maxErrorRetry >= 0) c.setMaxErrorRetry(maxErrorRetry); // default: SDK's (3)
AmazonS3ClientBuilder.standard()...withPathStyleAccessEnabled(pathStyleAccess) // default true
```
Startup log:
```
MinIO client settings: endpoint=http://11.0.0.145:9007 pathStyle=true connectTimeout=10000ms
  socketTimeout=50000ms maxConnections=50 maxErrorRetry=default
```

**Why:** without path-style, the AWS SDK addresses buckets as `bucket.host` whenever
`minio.rest-url` is a **host name**. That needs a DNS entry per bucket, and a failing
lookup plus retries produces long silent gaps. MinIO always accepts path-style
(`host/bucket`).

**Behaviour:**
- If `minio.rest-url` is an **IP address** (the file default `http://11.0.0.145` is),
  the SDK already used path-style: **no change at all**.
- If it is a **host name**, requests change from `bucket.host/key` to `host/bucket/key`.
  This only matters if a proxy in front of MinIO routes by bucket sub-domain.
  **Confirm with DevOps before production.**
- Timeouts, pool and retries keep their previous values until someone sets them.

**Rollback without code:** `forward.minio.path-style-access=false` (Consul or
properties).

**Other services:** none (only this service's own MinIO client).

---

## 6. C4: Per-call timing inside the slow database steps

**File:** `RetrievalServiceImpl.java`:
- external send `loadFile` step (around line 264);
- internal send `loadFile` (around line 766) and `records` (around line 819);
- helpers `ensureCcFile` and `updateYellowNotes` now take a `StepTimer` and mark
  their read and write separately;
- new method `logIfSlow` (around line 1264); new property `forward.slow-step-ms`
  (default 1000, read in code; not set in `application.properties`).

**Why:** production showed `loadFile=26207ms` but not which of its MongoDB calls
was stuck, because APM agent 1.32 does not record MongoDB calls.

**What:** the existing summary line is **unchanged** (same step names, same format),
so the incident console and any log parser keep working. When a step takes longer
than `forward.slow-step-ms`, an **extra** WARN line lists its calls:
```
Slow External send step 'loadFile': inbox=… took 26207 ms
  [inboxRead=…ms, partCaseRead=…ms, yellowNotesRead(n)=…ms, yellowNotesSave(n)=…ms, ccFileRead=…ms, ccFileCreate=…ms]
Slow Internal send step 'records': inbox=… took … ms
  [ccFileRead, ccFileSave, cabinetRead, cabinetSave, originatorRead, applicationRead, rolesRead(n), partCaseSave, inboxSave]
```
Faster steps are logged at DEBUG only.

How to read it: if a lookup by id (`inboxRead`, `partCaseRead`) is the slow one,
MongoDB itself was paused (an `_id` lookup is never slow on its own). If a query
(`yellowNotesRead`, `ccFileRead`) is slow while id lookups are fast, check that
collection's index.

**Behaviour / other services:** none. The same database calls run in the same order.

**Test (local, 27 Nov):** internal send with `forward.slow-step-ms=0`:
```
Slow Internal send step 'loadFile': … took 59 ms [inboxRead=28ms, partCaseRead=27ms, yellowNotesRead(0)=3ms]
Slow Internal send step 'records': … took 192 ms [ccFileRead=32ms, ccFileSave=117ms, cabinetRead=3ms,
  originatorRead=16ms, partCaseSave=11ms, inboxSave=11ms]
Internal send completed: … in 333 ms [loadFile=60ms, records=193ms, background=10ms, recallAndMonitor=70ms]
```

---

## 7. C5: Kafka transactional id unique per pod

**File:** `application.properties`

**Before:**
```properties
spring.kafka.producer.transaction-id-prefix=forward-service
```
**After:**
```properties
spring.kafka.producer.transaction-id-prefix=forward-service-${HOSTNAME:local}-
```

**Why (production incident #4, 25 Nov 15:14):** two forward-service pods were running
(a rollout that never finished). Both used the transactional id `forward-service0`.
Kafka allows one producer per id, so the newer pod fenced the older one
(`ProducerFencedException`). A `deleteNotification` was never published, and a stale
notification stayed in a user's list.

**What:** in OpenShift/Kubernetes `HOSTNAME` is the pod name, so each pod gets its own
ids (for example `forward-service-forward-deployment-59b795c56-2pl6n-0`). Where
`HOSTNAME` is not set, `local` is used.

**Other services:** none. The same topics, messages and order are used. Consumers
(notification-service with `read_committed`, notification-websocket, audit-service,
search listener) never see transactional ids. Kafka transactions are kept on purpose:
notification-service relies on them.

**Test (local):** `transactional.id = forward-service-local-test-pod-0`, producer
registered, internal send completed, background messages published without errors.

**Before production:**
- If Consul also defines `spring.kafka.producer.transaction-id-prefix`, Consul wins
  and this change has no effect. Remove it there, or set it in the same form.
- If the Kafka cluster restricts transactional ids (ACLs), allow the prefix
  `forward-service-`. No Kafka security settings are configured today.

---

## 8. C6: Mailroom register rows for sub-department senders

**File:** `RetrievalServiceImpl.java`: mailroom block of the external send (around
line 603); new method `senderDepartmentDocument` (around line 1390).

**Why (production incident #6, 25 Nov 15:20, file ME-209-0001):** the background task
"mailroom registers" failed with *"Cannot create a reference to an object with a NULL
id"*. The user got 200, the numbers I26000001 / O26000001 were used, but the register
rows were not written.

**Cause:** when the sender's mailroom department could not be resolved (sub-department
senders), the code built a placeholder department with only a name and no id.
`OutboxMailroom.fromDepartment` is a `@DBRef` (`models/OutboxMailroom.java:32-33`),
which needs the stored document's id.

**Before:**
```java
if (fromMail == null || fromMail.getDeptName() == null) {
    fromMail = new DeptConfigS();               // no _id
    fromMail.setDeptName(fromDept.getDeptName());
}
```
**After:**
```java
if (fromMail == null || fromMail.getDeptName() == null) {
    fromMail = senderDepartmentDocument(fromDept.getDeptName(), senderDept);
}
// senderDepartmentDocument: reuse the sender department already loaded when the name
// matches; otherwise read it by name; only if it does not exist, the old placeholder
// (and a WARN "Sender mailroom department … not found").
```

**Behaviour:**
- Register rows in `outbox_mailroom` are now written for these sends, as intended.
- Same department name is used for registers and statistics as before.
- Small difference: a **new** `utilization_statistics` row for that department now also
  carries its display name and branch (they were empty before).
- At most one extra read (department by name), and none when it is the sender
  department already loaded.

**Other services:** the mailroom screens read the rows they always expected; nothing
else changes.

**Test:** compiled only. It runs only in an external send from a sub-department, which
needs a Keycloak token and MinIO STS (not available locally). **Must be tested on
staging:** external send from a sub-department user → new rows in `outbox_mailroom`,
no "NULL id" error in the log.

---

## 9. How to revert

### 9.1 Without a code change (configuration only)

| Problem seen | Setting (Consul or `application.properties`) |
|---|---|
| MinIO requests fail after deploy (proxy routing) | `forward.minio.path-style-access=false` |
| Too many "Slow … step" warnings | raise `forward.slow-step-ms` (e.g. `5000`) |
| Too many "Slow MinIO …" warnings | raise `forward.minio.slow-copy-ms` |
| Kafka id rejected / need the old id | `spring.kafka.producer.transaction-id-prefix=forward-service` (only with **one** pod; two pods with the same id fence each other again) |

C1 and C6 have no switch; revert them in code (below).

### 9.2 Before the changes are committed

```bash
# keep a copy of the changes first
git diff -- src/ > my-changes-backup.patch

# undo everything in the three files
git checkout -- src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java \
                src/main/java/com/eoffice/forward/awsconfig/AWSClientConfigService.java \
                src/main/resources/application.properties

# undo one file only, e.g. the Kafka id
git checkout -- src/main/resources/application.properties
```

### 9.3 After the changes are committed

```bash
git log --oneline            # find the commit(s)
git revert <commit-id>       # creates a new commit that undoes it; history is kept
```
If the changes are committed as one commit per item (C1…C6), each can be reverted on
its own. Recommended commit split:

| Commit | Contains |
|---|---|
| 1 | C1 + C2 (`copyLastDocxVersion`, `logCallTime`, `logCopyTime` call) |
| 2 | C3 (`AWSClientConfigService`, `forward.minio.*` properties) |
| 3 | C4 (`StepTimer` marks, `logIfSlow`, `forward.slow-step-ms`) |
| 4 | C5 (`transaction-id-prefix`) |
| 5 | C6 (`senderDepartmentDocument`) |

### 9.4 Compare with the old code

```bash
git diff 7d70863 -- src/                       # everything changed since the production commit
git diff 7d70863 -- src/main/resources/application.properties
```
Each change is also described with its before/after code in sections 3–8.

---

## 10. New and changed properties

| Property | Default | Where set | Meaning |
|---|---|---|---|
| `spring.kafka.producer.transaction-id-prefix` | `forward-service-${HOSTNAME:local}-` | `application.properties` | **Changed** (C5). Was `forward-service` |
| `forward.minio.path-style-access` | `true` | `application.properties` | C3: `host/bucket/key` addressing |
| `forward.minio.connection-timeout-ms` | `10000` | `application.properties` | C3: same as the SDK default |
| `forward.minio.socket-timeout-ms` | `50000` | `application.properties` | C3: same as the SDK default |
| `forward.minio.max-connections` | `50` | `application.properties` | C3: same as the SDK default |
| `forward.minio.max-error-retry` | `-1` (SDK default, 3) | `application.properties` | C3 |
| `forward.slow-step-ms` | `1000` | code default only | C4: threshold for the per-call WARN line |
| `forward.minio.slow-copy-ms` | `2000` | unchanged | C2 now also uses it for listing/metadata calls |

---

## 11. What was deliberately not changed

| Idea | Why not now |
|---|---|
| Use `prevVersionId` to skip the version scan | Points to the unsigned DOCX (undo-sign list). Would copy the wrong version |
| Cap the version scan | Would copy no DOCX for notings signed twice |
| Remove Kafka transactions (P5) | notification-service relies on `read_committed`; notification-websocket deletes all notifications of an inbox, so message order is critical; measured Kafka cost was 18 ms |
| Field-level `$set` instead of full `save()` | Valuable (also stops erasing other services' fields), but needs testing per flow. Next phase |
| Copy documents after the response / stop copying | Affects viewer, sign and UI |
| Rename endpoints, change status codes or `hasError` type | Gateway and UI depend on them |

---

## 12. Checklist before production

- [ ] Consul does not override `spring.kafka.producer.transaction-id-prefix`
- [ ] DevOps: `minio.rest-url` is an IP, or path-style works through any proxy
- [ ] Staging: one internal send and one external send succeed
- [ ] Staging: startup log shows `transactionalId=forward-service-<pod name>-0` and the `MinIO client settings` line
- [ ] Staging: external send from a **sub-department** user writes rows to `outbox_mailroom`, no "NULL id" error
- [ ] Staging: receiver of a signed noting can open both the PDF and the DOCX
- [ ] DevOps: finish or roll back the stuck rollout (two forward-service versions running)

## 13. What to watch after deploy

| Log text | Meaning |
|---|---|
| `Slow External send step 'loadFile'` / `Slow Internal send step …` | A database step over 1 s; the bracket names the stuck call |
| `Slow MinIO …` | A MinIO call over 2 s |
| `ProducerFencedException` | Should no longer appear; if it does, check the C5 prefix in Consul |
| `Cannot create a reference to an object with a NULL id` | Should no longer appear for mailroom registers |
| `Sender mailroom department … not found` | The sender's department does not exist in `departments` (data issue) |
