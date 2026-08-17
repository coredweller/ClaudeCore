# Notifications Service — Architecture Design

## Understand

You need a new `notification-service` (Java 21 / Spring Boot 3.5.x WebFlux, per CLAUDE.md) that fans a single logical notification out to three channels — email, push, and in-app — and is consumed by an Angular 21.x frontend. Scope requested: system diagram, integration with existing services, local-dev deployment topology, and a conceptual data model for delivery-status tracking. Scale: ~50k notifications/day now, ~500k/day (10x) within a year.

## Assumptions I'm Making

1. **"Existing services" are generic domain services** (order/user/account-type services) that will *trigger* notifications — this repo has no concrete existing services defined, so component names below (`order-service`, `user-service`, `identity-service`) are placeholders. Swap in your real service names.
2. **An event bus is acceptable new infrastructure.** Nothing in CLAUDE.md states one already exists; I'm proposing Kafka (already has a dedicated `kafka-expert` agent in this repo, suggesting it's in-stack) rather than assuming it's already running.
3. **Notification-service owns its own datastore** (PostgreSQL, per CLAUDE.md's primary DB) — it does not read other services' databases directly.
4. **In-app alerts need near-real-time delivery** (WebSocket push to the Angular client), not just poll-on-load — flag this if wrong, it changes the deployment topology (adds Redis for cross-instance pub/sub).
5. **"Roughly what the data model looks like"** means conceptual entities/relationships, not full DDL — full schema, indexes, and migrations are a `database-schema-designer` job (see Next Steps).

**NFRs not stated in the request — flagging rather than guessing:**

| NFR | Status | What I assumed to keep moving |
|---|---|---|
| Latency (in-app alert appears within Xs) | ❓ unstated | Assumed "seconds," drives WebSocket-vs-polling choice above |
| Availability target (SLA) | ❓ unstated | Assumed no 99.99% requirement — single-broker Kafka in prod would need revisiting if wrong |
| Delivery consistency | ❓ unstated | Assumed **at-least-once** is acceptable (industry norm for notifications) — exactly-once email delivery isn't achievable anyway once a third-party provider is in the loop |
| Retention of notification history | ❓ unstated | Assumed 90 days hot, then archive — confirm compliance/support requirements |
| PII/compliance handling of email content | ❓ unstated | Assumed no regulatory constraint (HIPAA/GDPR-special-category data) — if wrong, the payload storage design below needs encryption-at-rest review |

**Correct me now on any of the above, or I'll proceed with these.** (Proceeding per current session mode — everything below is built on these assumptions and is easy to adjust if they're wrong.)

---

## 1. System Context Diagram

```mermaid
graph TB
    User[fa:fa-user End User]
    SPA[Angular SPA<br/>notification bell + toast UI]

    subgraph Platform
        GW[API Gateway / BFF]
        ORD[order-service<br/>existing, illustrative]
        USR[user-service<br/>existing, illustrative]
        IDN[identity-service<br/>OIDC/auth, existing]
        NOTIF[notification-service<br/>Java 21 / Spring Boot 3.5 WebFlux]
        BUS[(Kafka<br/>domain events)]
        DB[(PostgreSQL<br/>notification_db)]
        CACHE[(Redis<br/>WS fan-out, idempotency cache)]
    end

    EMAIL[Email Provider<br/>SES / SendGrid]
    PUSH[Push Provider<br/>FCM HTTP v1 / APNs token auth]

    User --> SPA
    SPA -->|REST: history, prefs, mark-read| GW
    SPA -.->|WebSocket: live in-app alerts| NOTIF
    GW --> NOTIF

    ORD -->|publish domain events| BUS
    USR -->|publish domain events| BUS
    ORD -.->|sync trigger, e.g. OTP| NOTIF
    USR -.->|sync trigger| NOTIF

    BUS -->|consume| NOTIF
    IDN -.->|token validation| NOTIF
    NOTIF -->|persist status| DB
    NOTIF -->|pub/sub + dedup| CACHE
    NOTIF -->|send| EMAIL
    NOTIF -->|send| PUSH
```

**Two entry paths into `notification-service`, both real:**
- **Async (default):** domain services publish events (`order.placed`, `user.password_reset_requested`) to Kafka; `notification-service` consumes, decides templates/channels, fans out. Producers stay decoupled — they don't know or care that a notification results.
- **Sync (exception path):** for cases needing an immediate success/failure signal (e.g., "send this OTP now"), a domain service calls `notification-service`'s REST API directly with an idempotency key.

---

## 2. Integration Sequence Diagrams

### 2a. Async fan-out (the common path)

```mermaid
sequenceDiagram
    participant ORD as order-service
    participant BUS as Kafka
    participant NOTIF as notification-service
    participant DB as PostgreSQL
    participant EMAIL as Email Provider
    participant PUSH as Push Provider
    participant SPA as Angular SPA (WS)

    ORD->>BUS: publish order.placed {orderId, userId, ...}
    BUS->>NOTIF: @KafkaListener consumes event
    NOTIF->>DB: INSERT notification (status=PENDING)
    NOTIF->>DB: INSERT notification_delivery x3 (EMAIL, PUSH, IN_APP; status=PENDING)
    par fan out per channel
        NOTIF->>EMAIL: send(rendered template)
        EMAIL-->>NOTIF: 202 Accepted + provider_message_id
        NOTIF->>DB: UPDATE delivery SET status=SENT
    and
        NOTIF->>PUSH: send(device tokens, payload)
        PUSH-->>NOTIF: success / invalid-token per device
        NOTIF->>DB: UPDATE delivery SET status=SENT|FAILED
    and
        NOTIF->>DB: UPDATE delivery SET status=DELIVERED (in-app is instant on write)
        NOTIF->>SPA: WS push {notificationId, summary}
    end
    NOTIF->>BUS: ack offset (manual, after DB commit)
```

Manual Kafka acknowledgment (not auto-commit) so a crash between consume and DB write causes redelivery, not silent loss — this is the at-least-once assumption above; the `notification_delivery` row's unique `(notification_id, channel, recipient)` constraint plus an idempotency key on inbound events makes redelivery safe to reprocess.

### 2b. Sync trigger path (exception case)

```mermaid
sequenceDiagram
    participant ORD as order-service
    participant NOTIF as notification-service
    participant DB as PostgreSQL

    ORD->>NOTIF: POST /api/v1/notifications<br/>Idempotency-Key: {uuid}
    NOTIF->>DB: SELECT WHERE idempotency_key = ?
    alt already processed
        DB-->>NOTIF: existing row
        NOTIF-->>ORD: 200 OK (original result, not reprocessed)
    else new request
        NOTIF->>DB: INSERT notification + deliveries (status=PENDING)
        NOTIF-->>ORD: 202 Accepted {notificationId}
        Note over NOTIF: fan-out proceeds async, same as 2a
    end
```

---

## 3. Service Internals (brief — follows standard conventions)

`notification-service` follows the standard package layout from `.claude/skills/java-spring-api` (`controller → service → repository → model/dto`), plus three notification-specific additions — full patterns/templates live in that skill, not duplicated here:

- `kafka/` — `@KafkaListener` consumers per topic, using `ErrorHandlingDeserializer` + manual `Acknowledgment` (matches current Spring Kafka guidance — no auto-commit, no deprecated blocking consumer patterns)
- `channel/` — one interface (`NotificationChannelSender`) with `EmailChannelSender`, `PushChannelSender`, `InAppChannelSender` implementations, selected per delivery row. This is the seam that makes local-dev fakes and provider swaps (SES↔SendGrid, FCM↔APNs) painless — one interface, not a factory hierarchy, since there are exactly three concrete implementations today.
- `template/` — template resolution + rendering (subject/body per channel/locale), versioned so historical deliveries can be traced to the template version that produced them

---

## 4. Deployment Topology — Local Dev (Docker Compose)

```yaml
services:
  postgres:
    image: postgres:17-alpine   # verify current minor tag at build time
    environment:
      POSTGRES_DB: notification_db
      POSTGRES_USER: notification_app
      POSTGRES_PASSWORD: local_dev_only
    ports: ['5433:5432']        # offset from platform's default 5432 to avoid clashing with other services' local Postgres
    volumes: ['notification_pgdata:/var/lib/postgresql/data']
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U notification_app -d notification_db']
      interval: 5s
      timeout: 5s
      retries: 10

  kafka:
    # KRaft mode — no Zookeeper. Confirm the latest published tag; do not pin to :latest in a committed file.
    image: apache/kafka:3.9.0
    hostname: kafka
    ports: ['9092:9092']
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: 'broker,controller'
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: 'CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT'
      KAFKA_LISTENERS: 'CONTROLLER://:29093,PLAINTEXT_HOST://:9092,PLAINTEXT://:19092'
      KAFKA_ADVERTISED_LISTENERS: 'PLAINTEXT_HOST://localhost:9092,PLAINTEXT://kafka:19092'
      KAFKA_CONTROLLER_QUORUM_VOTERS: '1@kafka:29093'
      KAFKA_INTER_BROKER_LISTENER_NAME: 'PLAINTEXT'
      KAFKA_CONTROLLER_LISTENER_NAMES: 'CONTROLLER'
      CLUSTER_ID: 'notif-local-dev-cluster-id'
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: 'true'   # dev convenience only — disabled in staging/prod, topics provisioned explicitly there

  redis:
    image: redis:7-alpine
    ports: ['6379:6379']

  mailpit:
    # local SMTP capture + web UI for verifying rendered emails without hitting SES/SendGrid.
    # (MailHog is unmaintained; Mailpit is its actively maintained successor — avoiding the deprecated option.)
    image: axllent/mailpit:latest
    ports:
      - '8025:8025'   # web UI
      - '1025:1025'   # SMTP

  notification-service:
    build: ./notification-service
    ports: ['8081:8081']
    environment:
      SPRING_PROFILES_ACTIVE: local
      SPRING_R2DBC_URL: r2dbc:postgresql://postgres:5432/notification_db
      SPRING_R2DBC_USERNAME: notification_app
      SPRING_R2DBC_PASSWORD: local_dev_only
      SPRING_KAFKA_BOOTSTRAP_SERVERS: kafka:19092
      SPRING_REDIS_HOST: redis
      SPRING_MAIL_HOST: mailpit
      SPRING_MAIL_PORT: 1025
      PUSH_PROVIDER_MODE: noop        # local profile bean: logs instead of calling FCM — see below
    depends_on:
      postgres:
        condition: service_healthy
      kafka:
        condition: service_started
      redis:
        condition: service_started

volumes:
  notification_pgdata:
```

Notes on choices that aren't defaults:

- **No top-level `version:` key** — it's obsolete in current Compose (verified against Docker's compose-file docs); including it just produces a warning.
- **Kafka runs KRaft mode, no Zookeeper** — Zookeeper-based Kafka is the deprecated path; KRaft is the current supported mode for new deployments (verified against Apache Kafka's official example configs).
- **Push provider is stubbed locally.** FCM's current API is HTTP v1 with OAuth2 service-account auth (the legacy server-key API is deprecated) — that requires a real Firebase project even for testing, which doesn't belong in a docker-compose file. The `PushChannelSender` implementation is selected by Spring profile: `local` wires a `NoOpPushChannelSender` that logs the payload instead of calling FCM/APNs; `staging`/`prod` wire the real client against a real (test) Firebase project's service-account credentials from env/secrets.
- **Angular SPA is not containerized here.** It's run natively via `ng serve` for HMR speed, proxying `/api/**` to the gateway/`notification-service` and connecting its WebSocket client directly to `localhost:8081`. Containerizing it is straightforward to add if the team's convention is "everything in compose" — flagging as a choice, not an oversight.
- **Postgres exposed on 5433, not 5432** — assumption: other services in this platform likely also run local Postgres containers; offsetting avoids a port clash if this compose file is run alongside them. Confirm/adjust if `notification-service` gets its own docker network entirely.

---

## 5. Data Model (conceptual — not full DDL)

This stays at entity/relationship level per the request ("roughly what it looks like"). For actual DDL, indexes, constraints, and reversible migrations, run this through the **`database-schema-designer`** skill — that's its job, not this one's (see Next Steps).

```mermaid
erDiagram
    NOTIFICATION ||--o{ NOTIFICATION_DELIVERY : "fans out to"
    NOTIFICATION }o--|| NOTIFICATION_TEMPLATE : "rendered from"
    NOTIFICATION_DELIVERY }o--|| USER_NOTIFICATION_PREFERENCE : "filtered by"
    NOTIFICATION_DELIVERY ||--o| DEVICE_TOKEN : "targets (push only)"
    NOTIFICATION_DELIVERY ||--o| IN_APP_READ_STATE : "has (in-app only)"

    NOTIFICATION {
        uuid id PK
        string event_type "e.g. order.placed"
        string source_service "producer, for audit"
        uuid correlation_id "traces back to source event"
        uuid recipient_user_id
        jsonb context_payload "template variables"
        string idempotency_key UK "dedup for sync path"
        timestamp created_at
    }

    NOTIFICATION_TEMPLATE {
        uuid id PK
        string event_type
        string channel "EMAIL | PUSH | IN_APP"
        string locale
        int version
        text subject_template
        text body_template
    }

    NOTIFICATION_DELIVERY {
        uuid id PK
        uuid notification_id FK
        string channel "EMAIL | PUSH | IN_APP"
        string status "PENDING|SENT|DELIVERED|FAILED|BOUNCED"
        int attempt_count
        string provider_message_id "for tracing with SES/FCM/etc"
        string failure_reason
        timestamp last_attempted_at
        timestamp delivered_at
    }

    USER_NOTIFICATION_PREFERENCE {
        uuid user_id PK
        string category "e.g. ORDER_UPDATES, MARKETING"
        string channel
        boolean opted_in
    }

    DEVICE_TOKEN {
        uuid id PK
        uuid user_id
        string platform "ANDROID|IOS|WEB"
        string token
        boolean active
    }

    IN_APP_READ_STATE {
        uuid delivery_id PK, FK
        timestamp read_at
        timestamp dismissed_at
    }
```

Key design intent worth calling out (still conceptual, but drives the eventual schema):

- **`NOTIFICATION` (the logical event) is separate from `NOTIFICATION_DELIVERY` (one row per channel attempt).** This is what makes "delivery status" trackable per-channel — email can bounce while push succeeds, and the UI/support tooling needs to see both independently, not one blended status.
- **`status` on delivery is a small closed set** (`PENDING/SENT/DELIVERED/FAILED/BOUNCED`) — in the real Java model this should be a Java enum, not a free-text column, so the compiler enforces exhaustive handling per this repo's type-safety rules.
- **`idempotency_key` lives on `NOTIFICATION`, unique-constrained** — this is what makes the sync-path retry in diagram 2b safe.
- **No cross-service foreign keys.** `recipient_user_id` and `device_token.user_id` are opaque IDs, not FKs into another service's table — `notification-service` owns its data independently, consistent with per-service data ownership.

---

## 6. Scale Analysis (50k/day → 500k/day)

| Metric | Today (50k/day) | +10x (500k/day) |
|---|---|---|
| Average throughput | ~0.6 msg/sec | ~5.8 msg/sec |
| Realistic peak (digest sends, campaign bursts) | tens/sec | low hundreds/sec |

**Honest read: this volume alone does not require Kafka.** A transactional outbox + scheduled poller against Postgres would handle 500k/day without strain. Kafka is being recommended here for three reasons that aren't about raw throughput:

1. **Decoupling** — `order-service`/`user-service` publish-and-forget; they don't need to know `notification-service` exists, and a `notification-service` outage doesn't back-pressure them.
2. **Replay/audit** — a durable event log lets you reprocess a bad deploy's worth of notifications, or backfill a new channel, without asking every producer to resend.
3. **Room past the stated 10x** — if this pattern gets reused for other event-driven consumers later (analytics, audit logging), the broker is shared infrastructure, not single-purpose.

If none of those three matter to you, or if Kafka isn't already running somewhere in this platform, a **transactional outbox table + `@Scheduled` poller** is a materially simpler alternative at this scale — fewer moving parts, no broker to operate, at the cost of losing multi-consumer fan-out and replay. **This is a real fork in the design, not a formality — worth an ADR before committing** (see Next Steps).

---

## 7. NFR Conformance

**What this design satisfies:**
- Decoupling of notification concerns from domain services (event-driven default path)
- Per-channel delivery tracking independent of the other channels
- At-least-once delivery with safe reprocessing (idempotency key + manual Kafka ack + unique delivery constraint)
- Horizontal scalability of the consumer side (Kafka consumer group — add `notification-service` instances, partitions rebalance)
- Local dev parity for email (Mailpit) without touching a real provider; push safely stubbed

**What this design does NOT yet satisfy — because the NFR wasn't given:**
- No defined latency SLA for in-app alert delivery (WebSocket path assumed "seconds," unconfirmed)
- No defined availability target — single-broker Kafka above is dev-only; a prod topology (3+ brokers, replication factor ≥3) isn't specified here since none was requested
- No defined retention/archival policy for `notification_delivery` history
- No compliance/PII review of `context_payload` (jsonb) — if email bodies contain regulated data, this needs encryption-at-rest and access-control review before that column ships as-is

---

## Next Steps (deliberately not drafted here)

Per this repo's architecture-design skill, these are handed off rather than drafted inline:

1. **ADR for the Kafka-vs-outbox decision in §6** — genuine trade-off with a real alternative, worth recording formally. Say the word and I'll invoke `architecture-decision-records`.
2. **Full OpenAPI 3.1 contract** for `notification-service`'s REST surface (`POST /api/v1/notifications`, `GET /api/v1/notifications` history, `PATCH /api/v1/notifications/{id}/read`, preference endpoints) — invoke `openapi-spec-generation` when you're ready to lock the interface.
3. **Full schema** (DDL, indexes — especially on `notification_delivery(recipient... , status)` and `(notification_id)`, constraints, reversible migrations) for the conceptual model in §5 — invoke `database-schema-designer`.

## Open Questions (blocking a production-ready version of this design, not this draft)

- What are the real names/contracts of the "existing services" this integrates with?
- Is Kafka already running anywhere in this platform, or would it be new infrastructure?
- Latency/availability targets for in-app alerts and for email/push?
- Does `context_payload` ever carry regulated PII?
- Retention requirement for notification history?
