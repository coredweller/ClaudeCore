# ADR-001: Order-Fulfillment Event Transport — Kafka (Primary) vs Webhook (Fallback)

**Status:** Accepted
**Date:** 2026-08-16
**Deciders:** Order Service team, Fulfillment Service team
**Scope:** Transport for order-fulfillment domain events between two Go microservices (Order Service → Fulfillment Service, and any future consumers)

---

## Assumptions

Your request frames webhook as "the fallback path," which tells me the primary transport is meant to be something else — almost certainly Kafka, given the two options named. I'm proceeding on that reading. Specific assumptions I'm making to fill gaps you didn't specify:

1. Events in scope: `order.fulfillment.requested`, `order.fulfillment.shipped`, `order.fulfillment.cancelled`, `order.fulfillment.failed` — domain events raised by the Order Service and consumed by the Fulfillment Service.
2. Both services are Go, per this repo's stack conventions (chi v5, pgx/v5, slog, golang-migrate).
3. At-least-once delivery is a hard requirement — a lost fulfillment event means an unshipped or double-shipped order. This is non-negotiable for a commerce domain.
4. Within 6–12 months, at least one more consumer (notifications, inventory, analytics/reporting) will need the same event stream. I'm treating this as likely, not certain.
5. No message broker exists in the stack today — this is a greenfield infrastructure decision, not "we already run Kafka elsewhere."
6. Throughput is moderate: tens to low hundreds of events/sec sustained, bursting higher during sales events — not web-scale (millions/sec).
7. The team can either operate a small Kafka cluster or use a managed offering (Confluent Cloud, AWS MSK, Redpanda Cloud) — i.e., Kafka is operationally viable, not something ruled out by team size.
8. The webhook fallback exists for two concrete reasons, not vague resilience theater: (a) graceful degradation when Kafka is unreachable, and (b) onboarding consumers that can't or won't run a Kafka client (external partners, a serverless job, a low-volume internal tool).

If assumption 6 or 7 is wrong — e.g., this really is just two services forever, low volume, no ops budget — the recommendation flips. See "When This Decision Should Be Revisited" below. Correct me now if any of these are off; otherwise I'm proceeding on this basis.

---

## Context

The Order Service needs to notify the Fulfillment Service (and, later, other consumers) when an order changes state in ways that require fulfillment action: created/paid, fulfillment requested, shipped, cancelled, failed. Two transports are on the table:

- **Kafka**: a durable, partitioned, replayable event log with pub/sub semantics.
- **Webhook**: the Order Service makes a direct HTTP POST to a URL the Fulfillment Service exposes.

## Decision Drivers

| Driver | Why it matters here |
|---|---|
| No event loss | Missed fulfillment event = order never ships, or ships twice. Direct revenue/customer-trust impact. |
| Ordering per order | Fulfillment state machine (requested → picked → packed → shipped) breaks if events for the same order arrive out of sequence. |
| Replay / audit | Commerce systems routinely need to replay events after a bug fix or reconstruct history for a support/finance dispute. |
| Fan-out | More consumers are plausible; re-plumbing point-to-point HTTP calls for every new consumer doesn't scale organizationally. |
| Operational cost | A cluster (or managed service) is a real ongoing cost — money and cognitive load — that has to be justified, not assumed. |
| Coupling / availability | Point-to-point HTTP means the sender is blocked (or must queue) if the receiver is down; a broker decouples that. |
| Time-to-first-version | Webhook is buildable in a day; Kafka needs infra provisioning, topic/ACL setup, schema registry, and monitoring before the first event flows. |

## Options Considered

### Option A — Webhook only
Order Service POSTs directly to a Fulfillment Service endpoint on every state change.

- ✅ Simplest possible implementation; no new infra.
- ❌ No ordering guarantee under retries (a retried older event can land after a newer one).
- ❌ No replay — once delivered (or exhausted), the event is gone unless the receiver stores it.
- ❌ Every new consumer means the Order Service adds another outbound call, another retry policy, another failure mode to manage. Fan-out logic creeps into the producer.
- ❌ Sender and receiver are temporally coupled: if Fulfillment Service is down for a deploy, events must be buffered and retried by the producer itself (essentially reimplementing a queue, badly).

### Option B — Kafka only
All order-fulfillment events flow through a Kafka topic; Fulfillment Service (and future consumers) subscribe via consumer groups.

- ✅ Ordering per partition (keyed by `orderId`), replay via offset reset, natural fan-out to N consumers, decoupled producer/consumer availability.
- ❌ Single point of failure for *all* delivery — if the cluster or the client library has an incident, nothing moves, including to consumers who'd otherwise be fine with a simple HTTP call.
- ❌ Doesn't fit external or low-trust consumers (a partner integration isn't getting a Kafka client and cluster credentials).
- ❌ Full infra lift on day one for what starts as a two-service integration.

### Option C — Kafka primary, Webhook fallback (chosen)
Kafka is the default transport. A webhook path exists for two specific, bounded cases: (1) automatic degraded-mode delivery when Kafka is unreachable, gated by a circuit breaker, and (2) an explicit subscription mechanism for consumers that can't run a Kafka client.

- ✅ Gets ordering, replay, and fan-out where it matters (internal consumers, the common case).
- ✅ Gets resilience and low-friction onboarding where Kafka is the wrong tool (external/lightweight consumers, and graceful degradation during a Kafka incident).
- ❌ Two code paths to build, test, and keep behaviorally consistent (mitigated below by a shared canonical event schema).
- ❌ More moving parts than either option alone — justified only because the two paths solve genuinely different problems, not because "more resilience is always better" (see Decision Drivers — this isn't speculative flexibility, it's driven by drivers 1, 3, and 4 above).

## Comparison Matrix

| Dimension | Kafka | Webhook |
|---|---|---|
| Delivery guarantee | At-least-once, broker-durable | At-least-once *if* sender implements retry + persistent queue; otherwise best-effort |
| Ordering | Per-partition (key by `orderId`) | Not guaranteed under retries; needs app-level sequence check |
| Replay | Native (offset reset, configurable retention) | None, unless explicitly built (event store table) |
| Fan-out to N consumers | Native (consumer groups) | Linear — one HTTP call + retry policy per consumer |
| Coupling | Producer/consumer decoupled by broker | Producer blocked/queuing if consumer is down |
| External/partner consumers | Poor fit (client, credentials, network access) | Good fit (standard HTTP + signature) |
| Time to first working version | Days (infra + topic + schema registry + monitoring) | Hours |
| Ongoing ops cost | Cluster or managed-service bill + monitoring + upgrades | Near zero infra; retry/DLQ logic lives in app code |
| Typical added latency (same DC) | ~5–20ms produce + consumer poll interval | ~10–50ms direct call, no poll interval |
| Failure blast radius | Cluster incident affects all consumers | One consumer's outage affects only that consumer's calls |

## Decision

**Kafka is the primary transport** for order-fulfillment events between internal consumers. **A webhook path is defined as a documented fallback and secondary delivery channel** — not a parallel, independently-designed system — sharing the same canonical event schema as the Kafka payload.

Fallback triggers, specifically:
1. Kafka produce fails or a circuit breaker (open after N consecutive broker errors / timeout) trips — the Order Service's outbox relay switches to webhook delivery for any subscriber registered to receive it, and logs/alerts on the degraded state.
2. A consumer is explicitly registered as webhook-only (e.g., an external partner, a low-volume internal tool that doesn't warrant a Kafka client) via a subscription record — this consumer never sees Kafka at all.

This is not "build both because more is safer." It's built because driver 4 (fan-out to consumers that can't or shouldn't run Kafka clients) and driver 6 (availability decoupling) are real, separately-justified requirements — Kafka alone doesn't satisfy either.

## Consequences

### Positive
- Internal consumers get ordering, replay, and cheap fan-out without re-plumbing point-to-point calls for each new one.
- A Kafka incident degrades to slower, unordered delivery instead of total data loss — events aren't silently dropped.
- External/lightweight consumers get a normal HTTP integration instead of being forced onto Kafka.

### Negative / Risks
- Two delivery code paths must both be tested and kept in sync with the canonical event schema. **Mitigation:** one shared Go struct/schema for the event envelope, serialized to both the Kafka value and the webhook body; contract tests assert both serializations match the schema.
- Webhook path has weaker ordering guarantees than Kafka. **Mitigation:** every event carries `orderId` + a monotonic `sequence` number; the Fulfillment Service's state machine rejects/reorders out-of-sequence transitions rather than assuming delivery order (documented below).
- Running Kafka for what starts as a two-service integration is real, non-trivial cost. **Mitigation:** use a managed service (Confluent Cloud / MSK / Redpanda Cloud) rather than self-hosting initially, to avoid absorbing cluster-ops cost before it's justified by consumer count.
- Circuit-breaker logic (Kafka up/down detection) is itself a new failure mode to get wrong (e.g., flapping). **Mitigation:** conservative trip thresholds (N consecutive failures over a rolling window, not single-failure trip) and a manual override to force fallback mode during planned Kafka maintenance.

## When This Decision Should Be Revisited

This recommendation is not unconditional. Revisit if:
- Assumption 4 is wrong and there is, with confidence, never going to be a third consumer — the fan-out and replay arguments for Kafka weaken substantially, and a webhook-primary design with a transactional outbox and a persisted event log (for the replay need alone) may be simpler and cheaper.
- Assumption 6/7 is wrong and there's no realistic path to operating or paying for even a managed Kafka offering — don't build Kafka you can't operate; go webhook-primary and revisit when that constraint lifts.
- Sustained throughput is discovered to be very low (single-digit events/sec) and no other bounded context in the org has a use for a shared event bus — the infra cost isn't justified by this integration alone.

## Architecture Overview

```mermaid
flowchart LR
    subgraph Order Service
        OS[Order Service] --> OB[(Outbox Table)]
        OB --> REL[Outbox Relay]
    end

    REL -->|primary| KAFKA[(Kafka topic:\norder.fulfillment.v1)]
    REL -->|fallback, circuit breaker open\nor webhook-only subscriber| WH[Webhook Delivery]

    KAFKA --> FS1[Fulfillment Service\nconsumer group]
    KAFKA --> FUTURE[Future consumers:\nnotifications, inventory,\nanalytics]

    WH -->|POST /v1/webhooks/order-events| FS2[Fulfillment Service\nwebhook endpoint]
    WH -->|POST, signed| EXT[External/partner\nconsumer]

    FS1 -.same handler/idempotency store.- FS2
```

The Order Service writes to an outbox table in the same DB transaction as the order-state change (transactional outbox pattern — avoids the classic "wrote to DB, crashed before publishing" gap). A relay process reads the outbox and publishes to Kafka by default, falling back to webhook per the trigger conditions above.

---

## Canonical Event Schema

Used verbatim as the Kafka message value and as the webhook request body — this is what keeps the two paths from drifting apart.

```json
{
  "eventId": "b3f1c2a4-6e2a-4b1e-9c3d-1a2b3c4d5e6f",
  "eventType": "order.fulfillment.shipped",
  "version": 1,
  "orderId": "8f14e45f-ceea-467e-adde-1234567890ab",
  "sequence": 4,
  "occurredAt": "2026-08-16T14:32:05Z",
  "data": {
    "carrier": "ups",
    "trackingNumber": "1Z999AA10123456784",
    "shippedItems": [
      { "sku": "SKU-1001", "quantity": 2 }
    ]
  }
}
```

| Field | Type | Notes |
|---|---|---|
| `eventId` | UUIDv4 | Unique per event instance; the idempotency key. |
| `eventType` | string | Dot-namespaced: `order.fulfillment.{requested\|shipped\|cancelled\|failed}`. |
| `version` | int | Schema version of the `data` payload for this `eventType`. Additive-only within a version. |
| `orderId` | UUIDv4 | Partition key on Kafka; correlation key on webhook. |
| `sequence` | int | Monotonically increasing per `orderId`, assigned by the Order Service. Used by consumers to detect out-of-order delivery. |
| `occurredAt` | RFC3339 UTC | Business event time, not delivery time. |
| `data` | object | Event-type-specific payload. |

## Kafka Path (Primary) — Design Notes

- **Topic:** `order.fulfillment.v1`, 12 partitions, replication factor 3.
- **Partition key:** `orderId` — guarantees all events for one order land in the same partition and are read in order by a given consumer.
- **Producer:** `acks=all`, idempotent producer enabled (`enable.idempotence=true`) to avoid duplicate writes on retry.
- **Consumer:** manual offset commit, committed only after the handler completes and is idempotent (dedupe on `eventId`, same store used by the webhook path).
- **Retention:** 7 days — long enough to replay after a bug fix or reprocess a support incident, short enough to keep storage cost bounded at the assumed volume.
- **Schema evolution:** JSON Schema (or Avro if a schema registry is already planned) validated at produce time; consumers reject unknown `version` values for a given `eventType` rather than guessing.

## Webhook Fallback Path — API Contract

### When it's used
1. Kafka circuit breaker open (N ≥ 5 consecutive produce failures within 30s), automatically, for any subscriber capable of receiving webhooks.
2. Consumer registered with `deliveryMode: webhook` in the subscription registry — used regardless of Kafka health.

### Endpoint

```
POST /v1/webhooks/order-events
Host: <consumer-provided base URL, e.g. fulfillment.internal or partner's registered URL>
```

One event per request — no batching, to keep retry semantics simple (a batch failure shouldn't force redelivery of already-processed events in the same batch).

### Request Headers

| Header | Example | Purpose |
|---|---|---|
| `Content-Type` | `application/json` | |
| `X-Event-Id` | `b3f1c2a4-...` | Idempotency key — mirrors `eventId` in the body. |
| `X-Event-Type` | `order.fulfillment.shipped` | Lets the receiver route/filter without parsing the body first. |
| `X-Event-Timestamp` | `2026-08-16T14:32:05Z` | Mirrors `occurredAt`. |
| `X-Delivery-Attempt` | `1` | Increments on each retry; receivers can use it for logging/alerting on high attempt counts. |
| `X-Webhook-Subscription-Id` | `sub_9f2a...` | Identifies which registered subscription this delivery belongs to (supports multiple registered consumers with different secrets/URLs). |
| `X-Signature` | `sha256=6f1e...` | HMAC-SHA256 of the raw request body, using the subscription's shared secret. |
| `X-Signature-Key-Id` | `key_2026_08` | Identifies which secret version signed the request, so secrets can be rotated without a hard cutover. |

### Request Body
The canonical event schema above, sent as-is.

### Response Contract

| Status | Meaning | Sender behavior |
|---|---|---|
| `200` / `202` | Accepted | Stop — success. |
| `409` | Already processed (duplicate `eventId`) | Stop — treated as success, not an error. |
| `400` / `422` | Malformed payload / schema violation | Stop retrying immediately — route to DLQ, alert. Retrying a malformed request cannot succeed. |
| `401` / `403` | Signature invalid / unauthorized | Stop retrying immediately — security alert, not a transient issue. |
| `5xx` or timeout (> 5s) | Transient failure | Retry per backoff schedule below. |

The receiver must respond within 5 seconds; the sender treats a non-response as a `5xx`-equivalent transient failure.

### Retry & Backoff

Exponential backoff with jitter: `1s, 5s, 30s, 2m, 10m, 30m, 2h, 6h` (8 attempts, ~9h total window). After the final attempt fails, the event moves to the dead-letter store.

### Idempotency

The receiver persists processed `eventId`s (DB table or Redis with a 7-day TTL, matching Kafka retention so both paths have comparable replay windows) and short-circuits to `409` on a repeat — this is the same dedupe store used by the Kafka consumer handler, since both paths can, in theory, deliver the same event (e.g., Kafka recovers mid-fallback and both paths fire).

### Ordering Caveat (explicit limitation vs. Kafka)

Webhook delivery does **not** guarantee order — a retried older event can arrive after a newer one. The receiver must check `sequence` per `orderId`: if an incoming event's `sequence` is not exactly `lastProcessedSequence + 1`, hold it in a short-lived out-of-order buffer (keyed by `orderId`) rather than applying it, and re-check when the missing predecessor arrives or a timeout (e.g., 2 minutes) elapses, at which point it's escalated to the DLQ for manual review rather than silently applied out of order.

### Dead-Letter Handling & Replay

Failed-after-final-attempt events go to a `webhook_dead_letters` table (`eventId`, full payload, `lastError`, `attemptCount`, `firstAttemptAt`, `lastAttemptAt`). An alert fires on insert. Manual replay:

```
POST /v1/webhooks/order-events/replay/{eventId}
```

Re-delivers the stored payload through the same signing/retry pipeline, attempt counter reset.

### Versioning

- URI is versioned (`/v1/...`) for transport-contract changes (headers, response codes).
- Payload `version` field is versioned independently for `data` schema changes per `eventType`.
- Breaking transport changes require a new URI version; consumers negotiate via their subscription record.

### Security
- HMAC-SHA256 signature required on every request; receivers reject unsigned or mismatched-signature requests with `401` before touching the body.
- Secrets are per-subscription, rotatable via `X-Signature-Key-Id` (old and new key both valid during a rotation window).
- For internal consumers, mTLS between services is layered on top of HMAC, not a replacement for it (defense in depth — HMAC also protects against a compromised intermediate proxy).
- External/partner subscriptions are additionally IP-allowlisted where the partner can provide stable egress IPs.

### Sequence Diagram — Fallback Delivery

```mermaid
sequenceDiagram
    participant OS as Order Service
    participant OB as Outbox Relay
    participant K as Kafka
    participant FS as Fulfillment Service
    participant DLQ as Dead-Letter Store

    OS->>OB: order.fulfillment.shipped (outbox row)
    OB->>K: produce(event)
    K--xOB: timeout / broker error (x5)
    Note over OB: circuit breaker opens
    OB->>FS: POST /v1/webhooks/order-events (attempt 1)
    FS--xOB: 503 (deploy in progress)
    Note over OB: backoff 1s
    OB->>FS: POST /v1/webhooks/order-events (attempt 2)
    FS-->>OB: 200 accepted
    Note over FS: dedupe store records eventId
```

### Example — Successful Delivery

```
POST /v1/webhooks/order-events HTTP/1.1
Content-Type: application/json
X-Event-Id: b3f1c2a4-6e2a-4b1e-9c3d-1a2b3c4d5e6f
X-Event-Type: order.fulfillment.shipped
X-Event-Timestamp: 2026-08-16T14:32:05Z
X-Delivery-Attempt: 1
X-Webhook-Subscription-Id: sub_9f2a1c
X-Signature: sha256=6f1e0a...
X-Signature-Key-Id: key_2026_08

{
  "eventId": "b3f1c2a4-6e2a-4b1e-9c3d-1a2b3c4d5e6f",
  "eventType": "order.fulfillment.shipped",
  "version": 1,
  "orderId": "8f14e45f-ceea-467e-adde-1234567890ab",
  "sequence": 4,
  "occurredAt": "2026-08-16T14:32:05Z",
  "data": {
    "carrier": "ups",
    "trackingNumber": "1Z999AA10123456784",
    "shippedItems": [{ "sku": "SKU-1001", "quantity": 2 }]
  }
}
```

```
HTTP/1.1 200 OK
Content-Type: application/json

{ "status": "accepted", "eventId": "b3f1c2a4-6e2a-4b1e-9c3d-1a2b3c4d5e6f" }
```

### Example — Duplicate (idempotent no-op)

```
HTTP/1.1 409 Conflict
Content-Type: application/json

{ "status": "already_processed", "eventId": "b3f1c2a4-6e2a-4b1e-9c3d-1a2b3c4d5e6f" }
```

### Minimal OpenAPI Fragment

```yaml
openapi: 3.1.0
info:
  title: Fulfillment Service — Order Events Webhook
  version: "1.0"
paths:
  /v1/webhooks/order-events:
    post:
      summary: Receive an order-fulfillment event (Kafka fallback / webhook-only subscribers)
      parameters:
        - in: header
          name: X-Event-Id
          required: true
          schema: { type: string, format: uuid }
        - in: header
          name: X-Signature
          required: true
          schema: { type: string }
        - in: header
          name: X-Signature-Key-Id
          required: true
          schema: { type: string }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/OrderFulfillmentEvent'
      responses:
        '200': { description: Accepted }
        '409': { description: Duplicate — already processed }
        '400': { description: Malformed payload — not retried }
        '401': { description: Invalid signature — not retried }
        '5XX': { description: Transient failure — will be retried }
  /v1/webhooks/order-events/replay/{eventId}:
    post:
      summary: Manually replay a dead-lettered event
      parameters:
        - in: path
          name: eventId
          required: true
          schema: { type: string, format: uuid }
      responses:
        '202': { description: Replay queued }
        '404': { description: No dead-lettered event with this id }
components:
  schemas:
    OrderFulfillmentEvent:
      type: object
      required: [eventId, eventType, version, orderId, sequence, occurredAt, data]
      properties:
        eventId: { type: string, format: uuid }
        eventType:
          type: string
          enum:
            - order.fulfillment.requested
            - order.fulfillment.shipped
            - order.fulfillment.cancelled
            - order.fulfillment.failed
        version: { type: integer, minimum: 1 }
        orderId: { type: string, format: uuid }
        sequence: { type: integer, minimum: 0 }
        occurredAt: { type: string, format: date-time }
        data: { type: object }
```

---

## Rollout Plan

1. Stand up managed Kafka (not self-hosted) and the `order.fulfillment.v1` topic; wire the Order Service outbox relay to produce to it.
2. Build the Fulfillment Service Kafka consumer with the shared idempotency store first — this is the path that carries production traffic day one.
3. Build the webhook endpoint and circuit breaker second, and validate it by intentionally blocking Kafka access in a staging environment to confirm fallback actually triggers and delivers.
4. Load-test the fallback path in isolation — it will be exercised rarely, which is exactly the kind of code path that rots silently. Add a scheduled synthetic check that exercises it monthly even when Kafka is healthy.
5. Only add a third consumer via webhook-only subscription once an actual candidate exists — don't pre-build partner onboarding tooling speculatively.

## Open Questions

- Confirm actual expected throughput and consumer count — the Kafka-primary call is driven by those assumptions (see "Assumptions" and "When This Decision Should Be Revisited").
- Confirm whether a managed Kafka offering is acceptable from a security/compliance standpoint, or whether self-hosting is required — changes the ops-cost side of the tradeoff materially.
- Confirm retention requirement (7 days assumed) against any actual audit/replay SLA the business has committed to.
