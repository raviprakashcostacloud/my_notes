# Forward Service: End-to-End Guide

> Who this is for: a developer who is new to this service. It explains what the
> service does, how it is built, how one request flows through it, and what is
> risky in the current code (from a full code review on 2026-11-20, branch
> `navy-latest-branch`, commit `7d70863`).
>
> Every statement below was checked against the source code. Where something
> needs to be confirmed at runtime, it is marked **(verify)**.

---

## Table of contents

1. [What the service does, in one paragraph](#1-what-the-service-does-in-one-paragraph)
2. [Domain vocabulary](#2-domain-vocabulary)
3. [Tech stack](#3-tech-stack)
4. [System context: who it talks to](#4-system-context-who-it-talks-to)
5. [Code layout and layers](#5-code-layout-and-layers)
6. [Startup lifecycle](#6-startup-lifecycle)
7. [Life of a request](#7-life-of-a-request)
8. [Endpoints and their flows](#8-endpoints-and-their-flows)
9. [Data model (MongoDB)](#9-data-model-mongodb)
10. [MinIO: where documents live and how they move](#10-minio-where-documents-live-and-how-they-move)
11. [Kafka: topics in and out](#11-kafka-topics-in-and-out)
12. [Concurrency and threading model](#12-concurrency-and-threading-model)
13. [Transactions and consistency](#13-transactions-and-consistency)
14. [Error handling contract](#14-error-handling-contract)
15. [Configuration reference](#15-configuration-reference)
16. [Design style and patterns used](#16-design-style-and-patterns-used)
17. [Code review findings](#17-code-review-findings)
18. [How to build, run and debug](#18-how-to-build-run-and-debug)
19. [Open questions to clarify with the team](#19-open-questions-to-clarify-with-the-team)

---

## 1. What the service does, in one paragraph

`forward-service` is one microservice of an **e-Office** system (digital
government file handling; the logs show a Navy deployment, e.g. role
`nhq.dit.pdit`). Its one job is to **move a file from its current holder to
the next one**. A "file" is a *part case*: notings (minutes, DOCX that become
signed PDFs) plus enclosures (attachments). It can also move a *service letter*.
A move ("forward" / "send") can be:

- **internal**: to another role in the same department; only database records change.
- **external**: to another department; the documents are also **copied into the
  receiving department's MinIO bucket**.

On every move the service updates about 15 MongoDB collections (inbox, outbox,
part case, cabinet, events timeline, registers, ...). It then publishes Kafka
messages so that other services can send notifications, write the audit log and
update the search index.

---

## 2. Domain vocabulary

| Term | Meaning in the code |
|---|---|
| **Part case** (`PartCaseInventory`, collection `File_inventory`) | The file itself: `notingList`, `enclosureList`, `deptList` (departments it has visited), `inDepartment` (where it is now), route lists. |
| **Noting** (`FileDetails` in `notingList`) | A minute sheet. Stored in MinIO, versioned: a DOCX version and, once signed, a PDF version under the **same key**. |
| **Enclosure** (`FileDetails` in `enclosureList`) | An attachment. One of them can be the **cover letter** (`flagNumber`). |
| **Inbox item** (`InboxInventory`, `PA_inbox_inventory`) | "This file is now with role X." Forwarding mainly means **re-pointing `roleName`** of this record. |
| **Outbox item** (`OutboxInventory`, `PA_Outbox_inventory`, *second DB*) | The sender's "sent items" record, also used as a read receipt (`fileStatus`: `sent` / `seen` / `action`). |
| **Cabinet** (`Cabinet`) | The registry entry of a file: status (`Draft`, `In-Progress`, `Hold`, `Merged`, `Reopened`), custodian, residing-with. A file that is not in an inbox yet is addressed by its cabinet id. |
| **Department / directorate** (`DeptConfigS`, `departments`) | Organisational unit. **Its name is also its MinIO bucket name.** Has a coordinator role (`deptCoordRole`), a mailroom role, an optional `parentDir` (sub-department) and the `isSuperDir` / `cordDept` flags. |
| **User** (`DeptConfigT`, `user`) | A person, with a `@DBRef` list of roles. |
| **Role** (`Roles`, `roles`) | A position, e.g. `nhq.dit.pdit`. `@Id` = `roleName`. **The system routes files to roles, not to people.** |
| **Coordinator role** | The role that receives a department's incoming external files. |
| **Mailroom** (`MailRoom`, `OutboxMailroom`, `Register`) | Inward/outward registry. It numbers every external movement as `I<yy><000001>` / `O<yy><000001>`. Turned on by `isMailRoom=true`. |
| **Service letter** (`ServiceLetterInventory`) | A formal letter with its own documents (`coverLetterDocs`), copied into the receiver's `Dak/` folder. |
| **Personal application (PA)** (`PersonalApplicationInventory`, `PA_inventory`) | A file created by an individual (leave and similar requests); an inbox item has `type = "PA"`. |
| **Yellow notes** | Sticky notes on a file. When a file moves, notes that are not eyes-only become visible to the receiving role. |
| **CC file** (`FileInventoryCC`) | A department's own copy of a file's state (noting list, sign flags). |
| **Recall** (`NotingPrevVersion`, `NotingPrevVersionRecall`) | Previous version ids saved at send time, so the sender can "undo sign". |
| **Events** (`Events`) | The timeline shown in the UI: which departments and roles the file visited. |

---

## 3. Tech stack

| Area | Choice | Notes |
|---|---|---|
| Language / runtime | **Java 8** | `pom.xml` `java.version=1.8`; Docker image `eclipse-temurin:8-jdk` |
| Framework | **Spring Boot 2.7.5**, Spring Cloud 2021.0.4 | Packaged as an executable **WAR** (`spring-boot-starter-tomcat` is `provided`, but `java -jar` still works) |
| Database | **MongoDB**, two databases | `Eoffice_PA` (primary) and `Eoffice_PA_2` (outbox and transactions) |
| Object storage | **MinIO** via **AWS SDK v1** (`aws-java-sdk 1.12.336`) | Logs in with STS `AssumeRoleWithWebIdentity` using the user's Keycloak JWT |
| Messaging | **Kafka** (`spring-kafka`), **transactional producer** | `transaction-id-prefix=forward-service` |
| Config / discovery | **Consul** (`spring-cloud-starter-consul-all`) | Config is imported from Consul, and the service registers itself there |
| Observability | Elastic APM agent (attached at runtime), Fluentd log appender, MDC request ids | Logback config is `src/main/resources/logback-test.xml` |
| Boilerplate | Lombok | `@Data`, `@Builder` on models |
| Other deps that are not used | PostgreSQL driver, Zipkin URL, OAuth2 JWK URI (Spring Security is **not** on the classpath) | See findings |

---

## 4. System context: who it talks to

```mermaid
flowchart LR
    UI[Web UI / API gateway] -->|REST /forward_service/api/*<br/>headers: sessionId, roleName, Authorization ...| FS[forward-service :9086]

    FS -->|session check, inbox, part case,<br/>cabinet, events, registers, users...| M1[(MongoDB<br/>Eoffice_PA)]
    FS -->|outbox, FileTransactions| M2[(MongoDB<br/>Eoffice_PA_2)]
    FS -->|STS AssumeRoleWithWebIdentity<br/>user's JWT -> temp creds| STS[MinIO STS]
    FS -->|list versions, copy objects,<br/>create bucket| MINIO[(MinIO<br/>1 bucket per department)]
    FS -->|notification, deleteNotification,<br/>audit, elasticCabinet| K[[Kafka]]
    K -->|sendFile, sendFileInternal<br/>only if sendUsingKafka=true| FS
    FS -->|register + config import| CONSUL[Consul]
    FS -->|APM traces| APM[Elastic APM]
    FS -->|logs| FLU[Fluentd]

    K --> NS[notification-service]
    K --> AS[audit-service]
    K --> ES[search / elastic indexer]
```

The service does **not** call other microservices over HTTP. All coordination
with other services goes through **shared MongoDB collections** (the same DB is
used by inbox, file, PA and other services) and **Kafka**.

---

## 5. Code layout and layers

```
src/main/java/com/eoffice/forward/
├── ForwardServiceApplication.java   @SpringBootApplication entry point
├── IncomingFilter.java              session check for /forward_service/api/**
├── ElasticApmConfig.java            attaches the APM agent at startup
├── MyConfig.java                    empty @ConfigurationProperties("for") (unused)
├── config/
│   ├── RequestCorrelationFilter     requestId/user/role into MDC, X-Request-Id, access log
│   ├── MultipleConfig               two MongoTemplates (newdb1 = primary, newdb2)
│   ├── NewDB1Config / NewDB2Config  repository/ -> db1, repository2/ -> db2
│   ├── AsyncConfig                  two thread pools (see §12)
│   ├── StartupWarmUp                warms Kafka, MinIO, Mongo after startup
│   ├── MongoIndexInitializer        ensures indexes after startup
│   ├── Config.java                  (commented out: Mongo transaction manager)
│   └── WebSecurityConfig.java       (commented out: JWT resource server)
├── controller/ForwardPCController   HTTP adapter only, every endpoint documented in Javadoc
├── listener/SendFileKafkaListener   Kafka adapter for queued sends
├── service/                         interfaces: ForwardService, RetrievalService, AWS*, MongoService
├── serviceImpl/
│   ├── ForwardServiceImpl   (800 lines)  use-case layer: resolve sender/receiver, validate, remarks, Kafka-vs-direct
│   ├── RetrievalServiceImpl (1700 lines) the engine: MinIO copies + all DB updates + events + Kafka
│   └── EsearchProducer                  publishes to elasticCabinet
├── awsconfig/
│   ├── AWSConfigService         STS login (one shared STS client)
│   ├── AWSClientConfigService   per-token cache of S3 clients
│   └── AWSS3ContentService      an anonymous AmazonS3 bean (unused)
├── models/        25 Mongo @Document classes
├── dto/           request/response/Kafka DTOs (ForwardRequestHeaders, RemarksDTO, ...)
├── repository/    Spring Data repos on Eoffice_PA
├── repository2/   Spring Data repos on Eoffice_PA_2 (OutboxInventory, FileTransactions)
├── exception/     CustomException + @RestControllerAdvice
└── util/StepTimer per-step timing for one log line
src/main/java/kafka/AuditMessage.java   audit payload (note: outside the com.eoffice package)
```

### Layering

```mermaid
flowchart TB
    subgraph Inbound adapters
      F1[RequestCorrelationFilter<br/>order: HIGHEST]
      F2[IncomingFilter<br/>session check]
      C[ForwardPCController]
      L[SendFileKafkaListener]
    end
    subgraph Application layer
      FS[ForwardServiceImpl<br/>who is sender / receiver?<br/>validate, save remark,<br/>direct or queued?]
    end
    subgraph Domain engine
      RS[RetrievalServiceImpl<br/>sendFiles / sendFilesInternally /<br/>sendAsServiceLetter]
    end
    subgraph Outbound adapters
      REPO[Spring Data repositories<br/>db1 + db2]
      AWS[AWSClientConfigService<br/>MinIO client cache]
      KT[KafkaTemplate + EsearchProducer]
    end
    F1 --> F2 --> C --> FS
    L --> FS
    FS --> RS
    FS --> REPO
    RS --> REPO
    RS --> AWS
    RS --> KT
```

The split between `ForwardService` and `RetrievalService` is **by responsibility,
not by domain**: `ForwardServiceImpl` works out *who* sends to *whom*;
`RetrievalServiceImpl` does the actual *move*. Both use repositories directly;
there is no domain model with behaviour (see §16).

---

## 6. Startup lifecycle

1. Spring Boot starts. Config comes from `application.properties` **plus Consul**
   (`spring.config.import=consul:...`). Consul values and Kubernetes env vars
   override the hard-coded IPs.
2. `ElasticApmConfig` attaches the APM agent (`elastic.apm.enabled=true`).
3. `MultipleConfig` builds two `MongoTemplate`s. `NewDB1Config` / `NewDB2Config`
   bind the repository packages to them.
4. `MongoService` (constructor) ensures indexes on `departments.dept_name` and
   `user.dept_role`.
5. Tomcat starts on `server.port=${port}` = **9086**. The service registers in
   Consul with health check `http://<ip>:9086/actuator/health`.
6. On `ApplicationReadyEvent`:
   - `MongoIndexInitializer` ensures the compound indexes used by the send queries.
   - `StartupWarmUp` (background thread) opens the Kafka transactional producer,
     builds a MinIO client, and runs one dummy query per repository. This exists
     because the first send after a restart used to take ~3 minutes.
7. The Kafka listeners start consuming `sendFile` / `sendFileInternal`.

The logs from 2026-11-03 show startup took ~160 s
(`Root WebApplicationContext: initialization completed in 49202 ms`, plus APM and
Consul). The pod appears to be short on CPU.

---

## 7. Life of a request

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant RCF as RequestCorrelationFilter
    participant IF as IncomingFilter
    participant C as ForwardPCController
    participant FS as ForwardServiceImpl
    participant RS as RetrievalServiceImpl
    participant DB as MongoDB
    participant S3 as MinIO
    participant K as Kafka
    participant BG as forwardTaskExecutor

    UI->>RCF: POST /forward_service/api/sendFilesSection/{inboxId}
    RCF->>RCF: MDC requestId/user/role, set X-Request-Id
    RCF->>IF: chain
    IF->>DB: Session_inventory.findById(sessionId)
    alt missing / inactive
        IF-->>UI: 401 "Invalid session!!"
    end
    IF->>C: chain
    C->>C: copy all headers into ForwardRequestHeaders
    C->>FS: sendFilesSection(inboxId, remarks, headers)
    Note over FS: @Transactional opens a KAFKA transaction (not Mongo)
    FS->>RS: isSendInProgress? (in-memory)
    FS->>DB: receiver dept, sender user by role, receiver user by role
    FS->>DB: save Remarks (if comment)
    FS->>RS: sendFiles(...)
    RS->>S3: STS login (cache miss only), ensure bucket
    RS->>DB: inbox / cabinet / part case / yellow notes / CC file
    par for every noting
        RS->>S3: list versions, copy DOCX version, copy latest (some awaited, some background)
    end
    par for every enclosure
        RS->>S3: copy
    end
    RS->>DB: cabinet, service letter, registers*, statistics, inbox, events, outbox, mailroom
    RS->>K: deleteNotification (inside request transaction)
    RS-)BG: save part case, notification, audit, elasticCabinet, read receipt, registers*
    RS-->>FS: {status, hasError:"false", pcFileNumber}
    FS-->>C: ForwardResult.ok
    Note over FS: Kafka transaction commits
    C-->>UI: 200
    RCF->>RCF: access log "POST ... -> 200 in N ms"
```

---

## 8. Endpoints and their flows

Base path: **`/forward_service/api`**. Every endpoint first goes through the
session check. The controller's Javadoc
([ForwardPCController.java](../src/main/java/com/eoffice/forward/controller/ForwardPCController.java))
lists every header per endpoint.

| Method & path | Purpose | Copies documents? | Kafka-queued option |
|---|---|---|---|
| `POST /sendFilesSection/{id}` | External send to another department's **coordinator** | Yes | Yes (`sendFile`) |
| `POST /sendFilesServiceNumber/{id}` | External send to a **specific role** in another department | Yes | No |
| `POST /sendAsServiceLetter/{id}` | Forward a **service letter** | Yes (into `Dak/`) | No |
| `POST /sendFilesInternalServiceNumber/{id}` | Internal send to another role, same department | No | Yes (`sendFileInternal`) |
| `POST /sendMultipleFilesInternally?idArray=a,b` | Bulk internal reassignment | No | No |
| `GET  /sendToCoord/{mailRoomId}` | Mailroom hands a received file to its coordinator | No | No |
| `GET  /get-transactions` | Status of queued sends for a role | — | — |
| `POST /mongo_users`, `POST /mongo_departments` | Admin seeding: upsert raw user/department document | — | — |
| `GET  /version`, `GET /getConfigData` | Diagnostics | — | — |

### 8.1 External send (`sendFilesSection`), step by step

`ForwardServiceImpl.sendFilesSection` → `RetrievalServiceImpl.sendFiles`

1. **Choose the path.** With `sendUsingKafka=true` it adds `fileNo` to the
   role's `FileTransactions.inProgressFiles`, publishes the whole request
   (including the token) to topic `sendFile`, and returns `{status:"ok"}`.
   Steps 2–10 then run in `SendFileKafkaListener`.
2. **Double-click guard.** If the inbox id is in the in-memory map →
   500 "File is in process!".
3. **Resolve the parties.** Receiver department by the `group` header (or the
   sender's own department if `externalAddresse` is set). Receiver role = its
   coordinator. Sender = the **first user that holds `roleName`**.
   `isReturn=true` sends the file back to whoever sent the service letter.
4. **Remark.** If the body has a comment, it is saved to `Remarks`, but only if
   `partCase.inDepartment == sendTo`.
5. **Department rules** (in `sendFiles`):
   - receiver `isSuperDir` → the actual receiver is the coordinator of `cordDept`;
   - sender has a `parentDir` → it acts as the parent directorate's coordinator;
   - both share a `parentDir` → this is a "within section" send, which is allowed
     even when `maxFlagNumber == 0`.
6. **Load the file.** From the inbox item, or from the cabinet if it is not in
   any inbox yet; in that case it checks Draft ownership and that no noting is
   still a draft. Yellow notes and the CC file are updated.
7. **Notings.** All recall entries for the file are deleted. Then, for each
   noting in parallel: if the latest version is a PDF, the previous DOCX version
   is copied first; then the latest version. The noting URL is rewritten
   (`<srcBucket>/Files/...` → `<receiver>/External-Files/...`), `signed=false`,
   status `Internal`→`External`. New recall entries are saved in one batch.
8. **Enclosures.** Copied in parallel and awaited. Cover-letter handling goes
   to `Dak/<fileNumber><n>/`.
9. **Records.** Part case (`inDepartment`, lists), comments, outbox entry. Then
   the mailroom: utilization statistics, inward/outward register numbers,
   `outbox_mailroom` rows. Then service letter / cabinet, the inbox item
   (re-pointed to the receiver role, `status=3`, unread), events timeline (sent
   + received + department trail), outbox, mailroom entry.
10. **Messages.** `deleteNotification` is sent in the request's Kafka transaction.
    In the background it then **saves the part case**, sends `notification`,
    `audit` and `elasticCabinet`, and updates the read receipt. With
    `monitor=true` the file is added to `File_Monitor` for the sender.

### 8.2 Internal send (`sendFilesInternalServiceNumber`)

`RetrievalServiceImpl.sendFilesInternally`. No MinIO work. It re-points the
inbox to `toroleName`. If the role changes, it **resets every noting's
`signed` flag** (the new holder must sign again). It updates the CC file,
cabinet `residingWith`, yellow notes and the internal/external lists, and saves
the part case and the inbox synchronously. **In the background** it writes the
outbox entry and the event, and sends delete-notification → notification →
elastic → audit (in that order, from one thread). Finally it clears recall
entries and optionally adds the file to monitoring.

### 8.3 Service letter (`sendAsServiceLetter`)

It only does anything if the body has a non-empty comment; otherwise it
returns **200 with an empty body**. It copies every `coverLetterDocs` entry into
`<receiver>/Dak/<fileNumber><count+1>/` (in parallel, awaited), saves the part
case and the outbox, updates the read receipt, sends `deleteNotification` and
`notification`, saves the inbox (`deciderType=3`) and the service letter, and
publishes `audit`.

### 8.4 Bulk internal (`sendMultipleFilesInternally`)

It reads all items in 3 bulk queries. Per item it sets role, `status=3`,
unread, a `FileHistory("Forwarded")` and an outbox entry. Writes are batched in
a `finally`, so **items processed before a failure are still saved**
(deliberately partial).

### 8.5 Mailroom → coordinator (`sendToCoord`)

It marks `MailRoom`-status documents as `External`, refreshes the department
counters, increments the inward register and builds `I<yy><6 digits>`, assigns
the inbox item to the coordinator, writes `outbox_mailroom` (inward), and
deletes the `Mail_Room` entry.

---

## 9. Data model (MongoDB)

Two databases, chosen **by Java package**:

| DB (property) | Repositories package | Collections |
|---|---|---|
| `Eoffice_PA` (`spring.data.mongodb.newdb1.uri`) – **primary** | `repository/` | `PA_inbox_inventory`, `File_inventory`, `Cabinet`, `File_inventory_CC`, `Events`, `YellowNotes`, `NotingPrevVersionRecall`, `ServiceLetter_inventory`, `Register`, `utilization_statistics`, `Mail_Room`, `outbox_mailroom`, `File_Monitor`, `Remarks`, `comment`, `PA_event_history_inventory`, `PA_inventory`, `departments`, `user`, `roles`, `Session_inventory`, (unused here: `File_track_inventory`, `NotingHistory`) |
| `Eoffice_PA_2` (`spring.data.mongodb.newdb2.uri`) | `repository2/` | `PA_Outbox_inventory`, `FileTransactions` |

```mermaid
erDiagram
    CABINET ||--|| PART_CASE : "partcaseId"
    INBOX }o--|| PART_CASE : "partCaseId"
    INBOX }o--o| PERSONAL_APP : "personalApplicationInventoryId"
    INBOX }o--o| SERVICE_LETTER : "serviceLetterId"
    PART_CASE ||--o{ FILE_DETAILS : "notingList / enclosureList (embedded)"
    PART_CASE ||--o{ CC_FILE : "fileId + department"
    PART_CASE ||--o{ YELLOW_NOTES : "fileId"
    PART_CASE ||--o{ REMARKS : "pcId"
    OUTBOX }o--|| INBOX : "inboxId"
    MAIL_ROOM }o--|| OUTBOX : "outboxId"
    EVENTS }o--|| PART_CASE : "file = pcFileNumber, per dept"
    RECALL }o--|| PART_CASE : "fileName = pcFileNumber"
    USER }o--o{ ROLE : "@DBRef dept_role"
    DEPARTMENT ||--o{ ROLE : "deptCoordRole / deptMailRole"
    REGISTER }o--|| DEPARTMENT : "dept + year counters"
```

Important points:

- **Shared schema.** These collections are also written by other e-Office
  services. A field change here can break them, and the other way round.
- **References are by string id or by business key** (e.g. `pcFileNumber` for
  events and recall). The only real `@DBRef` is user → roles.
- **Document URLs are stored as `"<bucket>/<path>"`.** The bucket is the
  department name, so "moving" a document means "rewriting the URL prefix".

---

## 10. MinIO: where documents live and how they move

- **One bucket per department** (bucket name = `deptName`). It is created on
  first use **with object lock and a public-read policy** (see finding S3).
- **Authentication:** the user's Keycloak JWT is exchanged through MinIO STS
  (`AssumeRoleWithWebIdentity`, 1 h) for temporary keys. So **MinIO enforces the
  user's own policy on every copy.** Clients are cached by SHA-256(token) and
  expire at the earliest of: 15 min, credential expiry minus 2 min, or the JWT
  `exp`.
- **Key layout:** `Files/...` (own documents), `External-Files/...` (received
  from another department), `Dak/<fileNumber><n>/...` (service letters).
- **Versioning matters.** The sign service uploads the signed PDF to the **same
  key** as the DOCX. So "latest version is PDF" is detected from `Content-Type`.
  The previous DOCX version is copied first so that the PDF stays the latest
  version at the destination.
- **Copies are server-side** (`copyObject`): no bytes go through this service.
  The time is spent on MinIO round trips (list versions + metadata per version +
  copies).

---

## 11. Kafka: topics in and out

| Topic | Direction | Payload | When |
|---|---|---|---|
| `sendFile` | out **and in** (group `sendFile`) | `SendFileKafkaDTO` (whole request **incl. bearer token**) | External send with `sendUsingKafka=true` |
| `sendFileInternal` | out **and in** (group `sendFileInternal`) | `SendFileKafkaInternalDTO` | Internal send with `sendUsingKafka=true` |
| `notification` | out | `{subject, fileNumber, roleName, type, inboxId, priority}` | Every send |
| `deleteNotification` | out | `{inboxId}` | Every send (removes the previous holder's notification) |
| `audit` | out | `kafka.AuditMessage` | Every send |
| `elasticCabinet` | out | `{"id","department","fDepartment"}` (hand-built JSON string) | External and internal sends |

The producer is **transactional**. The request's `deleteNotification` is sent in
the transaction opened by `@Transactional`. Everything sent from background
threads uses `executeInTransaction` (one short transaction per message).
Serializer: `JsonSerializer`. Consumer: `JsonDeserializer` with
`trusted.packages=*`.

`sendUsingKafka` defaults to **false** and is not in `application.properties`.
Whether it is on in production is decided in Consul **(verify)**.

---

## 12. Concurrency and threading model

| Thread(s) | What runs there |
|---|---|
| Tomcat `http-nio-9086-exec-*` (default 200) | Whole request incl. awaiting copies |
| `minio-copy-*` (64, queue 256, CallerRuns) | Copies the request **waits for** |
| `forward-async-*` (32–64, queue 2000, CallerRuns) | Fire-and-forget: part-case save, notifications, audit, outbox, events, registers, background copies |
| Kafka listener container threads | Queued sends (same code path as HTTP) |
| `minio-client-cache` | Evicts and shuts down cached S3 clients |
| `forward-warmup` | One-time warm-up |

Both pools copy MDC, so background log lines carry the request's `req=` id.
Shutdown is graceful (60 s), and the pools drain queued work.

**Double-send protection** is two in-memory `ConcurrentHashMap`s keyed by inbox
id (`isProcessSection`, `isProcessInternal`). They only protect **one JVM**
(see finding C3).

---

## 13. Transactions and consistency

This is the most important design fact to understand:

> `@Transactional` in this service is bound to the **Kafka** transaction manager
> (Spring Boot auto-creates it because `transaction-id-prefix` is set). The
> **Mongo transaction manager is commented out** (`config/Config.java`).
>
> So **MongoDB writes are not atomic**. One external send does roughly 20–30
> separate writes across two databases, plus MinIO copies that cannot be
> undone, plus Kafka messages in at least four separate transactions. If any
> step fails half-way, everything written before it stays.

What "rollback" means today:

| Step fails at... | MongoDB | MinIO | Kafka |
|---|---|---|---|
| Before `sendFiles` | Remark may already be saved | nothing | request tx aborted |
| During notings | Yellow notes, CC file, **recall entries deleted & re-saved** | some copies done | aborted |
| After inbox save | Inbox points to receiver, outbox/events may be missing | done | `deleteNotification` aborted; background ones may still be sent |
| In the background part-case save | **Inbox at receiver, part case still says sender** | done | notification sent anyway |

The code accepts this because it was built for the happy path. Any redesign
should start here (outbox pattern, or Mongo transactions on a replica set, or an
idempotent step-by-step saga).

---

## 14. Error handling contract

- The service throws `CustomException(message, HttpStatus)`.
  `CustomExceptionHandler` renders
  `{error, message, statusCode, httpStatus, serviceName, time, requestId}`.
- **The send endpoints report every failure as HTTP 500**
  (`ForwardServiceImpl.asServerError`). This includes validation errors that are
  raised as 400 (e.g. a missing `flagNumber` header or a missing comment).
  Only remark/department mismatches return a real 400 (`ForwardResult.badRequest`).
- `RetrievalServiceImpl` returns a map, not exceptions. `hasError` is the
  **String** `"true"/"false"` for `sendFiles` and a **Boolean** for
  `sendFilesInternally`. So a failed internal send is answered **200
  `{hasError:true, error}`**. The UI relies on this (there is a comment in the
  code saying not to change it).
- Queued (Kafka) sends never throw. They record the result in `FileTransactions`
  (`inProgressFiles`, `errorFiles`). The UI polls `/get-transactions`.

---

## 15. Configuration reference

| Property | Default | Meaning |
|---|---|---|
| `port` / `server.port` | 9086 | HTTP port |
| `spring.data.mongodb.newdb1.uri` / `newdb2.uri` | hard-coded IPs | The two Mongo databases |
| `minio.rest-url`, `minio.rest-port` | `http://11.0.0.145`, 9007 | MinIO + STS endpoint |
| `kafka_producer_bootstrap_servers` | `11.0.0.145:9092` | Kafka |
| `spring.cloud.consul.*`, `spring.config.import` | `11.0.0.145:8800` | Consul config + registration |
| `sendUsingKafka` | `false` | Queue sends on Kafka instead of running them in the request |
| `isMailRoom` | `true` | Use inward/outward registers on external sends |
| `forward.async.*` | 32 / 64 / 2000 | Background pool |
| `forward.minio.copy.*` | 64 / 256 | Awaited-copy pool |
| `forward.minio.client-cache.*` | 900 s / 2000 / 300 s | S3 client cache |
| `forward.minio.slow-copy-ms` | 2000 | Warn on slow copies |
| `forward.warmup.enabled`, `forward.mongo.ensure-indexes` | true | Startup helpers |
| `elastic.apm.*`, `fluentD.*` | — | Observability |
| `version` | 1.0.5 | Returned by `/version` |

In Kubernetes (`test.yaml`) the same keys are overridden with env vars. Note that
the manifest says `containerPort: 9025` while the app listens on 9086 **(verify)**.

---

## 16. Design style and patterns used

What the code does:

- **Layered "controller → service → repository" Spring app**, with thin adapters
  (controller, Kafka listener) and a request-headers DTO (`ForwardRequestHeaders`).
- **Transaction script** style: each use case is one long procedural method that
  loads documents, mutates them in memory, and saves them. Models are anemic
  Lombok `@Data` classes, and the business rules are in the service methods.
- **Database-per-package** routing (`@EnableMongoRepositories(basePackages, mongoTemplateRef)`).
- **Integration through a shared database plus events** with the other e-Office
  services.
- **Async fan-out** with `CompletableFuture` on dedicated bounded pools;
  CallerRuns as back-pressure.
- **Per-token client cache** with TTL and deferred shutdown.
- **Optional command queue**: the same use case can run synchronously (HTTP) or
  asynchronously (Kafka), and the result is stored in a status document.
- **Correlation id** through MDC, carried into pools and Kafka listeners.

What it does not have: a domain model, idempotency keys, optimistic locking
(`@Version`), distributed locks, atomic counters, unit tests, or authorization
on the server side.

---

## 17. Code review findings

Severity is about the impact in production. The references point to the current
code. Items marked *(known)* are already listed in
`docs/FORWARD_SERVICE_ARCHITECTURE.md` §4. Note that several items in that
older list (warm-up, step timing, read-receipt fallback, double-click order,
Mongo URI logging) **are already fixed in the code**, so that section is partly
out of date.

### Security

| # | Severity | Finding | Where |
|---|---|---|---|
| S1 | **Critical** | **No server-side authorization.** Spring Security is not on the classpath (`WebSecurityConfig` is commented out). The only check is "does an active session with this `sessionId` exist". The acting identity (`userName`, `roleName`, `department`, `group`, `toroleName`) comes from **client headers** and is never compared with the session's `username`. Any logged-in user can forward any file as any role. (MinIO copies are still checked by the user's JWT, but all DB changes are not.) | [IncomingFilter.java:38-55](../src/main/java/com/eoffice/forward/IncomingFilter.java#L38-L55), [ForwardServiceImpl.java:172](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L172) |
| S2 | **Critical** | **`POST /mongo_users` and `/mongo_departments` save raw documents** for any valid session. Anyone can give a user any role, or change a department's coordinator or mailroom role, which leads to privilege escalation and file redirection. | [ForwardPCController.java:271-288](../src/main/java/com/eoffice/forward/controller/ForwardPCController.java#L271-L288) |
| S3 | **High** | **New department buckets get a public-read policy** (`Principal.AllUsers`, `s3:GetObject`). Anyone who can reach MinIO can download documents without credentials if they know or guess the key. (Existing buckets are only affected if they were created this way; **verify** the bucket policies.) | [RetrievalServiceImpl.java:1520-1536](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1520-L1536) |
| S4 | Medium | **Bearer tokens are written to Kafka** (`token`, `clippedToken` in `SendFileKafkaDTO`) and stay in the topic for the retention period. The consumer uses `JsonDeserializer` with `trusted.packages=*`. | [ForwardServiceImpl.java:150-159](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L150-L159), `application.properties` |
| S5 | Low | `logs.txt` is committed, and it contains user ids, role names and inbox ids. Infrastructure IPs are hard-coded in `application.properties`. | repo root |

### Correctness and data consistency

| # | Severity | Finding | Where |
|---|---|---|---|
| C1 | **High** | **There are no MongoDB transactions** (see §13). `@Transactional` only covers Kafka. A failure part-way through a send leaves records partly updated, and a retry runs on top of that state. | `config/Config.java` (commented out) |
| C2 | **High** | **The external send saves the part case in the background, after responding.** The inbox already points to the receiver. If the save fails, the file's `inDepartment`, noting URLs and flags stay at the sender. If the receiver forwards quickly, they read the stale part case, and one of the two saves overwrites the other. | [RetrievalServiceImpl.java:694-703](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L694-L703) |
| C3 | **High** | **The double-send guard is in memory, per JVM**, and uses two separate maps for internal and external sends. With more than one replica, or a Kafka-queued send plus a direct one, the same file can be forwarded twice at the same time. | [RetrievalServiceImpl.java:193-194](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L193-L194), `:214`, `:741` |
| C4 | **High** | **Some document copies are not awaited.** For signed notings, the copy of the *latest* (signed PDF) version runs in the background (`copyInBackgroundAfter`). Cover-letter and `Dak/` copies in the external send use `copyAsync`. A failure is only logged, so the user is told "sent" while the receiver may be missing the signed PDF. | [RetrievalServiceImpl.java:366-369](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L366-L369), `:386-389`, `:456`, `:467` |
| C5 | **High** | **Register numbers are read-modify-write and saved in the background.** Inward/outward numbers (`I26000123`) are computed from a value read earlier and saved later on another thread. Two concurrent sends to the same department get the **same register number**. `sendToCoord` has the same problem, as do the utilization statistics. These should be atomic `$inc` (`findAndModify`) updates. | [RetrievalServiceImpl.java:599-611](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L599-L611), [ForwardServiceImpl.java:496-500](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L496-L500) |
| C6 | Medium | **`FileTransactions` loses updates on the Kafka path.** The role's whole status document is put into the message when it is queued, and the listener later saves that old copy back. Two queued sends by the same role overwrite each other's `inProgressFiles` / `errorFiles`, so files can stay "in progress" or errors can disappear. | [ForwardServiceImpl.java:700-727](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L700-L727) |
| C7 | Medium | **Health check always passes.** `IncomingFilter` never calls `chain.doFilter` for paths outside `/forward_service/api`, so `/actuator/health` (Consul's check) returns an **empty 200**, even when Mongo or Kafka is down. *(known #10)* | [IncomingFilter.java:38-58](../src/main/java/com/eoffice/forward/IncomingFilter.java#L38-L58) |
| C8 | Medium | **Time zones are mixed.** `offSetTime()` = `LocalDateTime.now(IST)`, but `Remarks`, `FileHistory`, the bulk outbox and statistics use `LocalDateTime.now()` (the JVM zone). Mongo stores `LocalDateTime` by converting with the JVM default zone, so if the pod runs in UTC the IST values are stored 5h30 off **(verify)**. | [RetrievalServiceImpl.java:1691](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1691), [ForwardServiceImpl.java:408](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L408) |
| C9 | Medium | **`sendAsServiceLetter` fails late.** `new ObjectId(paId)` with a null `paId` throws *after* the copies, the part-case save and the outbox save, which leaves a sent-items record for a letter that was never moved. | [RetrievalServiceImpl.java:1059-1061](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L1059-L1061) |
| C10 | Medium | **Internal send writes the outbox entry and the event in the background**, after answering 200. If they fail, the sender's "sent items" and the timeline silently miss the move. | [RetrievalServiceImpl.java:891-925](../src/main/java/com/eoffice/forward/serviceImpl/RetrievalServiceImpl.java#L891-L925) |
| C11 | Low | **Status codes are lost.** 400-type validations are rewrapped as 500 by `asServerError`. A failed internal send returns 200 with `hasError:true` *(known #9)*. A service letter without a comment returns 200 with an empty body. | [ForwardServiceImpl.java:798-800](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L798-L800) |
| C12 | Low | **The receiver is "the first user holding the role"** (`users.get(0)`). If a role is shared, which user is used depends on the order Mongo returns them in. | [ForwardServiceImpl.java:658-664](../src/main/java/com/eoffice/forward/serviceImpl/ForwardServiceImpl.java#L658-L664) |
| C13 | Low | **Mongo wiring is fragile.** `newdb2MongoTemplate()` calls the `@Bean` method `newdb2MongoDatabaseFactory(getNewDb2Props())`, but the factory bean's own parameter `MongoProperties` would resolve to the `@Primary` (db1) properties if Spring created it first. It works today because of the order beans are declared in **(verify that `PA_Outbox_inventory` really is in `Eoffice_PA_2`)**. | [MultipleConfig.java:36-58](../src/main/java/com/eoffice/forward/config/MultipleConfig.java#L36-L58) |

### Performance (observed in `logs.txt`, 2026-11-03)

- External sends took **37 s and 104 s**. Almost all of it was MinIO work: per
  noting, it lists versions and then makes **one metadata call per version**
  until it finds a DOCX (`copyLastDocxVersion`).
- Every send also runs the timeline update, which does one query and one save
  per department the file has visited (`propagateDeptTrail`).
- Four or more Kafka transactions per send (request tx + notification + audit +
  elastic ×1–2).
- Ideas to try: record the DOCX version id when the file is signed (instead of
  scanning the history), check MinIO latency, which is likely the cause rather
  than this code, and batch the event writes.

### Maintainability

- Two god classes (`RetrievalServiceImpl` 1.7k lines, `sendFiles` ~520 lines,
  24-parameter method signatures). The response contract is
  `HashMap<String,Object>` with stringly-typed flags.
- **No unit tests.** The one test class is a `@SpringBootTest` that writes to a
  real database and needs Consul, Kafka and Mongo.
- Dead or unused code: `MyConfig` (empty; `/getConfigData` returns `{}`),
  `AWSS3ContentService` bean, `FileTrackInventory` / `NotingHistory` repos,
  several DTOs, commented-out classes (`Config`, `WebSecurityConfig`, the old
  outbox repo), unused PostgreSQL driver, `spring-boot-devtools` in the
  production WAR.
- `MongoService` and `MongoIndexInitializer` both create indexes on
  `departments` / `user`.
- Logging config lives in `logback-test.xml` under `src/main/resources`.
- Platform end-of-life: Java 8, Spring Boot 2.7 (OSS support ended Nov 2023),
  AWS SDK v1 (end of support Dec 2025).
- The `.gitIgnore` file name has the wrong case. This works on Windows but is
  ignored by git on Linux/macOS.

### Suggested priority order

1. S1 + S2 (authorization, admin endpoints), S3 (bucket policy).
2. C1 / C2 / C4 / C5 (atomicity, background part-case save, awaited copies,
   atomic counters).
3. C3 / C6 (distributed lock or a conditional update on the inbox, for example
   `findAndModify` where `roleName == fromRole`, which gives an idempotent
   send).
4. C7 (health check), then performance.

---

## 18. How to build, run and debug

```bash
# build (needs JDK 8+; tests need live infra, so skip them)
./mvnw clean package -DskipTests
# -> target/forward_service-1.0.0.war

# run locally (override infra endpoints; Consul import must be reachable or disabled)
java -jar target/forward_service-1.0.0.war \
  --spring.config.import=optional:consul: \
  --spring.cloud.consul.enabled=false \
  --spring.data.mongodb.newdb1.uri=mongodb://localhost:27017/Eoffice_PA \
  --spring.data.mongodb.newdb2.uri=mongodb://localhost:27017/Eoffice_PA_2 \
  --kafka_producer_bootstrap_servers=localhost:9092 \
  --minio.rest-url=http://localhost --minio.rest-port=9000 \
  --elastic.apm.enabled=false

# docker
docker build -t forward-service . && docker run -p 9086:9086 forward-service
```

Debugging tips:

- Every response has an `X-Request-Id` header. Search the logs for `req=<id>` to
  see the whole request, including background threads.
- A finished send logs a single timing line:
  `External send completed: inbox=... in N ms [departments=..ms, minioClient=..ms, loadFile=..ms, notingCopies(n)=..ms, ...]`.
  This shows which step was slow.
- Slow MinIO copies (> 2 s) are logged as `WARN Slow MinIO copy ...`.
- Background failures are logged as `Background task failed (<what>)`.
- A minimal call:

```bash
curl -X POST "http://localhost:9086/forward_service/api/sendFilesInternalServiceNumber/<inboxId>" \
  -H "sessionId: <active session id>" -H "Authorization: Bearer <jwt>" \
  -H "fileNo: <file no>" -H "monitor: false" -H "flagNumber: null" \
  -H "group: <dept>" -H "roleName: <from role>" -H "toroleName: <to role>" \
  -H "department: <dept>" -H "Content-Type: application/json" \
  -d '{"pcId":"<partCaseId>","comment":"","internalList":[]}'
```

---

## 19. Open questions to clarify with the team

1. Is `sendUsingKafka` enabled in any environment (Consul value)?
2. How many replicas run in production? This decides how urgent C3 and C5 are.
3. Is there an API gateway in front that validates the JWT and pins
   `userName` / `roleName` to it? If so, S1 is less severe; if not, it is
   critical.
4. Are the `/mongo_users` and `/mongo_departments` endpoints used by any client,
   or can they be removed or restricted?
5. What policy do the existing department buckets have (public-read or not)?
6. Is MongoDB a replica set? Mongo transactions need one.
7. What time zone do the pods run in, and what do the other services expect for
   stored dates?
8. Which other services read or write the same collections? This is the
   contract you have to keep when changing schemas.
