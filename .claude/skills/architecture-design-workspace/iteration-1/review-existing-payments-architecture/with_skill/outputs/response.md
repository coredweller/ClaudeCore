# Architecture Review: Payments Flow (Node.js → Stripe → Postgres)

## Assumptions I'm making

No code or NFRs were provided, so I'm reviewing the design as you described it: a single Node.js service that (1) receives a charge request, (2) calls Stripe to create/confirm a charge, and (3) writes a transaction record to Postgres. Specifically I'm assuming:

1. **Charge flow today** is roughly: validate request → call Stripe (`charges.create` or `paymentIntents.create/confirm`) → on response, write one row to a `transactions` table in Postgres → return result to caller. (If Postgres is written *before* the Stripe call instead, the failure analysis below still applies, just mirrored — see the note under Gap 1.)
2. There's **no queue, outbox table, or webhook consumer** in the flow as described — the user didn't mention one, and "calls out to Stripe... and writes... to Postgres" reads as a direct, synchronous two-step process.
3. This is a **synchronous request/response API** (a client is waiting on the result), not a batch/offline job.
4. "Scale it" means more concurrent traffic, not a change in payment methods or currencies.

Correct me if any of these are wrong — the failure analysis changes if there's already a webhook handler or queue you didn't mention.

---

## Current Architecture, Restated

### System context

```mermaid
graph TB
    Client[Client<br/>Web / Mobile]
    Svc[Node.js Payments Service]
    DB[(Postgres<br/>transactions table)]
    Stripe[Stripe<br/>Charges / PaymentIntents API]

    Client -->|POST /charges| Svc
    Svc -->|create charge| Stripe
    Svc -->|INSERT transaction row| DB
    Svc -->|200 / error| Client
```

### Sequence — happy path as described

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Node.js Payments Service
    participant STRIPE as Stripe API
    participant DB as Postgres

    C->>S: POST /charges {amount, customer, source}
    S->>S: Validate input
    S->>STRIPE: Create charge
    STRIPE-->>S: 200 {charge.id, status: succeeded}
    S->>DB: INSERT transaction (charge_id, status, amount)
    DB-->>S: Ack
    S-->>C: 201 Created
```

This is the entire flow today, as described: one outbound call, one write, no intermediate state, no reconciliation step, no idempotency key mentioned, no webhook consumer.

---

## NFRs This Design Needs to Meet

You didn't state explicit NFRs, so I'm inferring the ones implied by "worried about retries and partial failures" and "scale it": correctness under retry, no double-charges, no charge/record drift, graceful degradation under Stripe slowness, and horizontal scalability without introducing new failure modes. Flag if you had different priorities (e.g. cost, specific latency SLA).

| NFR | Target (inferred) |
|---|---|
| **No duplicate charges** on client retry or network blip | Hard requirement — this is money |
| **No orphaned charges** (Stripe charged, no DB record) | Hard requirement — undetectable revenue/support risk |
| **No orphaned records** (DB row exists, Stripe never charged / charge failed) | Hard requirement — false "paid" state shown to customer |
| **Correct outcome on ambiguous Stripe response** (timeout, 5xx, connection drop) | Must not blindly retry a request that may have already succeeded |
| **Scales horizontally** (multiple service instances) | No shared in-memory state, no race on the same charge |
| **Survives a Postgres blip** without losing track of a Stripe charge that already happened | Must degrade to "retry-safe pending state," not silent data loss |

---

## Does the Design Hold Up? — Verdict

### What WORKS
- Nothing here is broken for the pure happy path: valid request, Stripe responds fast and success, DB write succeeds. That path is correct.

### What's BROKEN

- **Duplicate charges on retry:** ❌ No idempotency key is described on the Stripe call. If the client, a load balancer, or your own retry logic re-sends the same charge request after a timeout, Stripe has no way to recognize it as the same operation — it will create a second charge. Stripe's own SDK guidance (verified via Stripe Node docs) is explicit that idempotency keys are required for this: `RequestOptions.idempotencyKey` exists precisely so retried requests are deduplicated server-side, and stripe-node's built-in retry logic (`maxNetworkRetries`) only auto-retries requests it can safely replay under an idempotency key — it does not synthesize one for you on `create`/`confirm` calls unless you supply it.
- **Orphaned charge, no record (the core partial-failure case):** ❌ In the sequence above, if Stripe returns success and the subsequent `INSERT` to Postgres fails (pool exhaustion, deploy mid-request, constraint violation, network blip to the DB) — the customer is charged, and there is no record of it anywhere in your system. Nothing in the current design detects or heals this. At current volume this might get caught by a human reconciling against the Stripe dashboard; it will not scale.
- **Ambiguous outcomes on Stripe call itself:** ❌ A timeout or connection reset on the `Create charge` call is indistinguishable, from the caller's point of view, between "request never reached Stripe" and "Stripe processed it but the response was lost in transit." Per Stripe's own retry semantics, this exact class of error (connection errors, 409s, 5xx) is the ambiguous case their SDK is built to retry safely — but *only* if an idempotency key was attached to the original attempt. Without one, a naive retry-on-timeout in your service becomes a second charge.
- **No reconciliation against Stripe as source of truth:** ❌ There's no webhook consumer. Stripe's own documentation is direct on this: order/payment fulfillment should be driven by the `payment_intent.succeeded` webhook event (or by re-fetching the PaymentIntent), not solely by the synchronous API response — because a PaymentIntent can transition state after your synchronous call returns (`requires_action`, async payment methods, disputes, delayed bank confirmations). A design with no webhook endpoint has no way to learn about a state change that happens after the initial HTTP round-trip, and no way to self-heal the orphaned-charge case above.
- **No explicit transaction state machine:** ❌ The `transactions` table appears to be written once, after the fact, rather than as `pending → succeeded/failed`. Without a `pending` row created *before* the Stripe call, you can't distinguish "we never attempted this charge" from "we attempted it and lost track of the result" during recovery.

### Will it hold up under scale?

No, and scale makes each gap above worse, not better — more concurrent requests means more chances to hit the timeout/partial-failure window, and a growing transaction volume makes manual reconciliation against the Stripe dashboard infeasible. Horizontal scaling (multiple instances of the service) doesn't itself add new problems here — nothing in the described design has in-process shared state — but it does raise absolute request volume, which increases how often the existing gaps are hit.

---

## Target Architecture

The fix is a **local-first, webhook-reconciled** flow: create the "we're attempting this" record before calling Stripe, always call Stripe with an idempotency key, and treat Stripe's webhook (not the synchronous response) as the final source of truth.

### Sequence — target design

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Node.js Payments Service
    participant DB as Postgres
    participant STRIPE as Stripe API
    participant WH as Webhook Handler

    C->>S: POST /charges {amount, customer, source, request_id}
    S->>S: Validate input
    S->>DB: INSERT transaction (status=pending, idempotency_key=request_id)
    DB-->>S: Ack
    S->>STRIPE: Create/confirm PaymentIntent (idempotencyKey=request_id)
    alt Stripe responds (success or definitive failure)
        STRIPE-->>S: 200 {status}
        S->>DB: UPDATE transaction SET status, stripe_charge_id
        DB-->>S: Ack
        S-->>C: 201 Created {status}
    else Timeout / connection error / 5xx (ambiguous)
        S->>DB: leave status=pending
        S-->>C: 202 Accepted {status: pending} (or safe SDK-level retry w/ same idempotencyKey)
    end

    STRIPE->>WH: webhook: payment_intent.succeeded / .payment_failed
    WH->>WH: verify signature
    WH->>DB: UPSERT transaction by stripe_charge_id → final status
    DB-->>WH: Ack
    Note over WH,DB: Webhook is the authoritative reconciliation path —<br/>heals any row left in "pending" by a partial failure above
```

### What changed and why

| Change | Failure mode it closes |
|---|---|
| Write a `pending` row **before** calling Stripe, keyed by a client-supplied `request_id` | Lets recovery distinguish "never attempted" from "attempted, outcome unknown" |
| Pass that `request_id` as Stripe's `idempotencyKey` on every attempt (initial + any retry) | Client retries / SDK retries can no longer create a second charge |
| Treat timeout/5xx/connection-error as "ambiguous, not failed" — leave `pending`, don't show the customer a hard failure | Matches Stripe's own retry-safety model; avoids a false "declined" shown to a customer who was actually charged |
| Add a Stripe webhook endpoint (`payment_intent.succeeded`, `.payment_failed`, `.canceled`) as the **authoritative** status writer | Closes the orphaned-charge gap — even if the synchronous DB write fails, the webhook heals the row once Stripe's event arrives; also handles async/delayed payment methods correctly |
| Verify webhook signatures; make the webhook handler idempotent (upsert by `stripe_charge_id`, not blind insert) | Webhooks can be delivered more than once by Stripe — the handler must tolerate replay |
| Unique constraint on `(idempotency_key)` and on `(stripe_charge_id)` in the `transactions` table | Turns "shouldn't happen" duplicate-write races into a DB-enforced guarantee instead of an application-logic hope |
| A periodic reconciliation job (list recent Stripe charges vs. rows still `pending` past N minutes) | Safety net for the case where even the webhook is missed (Stripe recommends this in addition to webhooks, not instead of) |

### NFR diff — target vs. current

| NFR | Current | Target |
|---|---|---|
| No duplicate charges on retry | ❌ | ✅ idempotency key enforced client- and DB-side |
| No orphaned charges | ❌ | ✅ webhook heals any row stuck `pending` |
| No orphaned records | ❌ | ✅ `pending` row always precedes the Stripe call |
| Correct handling of ambiguous responses | ❌ | ✅ ambiguous → `pending`, not `failed`; never blind-retries without the key |
| Scales horizontally | ⚠️ no shared state, but every gap above scales with volume | ✅ same statelessness, but correctness no longer degrades with volume |
| Survives a Postgres blip mid-flow | ❌ silent loss | ✅ webhook is the backstop even if the synchronous write never happens |

---

## Decisions & Trade-offs

- **Webhook as source of truth vs. trusting the synchronous response** — the synchronous response is faster to build and fine for a demo, but it's provably incomplete for anything beyond simple card payments (Stripe itself documents PaymentIntents that change state after the initial call). Trade-off: you now own a public webhook endpoint, signature verification, and replay-safe handling — real but well-trodden work.
- **`pending`-before-call vs. call-then-write** — writing `pending` first adds one extra DB round-trip to the hot path and means some rows will legitimately sit in `pending` (retry window, webhook lag). That's the correct trade: a slightly slower happy path in exchange for the DB always knowing an attempt exists.
- **Reconciliation job vs. webhook-only** — webhooks aren't 100% delivery-guaranteed in practice (endpoint downtime, misconfiguration). A periodic sweep is cheap insurance; I'd treat it as required, not optional, once real money is moving at scale.
- **Not recommending a full outbox/message-queue pattern here** — for a single service with one external call and one DB write, the `pending`-row + webhook-reconciliation pattern gets you the same correctness without adding infrastructure (a broker, consumers, DLQ). If this service grows to fan out to multiple downstream systems per charge (ledger, notifications, fraud checks), revisit — that's when a transactional outbox earns its complexity.

---

## Next Steps

This review stops at "here's the interface shape and the decisions that need recording" per the architecture-design process:

1. If you want the schema change (`pending` status, unique constraints, webhook event log table) formalized with migrations and indexing — that's the `database-schema-designer` skill.
2. If you want the retry/idempotency/webhook decisions above written up as a formal record (so "why we added a webhook handler" doesn't get re-litigated in six months) — that's the `architecture-decision-records` skill.
3. If you want the `/charges` endpoint and the new webhook endpoint specified as a contract — that's the `openapi-spec-generation` skill.
4. Implementation itself would route through the `typescript-api` skill (Fastify + Zod + Drizzle, per this repo's stack) and get security/architecture review from `code-reviewer` / `security-reviewer` afterward.

Say the word on any of those and I'll pull in the right skill rather than drafting them inline here.
