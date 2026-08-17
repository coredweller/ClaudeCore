# Order-Fulfillment Events: Kafka vs. Webhook

## 1. Understanding & Assumptions

Two Go microservices are involved:

- **Order Service** — owns the order lifecycle, is the producer of fulfillment-relevant events (`order.placed`, `order.paid`, `order.cancelled`, etc.).
- **Fulfillment Service** — owns warehouse/shipping workflow, is the consumer that reacts to those events (allocate stock, generate pick list, ship, etc.).

No NFRs, scale figures, or infra constraints were supplied, so I'm proceeding on the following assumptions per the project's core-behaviors rule (surface assumptions before non-trivial work). Correct any of these and the recommendation below may change:

1. **Delivery guarantee**: at-least-once is required — silently dropping a fulfillment event (e.g., a cancellation) is a business-visible failure, not just a UX blemish.
2. **Ordering**: per-order ordering matters (e.g., `order.paid` must not be processed after `order.cancelled` for the same order), but cross-order ordering does not.
3. **Fan-out**: today there's one consumer (Fulfillment Service), but Order events are the kind of thing analytics, notifications, and billing will also want to consume within the next 1-2 quarters.
4. **Volume/spikiness**: order volume is bursty (promotions, flash sales) — the consumer should not be able to backpressure the producer's request path.
5. **Audit/replay**: fulfillment discrepancies need to be debuggable after the fact ("what events did we actually emit for order X, in what order").
6. **Team/infra**: the team already operates (or can operate) a Kafka cluster or managed equivalent (MSK/Confluent Cloud) — this is the single biggest swing factor in the decision and is called out explicitly in the ADR.
7. **Latency**: fulfillment reacting within low single-digit seconds is acceptable; this is not a synchronous request/response path.

If assumption 6 is false (no team currently runs Kafka and there's no appetite to operate one), the decision in the ADR below should be revisited — that's flagged explicitly as a risk, not buried.

---

## 2. System Context

```mermaid
graph TB
    OrderSvc[Order Service<br/>Go]
    FulfillSvc[Fulfillment Service<br/>Go]
    Kafka[(Kafka<br/>topic: order.fulfillment.events)]
    Outbox[(Order Service<br/>Outbox Table)]
    DLQ[(Dead Letter Queue)]

    OrderSvc -->|1. Write event, same DB txn| Outbox
    Outbox -->|2. Relay publishes| Kafka
    Kafka -->|3. Consume, partition key = order_id| FulfillSvc
    OrderSvc -.->|4. Fallback: direct HTTP POST<br/>when Kafka publish fails / circuit open| FulfillSvc
    FulfillSvc -.->|5. Failed webhook deliveries after retry budget| DLQ
```

## 3. Sequence Diagrams

### 3.1 Primary path — Kafka

```mermaid
sequenceDiagram
    participant O as Order Service
    participant DB as Order DB (outbox table)
    participant R as Outbox Relay
    participant K as Kafka (order.fulfillment.events)
    participant F as Fulfillment Service

    O->>DB: Write order state change + outbox row (same txn)
    DB-->>O: Commit
    R->>DB: Poll unpublished outbox rows
    R->>K: Publish(key=order_id, event)
    K-->>R: Ack (all in-sync replicas)
    R->>DB: Mark outbox row published
    K-->>F: Deliver event (consumer group, per-partition order)
    F->>F: Process (idempotent on event_id)
    F-->>K: Commit offset
```

### 3.2 Fallback path — Webhook

```mermaid
sequenceDiagram
    participant O as Order Service
    participant CB as Circuit Breaker
    participant F as Fulfillment Service
    participant DLQ as Dead Letter Store

    O->>CB: Attempt Kafka publish
    CB--xO: Publish fails / breaker already open
    O->>F: POST /v1/webhooks/order-fulfillment-events<br/>(X-Webhook-Signature, X-Webhook-Timestamp)
    alt 2xx
        F-->>O: 202 Accepted
    else 5xx / timeout
        F--xO: Failure
        O->>O: Retry with exponential backoff (bounded attempts)
        O->>DLQ: Exhausted retries → dead-letter for manual replay
    end
```

---

## 4. Architecture Decision Record

*Delegated to the `architecture-decision-records` skill, using its Standard MADR template (the decision has real trade-offs and three genuine options, which the skill's own complexity table maps to MADR rather than the lightweight or Y-statement formats).*

```markdown
# ADR-0001: Event Transport for Order → Fulfillment Integration

## Status

Accepted

## Context

The Order Service needs to notify the Fulfillment Service of order lifecycle events
(placed, paid, cancelled, refunded) so fulfillment can allocate stock, generate pick
lists, and trigger shipping. Both services are independently deployable Go
microservices with separate datastores — this is a cross-service integration, not an
in-process call.

Order volume is bursty around promotions. Fulfillment discrepancies need to be
auditable after the fact. Within the next 1-2 quarters, additional consumers
(analytics, notifications, billing) are expected to want the same event stream.

## Decision Drivers

- **Must support at-least-once delivery** — a dropped `order.cancelled` event means
  fulfillment ships an order that should have been stopped.
- **Must preserve per-order ordering** — processing `order.paid` after
  `order.cancelled` for the same order is a correctness bug, not a cosmetic issue.
- **Must not let a slow/down consumer backpressure the Order Service's write path** —
  placing an order must not block on fulfillment's availability.
- **Should support multi-consumer fan-out** without the Order Service knowing the
  consumer list in advance.
- **Should support replay/audit** for reconciling fulfillment discrepancies.
- **Team familiarity / operability** — whichever option is chosen has to be operable
  by the current team without a dedicated platform team.

## Considered Options

### Option 1: Kafka only

- **Pros**: durable log with configurable retention (replay/audit for free);
  partition-by-`order_id` gives per-order ordering; consumer groups give fan-out
  without producer changes; decouples producer availability from consumer
  availability; battle-tested backpressure handling (consumer pulls at its own pace).
- **Cons**: requires operating (or paying for a managed) Kafka cluster; adds a
  consumer-group/rebalancing failure mode the team has to understand; if the broker
  itself is down or unreachable (network partition, cluster maintenance), the Order
  Service has no fallback and either blocks or drops the event.

### Option 2: Webhook only

- **Pros**: simplest possible integration — one HTTP endpoint, no broker to run;
  trivial to onboard a new, low-volume consumer (e.g., a partner integration) that
  can't run a Kafka consumer; failure is visible synchronously (non-2xx / timeout).
- **Cons**: no ordering guarantee across concurrent HTTP calls without extra work on
  both sides; no replay — once a delivery attempt is exhausted, the event is gone
  unless the sender persists it separately; fan-out to N consumers means N
  independent HTTP integrations, each with its own retry/backoff/DLQ logic living in
  the Order Service; a slow consumer directly threatens the producer's retry queue
  and, if called synchronously from the request path, its latency.

### Option 3: Kafka primary, webhook fallback (chosen)

- **Pros**: gets Option 1's durability, ordering, replay, and fan-out for the
  steady-state path; adds a narrow, well-scoped escape hatch for the one failure mode
  Option 1 can't cover on its own — the broker itself being unreachable — so a Kafka
  outage doesn't silently stall fulfillment.
- **Cons**: two code paths to maintain instead of one; the fallback path reintroduces
  Option 2's ordering weakness for whatever traffic flows through it, which has to be
  handled explicitly (idempotency keys, sequence numbers) rather than assumed away.

## Decision

We will use **Option 3: Kafka as the primary transport, with a direct HTTP webhook
as a bounded fallback**.

Implementation shape:
- Order Service writes events to an **outbox table in the same DB transaction** as
  the order state change, then a relay process publishes to the
  `order.fulfillment.events` Kafka topic, partitioned by `order_id`.
- A **circuit breaker** around the Kafka publish step: after Kafka publish attempts
  fail past a threshold (broker unreachable, not a single transient error), the
  Order Service falls back to a **direct HTTP POST** to the Fulfillment Service's
  webhook receiver, so fulfillment isn't stalled behind a broker outage.
- The webhook path is a **fallback, not a load-balanced alternative** — it does not
  carry traffic under normal operation, which keeps its ordering weakness confined
  to a rare, bounded window instead of being a standing design constraint.

## Rationale

Kafka wins on every "must have" driver: at-least-once, per-order ordering via
partition key, and consumer-driven pacing that keeps a slow Fulfillment Service from
ever blocking the Order Service's write path. Webhook-only fails the ordering and
replay drivers outright and pushes fan-out complexity into the Order Service.

Kafka-only was rejected as the *sole* transport because its one real failure mode —
the broker being unreachable — has no graceful degradation without a fallback, and
"block order placement on a message broker" is not acceptable. The webhook fallback
buys graceful degradation for that specific scenario without inheriting webhook's
weaknesses everywhere, because it only carries traffic when Kafka is already down.

## Consequences

### Positive

- Steady-state path gets durability, replay, ordering, and fan-out for future
  consumers without re-deriving them per consumer.
- A Kafka outage degrades to "events flow via webhook, no ordering guarantee for
  that window" instead of "order placement fails" or "fulfillment silently misses
  events."
- The outbox pattern means an Order Service crash between DB commit and Kafka
  publish cannot lose an event — the relay retries from the outbox table.

### Negative

- Operating a Kafka cluster (or paying for/administering a managed one) is new
  operational surface for the team: partition rebalancing, consumer lag monitoring,
  broker upgrades.
- Two delivery code paths exist; the fallback path must be tested and kept working
  even though it rarely carries production traffic — untested failure paths tend to
  fail when finally exercised.
- The webhook fallback path can deliver events out of order or more than once
  relative to Kafka's guarantees; Fulfillment Service must treat every inbound event
  (from either path) as **not** inherently ordered and **not** inherently unique —
  see the API contract's idempotency-key and sequence-number fields.

### Risks

- **Risk**: Team has no current Kafka operating experience (see Assumption 6 in the
  covering document). **Mitigation**: start with a managed offering (Confluent
  Cloud / MSK Serverless) to avoid owning broker operations before committing to
  self-hosted Kafka.
- **Risk**: Fallback path is rarely exercised and could silently rot (schema drift,
  expired credentials). **Mitigation**: exercise the fallback path in a scheduled
  chaos/game-day test, not just at incident time.
- **Risk**: Consumers other than Fulfillment Service eventually need the webhook
  fallback too, multiplying the N-consumer problem Option 2 was rejected for.
  **Mitigation**: keep the fallback scoped to Fulfillment Service only; new
  consumers get a Kafka consumer group, not a webhook.

## Implementation Notes

- Topic: `order.fulfillment.events`, partition key = `order_id`, retention sized for
  the audit/replay window fulfillment reconciliation needs.
- Circuit breaker trips on sustained publish failure (e.g., N consecutive failures or
  broker connection error), not on a single transient timeout.
- Webhook receiver contract is specified separately — see the OpenAPI spec delegated
  to the `openapi-spec-generation` skill.
- Every event, on either path, carries an `event_id` (UUID) for idempotency and a
  monotonic `sequence_number` per `order_id` so Fulfillment Service can detect
  out-of-order delivery on the fallback path and reorder or reject accordingly.

## Related Decisions

- None yet — this is the first ADR for the Order → Fulfillment integration.
```

---

## 5. API Contract — Webhook Fallback Path

*Delegated to the `openapi-spec-generation` skill, using its design-first skeleton template (this is a new contract, no existing implementation to reverse-engineer from) as the structural starting point, customized for the domain and for HMAC-signed webhook delivery.*

```yaml
openapi: 3.1.0
info:
  title: Fulfillment Webhook Receiver API
  version: 1.0.0
  description: >
    Fallback delivery path for order-fulfillment events, used by the Order Service
    when the primary Kafka transport (topic `order.fulfillment.events`) is
    unavailable (circuit breaker open). Not a load-balanced alternative to Kafka —
    this endpoint carries traffic only during Kafka outages, so callers and
    receivers must both treat delivery as out-of-order-capable and duplicate-capable.

servers:
  - url: https://fulfillment.internal.example.com/v1
    description: Production (internal network only, not public internet)
  - url: http://localhost:8081/v1
    description: Local development

paths:
  /webhooks/order-fulfillment-events:
    post:
      operationId: receiveOrderFulfillmentEvent
      summary: Receive a single order-fulfillment event via the Kafka fallback path
      tags: [Webhooks]
      security:
        - webhookSignature: []
      parameters:
        - $ref: "#/components/parameters/WebhookSignatureHeader"
        - $ref: "#/components/parameters/WebhookTimestampHeader"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/OrderFulfillmentEvent"
            examples:
              orderCancelled:
                value:
                  eventId: "018f1a3e-2c4b-7c9a-9b1e-4b5a6c7d8e9f"
                  eventType: "order.cancelled"
                  orderId: "ord_9f8e7d6c5b4a"
                  sequenceNumber: 3
                  occurredAt: "2026-08-16T14:32:05.123Z"
                  deliveryAttempt: 1
                  payload:
                    status: "cancelled"
                    reason: "customer_requested"
      responses:
        "202":
          description: >
            Event accepted for processing. Returned both for a new event and for a
            duplicate `eventId` already processed (idempotent no-op) — callers must
            not distinguish "new" from "duplicate" from the response alone.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/WebhookAck"
        "400":
          description: Malformed request body (schema validation failure).
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
        "401":
          description: >
            Missing or invalid HMAC signature, or timestamp outside the allowed
            skew window (replay protection).
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
        "422":
          description: >
            Well-formed request that fails business validation (e.g., unknown
            `orderId`, `eventType` not in the accepted enum).
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
        "429":
          description: >
            Receiver applying backpressure. Sender must honor `Retry-After` and
            back off — this response exists specifically because the webhook path
            has no consumer-driven pacing the way Kafka does.
          headers:
            Retry-After:
              schema:
                type: integer
                description: Seconds to wait before retrying.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
        "5XX":
          description: >
            Receiver failure. Sender retries with exponential backoff up to its
            configured attempt budget, then dead-letters the event for manual
            replay — see ADR-0001, Implementation Notes.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"

components:
  parameters:
    WebhookSignatureHeader:
      name: X-Webhook-Signature
      in: header
      required: true
      description: >
        `sha256=<hex>` — HMAC-SHA256 over `{X-Webhook-Timestamp}.{raw request body}`
        using the shared secret provisioned for the Order Service. OpenAPI has no
        native HMAC construct; this is documented behavior enforced by the
        `webhookSignature` security scheme below.
      schema:
        type: string
        pattern: "^sha256=[0-9a-f]{64}$"

    WebhookTimestampHeader:
      name: X-Webhook-Timestamp
      in: header
      required: true
      description: >
        Unix epoch milliseconds when the request was signed. Receiver rejects
        (401) requests where `abs(now - timestamp) > 300000` (5 minute skew) to
        bound replay-attack exposure.
      schema:
        type: integer
        format: int64

  schemas:
    OrderFulfillmentEvent:
      type: object
      required: [eventId, eventType, orderId, sequenceNumber, occurredAt, deliveryAttempt, payload]
      properties:
        eventId:
          type: string
          format: uuid
          description: >
            Idempotency key. Receiver must persist processed `eventId`s (or a
            bounded recent window of them) and treat a repeat as a no-op returning
            202, not reprocess it.
        eventType:
          type: string
          enum: [order.placed, order.paid, order.cancelled, order.refunded, order.fulfilled]
        orderId:
          type: string
          minLength: 1
        sequenceNumber:
          type: integer
          format: int64
          description: >
            Monotonically increasing per `orderId`, assigned by the Order Service
            at write time. The webhook path has no cross-request ordering
            guarantee (unlike a Kafka partition), so the receiver uses this field
            to detect and handle out-of-order delivery — e.g., buffering or
            rejecting an event whose `sequenceNumber` implies a gap.
        occurredAt:
          type: string
          format: date-time
          description: When the underlying order state change happened, not when the webhook was sent.
        deliveryAttempt:
          type: integer
          minimum: 1
          description: Which retry attempt this is, for receiver-side observability.
        payload:
          type: object
          description: Event-type-specific fields.
          properties:
            status:
              type: string
            reason:
              type: string
          additionalProperties: true

    WebhookAck:
      type: object
      required: [eventId, status]
      properties:
        eventId:
          type: string
          format: uuid
        status:
          type: string
          enum: [accepted, duplicate]

    Error:
      type: object
      required: [code, message]
      properties:
        code:
          type: string
          enum: [invalid_signature, timestamp_skew, validation_failed, unknown_order, rate_limited, internal_error]
        message:
          type: string

  securitySchemes:
    webhookSignature:
      type: apiKey
      in: header
      name: X-Webhook-Signature
      description: >
        Not a bearer/API-key credential in the usual sense — this scheme
        documents that the request MUST carry a valid HMAC-SHA256 signature (see
        the `X-Webhook-Signature` and `X-Webhook-Timestamp` parameter
        descriptions for the exact construction). OpenAPI 3.1 has no first-class
        HMAC security scheme; `apiKey` is the closest structural fit and the
        verification algorithm is captured in prose, not machine-checkable by
        the spec alone.
```

### Retry / idempotency semantics (sender and receiver contract)

- **Sender (Order Service)**: exponential backoff (e.g., 1s, 2s, 4s, 8s, capped),
  bounded attempt count (e.g., 5), honors `Retry-After` on 429. Exhausted retries →
  dead-letter for manual replay, per ADR-0001.
- **Receiver (Fulfillment Service)**: `eventId` is the idempotency key — persist
  processed IDs (bounded window, e.g., 7 days) and return `202 {status: duplicate}`
  for a repeat rather than reprocessing. `sequenceNumber` is a per-`orderId` gap
  detector, not a substitute for the idempotency key.
- Both sides must assume the webhook path can deliver **out of order** and **more
  than once** — this is the explicit trade-off accepted in ADR-0001 for a path that
  only exists to degrade gracefully during a Kafka outage.

---

## 6. NFR Coverage

What this design does and doesn't satisfy, against the assumptions in Section 1:

- **At-least-once delivery**: Satisfied on both paths — outbox pattern + Kafka ack on
  the primary path, retry-to-dead-letter on the fallback path.
- **Per-order ordering**: Satisfied on the primary path (partition key = `order_id`).
  **Not guaranteed** on the fallback path — mitigated, not eliminated, via
  `sequenceNumber` gap detection. This is an accepted trade-off, not an oversight.
- **Fan-out to future consumers**: Satisfied via Kafka consumer groups. **Not
  satisfied** by the webhook path — the fallback is intentionally scoped to
  Fulfillment Service only (see ADR-0001 risk mitigation); a new consumer needing a
  fallback delivery path is a new ADR, not an extension of this one.
- **Producer never blocked by consumer availability**: Satisfied — Kafka decouples
  producer/consumer pacing; the webhook fallback is triggered by a circuit breaker on
  the *broker*, not by Fulfillment Service's availability, so a slow-but-up
  Fulfillment Service applies backpressure via 429, not by blocking the Order
  Service's request path.
- **Audit/replay**: Satisfied for the primary path (Kafka retention). **Not
  satisfied** for events delivered solely via the fallback path beyond whatever the
  receiver persists — flagged as a gap; if fallback-path audit depth needs to match
  Kafka's, the receiver's dead-letter/processed-event store needs an explicit
  retention policy, which is not yet specified.
- **Team operability**: Conditionally satisfied — contingent on Assumption 6 (Kafka
  operating experience or a managed offering). Flagged as the ADR's top risk with an
  explicit mitigation (start managed, not self-hosted).
