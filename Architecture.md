this also has unescaped html characters
# Wihda Backend Architecture Diagrams

## 1. System Architecture Overview

```mermaid
flowchart TB
    subgraph Client["Mobile App / Web Client"]
        APP[Wihda App]
    end

    subgraph Cloudflare["Cloudflare Edge Network"]
        WORKER[Workers API Server<br/>Hono Framework]
        DO[Durable Objects<br/>ChatThreadDO]
        D1[(D1 Database<br/>SQLite)]
        R2[(R2 Storage<br/>Images/Media)]
        KV[(KV Namespace<br/>Rate Limiting/Sessions)]
    end

    subgraph Queues["Cloudflare Queues"]
        MQ[MATCHING_QUEUE]
        CQ[CAMPAIGN_QUEUE]
        NQ[NOTIFICATION_QUEUE]
        VQ[VERIFICATION_QUEUE]
    end

    subgraph External["External Services"]
        FCM[Firebase Cloud Messaging]
        SCRAPER[Campaign Scraper]
        KYC[KYC Provider<br/>Onfido/Persona/etc.]
    end

    APP -->|HTTPS/REST| WORKER
    WORKER --> D1
    WORKER --> R2
    WORKER --> KV
    WORKER --> DO
    WORKER --> MQ
    WORKER --> CQ
    WORKER --> NQ
    WORKER --> VQ
    WORKER --> KYC
    
    MQ -->|Process Matches| WORKER
    CQ -->|Ingest Campaigns| WORKER
    NQ -->|Send Notifications| WORKER
    VQ -->|Process Verification| WORKER
    
    NQ -->|Push| FCM
    CQ -.->|Source| SCRAPER
    KYC -.->|Webhook| WORKER

    style WORKER fill:#f38020,stroke:#333,color:#fff
    style D1 fill:#3b82f6,stroke:#333,color:#fff
    style R2 fill:#10b981,stroke:#333,color:#fff
    style KV fill:#8b5cf6,stroke:#333,color:#fff
```

---

## 2. Database Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ USER_NEIGHBORHOODS : "joins"
    USERS ||--o{ LEFTOVER_OFFERS : "creates"
    USERS ||--o{ LEFTOVER_NEEDS : "creates"
    USERS ||--o{ COIN_LEDGER_ENTRIES : "earns"
    USERS ||--o{ CLEANIFY_SUBMISSIONS : "submits"
    USERS ||--o{ NOTIFICATIONS : "receives"
    USERS ||--o{ CHAT_MESSAGES : "sends"
    USERS ||--o{ MODERATION_LOGS : "performs"
    USERS ||--o{ VERIFICATION_SESSIONS : "attempts"
    USERS ||--o{ VERIFICATION_DOCUMENTS : "uploads"
    
    VERIFICATION_SESSIONS ||--o{ VERIFICATION_DOCUMENTS : "contains"
    
    NEIGHBORHOODS ||--o{ USER_NEIGHBORHOODS : "has"
    NEIGHBORHOODS ||--o{ LEFTOVER_OFFERS : "contains"
    NEIGHBORHOODS ||--o{ LEFTOVER_NEEDS : "contains"
    NEIGHBORHOODS ||--o{ MATCHES : "hosts"
    NEIGHBORHOODS ||--o{ CLEANIFY_SUBMISSIONS : "tracks"
    NEIGHBORHOODS ||--o{ CAMPAIGNS : "lists"
    NEIGHBORHOODS ||--o{ COIN_LEDGER_ENTRIES : "validates"
    NEIGHBORHOODS ||--o{ CHAT_THREADS : "contains"
    
    LEFTOVER_OFFERS ||--o{ MATCHES : "matched_with"
    LEFTOVER_NEEDS ||--o{ MATCHES : "matched_with"
    
    MATCHES ||--|| CHAT_THREADS : "creates"
    CHAT_THREADS ||--o{ CHAT_MESSAGES : "contains"
    
    USERS {
        text id PK
        text email UK
        text phone UK
        text password_hash
        text display_name
        text role "user/moderator/admin"
        text status "active/banned/suspended"
        text language_preference
        text fcm_token
        text verification_status "unverified/pending/verified/failed/review_required"
        text verified_at
        text verification_provider
        text verification_level "basic/full"
        text last_verification_id FK
        text created_at
        text updated_at
    }

    VERIFICATION_SESSIONS {
        text id PK
        text user_id FK
        text neighborhood_id FK
        text provider
        text provider_session_id
        text status "created/pending/processing/verified/failed/review_required/expired/cancelled"
        text result_json
        real score
        text reason_codes
        text created_at
        text updated_at
        text completed_at
    }

    VERIFICATION_DOCUMENTS {
        text id PK
        text verification_id FK
        text user_id FK
        text doc_type "national_id/passport/driver_license/residence_permit"
        text country
        text front_media_url
        text back_media_url
        text selfie_media_url
        text liveness_media_url
        text status "uploaded/processing/accepted/rejected"
        text created_at
    }
    
    NEIGHBORHOODS {
        text id PK
        text name
        text city
        text country
        real center_lat
        real center_lng
        real radius_meters
        text geo_polygon
        integer is_active
        text created_at
        text updated_at
    }
    
    USER_NEIGHBORHOODS {
        text id PK
        text user_id FK
        text neighborhood_id FK
        text joined_at
        text left_at
        integer is_primary
    }
    
    LEFTOVER_OFFERS {
        text id PK
        text user_id FK
        text neighborhood_id FK
        text title
        text description
        text survey_json
        integer schema_version
        integer quantity
        text pickup_window_start
        text pickup_window_end
        text expiry_at
        text status "draft/active/matched/closed/cancelled/expired"
        text created_at
        text updated_at
    }
    
    LEFTOVER_NEEDS {
        text id PK
        text user_id FK
        text neighborhood_id FK
        text survey_json
        integer schema_version
        text urgency "low/normal/high/urgent"
        text status "active/matched/closed/cancelled"
        text created_at
        text updated_at
    }
    
    MATCHES {
        text id PK
        text neighborhood_id FK
        text offer_id FK
        text need_id FK
        text offer_user_id FK
        text need_user_id FK
        real score
        text match_reason
        text status "active/pending_closure/closed/cancelled/disputed"
        text closed_by
        text closed_at
        text closure_type "successful/cancelled/expired/disputed"
        text dispute_reason
        integer coins_awarded
        text created_at
        text updated_at
    }
    
    COIN_LEDGER_ENTRIES {
        text id PK
        text user_id FK
        text neighborhood_id FK
        text source_type
        text source_id
        integer amount
        text category
        text description
        text status "valid/void"
        text created_at
        text created_by
        text voided_at
        text voided_by
        text void_reason
    }
    
    CLEANIFY_SUBMISSIONS {
        text id PK
        text user_id FK
        text neighborhood_id FK
        text before_photo_url
        text after_photo_url
        real geo_lat
        real geo_lng
        text description
        text status "pending/approved/rejected"
        text submitted_at
        text reviewer_id FK
        text reviewed_at
        text review_note
        integer coins_awarded
        text created_at
        text updated_at
    }
    
    CHAT_THREADS {
        text id PK
        text match_id FK
        text neighborhood_id FK
        text participant_1_id FK
        text participant_2_id FK
        text status "active/closed/archived"
        text last_message_at
        text created_at
        text closed_at
    }
    
    CHAT_MESSAGES {
        text id PK
        text thread_id FK
        text sender_id FK
        text body
        text message_type "text/image/system/location"
        text media_url
        text metadata
        text read_at
        text created_at
        text deleted_at
    }
    
    CAMPAIGNS {
        text id PK
        text neighborhood_id FK
        text title
        text description
        text organizer
        text location
        real location_lat
        real location_lng
        text start_dt
        text end_dt
        text url
        text image_url
        text source "scrape/manual/api"
        text source_identifier
        text external_id
        text status "active/expired/cancelled"
        text last_seen_at
        text created_at
        text updated_at
    }
    
    NOTIFICATIONS {
        text id PK
        text user_id FK
        text type
        text title
        text body
        text data
        text read_at
        text sent_at
        text created_at
    }
    
    MODERATION_LOGS {
        text id PK
        text moderator_id FK
        text action_type
        text target_type
        text target_id
        text reason
        text metadata
        text created_at
    }
```

---

## 3. API Routes Structure

```mermaid
flowchart LR
    subgraph Public["Public Endpoints"]
        HEALTH[GET /health]
        OPENAPI[GET /openapi.json]
        V1[GET /v1]
    end

    subgraph Auth["/v1/auth"]
        SIGNUP[POST /signup]
        LOGIN[POST /login]
        REFRESH[POST /refresh]
    end

    subgraph User["/v1/me"]
        ME[GET /]
        UPDATE[PUT /]
        COINS[GET /coins]
        LEAVE[POST /leave-neighborhood]
    end

    subgraph Neighborhood["/v1/neighborhoods"]
        LOOKUP[GET /lookup]
        JOIN[POST /join]
        LIST[GET /]
        DETAIL[GET /:id]
        MEMBERS[GET /:id/members]
        STATS[GET /:id/stats]
    end

    subgraph Leftovers["/v1/leftovers"]
        OFFERS[GET/POST /offers]
        OFFER_DETAIL[GET /offers/:id]
        NEEDS[GET/POST /needs]
        MATCHES[GET /matches]
        CLOSE[POST /matches/:id/close]
    end

    subgraph Chat["/v1/chats"]
        THREADS[GET /]
        THREAD[GET /:id]
        SEND[POST /:id/messages]
        WS[WebSocket /:id/ws]
    end

    subgraph Cleanify["/v1/cleanify"]
        SUBMIT[POST /submissions]
        SUBMISSIONS[GET /submissions]
        APPROVE[POST /submissions/:id/approve]
        REJECT[POST /submissions/:id/reject]
        CLEANIFY_STATS[GET /stats]
    end

    subgraph Campaigns["/v1/campaigns"]
        CAMPAIGNS_LIST[GET /]
        CAMPAIGN_DETAIL[GET /:id]
    end

    subgraph Uploads["/v1/uploads"]
        PRESIGNED[POST /presigned-url]
    end

    subgraph Verification["/v1/verification"]
        START[POST /start]
        UPLOAD_URL[POST /presigned-url]
        SUBMIT[POST /submit]
        STATUS[GET /status]
        WEBHOOK[POST /webhook]
    end

    subgraph Notifications["/v1/notifications"]
        NOTIF_LIST[GET /]
        MARK_READ[POST /read]
    end

    CLIENT((Client)) --> Public
    CLIENT --> Auth
    Auth -->|JWT| User
    Auth -->|JWT| Neighborhood
    Auth -->|JWT| Leftovers
    Auth -->|JWT| Chat
    Auth -->|JWT| Cleanify
    Auth -->|JWT| Campaigns
    Auth -->|JWT| Uploads
    Auth -->|JWT| Verification
    Auth -->|JWT| Notifications

    style Auth fill:#ef4444,stroke:#333,color:#fff
    style User fill:#3b82f6,stroke:#333,color:#fff
    style Leftovers fill:#10b981,stroke:#333,color:#fff
    style Chat fill:#8b5cf6,stroke:#333,color:#fff
    style Cleanify fill:#f59e0b,stroke:#333,color:#fff
```

---

## 4. Authentication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Auth Routes
    participant D as D1 Database
    participant K as KV Namespace
    participant Q as Notification Queue

    Note over C,Q: SIGNUP FLOW (Verification Mandatory)
    C->>A: POST /v1/auth/signup
    A->>A: Validate email/phone, password
    A->>D: Check if user exists
    D-->>A: No existing user
    A->>A: Hash password (bcrypt)
    A->>D: INSERT INTO users (status: 'pending_verification')
    A->>D: INSERT INTO verification_sessions (status: 'created')
    A->>A: Generate Restricted 'Verification' JWT
    A-->>C: 200 OK { verification_session_id, restricted_token }
    
    Note over C,Q: (User completes Verification Flow - see Diagram 5)
    
    Note over C,Q: VERIFICATION SUCCESS (WEBHOOK)
    Q->>A: Webhook: Verification Approved
    A->>D: UPDATE users SET status = 'active', verification_status = 'verified'
    A->>Q: Send welcome notification
    A-->>C: (User can now Login)

    Note over C,Q: LOGIN FLOW
    C->>A: POST /v1/auth/login
    A->>D: Find user by email/phone
    D-->>A: User record
    A->>A: Verify password hash
    A->>A: Check status (must be 'active')
    alt Status is 'pending_verification'
        A-->>C: 403 Forbidden { reason: "verification_required" }
    end
    A->>D: Get user's neighborhood
    A->>A: Generate Full JWT (neighborhood_id, verification_status)
    A-->>C: 200 OK { access_token, refresh_token, user }

    Note over C,Q: TOKEN REFRESH FLOW
    C->>A: POST /v1/auth/refresh
    A->>K: Validate refresh token
    K-->>A: Token valid
    A->>D: Get user by ID
    D-->>A: User still active
    A->>A: Generate new JWT (include verification_status)
    A-->>C: 200 OK { access_token, expires_in }

    Note over C,Q: PROTECTED REQUEST
    C->>A: GET /v1/me (Authorization: Bearer JWT)
    A->>A: Verify JWT signature
    A->>A: Extract user_id, role, neighborhood_id, verification_status
    A->>D: Query user data
    D-->>A: User profile
    alt Resource Restricted by Verification
        A->>A: Check if verification_status == 'verified'
        A-->>C: 403 Forbidden (If unverified)
    end
    A-->>C: 200 OK { user }
```

---

## 5. Verification Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant W as Workers API
    participant D as D1 Database
    participant R2 as R2 Storage
    participant Q as Verification Queue
    participant K as KYC Provider

    Note over C,K: INITIALIZATION
    C->>W: POST /v1/verification/start
    W->>D: INSERT INTO verification_sessions (status: created)
    W-->>C: 200 OK { session_id, upload_requirements }

    Note over C,K: DOCUMENT UPLOAD
    C->>W: POST /v1/verification/presigned-url
    W->>R2: Generate Presigned URLs (front, back, selfie)
    W-->>C: { urls }
    C->>R2: PUT document images/selfie
    R2-->>C: 200 OK

    Note over C,K: SUBMISSION & PROCESSING
    C->>W: POST /v1/verification/submit
    W->>D: UPDATE verification_sessions (status: pending)
    W->>Q: Enqueue Verification Job
    W-->>C: 200 OK { status: "pending" }

    Q->>W: Trigger Queue Handler
    W->>K: Submit to Provider (URLs, session_id)
    K-->>W: 202 Accepted

    Note over C,K: ASYNC COMPLETION (WEBHOOK)
    K->>W: POST /v1/verification/webhook (signed)
    W->>W: Verify Webhook Signature
    W->>D: UPDATE verification_sessions (status: verified/failed)
    W->>D: UPDATE users (verification_status: verified/failed)
    W->>D: INSERT notification
    W-->>K: 200 OK
```

### Verification Security & PII
- **Webhook Protection**: All callback endpoints use signature verification to ensure requests originate from the KYC provider.
- **Upload Validation**: Strict MIME type and size limits for document uploads.
- **PII Controls**: Document references are encrypted; strict access control restricts document viewing to the user and authorized admins.
- **Retention Policy**: Raw document images are scheduled for deletion from R2 after verification is finalized.
- **Performance**: High-intensity processing (OCR/Face Matching) is offloaded to external providers to respect Worker CPU limits.

---

## 6. Leftovers Matching Flow

```mermaid
flowchart TB
    subgraph Input["User Actions"]
        CREATE_OFFER["Create Offer\nPOST /v1/leftovers/offers"]
        CREATE_NEED["Create Need\nPOST /v1/leftovers/needs"]
    end

    subgraph Queue["Matching Queue Processing"]
        RECEIVE["Receive Message / match_offer / match_need"]
        GET_CANDIDATES["Get Active/ Needs / Offers"]
        FILTER["Filter Same User"]
    end

    subgraph Scoring["Match Scoring Algorithm"]
        FOOD["Food Type Match\nWeight: 50%"]
        DIET["Diet Constraints\nWeight: 20%"]
        PORTIONS["Portions Match\nWeight: 15%"]
        TIME["Pickup Time\nWeight: 10%"]
        DISTANCE["Distance\nWeight: 5%"]
        CALC["Calculate Total Score\n0.0 - 1.0"]
    end

    subgraph Result["Match Creation"]
        THRESHOLD{"Score >= 0.4?"}
        CREATE_MATCH["Create Match Record"]
        CREATE_CHAT["Create Chat Thread"]
        NOTIFY["Send Notifications\nto Both Users"]
        END_NODE["No Match Found"]
    end

    CREATE_OFFER -->|Queue Message| RECEIVE
    CREATE_NEED -->|Queue Message| RECEIVE
    RECEIVE --> GET_CANDIDATES
    GET_CANDIDATES --> FILTER
    FILTER --> FOOD
    FOOD --> DIET
    DIET --> PORTIONS
    PORTIONS --> TIME
    TIME --> DISTANCE
    DISTANCE --> CALC
    CALC --> THRESHOLD
    THRESHOLD -->|Yes| CREATE_MATCH
    THRESHOLD -->|No| END_NODE
    CREATE_MATCH --> CREATE_CHAT
    CREATE_CHAT --> NOTIFY

    style Scoring fill:#fef3c7,stroke:#333
    style Result fill:#d1fae5,stroke:#333
```

---

## 7. Match Score Calculation Details

```mermaid
flowchart LR
    subgraph Offer["Leftover Offer Survey"]
        O1[food_type: cooked_meal]
        O2[diet_constraints: halal]
        O3[portions: 4]
        O4[pickup_time: evening]
        O5[distance_willing: 3km]
    end

    subgraph Need["Leftover Need Survey"]
        N1[food_type: cooked_meal]
        N2[diet_constraints: halal, vegetarian]
        N3[portions: 2]
        N4[pickup_time: flexible]
        N5[distance_willing: 5km]
    end

    subgraph Score["Score Calculation"]
        S1["Food Type: 50/50<br/>(exact match)"]
        S2["Diet: 10/20<br/>(1 of 2 satisfied)"]
        S3["Portions: 15/15<br/>(offer >= need)"]
        S4["Time: 7/10<br/>(need is flexible)"]
        S5["Distance: 5/5<br/>(within range)"]
        TOTAL["Total: 87/100<br/>Score: 0.87"]
    end

    O1 --> S1
    N1 --> S1
    O2 --> S2
    N2 --> S2
    O3 --> S3
    N3 --> S3
    O4 --> S4
    N4 --> S4
    O5 --> S5
    N5 --> S5

    S1 --> TOTAL
    S2 --> TOTAL
    S3 --> TOTAL
    S4 --> TOTAL
    S5 --> TOTAL

    style TOTAL fill:#10b981,stroke:#333,color:#fff
```

---

## 8. Coin/Reward System Flow

```mermaid
flowchart TB
    subgraph Sources["Coin Earning Sources"]
        S1[Leftovers Match<br/>Giver: +200 coins]
        S2[Leftovers Match<br/>Receiver: +50 coins]
        S3[Cleanify Approved<br/>+150 coins]
        S4[Signup Bonus<br/>+50 coins]
        S5[Referral Bonus<br/>+TBD coins]
        S6[Admin Adjustment<br/>±N coins]
    end

    subgraph Ledger["Coin Ledger (Append-Only)"]
        ENTRY[Create Ledger Entry]
        IDEMPOTENT{Idempotency Check<br/>source_type + source_id + user_id}
        VALIDATE[Validate Entry]
        APPEND[Append to Ledger]
        BALANCE[Calculate Balance<br/>SUM valid entries]
    end

    subgraph Actions["Coin Actions"]
        VIEW[View Balance<br/>GET /v1/me/coins]
        HISTORY[View History<br/>GET /v1/me/coins/history]
        VOID[Void Entry<br/>Admin Only]
    end

    S1 --> ENTRY
    S2 --> ENTRY
    S3 --> ENTRY
    S4 --> ENTRY
    S5 --> ENTRY
    S6 --> ENTRY

    ENTRY --> IDEMPOTENT
    IDEMPOTENT -->|Unique| VALIDATE
    IDEMPOTENT -->|Duplicate| SKIP[Skip - Already Awarded]
    VALIDATE --> APPEND
    APPEND --> BALANCE

    BALANCE --> VIEW
    APPEND --> HISTORY
    APPEND -.->|Admin| VOID

    style Ledger fill:#8b5cf6,stroke:#333,color:#fff
    style Sources fill:#fef3c7,stroke:#333
```

---

## 9. Cleanify Submission Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Cleanify Routes
    participant R2 as R2 Storage
    participant D as D1 Database
    participant M as Moderator
    participant Q as Notification Queue

    Note over U,Q: SUBMISSION FLOW
    U->>C: POST /v1/uploads/presigned-url
    C->>R2: Generate presigned URL
    R2-->>C: Upload URL + file_key
    C-->>U: { upload_url, file_key }
    
    U->>R2: PUT photo (before/after)
    R2-->>U: 200 OK
    
    U->>C: POST /v1/cleanify/submissions
    C->>C: Validate user has neighborhood
    C->>D: INSERT INTO cleanify_submissions
    C-->>U: 201 Created { submission }

    Note over U,Q: MODERATION FLOW
    M->>C: GET /v1/cleanify/submissions?status=pending
    C->>D: SELECT pending submissions
    D-->>C: List of submissions
    C-->>M: { submissions }

    alt Approved
        M->>C: POST /v1/cleanify/submissions/:id/approve
        C->>D: UPDATE status = 'approved'
        C->>D: INSERT coin_ledger_entry (+150)
        C->>Q: Send notification (cleanify_approved)
        C->>D: INSERT moderation_log
        C-->>M: 200 OK
    else Rejected
        M->>C: POST /v1/cleanify/submissions/:id/reject
        C->>D: UPDATE status = 'rejected'
        C->>Q: Send notification (cleanify_rejected)
        C->>D: INSERT moderation_log
        C-->>M: 200 OK
    end
```

---

## 10. Campaign Ingestion Flow

```mermaid
flowchart TB
    subgraph Trigger["Trigger Sources"]
        CRON["Cron Job\nEvery 12 Hours"]
        MANUAL["Manual Trigger"]
    end

    subgraph Process["Campaign Queue Processing"]
        EXPIRE["Expire Old Campaigns"]
        GET_HOODS["Get Active Neighborhoods"]
        LOOP["For Each Neighborhood"]
    end

    subgraph Sources["Campaign Sources"]
        SCRAPE["Web Scraper\nFacebook Events, etc."]
        API["External API"]
        USER["User Submission"]
    end

    subgraph Storage["Campaign Storage"]
        UPSERT["Upsert Campaign\nON CONFLICT (source, url)"]
        UPDATE_LAST["Update last_seen_at"]
        DEDUPE["Skip Duplicates"]
    end

    subgraph Notify["User Notifications"]
        NEW_CAMPAIGNS["New Campaigns Found"]
        BROADCAST["Broadcast to\nNeighborhood Users"]
    end

    CRON --> EXPIRE
    MANUAL --> EXPIRE
    EXPIRE --> GET_HOODS
    GET_HOODS --> LOOP
    LOOP --> SCRAPE
    LOOP --> API
    LOOP --> USER
    SCRAPE --> UPSERT
    API --> UPSERT
    USER --> UPSERT
    UPSERT -->|New| NEW_CAMPAIGNS
    UPSERT -->|Existing| UPDATE_LAST
    UPSERT -->|Duplicate| DEDUPE
    NEW_CAMPAIGNS --> BROADCAST

    style Process fill:#3b82f6,stroke:#333,color:#fff
    style Sources fill:#fef3c7,stroke:#333
```

---

## 11. Chat System Architecture

```mermaid
flowchart TB
    subgraph Trigger["Chat Creation"]
        MATCH[Match Created]
    end

    subgraph Storage["Storage Layer"]
        THREAD_D1[Chat Thread<br/>D1 Database]
        MESSAGES_D1[Messages<br/>D1 Database]
        DO[Durable Object<br/>ChatThreadDO]
        R2_MEDIA[R2 Storage<br/>Media Files]
    end

    subgraph API["Chat API"]
        LIST[GET /v1/chats<br/>List Threads]
        HISTORY[GET /v1/chats/:id<br/>Message History]
        SEND[POST /v1/chats/:id/messages<br/>Send Message]
        WS[WebSocket<br/>Real-time Chat]
    end

    subgraph Realtime["Real-time Features"]
        CONNECT[Client Connects<br/>to Durable Object]
        BROADCAST[Broadcast to<br/>Other Participant]
        NOTIFY[Send Push<br/>Notification]
    end

    MATCH --> THREAD_D1
    THREAD_D1 --> DO
    
    LIST --> THREAD_D1
    HISTORY --> MESSAGES_D1
    SEND --> MESSAGES_D1
    SEND --> R2_MEDIA
    
    WS --> CONNECT
    CONNECT --> DO
    DO --> BROADCAST
    DO --> NOTIFY

    style DO fill:#f59e0b,stroke:#333,color:#fff
    style Realtime fill:#10b981,stroke:#333,color:#fff
```

---

## 12. Notification System Flow

```mermaid
flowchart TB
    subgraph Triggers["Notification Triggers"]
        T1[Match Created]
        T2[New Message]
        T3[Match Closed]
        T4[Coins Awarded]
        T5[Cleanify Approved/Rejected]
        T6[Campaign New]
        T7[System Broadcast]
        T8[Verification Approved]
        T9[Verification Failed]
    end

    subgraph Queue["Notification Queue"]
        ENQUEUE[Send to Queue]
        PROCESS[Process Batch]
        GET_TOKEN[Get User FCM Token]
    end

    subgraph Channels["Delivery Channels"]
        PUSH[FCM Push Notification]
        IN_APP[In-App Notification<br/>Database Storage]
    end

    subgraph Status["Tracking"]
        STORE[Store in DB]
        SENT[Mark sent_at]
        READ[Mark read_at<br/>when user views]
    end

    T1 --> ENQUEUE
    T2 --> ENQUEUE
    T3 --> ENQUEUE
    T4 --> ENQUEUE
    T5 --> ENQUEUE
    T6 --> ENQUEUE
    T7 --> ENQUEUE
    T8 --> ENQUEUE
    T9 --> ENQUEUE

    ENQUEUE --> PROCESS
    PROCESS --> GET_TOKEN
    
    GET_TOKEN -->|Has Token| PUSH
    GET_TOKEN -->|No Token| IN_APP
    
    PUSH --> STORE
    IN_APP --> STORE
    STORE --> SENT
    SENT --> READ

    style Queue fill:#8b5cf6,stroke:#333,color:#fff
    style Channels fill:#ef4444,stroke:#333,color:#fff
```

---

## 13. Rate Limiting Strategy

```mermaid
flowchart TB
    subgraph Request["Incoming Request"]
        REQ[API Request]
        EXTRACT[Extract IP + User ID]
    end

    subgraph Check["Rate Limit Check"]
        KEY[Generate Key<br/>ip:endpoint or user:endpoint]
        KV_GET[KV GET counter]
        INCREMENT[KV INCR counter]
        TTL[Set TTL if new]
    end

    subgraph Decision["Decision"]
        LIMIT{Within Limit?}
        ALLOW[Allow Request]
        BLOCK[Block Request<br/>429 Too Many Requests]
    end

    subgraph Limits["Rate Limits by Endpoint"]
        AUTH[Auth: 5/min IP<br/>10/min User]
        CREATE[Create: 20/min User]
        READ[Read: 60/min User]
        UPLOAD[Upload: 10/min User]
        KYC_LIMIT[Verification: 3/hr User]
    end

    REQ --> EXTRACT
    EXTRACT --> KEY
    KEY --> KV_GET
    KV_GET --> INCREMENT
    INCREMENT --> TTL
    TTL --> LIMIT
    LIMIT -->|Yes| ALLOW
    LIMIT -->|No| BLOCK

    ALLOW --> AUTH
    ALLOW --> CREATE
    ALLOW --> READ
    ALLOW --> UPLOAD
    ALLOW --> KYC_LIMIT

    style Check fill:#3b82f6,stroke:#333,color:#fff
    style Decision fill:#ef4444,stroke:#333,color:#fff
```

---

## 14. Security & Middleware Pipeline

```mermaid
flowchart LR
    subgraph Request["Incoming Request"]
        REQ[HTTP Request]
    end

    subgraph Middleware["Middleware Stack"]
        CORS[CORS Check]
        RATE[Rate Limiting]
        AUTH[Auth Middleware<br/>JWT Validation]
        HOOD[Neighborhood Check]
        VERIFY[Verification Check]
    end

    subgraph Handler["Route Handler"]
        VALIDATE[Input Validation<br/>Zod Schemas]
        PROCESS[Business Logic]
        RESPONSE[Response]
    end

    subgraph Error["Error Handling"]
        ERR_400[400 Bad Request]
        ERR_401[401 Unauthorized]
        ERR_403[403 Forbidden]
        ERR_404[404 Not Found]
        ERR_429[429 Rate Limited]
        ERR_500[500 Internal Error]
    end

    REQ --> CORS
    CORS -->|Pass| RATE
    CORS -->|Fail| ERR_400
    RATE -->|Pass| AUTH
    RATE -->|Exceeded| ERR_429
    AUTH -->|Valid| HOOD
    AUTH -->|Invalid| ERR_401
    HOOD -->|Has Neighborhood| VERIFY
    HOOD -->|No Neighborhood| ERR_403
    VERIFY -->|Verified/Skip| VALIDATE
    VERIFY -->|Unverified| ERR_403
    VALIDATE -->|Valid| PROCESS
    VALIDATE -->|Invalid| ERR_400
    PROCESS -->|Success| RESPONSE
    PROCESS -->|Not Found| ERR_404
    PROCESS -->|Error| ERR_500

    style Middleware fill:#8b5cf6,stroke:#333,color:#fff
    style Error fill:#ef4444,stroke:#333,color:#fff
```

---

## 15. Data Flow Summary

```mermaid
flowchart TB
    subgraph Users["User Layer"]
        U1[Neighborhood Resident]
        U2[Moderator]
        U3[Admin]
    end

    subgraph Features["Feature Modules"]
        F1[Leftovers<br/>Food Sharing]
        F2[Cleanify<br/>Cleaning Actions]
        F3[Campaigns<br/>Local Events]
        F4[Chat<br/>Communication]
        F5[Verification<br/>KYC / Face + Docs]
    end

    subgraph Core["Core Services"]
        AUTH_SVC[Authentication]
        MATCH_SVC[Matching Engine]
        COIN_SVC[Reward System]
        NOTIF_SVC[Notifications]
    end

    subgraph Infrastructure["Infrastructure"]
        D1_SVC[(D1 Database)]
        R2_SVC[(R2 Storage)]
        KV_SVC[(KV Cache)]
        QUEUE_SVC[Queues]
    end

    U1 --> F1
    U1 --> F2
    U1 --> F3
    U1 --> F4
    U1 --> F5
    U2 --> F1
    U2 --> F2
    U3 --> F1
    U3 --> F2
    U3 --> F3

    F1 --> MATCH_SVC
    F1 --> COIN_SVC
    F2 --> COIN_SVC
    F4 --> NOTIF_SVC

    AUTH_SVC --> D1_SVC
    AUTH_SVC --> KV_SVC
    MATCH_SVC --> D1_SVC
    MATCH_SVC --> QUEUE_SVC
    COIN_SVC --> D1_SVC
    NOTIF_SVC --> D1_SVC
    NOTIF_SVC --> QUEUE_SVC

    F2 --> R2_SVC
    F4 --> R2_SVC
    F5 --> R2_SVC
    F5 --> KYC_LIMIT

    style Features fill:#10b981,stroke:#333,color:#fff
    style Core fill:#3b82f6,stroke:#333,color:#fff
    style Infrastructure fill:#8b5cf6,stroke:#333,color:#fff
```

---

## Summary

The Wihda Backend is a **serverless API** built on **Cloudflare Workers** with the following key characteristics:

| Component | Technology | Purpose |
|-----------|------------|---------|
| API Framework | Hono | Lightweight HTTP routing |
| Database | D1 (SQLite) | Primary data storage |
| File Storage | R2 | Images and media files |
| Cache/Rate Limit | KV Namespace | Fast key-value store |
| Queues | Cloudflare Queues | Async job processing |
| Real-time | Durable Objects | WebSocket chat |
| Auth | JWT (jose library) | Stateless authentication |

### Key Design Patterns

1. **Multi-tenancy**: All data scoped by `neighborhood_id`
2. **Event-driven**: Queues for matching, notifications, campaigns
3. **Append-only ledger**: Coins tracked via immutable entries
4. **Idempotency**: Prevents duplicate rewards/actions
5. **Rate limiting**: Protects against abuse at edge level