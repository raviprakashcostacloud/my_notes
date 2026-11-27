# Forward Service: Sequence Diagrams for Every API

> Who this is for: developers who work on or call `forward-service`.
> Based on the code at commit `7d70863` (branch `navy-latest-branch`).
> For the concepts (part case, inbox, coordinator role, ...), see
> [FORWARD_SERVICE_GUIDE.md](FORWARD_SERVICE_GUIDE.md).

Base path of every endpoint: **`/forward_service/api`**, port **9086**.

## Index

| # | API | Diagram |
|---|---|---|
| 0 | Common filter chain (every request) | [§0](#0-common-filter-chain-every-request) |
| 1 | `GET /version` | [§1](#1-get-version) |
| 2 | `GET /getConfigData` | [§2](#2-get-getconfigdata) |
| 3 | `POST /sendFilesSection/{id}`: external send to the coordinator | [§3](#3-post-sendfilessectionid--external-send-to-a-departments-coordinator) |
| 4 | `POST /sendFilesServiceNumber/{id}`: external send to a role | [§4](#4-post-sendfilesservicenumberid--external-send-to-a-specific-role) |
| 5 | `POST /sendAsServiceLetter/{id}` | [§5](#5-post-sendasserviceletterid--forward-a-service-letter) |
| 6 | `POST /sendFilesInternalServiceNumber/{id}`: internal send | [§6](#6-post-sendfilesinternalservicenumberid--internal-send) |
| 7 | `POST /sendMultipleFilesInternally` | [§7](#7-post-sendmultiplefilesinternally--bulk-internal-forward) |
| 8 | `GET /sendToCoord/{id}` | [§8](#8-get-sendtocoordid--mailroom-hands-file-to-coordinator) |
| 9 | `GET /get-transactions` | [§9](#9-get-get-transactions--status-of-queued-sends) |
| 10 | `POST /mongo_users` | [§10](#10-post-mongo_users--admin-upsert-user) |
| 11 | `POST /mongo_departments` | [§11](#11-post-mongo_departments--admin-upsert-department) |
| 12 | Kafka consumer `sendFile` | [§12](#12-kafka-consumer-sendfile-queued-external-send) |
| 13 | Kafka consumer `sendFileInternal` | [§13](#13-kafka-consumer-sendfileinternal-queued-internal-send) |

### Participants used in the diagrams

| Alias | Component |
|---|---|
| `UI` | Web client (or API gateway) |
| `RCF` | `RequestCorrelationFilter` |
| `IF` | `IncomingFilter` (session check) |
| `C` | `ForwardPCController` |
| `FS` | `ForwardServiceImpl` |
| `RS` | `RetrievalServiceImpl` |
| `AWS` | `AWSClientConfigService` (S3 client cache) + `AWSConfigService` (STS) |
| `CP` | `minioCopyExecutor` pool: copies that the request **waits for** |
| `BG` | `forwardTaskExecutor` pool: **fire-and-forget** work |
| `DB1` | MongoDB `Eoffice_PA` |
| `DB2` | MongoDB `Eoffice_PA_2` (outbox, FileTransactions) |
| `S3` | MinIO |
| `K` | Kafka |
| `EH` | `CustomExceptionHandler` |

Notation: solid arrows are synchronous calls. `-)` is an asynchronous hand-off.
A `par` block runs in parallel. `[DB1] PA_inbox_inventory` means a collection in that database.

---

## 0. Common filter chain (every request)

Every diagram below starts **after** this chain. It is shown once here.

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant RCF as RequestCorrelationFilter
    participant IF as IncomingFilter
    participant DB1 as MongoDB Eoffice_PA
    participant C as ForwardPCController
    participant EH as CustomExceptionHandler

    UI->>RCF: HTTP request
    RCF->>RCF: requestId = X-Request-Id or reqId header or new UUID
    RCF->>RCF: MDC put requestId, user(userName), role(roleName or fromroleName)
    RCF->>RCF: response header X-Request-Id
    RCF->>IF: chain.doFilter

    alt path contains /forward_service/api
        IF->>DB1: Session_inventory.findById(sessionId header)
        alt session missing or isActive=false
            IF-->>UI: 401 "Invalid session!!"
        else session active
            IF->>C: chain.doFilter
            C->>C: Spring binds the required @RequestHeader values (missing one = 400)
            C->>C: headersOf(request) builds ForwardRequestHeaders
            Note over C: endpoint-specific flow (sections 1-11)
            alt CustomException / ResponseStatusException / other
                C->>EH: exception
                EH-->>UI: JSON {error, statusCode, httpStatus, serviceName, time, requestId}
            else success
                C-->>UI: response
            end
        end
    else any other path (e.g. /actuator/health)
        Note over IF: BUG: chain.doFilter is never called
        IF-->>UI: empty 200
    end

    RCF->>RCF: log "METHOD URI -> status in N ms", MDC.clear
```

---

## 1. `GET /version`

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController

    UI->>C: GET /version (sessionId)
    C->>C: read @Value("${version}")
    C-->>UI: 200 "1.0.5"
```

---

## 2. `GET /getConfigData`

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController

    UI->>C: GET /getConfigData (sessionId)
    C->>C: return MyConfig bean (prefix "for.", has no fields)
    C-->>UI: 200 {}
```

---

## 3. `POST /sendFilesSection/{id}`: external send to a department's coordinator

**Required headers:** `sessionId, userName, department, roleName, clientAddress, fileNo, monitor`.
**Other headers used:** `Authorization, group, sendTo, flagNumber, coverLetter, isReturn,
sendAsDraft, externalAddresse, displayDeptName, displayRoleName, fromDisplayRolename,
internalComment, externalComment, reqId`.
**Body:** `RemarksDTO`. It is needed by `sendFiles`; without it the call fails with a 500.

### 3a. Entry: choosing the queued (Kafka) path or the direct path

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController
    participant FS as ForwardServiceImpl
    participant RS as RetrievalServiceImpl
    participant DB1 as MongoDB Eoffice_PA
    participant DB2 as MongoDB Eoffice_PA_2
    participant K as Kafka

    UI->>C: POST /sendFilesSection/{inboxId} + RemarksDTO
    C->>FS: sendFilesSection(inboxId, remarks, headers)
    Note over FS: @Transactional = Kafka transaction begins
    FS->>FS: clippedToken = Authorization without "Bearer "
    FS->>FS: group = externalAddresse set ? department : group header

    alt sendUsingKafka = true
        FS->>DB2: FileTransactions.findByRolename(roleName)
        FS->>DB2: save (inProgressFiles += fileNo)
        FS->>K: send "sendFile" SendFileKafkaDTO (whole request incl. token)
        FS-->>C: ok {status:"ok"}
        C-->>UI: 200 {status:"ok"}
        Note over K: processing continues in section 12
    else direct
        FS->>RS: isSendInProgress(inboxId)
        alt already in progress
            FS-->>UI: 500 "File is in process!"
        end
        FS->>DB1: departments.findByDeptName(group) = receiverDept
        FS->>FS: flagNumber null? -> 500 "Flag number of cover letter is missing!!"
        FS->>DB1: user.findByDeptRoleRoleName(roleName) = sender (first user)
        FS->>FS: narrowToRole(sender, roleName), sender.deptName = department
        alt isReturn = true
            FS->>DB1: File_inventory.findById(remarks.pcId)
            FS->>DB1: ServiceLetter_inventory.findById(pc.serviceLetterId)
            FS->>FS: group = letter.from, toRole = letter.roleName
            FS->>DB1: user.findByDeptRoleRoleName(toRole) = receiver
            FS->>DB1: departments.findByDeptName(group) for the display role name
        else normal
            FS->>FS: toRole = receiverDept.deptCoordRole
            FS->>DB1: user.findByDeptRoleRoleName(toRole) = receiver
        end
        opt remarks.comment not empty
            FS->>DB1: File_inventory.findById(remarks.pcId)
            alt part case missing
                FS-->>UI: 400 {error:"partcase id is not present!!"}
            else inDepartment != sendTo
                FS-->>UI: 400 {error:"remarks can be sent to same department only!!"}
            end
            FS->>DB1: Remarks.save
        end
        FS->>RS: sendFiles(receiverDept, inboxId, toRole, ..., external=true, isReturn, monitor)
        Note over RS: section 3b
        RS-->>FS: map {hasError, status, pcFileNumber, error}
        alt hasError = "true"
            FS-->>UI: 500 {error}
        else ok
            Note over FS: Kafka transaction commits
            FS-->>C: ok
            C-->>UI: 200 {status, hasError:"false", pcFileNumber}
        end
    end
```

### 3b. Core: `RetrievalServiceImpl.sendFiles` (shared by §3, §4 and §12)

This method is long, so it is split into **six phases**, one small diagram each.
They run one after another, in this order:

```mermaid
flowchart LR
    P1[1. Lock and<br/>resolve departments] --> P2[2. MinIO client<br/>and bucket]
    P2 --> P3[3. Load the file]
    P3 --> P4[4. Copy notings]
    P4 --> P5[5. Copy enclosures]
    P5 --> P6[6. Save records<br/>and notify]
```

Any failure in phases 1-5 returns `{hasError:"true", error}`; §3a then turns
that into HTTP 500. The lock from phase 1 is always released at the end.

#### 3b-1. Lock and resolve departments

```mermaid
sequenceDiagram
    autonumber
    participant FS as ForwardServiceImpl
    participant RS as RetrievalServiceImpl
    participant DB1 as MongoDB Eoffice_PA

    FS->>RS: sendFiles(...)
    RS->>RS: remarks body missing? fail
    RS->>RS: lock inboxId (in-memory map)
    alt already locked
        RS-->>FS: hasError true, "File is in process!"
    end
    RS->>DB1: departments.findByDeptName(sender dept)
    opt receiver is a super directorate
        RS->>DB1: departments.findByDeptName(receiver.cordDept)
        RS->>RS: receiver role = that dept's coordinator
    end
    opt sender has a parentDir
        RS->>DB1: departments.findByDeptName(parentDir)
        RS->>DB1: user.findByDeptRoleRoleName(parent coordinator)
        RS->>RS: sender = parent coordinator
    end
    RS->>RS: sendWithinSection = both have the same parentDir
```

#### 3b-2. MinIO client and bucket

```mermaid
sequenceDiagram
    autonumber
    participant RS as RetrievalServiceImpl
    participant AWS as AWSClientConfigService
    participant S3 as MinIO

    RS->>AWS: awsClientConfiguration(token)
    alt client cached and not expired
        AWS-->>RS: cached S3 client
    else cache miss
        AWS->>S3: STS AssumeRoleWithWebIdentity(user JWT)
        S3-->>AWS: temporary keys, valid 1 hour
        AWS-->>RS: new S3 client, cached by token hash
    end
    opt receiver bucket not seen before
        RS->>S3: doesBucketExist(receiver)
        opt bucket missing
            RS->>S3: createBucket with object lock
            RS->>S3: setBucketPolicy public read
        end
    end
```

#### 3b-3. Load the file

```mermaid
sequenceDiagram
    autonumber
    participant RS as RetrievalServiceImpl
    participant DB1 as MongoDB Eoffice_PA

    RS->>DB1: PA_inbox_inventory.findById(inboxId)
    alt found in inbox
        RS->>RS: check inbox role is the sender (unless return)
        RS->>DB1: File_inventory.findById(partCaseId)
        RS->>RS: check file may go outside the department
    else not in any inbox
        RS->>DB1: Cabinet.findById(inboxId)
        RS->>RS: Draft file? only its creator may send
        RS->>DB1: File_inventory.findById(cabinet.partcaseId)
        RS->>RS: any unsigned noting? fail "Sign noting..."
        RS->>RS: build a new inbox entry
    end
    RS->>DB1: YellowNotes find and saveAll (share with receiver)
    RS->>DB1: File_inventory_CC find, save if missing
    RS->>RS: inbox now points to receiver role, unread
    RS->>RS: add receiver to the file's department list
    RS->>DB1: Cabinet.findByPartcaseId (changed in memory)
```

#### 3b-4. Copy notings (the slow part)

All notings are processed **in parallel**. Inside one noting the order is fixed:
first the DOCX version, then the latest version (signed PDF).

```mermaid
sequenceDiagram
    autonumber
    participant RS as RetrievalServiceImpl
    participant CP as Copy pool (awaited)
    participant BG as Background pool
    participant S3 as MinIO
    participant DB1 as MongoDB Eoffice_PA

    RS->>DB1: NotingPrevVersionRecall.deleteAllByFileName
    loop each noting, all in parallel
        RS->>CP: start noting copy
        CP->>S3: listVersions(source key)
        CP->>S3: getObjectMetadata per version, until a DOCX is found
        opt latest is PDF and an older DOCX exists
            CP->>S3: copyObject(DOCX version to receiver)
        end
        alt unsigned noting with history
            CP->>S3: copyObject(latest) - request waits
        else signed noting
            CP->>BG: hand over latest copy
            BG->>S3: copyObject(latest) - NOT awaited
        end
        RS->>RS: rewrite URL to receiver/External-Files, signed false
    end
    RS->>DB1: NotingPrevVersionRecall.saveAll
    RS->>RS: wait for awaited copies, any failure stops the send
```

#### 3b-5. Copy enclosures

```mermaid
sequenceDiagram
    autonumber
    participant RS as RetrievalServiceImpl
    participant CP as Copy pool (awaited)
    participant BG as Background pool
    participant S3 as MinIO
    participant DB1 as MongoDB Eoffice_PA

    loop each enclosure
        alt it is the cover letter
            RS->>DB1: File_inventory.save
            RS->>DB1: ServiceLetter_inventory.findById
            RS->>BG: copy cover letter and its docs to receiver/Dak
            BG->>S3: copyObject per doc - NOT awaited
        else normal enclosure in another bucket
            RS->>CP: copy enclosure
            CP->>S3: copyObject to receiver/External-Files
        end
    end
    RS->>RS: wait for all enclosure copies, any failure stops the send
```

#### 3b-6. Save records and notify

```mermaid
sequenceDiagram
    autonumber
    participant RS as RetrievalServiceImpl
    participant BG as Background pool
    participant DB1 as MongoDB Eoffice_PA
    participant DB2 as MongoDB Eoffice_PA_2
    participant K as Kafka

    RS->>RS: file now in receiver department
    RS->>DB1: comment.save (internal and external comments)
    RS->>DB1: departments.findByDeptName(originator)
    opt mailroom enabled
        RS->>DB1: utilization_statistics find and save (sender and receiver)
        RS->>DB1: Register.findByDeptAndYear (sender and receiver)
        RS->>RS: build outward and inward numbers
        RS->>BG: save registers and outbox_mailroom rows
    end
    RS->>DB1: ServiceLetter_inventory.save (cover letter only)
    RS->>DB1: Cabinet.save (holder, status)
    RS->>DB1: PA_inbox_inventory.save - receiver now sees the file
    RS->>BG: read receipt
    BG->>DB2: PA_Outbox_inventory seen becomes action
    RS->>K: deleteNotification (request transaction)
    RS->>DB1: Events save sent and Received
    loop each department the file visited
        RS->>DB1: Events find latest and save trail
    end
    RS->>DB2: PA_Outbox_inventory.save (sender sent items)
    RS->>DB1: Mail_Room.save (external addressee only)
    RS->>BG: publish
    BG->>DB1: File_inventory.save - AFTER the response
    BG->>K: notification
    BG->>K: audit
    BG->>K: elasticCabinet
    opt monitor is true
        RS->>DB1: Cabinet find and File_Monitor save
    end
    RS->>RS: release inboxId lock
    RS-->>RS: return status OK, hasError false, pcFileNumber
```

---

## 4. `POST /sendFilesServiceNumber/{id}`: external send to a specific role

**Required headers:** `userName, clientAddress, sessionId`.
**Other headers used:** `Authorization, fromroleName, toroleName, group, department, flagNumber,
sendTo, coverLetter, sendAsDraft, externalAddresse, displayDeptName, displayRoleName,
internalComment, externalComment, fromDisplayRolename, reqId`.

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController
    participant FS as ForwardServiceImpl
    participant RS as RetrievalServiceImpl
    participant DB1 as MongoDB Eoffice_PA

    UI->>C: POST /sendFilesServiceNumber/{inboxId} + RemarksDTO
    C->>FS: sendFilesServiceNumber(inboxId, remarks, headers)
    Note over FS: @Transactional (Kafka)
    FS->>FS: clipToken(Authorization), missing -> 500
    FS->>FS: flagNumber required, "null" becomes "0"
    FS->>RS: isSendInProgress(inboxId)
    alt in progress
        FS-->>UI: 500 "File is in process!"
    end
    FS->>DB1: user.findByDeptRoleRoleName(fromroleName) = sender
    FS->>DB1: departments.findByDeptName(group) = receiverDept
    alt not found
        FS-->>UI: 500 "department not found!"
    end
    FS->>FS: sender.deptName = department header
    opt remarks.comment not empty
        FS->>DB1: File_inventory.findById(remarks.pcId)
        alt missing
            FS-->>UI: 400 {error:"partcase id is not present!!"}
        else inDepartment != sendTo
            FS-->>UI: 500 "remarks can be sent to same department only!!"
        end
        FS->>DB1: Remarks.save
    end
    FS->>RS: sendFiles(receiverDept, inboxId, toroleName, userName, ..., external=false, isReturn=false, monitor=false)
    Note over RS: same flow as section 3b (receiver role = toroleName, not the coordinator)
    RS-->>FS: result map
    alt hasError = "true"
        FS-->>UI: 500 {error}
    else
        FS-->>C: ok
        C-->>UI: 200 {status, hasError:"false", pcFileNumber}
    end
```

---

## 5. `POST /sendAsServiceLetter/{id}`: forward a service letter

**Required header:** `sessionId`.
**Other headers used:** `Authorization, flagNumber, group, userName, roleName (receiver),
fromroleName, serviceLetterId, sendTo, coverLetter, displayDeptName, displayRoleName, reqId`.

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController
    participant FS as ForwardServiceImpl
    participant RS as RetrievalServiceImpl
    participant AWS as AWS client cache / STS
    participant CP as minioCopyExecutor
    participant S3 as MinIO
    participant DB1 as MongoDB Eoffice_PA
    participant DB2 as MongoDB Eoffice_PA_2
    participant K as Kafka

    UI->>C: POST /sendAsServiceLetter/{inboxId} + RemarksDTO
    C->>FS: sendAsServiceLetter(inboxId, remarks, headers)
    FS->>FS: clipToken, parseFlagNumber ("null" = 0)
    FS->>DB1: user.findByDeptRoleRoleName(fromroleName) = sender

    alt remarks null or comment empty
        FS-->>UI: 200 {} (NOTHING is sent - existing behaviour)
    else comment present
        FS->>DB1: File_inventory.findById(remarks.pcId)
        alt missing
            FS-->>UI: 400 {error:"partcase id is not present!!"}
        else partCase.department != sendTo
            FS-->>UI: 400 {error:"remarks can be sent to same department only!!"}
        end
        FS->>DB1: Remarks.save
        FS->>RS: sendAsServiceLetter(group, inboxId, roleName, userName, fromRole, ...)

        RS->>AWS: awsClientConfiguration(token) (STS on a cache miss)
        RS->>S3: create the bucket if missing (public read)
        RS->>DB1: PA_inbox_inventory.findById(inboxId)
        alt missing or inbox.roleName != fromRole
            RS-->>UI: 400 "Service Letter Not Present in Inbox!!" (wrapped as 500)
        end
        RS->>RS: inbox -> receiver role, status=3
        RS->>DB1: File_inventory.findById(inbox.partCaseId)
        RS->>DB1: ServiceLetter_inventory.findById(serviceLetterId)
        RS->>DB1: ServiceLetter_inventory.countByToDept(receiver)
        par each coverLetterDoc
            RS-)CP: copyObject(doc -> receiver/Dak/fileNo+n/name)
            CP->>S3: copyObject
        end
        RS->>RS: wait for all, any failure -> exception (nothing saved yet)
        RS->>DB1: File_inventory.save(partCase)
        RS->>DB2: PA_Outbox_inventory.save(type "Service Letter")
        RS->>DB2: read receipt: find "seen", save "action" (synchronous)
        RS->>DB1: PA_inventory.findById(new ObjectId(paId))
        Note over RS: paId null -> fails HERE, after the outbox was already saved
        RS->>K: deleteNotification {inboxId} (request transaction)
        RS->>K: notification (own transaction)
        RS->>DB1: PA_inbox_inventory.save(deciderType=3, serviceLetterId)
        RS->>DB1: ServiceLetter_inventory.save(inboxId, from, to)
        RS->>K: audit (own transaction)
        RS-->>FS: {status, hasError:"false"}
        FS-->>C: ok
        C-->>UI: 200 {status, hasError:"false"}
    end
```

---

## 6. `POST /sendFilesInternalServiceNumber/{id}`: internal send

**Required headers:** `sessionId, fileNo, monitor`.
**Other headers used:** `Authorization, group, roleName (sender), toroleName, userName, department,
flagNumber, coverLetter, displayRoleName, displayDeptName, internalComment, externalComment,
fromDisplayRolename, reqId`.

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController
    participant FS as ForwardServiceImpl
    participant RS as RetrievalServiceImpl
    participant BG as forwardTaskExecutor
    participant DB1 as MongoDB Eoffice_PA
    participant DB2 as MongoDB Eoffice_PA_2
    participant K as Kafka

    UI->>C: POST /sendFilesInternalServiceNumber/{inboxId} + RemarksDTO
    C->>FS: sendFilesInternalServiceNumber(inboxId, remarks, headers)
    FS->>FS: clipToken, parseFlagNumber
    FS->>DB1: user.findByDeptRoleRoleName(roleName) = sender

    alt sendUsingKafka = true
        FS->>DB2: FileTransactions find + save (inProgressFiles += fileNo)
        FS->>K: send "sendFileInternal" SendFileKafkaInternalDTO
        FS-->>UI: 200 {status:"ok"}
        Note over K: continues in section 13
    else direct
        FS->>RS: isSendInProgress(inboxId)
        alt in progress
            FS-->>UI: 500 "File is in process!"
        end
        opt remarks.comment not empty
            FS->>DB1: File_inventory.findById(pcId)
            alt missing
                FS-->>UI: 400 {error:"partcase id is not present!!"}
            end
            FS->>DB1: Remarks.save
        end
        FS->>RS: sendFilesInternally(group, inboxId, toroleName, ...)

        RS->>RS: remarks required, isProcessInternal.putIfAbsent(inboxId)
        alt already locked
            RS-->>FS: {hasError:"true", error:"File is in process!"}
        end
        RS->>DB1: PA_inbox_inventory.findById(inboxId)
        alt found
            RS->>DB1: File_inventory.findById(inbox.partCaseId)
        else not found
            RS->>DB1: Cabinet.findById(inboxId)
            RS->>RS: Draft/Reopened and not creator -> "read access only!!"
            RS->>DB1: File_inventory.findById(cabinet.partcaseId)
            RS->>RS: build a new InboxInventory with id = inboxId
        end
        RS->>DB1: YellowNotes find + saveAll (share with toRole)
        RS->>DB1: File_inventory_CC.findByFileIdAndDepartment
        opt toRole != fromRole
            RS->>RS: every noting signed=false (new holder must sign)
        end
        RS->>DB1: File_inventory_CC.save
        RS->>DB1: Cabinet.findByPartcaseId, save (In-Progress, residingWith)
        RS->>DB1: departments.findByDeptName(partCase.department) = originator
        opt inbox has a paId
            RS->>DB1: PA_inventory.findById(paId)
        end
        loop internalList roles without deptName
            RS->>DB1: roles.findByRoleName (cached per role)
        end
        RS->>DB1: File_inventory.save(partCase)
        RS->>DB1: PA_inbox_inventory.save(roleName=toRole, status=3, unread)
        opt comments
            RS->>DB1: comment.save (internal / external)
        end
        RS-)BG: read receipt
        BG->>DB2: PA_Outbox_inventory find "seen", save "action"
        RS-)BG: internal event
        BG->>DB1: Events find latest(dept, file), save (role hand-over)
        RS-)BG: outbox entry
        BG->>DB2: PA_Outbox_inventory.save(fileStatus "sent")
        RS-)BG: publish (one thread, fixed order)
        BG->>K: deleteNotification (own transaction)
        BG->>K: notification
        BG->>K: elasticCabinet (fDepartment = from)
        BG->>K: audit
        BG->>K: elasticCabinet (fDepartment = null)
        RS->>DB1: NotingPrevVersionRecall.deleteAllByFileName
        opt monitor = true
            RS->>DB1: Cabinet.findFirstByFile, File_Monitor find + save
        end
        RS->>RS: finally isProcessInternal.remove(inboxId)
        RS-->>FS: {status, hasError:false (Boolean), pcFileNumber}
        Note over FS: hasError is a Boolean, so the "true" String check never matches
        FS-->>C: ok
        C-->>UI: 200 {status, hasError, pcFileNumber, error?}
        Note over UI: a failed internal send ALSO returns 200 with hasError:true
    end
```

---

## 7. `POST /sendMultipleFilesInternally`: bulk internal forward

**Request param:** `idArray=a,b,c`.
**Headers used:** `roleName (receiver), userName, dispalyUserName, displayRoleName, displayDeptName, sessionId`.

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController
    participant FS as ForwardServiceImpl
    participant DB1 as MongoDB Eoffice_PA
    participant DB2 as MongoDB Eoffice_PA_2

    UI->>C: POST /sendMultipleFilesInternally?idArray=a,b,c
    C->>FS: sendMultipleFilesInternally(ids, headers)
    FS->>DB1: PA_inbox_inventory.findAllById(ids)
    FS->>DB1: File_inventory.findAllById(partCaseIds of type "File")
    FS->>DB1: PA_inventory.findAllById(paIds of type "PA")
    loop each inboxId in order
        alt inbox missing
            FS->>FS: throw "Inbox item X not found!" (stops the loop)
        end
        FS->>FS: inbox: from=userName, roleName=toRole, status=3, unread
        FS->>FS: FileHistory "Forwarded"
        alt type PA
            FS->>FS: outbox subject/fileName from the PA (missing -> throw)
        else type File
            FS->>FS: outbox subject/fileName from the part case (missing -> throw)
        end
    end
    Note over FS: finally block: saves everything processed so far, even on failure
    FS->>DB1: PA_inbox_inventory.saveAll
    FS->>DB1: PA_event_history_inventory.saveAll
    FS->>DB2: PA_Outbox_inventory.saveAll
    alt a failure happened
        FS-->>UI: 500 {error} (earlier items stay forwarded)
    else
        FS-->>C: ok
        C-->>UI: 200 {status:"OK"}
    end
```

---

## 8. `GET /sendToCoord/{id}`: mailroom hands the file to the coordinator

**Required headers:** `department` (receiving department), `roleName`, plus `sessionId`.

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController
    participant FS as ForwardServiceImpl
    participant DB1 as MongoDB Eoffice_PA
    participant DB2 as MongoDB Eoffice_PA_2

    UI->>C: GET /sendToCoord/{mailRoomId}
    C->>FS: sendToCoord(mailRoomId, department, roleName)
    FS->>DB1: Mail_Room.findById(mailRoomId)
    alt missing
        FS-->>UI: 500 "Mail Room not found!"
    end
    FS->>DB1: File_inventory.findById(mailRoom.corrDocId)
    alt missing
        FS-->>UI: 500 "File not found!"
    end
    FS->>FS: notings/enclosures with status "MailRoom" become "External"
    FS->>FS: deptList.indexOf(department), missing -> error
    FS->>FS: update the notings/enclosures counters at that index
    FS->>DB1: File_inventory.save
    FS->>DB1: Register.findByDeptAndYear(department, year)
    FS->>DB1: Register.save(maxInward + 1) (read-modify-write, not atomic)
    FS->>FS: inwardId = I + yy + 6-digit n
    FS->>DB2: PA_Outbox_inventory.findById(mailRoom.outboxId)
    alt missing
        FS-->>UI: 500 "outbox not found"
    end
    FS->>DB1: PA_inbox_inventory.findById(outbox.inboxId)
    opt inbox found
        FS->>DB1: departments.findByDeptName(department)
        FS->>DB1: PA_inbox_inventory.save(roleName=coordinator, inwardsId, close=false)
    end
    FS->>DB1: outbox_mailroom.save(inward entry)
    FS->>DB1: Mail_Room.delete
    FS-->>C: "File Sent successfully!"
    C-->>UI: 200 "File Sent successfully!"
```

---

## 9. `GET /get-transactions`: status of queued sends

**Required header:** `roleName`.

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController
    participant FS as ForwardServiceImpl
    participant DB2 as MongoDB Eoffice_PA_2

    loop UI polls after a queued send
        UI->>C: GET /get-transactions (roleName)
        C->>FS: getTransactions(roleName)
        FS->>DB2: FileTransactions.findByRolename(roleName)
        alt found
            FS-->>C: {rolename, inProgressFiles[], errorFiles[]}
        else none
            FS-->>C: empty SendFileResponseDTO
        end
        C-->>UI: 200 JSON
    end
```

---

## 10. `POST /mongo_users`: admin upsert of a user

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController
    participant FS as ForwardServiceImpl
    participant DB1 as MongoDB Eoffice_PA

    UI->>C: POST /mongo_users + DeptConfigT JSON
    C->>FS: saveUser(doc)
    FS->>DB1: user.save(doc) (insert or replace by id, saved as sent, no validation)
    alt error
        FS-->>UI: 500 {error}
    else
        C-->>UI: 200 (empty body)
    end
    Note over UI,DB1: Any active session can call this (security finding S2)
```

---

## 11. `POST /mongo_departments`: admin upsert of a department

```mermaid
sequenceDiagram
    autonumber
    participant UI
    participant C as ForwardPCController
    participant FS as ForwardServiceImpl
    participant DB1 as MongoDB Eoffice_PA

    UI->>C: POST /mongo_departments + DeptConfigS JSON
    C->>FS: saveDepartment(doc)
    FS->>DB1: departments.save(doc) (insert or replace by id, saved as sent, no validation)
    alt error
        FS-->>UI: 500 {error}
    else
        C-->>UI: 200 (empty body)
    end
```

---

## 12. Kafka consumer `sendFile` (queued external send)

Produced by §3 when `sendUsingKafka=true`. Topic `sendFile`, group `sendFile`.

```mermaid
sequenceDiagram
    autonumber
    participant K as Kafka
    participant L as SendFileKafkaListener
    participant FS as ForwardServiceImpl
    participant RS as RetrievalServiceImpl
    participant DB1 as MongoDB Eoffice_PA
    participant DB2 as MongoDB Eoffice_PA_2

    K->>L: SendFileKafkaDTO
    L->>L: MDC requestId = reqId or new UUID, file = transactionId
    L->>FS: processSendFileMessage(msg)
    FS->>DB1: departments.findByDeptName(msg.group)
    FS->>FS: flagNumber null -> failure
    FS->>DB1: user.findByDeptRoleRoleName(fromRole) = sender, narrowToRole
    alt msg.isReturn
        FS->>DB1: File_inventory + ServiceLetter_inventory (original sender)
        FS->>DB1: user by toRole, departments by group
    else
        FS->>DB1: user.findByDeptRoleRoleName(coordinator role)
    end
    opt remarks.comment not empty
        FS->>DB1: File_inventory.findById(pcId)
        alt missing or wrong department
            FS->>DB2: FileTransactions.save(errorFiles += fileNo, inProgress -= fileNo)
            Note over FS: return (message consumed)
        end
        FS->>DB1: Remarks.save
    end
    FS->>RS: sendFiles(..., external=true, msg.isReturn, msg.monitorFile)
    Note over RS: same as section 3b
    RS-->>FS: result
    alt hasError
        FS->>DB2: FileTransactions.save(snapshot from the message + error)
    else success
        FS->>DB2: FileTransactions.save(snapshot from the message, inProgress -= fileNo)
    end
    Note over FS,DB2: The snapshot came from the message, so it can overwrite other sends' entries (finding C6)
    alt any exception
        FS->>DB2: FileTransactions.save(errorFiles += fileNo, reason)
    end
    L->>L: MDC.clear
```

---

## 13. Kafka consumer `sendFileInternal` (queued internal send)

Produced by §6 when `sendUsingKafka=true`. Topic `sendFileInternal`, group `sendFileInternal`.

```mermaid
sequenceDiagram
    autonumber
    participant K as Kafka
    participant L as SendFileKafkaListener
    participant FS as ForwardServiceImpl
    participant RS as RetrievalServiceImpl
    participant DB1 as MongoDB Eoffice_PA
    participant DB2 as MongoDB Eoffice_PA_2

    K->>L: SendFileKafkaInternalDTO
    L->>L: MDC requestId, file
    L->>FS: processSendFileInternalMessage(msg)
    FS->>FS: parseFlagNumber(msg.flagNumber)
    FS->>DB1: user.findByDeptRoleRoleName(fromRole) = sender
    opt remarks.comment not empty
        FS->>DB1: File_inventory.findById(pcId)
        alt missing
            FS->>DB2: FileTransactions.save(error "partcase id is not present!!")
            Note over FS: return
        end
        FS->>DB1: Remarks.save
    end
    FS->>RS: sendFilesInternally(msg.group, inboxId, msg.toRolename, ...)
    Note over RS: same as the direct path in section 6
    RS-->>FS: result (hasError Boolean)
    alt hasError true
        FS->>DB2: FileTransactions.save(errorFiles += fileNo, inProgress -= fileNo)
    else
        FS->>DB2: FileTransactions.save(inProgress -= fileNo, clear the old error)
    end
    alt any exception
        FS->>DB2: FileTransactions.save(errorFiles += fileNo, reason)
    end
    L->>L: MDC.clear
```

---

## Quick reference: what each API writes

| API | MongoDB writes | MinIO | Kafka out |
|---|---|---|---|
| `/sendFilesSection`, `/sendFilesServiceNumber` | Remarks, YellowNotes, CC file, Recall, Comment, Statistics, Register*, outbox_mailroom*, ServiceLetter, Cabinet, Inbox, Events, Outbox, Mail_Room, File_inventory*, File_Monitor (* = in the background) | DOCX version + latest per noting, enclosures, Dak docs | deleteNotification, notification, audit, elasticCabinet |
| `/sendAsServiceLetter` | Remarks, File_inventory, Outbox, read receipt, Inbox, ServiceLetter | cover letter docs → `Dak/` | deleteNotification, notification, audit |
| `/sendFilesInternalServiceNumber` | Remarks, YellowNotes, CC file, Cabinet, File_inventory, Inbox, Comment, read receipt*, Events*, Outbox*, Recall (delete), File_Monitor | — | deleteNotification, notification, audit, elasticCabinet ×2 |
| `/sendMultipleFilesInternally` | Inbox, FileHistory, Outbox | — | — |
| `/sendToCoord` | File_inventory, Register, Inbox, outbox_mailroom, Mail_Room (delete) | — | — |
| `/get-transactions`, `/version`, `/getConfigData` | — (read only) | — | — |
| `/mongo_users`, `/mongo_departments` | user / departments | — | — |
| queued `/sendFilesSection`, `/sendFilesInternalServiceNumber` | FileTransactions | — | sendFile / sendFileInternal |
