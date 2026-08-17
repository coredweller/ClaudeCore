# Notifications Service — Architecture & Design

## Assumptions I'm making

1. **Existing platform** consists of one or more Java 21 / Spring Boot 3.5 (WebFlux) backend services sitting behind a shared API gateway, with an Angular SPA frontend — per the stack in this repo's `CLAUDE.md`. I don't have a concrete existing-services list to inspect (this repo is an onboarding/tooling kit, not the actual platform codebase), so "existing services" below means generic domain services (e.g., Order, User/Identity, Payments) that would plausibly need to trigger notifications.
2. **PostgreSQL** is the system-of-record database (per the stack table), used here as the notification service's own dedicated schema/database — not shared tables in another service's DB.
3. **Delivery channels**: transactional email, mobile/web push, and in-app alerts (bell icon + notification center) — no SMS in scope (not mentioned; flagging in case that's wrong).
4. **Multi-tenancy**: not called out, so I'm assuming single-tenant (one user pool) unless told otherwise. If this platform is multi-tenant, several table designs below need a `tenant_id` column added everywhere.
5. **Volume**: 50k/day ≈ 0.6 notifications/sec average, but real traffic is bursty (digest emails, price-drop campaigns, incident alerts) — I'm designing for burst tolerance, not just the average.
6. A **message broker** is the right integration point for fan-out and for decoupling ingestion from delivery. I'm proposing Kafka as the default with RabbitMQ noted as a lighter-weight alternative — see the trade-off section. If the platform already standardized on one of these, that decision is made for us; I don't have evidence of an existing broker in this repo, so I'm flagging this as a real open question, not silently picking one.

If any of these are wrong, correct me and I'll adjust the design — the pieces most sensitive to a wrong assumption are the broker choice and multi-tenancy.

---

## 1. System Diagram (Context + Containers)

```mermaid
flowchart TB
    subgraph Client["Angular SPA"]
        UI[Notification Bell / Center]
        PrefUI[Preference Settings UI]
    end

    subgraph GW["API Gateway (existing)"]
        GWNode[Gateway / BFF]
    end

    subgraph Existing["Existing Platform Services (Java/Spring Boot)"]
        OrderSvc[Order Service]
        UserSvc[User / Identity Service]
        PaymentSvc[Payment Service]
    end

    subgraph Broker["Event Backbone"]
        Topic1[(domain-events topic)]
        Topic2[(notification-dispatch topic)]
        DLQ[(dead-letter topic)]
    end

    subgraph NotifSvc["Notification Service (new — Java 21 / Spring Boot WebFlux)"]
        Ingest[Ingestion API<br/>REST + Kafka Listener]
        Rules[Rule / Preference Engine]
        Template[Template Renderer]
        Dispatch[Dispatcher]
        EmailW[Email Worker]
        PushW[Push Worker]
        InAppW[In-App Worker]
        QueryAPI[Query API<br/>history / unread-count / mark-read]
        Realtime[Realtime Gateway<br/>SSE]
    end

    DB[(PostgreSQL<br/>notifications schema)]
    Redis[(Redis<br/>dedupe cache, rate limits, SSE fanout)]

    SES[Email Provider<br/>SES / SendGrid]
    FCM[Push Provider<br/>FCM]

    OrderSvc -- publish domain event --> Topic1
    UserSvc -- publish domain event --> Topic1
    PaymentSvc -- publish domain event --> Topic1
    OrderSvc -. sync REST for urgent sends .-> GWNode

    Topic1 --> Ingest
    GWNode -- POST /notifications --> Ingest

    Ingest --> Rules
    Rules -- calls for prefs/contact info --> UserSvc
    Rules --> Template
    Template --> Dispatch
    Dispatch --> Topic2
    Topic2 --> EmailW
    Topic2 --> PushW
    Topic2 --> InAppW

    EmailW --> SES
    PushW --> FCM
    InAppW --> DB
    EmailW --> DB
    PushW --> DB

    EmailW -. failed after retries .-> DLQ
    PushW -. failed after retries .-> DLQ

    InAppW -- publish --> Redis
    Redis -- pub/sub --> Realtime
    Realtime -- SSE stream --> UI

    UI -- REST --> GWNode
    PrefUI -- REST --> GWNode
    GWNode --> QueryAPI
    QueryAPI --> DB

    Rules --> Redis
```

**Reading it:** existing services never call the channel providers (SES/FCM) directly, and they never write to the notification DB directly. They either publish a domain event or call one small ingestion endpoint. Everything downstream of "Ingestion API" is the notification service's problem.

---

## 2. Component Responsibilities

| Component | Responsibility | Notes |
|---|---|---|
| **Ingestion API** | Accepts notification requests from two paths: async (Kafka consumer on `domain-events`) and sync (`POST /api/v1/notifications` REST, for services that want an immediate, explicit "send this now"). Validates payload, assigns an idempotency key if the caller didn't supply one, writes the `notifications` row. | The sync path exists because not everything should be modeled as "some other service's event that we happen to react to" — e.g., "resend verification email" is a direct, deliberate action, not a domain event. |
| **Rule / Preference Engine** | Resolves which channels apply for this notification's category, checks `user_notification_preferences`, checks quiet hours, checks suppression (e.g., unsubscribed, bounced email in last N days). | Calls User Service for contact info (email address, resolved via user ID) — see integration pattern below; this is the one place we accept a synchronous dependency on another service, and it's cached. |
| **Template Renderer** | Renders subject/body per channel from `notification_templates`, given the event payload as template variables. | Fails loud if a template is missing/version mismatch — never silently sends a blank notification. |
| **Dispatcher** | Writes one `notification_channel_deliveries` row per applicable channel, publishes one message per channel onto `notification-dispatch`. | This is the fan-out point — 1 notification → up to 3 channel messages. |
| **Email / Push / In-App Workers** | Each is an independent consumer group on `notification-dispatch`, filtered/keyed by channel. Calls the provider, updates delivery status, retries with backoff, moves to DLQ after max attempts. | Independently scalable — if email volume spikes (e.g., a digest run), only the email worker needs more replicas. |
| **Realtime Gateway** | Pushes in-app alerts to connected Angular clients over Server-Sent Events (SSE), backed by Redis pub/sub so it works across multiple service instances. | See trade-off below on SSE vs WebSocket vs polling. |
| **Query API** | Read side for the Angular frontend: paginated notification history, unread count, mark-as-read, preference CRUD. | Separate from the write/dispatch path so read load (bell icon polling as a fallback, notification center pagination) never backs up the send pipeline. |

---

## 3. How It Talks to Existing Services

Two integration modes, deliberately kept separate:

### 3a. Async — domain events (the default, preferred path)

Existing services already changing state (order placed, payment failed, password changed) publish a domain event to a shared `domain-events` topic (or their own topic if the platform already partitions by producer — doesn't matter to us as consumers). The notification service subscribes and maps event types to notification categories via a config-driven mapping table (`event_type -> template_code, applicable_channels`), not a chain of `if/else` in code.

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant Bus as Kafka (domain-events)
    participant Notif as Notification Service
    participant Users as User Service
    participant Email as Email Provider
    participant Push as Push Provider
    participant UI as Angular Client

    Order->>Bus: publish OrderShipped{orderId, userId, ...}
    Bus->>Notif: consume OrderShipped
    Notif->>Notif: idempotency check (event id already processed?)
    Notif->>Users: GET /users/{id}/contact-info (cached, short TTL)
    Notif->>Notif: resolve prefs, render templates
    Notif->>Notif: write notifications + channel_deliveries rows (PENDING)
    Notif->>Bus: publish per-channel dispatch messages
    par fan-out
        Notif->>Email: send email
        Notif->>Push: send push
        Notif->>UI: SSE push (in-app)
    end
    Email-->>Notif: 202 accepted / message id
    Notif->>Notif: update delivery status SENT
```

**Why events, not direct calls:** if Order Service called the notification service synchronously on the checkout critical path, a slow email provider or a notification-service deploy would become a checkout outage. Publishing an event is fire-and-forget from the producer's perspective, and it means notification delivery failures never propagate back as user-facing errors on unrelated flows.

### 3b. Sync — explicit send API

For cases where a service needs to *deliberately* trigger a specific notification right now (password reset, MFA code, "resend receipt" button), it calls `POST /api/v1/notifications` directly through the existing gateway, authenticated the same way other internal service-to-service calls are (I'm assuming OAuth2 client-credentials / mTLS via the gateway, matching whatever the rest of the platform uses — I don't have visibility into that from this repo, so confirm). This still lands in the same `notifications` table and goes through the same rule engine and dispatcher — it just skips the Kafka hop for lower latency on things like MFA codes where seconds matter.

**Contract for both paths — idempotency is mandatory.** Every request carries (or is assigned) an `idempotency_key`. Kafka delivers at-least-once; a rebalance or consumer retry must not double-send a physical email. The `notifications.idempotency_key` unique constraint is what enforces this, not application-level "best effort" dedup.

### 3c. Frontend integration (Angular)

- **Notification bell / center**: `GET /api/v1/notifications?cursor=...` (cursor pagination, not offset — history grows unbounded), `GET /api/v1/notifications/unread-count`, `PATCH /api/v1/notifications/{id}/read`.
- **Live updates**: SSE stream `GET /api/v1/notifications/stream` — server pushes a small event (`{notificationId, category, unreadCount}`) when a new in-app alert lands for the logged-in user; the client then either renders it directly or refetches. Falls back to polling `unread-count` every 30–60s if SSE is blocked (some corporate proxies kill long-lived connections).
- **Preferences**: `GET/PUT /api/v1/notification-preferences` — per-category, per-channel opt-in/out and quiet hours, editable from account settings.

---

## 4. Local Dev Deployment

Following the repo's existing convention of `docker-compose up -d` for cross-cutting local infra:

```yaml
# docker-compose.yml (additions for notification-service)
services:
  notification-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: notifications
      POSTGRES_USER: notif_svc
      POSTGRES_PASSWORD: local_dev_only
    ports: ["5433:5432"]
    volumes: ["notif-db-data:/var/lib/postgresql/data"]

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  kafka:
    image: confluentinc/cp-kafka:7.6.0
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
    ports: ["9092:9092"]
    # KRaft mode — no separate Zookeeper container needed on recent Kafka images

  mailhog:
    image: mailhog/mailhog:v1.0.1
    ports:
      - "1025:1025"   # SMTP — notification-service points here in local profile
      - "8025:8025"   # web UI to inspect "sent" emails

  push-provider-stub:
    image: wiremock/wiremock:3.9.1
    volumes: ["./local/wiremock/fcm-stub:/home/wiremock"]
    ports: ["8089:8080"]  # stubs FCM's send endpoint so push "sends" locally without real devices

  notification-service:
    build: ./notification-service
    environment:
      SPRING_PROFILES_ACTIVE: local
      SPRING_R2DBC_URL: r2dbc:postgresql://notification-db:5432/notifications
      SPRING_KAFKA_BOOTSTRAP_SERVERS: kafka:9092
      SPRING_REDIS_HOST: redis
      MAIL_SMTP_HOST: mailhog
      MAIL_SMTP_PORT: 1025
      PUSH_FCM_BASE_URL: http://push-provider-stub:8080
    ports: ["8081:8080"]
    depends_on: [notification-db, kafka, redis, mailhog, push-provider-stub]
    volumes:
      - ./notification-service/src:/app/src  # dev inner-loop; use spring-boot-devtools for reload

volumes:
  notif-db-data:
```

```mermaid
flowchart LR
    subgraph LocalDev["docker-compose (local dev)"]
        direction LR
        NS[notification-service :8081]
        PG[(notification-db :5433)]
        RD[(redis :6379)]
        KF[(kafka :9092)]
        MH[mailhog :8025 UI]
        WM[wiremock FCM stub :8089]
        NS --> PG
        NS --> RD
        NS --> KF
        NS -->|SMTP| MH
        NS -->|HTTP| WM
    end
    NG[ng serve :4200] -->|proxy /api| NS
```

**Notes:**
- Postgres runs on `5433` locally to avoid clashing with any other service's Postgres on the default `5432` if the platform runs multiple services' compose files side by side.
- Mailhog replaces the real email provider entirely in local/dev — engineers can see rendered emails at `localhost:8025` without touching a real inbox or burning SES quota.
- The FCM stub (WireMock) means push-worker code paths are exercisable end-to-end locally without real device tokens or Google credentials.
- Kafka runs in KRaft mode (no Zookeeper) to keep the compose file smaller — this matches current Kafka best practice (Zookeeper mode is being phased out upstream).
- `ng serve` proxies `/api/*` to the gateway or directly to `notification-service:8081` via `proxy.conf.json`, consistent with how the rest of the Angular app would already be wired to local backends.

---

## 5. Data Model

```mermaid
erDiagram
    NOTIFICATIONS ||--o{ NOTIFICATION_CHANNEL_DELIVERIES : "fans out to"
    NOTIFICATIONS }o--|| NOTIFICATION_TEMPLATES : "rendered from"
    USER_NOTIFICATION_PREFERENCES }o--|| NOTIFICATIONS : "governs category"
    PUSH_TOKENS ||--o{ NOTIFICATION_CHANNEL_DELIVERIES : "targeted by (push only)"

    NOTIFICATIONS {
        uuid id PK
        varchar idempotency_key UK
        uuid recipient_user_id
        varchar category
        varchar template_code FK
        jsonb payload
        smallint priority
        varchar source_service
        varchar correlation_id
        varchar overall_status
        timestamptz created_at
    }

    NOTIFICATION_CHANNEL_DELIVERIES {
        uuid id PK
        uuid notification_id FK
        uuid recipient_user_id "denormalized, see note"
        varchar category "denormalized, see note"
        varchar channel
        varchar status
        varchar provider
        varchar provider_message_id
        smallint attempt_count
        smallint max_attempts
        text last_error
        timestamptz queued_at
        timestamptz sent_at
        timestamptz delivered_at
        timestamptz read_at
        timestamptz failed_at
        timestamptz next_retry_at
        timestamptz created_at
        timestamptz updated_at
    }

    NOTIFICATION_TEMPLATES {
        uuid id PK
        varchar code UK
        varchar channel
        varchar locale
        text subject_template
        text body_template
        int version
        boolean active
        timestamptz updated_at
    }

    USER_NOTIFICATION_PREFERENCES {
        uuid user_id PK
        varchar category PK
        varchar channel PK
        boolean enabled
        time quiet_hours_start
        time quiet_hours_end
        varchar timezone
    }

    PUSH_TOKENS {
        uuid id PK
        uuid user_id
        varchar platform
        varchar token
        boolean active
        timestamptz last_seen_at
    }
```

### Table-by-table intent

- **`notifications`** — one row per logical notification (the "OrderShipped alert for user X"), independent of how many channels it goes out on. `overall_status` is a denormalized rollup (`PENDING` / `PARTIALLY_SENT` / `SENT` / `FAILED`) computed from the child delivery rows, kept in sync by the dispatcher/workers — this avoids the frontend or a reporting job having to aggregate `notification_channel_deliveries` on every read.
- **`notification_channel_deliveries`** — the actual delivery-status tracking table (this is the piece the prompt specifically asked about). One row per `(notification, channel)`. This is where retry bookkeeping, provider message IDs (for reconciling bounce/delivery webhooks later), and read receipts live. `status` values: `QUEUED → SENDING → SENT → DELIVERED → READ` (happy path for email/push; `DELIVERED`/`READ` may never populate for channels whose providers don't give delivery receipts), or `→ FAILED` / `BOUNCED` / `SUPPRESSED` off the happy path.
- **`notification_templates`** — versioned so a template can be edited without breaking in-flight renders; `active` flag lets you stage a new version before cutover.
- **`user_notification_preferences`** — composite PK `(user_id, category, channel)`; absence of a row means "default enabled" (so we don't have to backfill a row per user per category on day one).
- **`push_tokens`** — supports multiple devices per user; `active=false` on token-invalid responses from FCM instead of deleting (keeps an audit trail, cheap to prune later).

### Deliberate denormalization — flagged, not hidden

`notification_channel_deliveries.recipient_user_id` and `.category` duplicate data already on `notifications`. Normalized design would require joining to `notifications` for the two hottest read queries the Angular frontend drives: "give me user X's unread in-app alerts" and "give me user X's notification history." At the volumes described (50k/day → 500k/day, with in-app being read on effectively every page load via the bell icon), that join is avoidable cost for zero benefit — the duplicated columns are set once at write time and never diverge. This is the one place I chose read performance over strict normalization; flagging it so it's a reviewed decision, not a default.

### Indexes worth calling out up front

- `notifications(idempotency_key)` — unique, enforces the at-least-once-delivery-safe write.
- `notification_channel_deliveries(recipient_user_id, channel, read_at)` — serves the unread-count and bell-icon queries directly.
- `notification_channel_deliveries(status, next_retry_at) WHERE status = 'FAILED'` — partial index, so the retry sweeper only scans rows that actually need retrying, not the whole table.
- `notifications(recipient_user_id, created_at DESC)` — notification-center pagination (cursor on `created_at, id`).

---

## 6. Reliability: Retries, Idempotency, Dead-Letters

- **At-least-once delivery** end to end (Kafka default). The `idempotency_key` unique constraint on `notifications` is the actual dedup guarantee — a redelivered event that's already been processed is detected and dropped (logged, not silently ignored) rather than re-sent to the user.
- **Retry with backoff**: each channel worker retries transient provider failures (5xx, timeout) up to `max_attempts` (default 5) with exponential backoff via `next_retry_at`. Permanent failures (invalid email format, unregistered push token) go straight to `FAILED`/`SUPPRESSED` without burning retries.
- **Dead-letter topic**: after max attempts, the dispatch message is moved to `notification-dispatch.DLQ` and the delivery row marked `FAILED` with `last_error` populated — this is inspectable/replayable, not a swallowed exception. Per this repo's error-handling standard, nothing in this pipeline catches-and-drops; every failure path either retries or lands in an observable failed state.
- **Bounce/complaint handling** (email specifically): SES/SendGrid webhook updates `provider_message_id` → looks up the delivery row → sets `BOUNCED`, and a hard bounce should flip a suppression flag so we stop emailing that address until the user re-confirms it. Not detailed further here since it depends on which provider is chosen.

---

## 7. Scaling: 50k/day → 500k/day

50k/day is ~0.6/sec average — trivial for a single Postgres instance and a couple of worker replicas. The design decisions above are made for the *10x* case, not the day-one case, specifically:

| Concern | Why it holds at 500k/day |
|---|---|
| **Ingestion → dispatch decoupling** | Kafka absorbs bursts (e.g., a marketing blast to 100k users triggered in one batch job) without the ingestion API or the synchronous callers blocking; workers drain the queue at their own sustainable rate. |
| **Per-channel worker scaling** | Email, push, and in-app workers are separate consumer groups — if a campaign is email-heavy, scale email-worker replicas independently instead of over-provisioning everything. |
| **Partition count** | Kafka topics should be created with enough partitions (e.g., 12) up front — repartitioning later is disruptive, and partition count is the ceiling on consumer parallelism per topic. |
| **Postgres writes** | ~500k notifications/day × up to 3 channel rows ≈ 1.5M delivery rows/day ≈ ~17/sec average, low hundreds/sec at peak. Well within a single well-indexed Postgres instance; read replicas only become relevant if reporting/analytics queries start competing with the write path. |
| **Retry sweeper** | Must be a scheduled job with `LIMIT`-based batching (not "scan the whole failed set"), or it becomes the bottleneck at scale — the partial index above is what keeps this cheap. |
| **SSE fanout** | Redis pub/sub means any notification-service instance can push to any connected client regardless of which instance the SSE connection landed on — this is what makes the realtime path horizontally scalable rather than sticky-session-dependent. |

What does **not** need to change between 50k and 500k: the schema, the API contracts, the broker topology. The only real scaling levers are replica counts and Kafka partition count, both of which are operational knobs, not redesigns — which is the point of decoupling ingestion from delivery in the first place.

---

## 8. Key Trade-offs (surfaced, not silently decided)

| Decision | Chosen | Alternative | Why / when to reconsider |
|---|---|---|---|
| **Message broker** | Kafka | RabbitMQ | Kafka fits if the rest of the platform is already event-driven and might want to replay/audit notification history from the log. RabbitMQ is materially simpler to operate for a single-purpose fan-out queue and has DLQ support built into the exchange model — if this is the *only* Kafka-adjacent thing on the platform, RabbitMQ is a legitimate "don't take on Kafka ops for one service" choice. **This is the assumption most worth confirming before implementation starts.** |
| **Realtime in-app delivery** | SSE | WebSocket / long-polling | SSE is one-directional (server→client), which is all this needs (client never pushes back over the same channel), and it's plain HTTP — no separate WS infra, works through most proxies, auto-reconnects natively in the browser. WebSocket would be justified if the platform later needs bidirectional realtime (chat, live collaboration) elsewhere and wants one mechanism for both. |
| **Sync ingestion endpoint alongside async events** | Both | Events-only | A pure events-only design is cleaner but forces every "send this specific thing now" use case (password reset, MFA) to be modeled as a synthetic event, which is awkward and adds latency for time-sensitive sends. Keeping a thin sync path is a deliberate, scoped exception, not an inconsistency. |
| **Denormalized `recipient_user_id`/`category` on delivery table** | Denormalized | Fully normalized | Covered above — chosen for the bell-icon hot path, at the cost of two columns that must be written once and never touched again (low risk of drift since they're never updated post-insert). |
| **Contact info resolution** | Sync call to User Service, cached | Consume user-profile-changed events and maintain a local read model | Started with the sync+cache version because it's simpler to build and reason about first (per this repo's "naive then optimize" convention); if User Service latency or availability becomes a bottleneck for the rule engine, migrate to a locally-maintained projection fed by user-profile events. Flagging now so it's a known future migration, not a surprise. |

---

## 9. Open Questions For You

1. **Broker**: does the platform already have Kafka or RabbitMQ running somewhere I should reuse, or is this greenfield for both? This is the single biggest unknown in the design above.
2. **Auth between services**: what does existing service-to-service auth look like (mTLS, OAuth2 client-credentials, shared gateway JWT passthrough)? Assumed something exists; the sync ingestion endpoint needs to plug into it.
3. **Multi-tenancy**: single-tenant confirmed, or does every table above need a `tenant_id`?
4. **SMS**: explicitly out of scope, or just not mentioned yet? Doesn't change today's design much (would be a fourth worker + channel enum value) but worth confirming before templates/preferences are built assuming exactly 3 channels.
5. **Email provider**: SES vs SendGrid vs something already contracted — affects the abstraction boundary in the email worker and the bounce-webhook integration.

---

## 10. What I'd Build First (sequencing, not full plan)

1. Schema + migrations for the five tables above, in the notification service's own Postgres database.
2. Ingestion API (sync endpoint only) + one hardcoded template + email worker + Mailhog — prove the write path and delivery-status tracking end to end before adding Kafka.
3. Kafka consumer for one real domain event from one existing service, using the same pipeline built in step 2.
4. Push worker + FCM stub.
5. In-app worker + SSE realtime gateway + Angular bell component.
6. Retry/DLQ hardening + bounce webhook handling.
7. Load test at the 500k/day burst profile before calling it done, not just the 50k/day steady state.

This sequencing gets a working, demoable slice (steps 1–2) before the broker or realtime pieces exist, which de-risks the two components with the most open questions above.
