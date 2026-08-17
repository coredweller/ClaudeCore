# Payments Flow Architecture Review

## What I'm working from

You haven't pointed me at the actual service code (no files were given), so this review is based on the description: a Node.js service that (1) calls Stripe to create a charge, then (2) writes a transaction record to Postgres. I don't have your real code, so I can't cite line numbers or confirm what's already there — everything below is a review of the *pattern as described*, plus the concrete things to check in your actual implementation.

**Assumptions I'm making** — correct me if any are wrong:
1. The flow is synchronous request/response: client hits your API, you call Stripe inline, then write to Postgres, then respond.
2. There's a single Postgres instance/cluster (no separate ledger DB).
3. You're not currently consuming Stripe webhooks as the source of truth (if you were, you probably wouldn't be asking this question).
4. "Scale" means more concurrent checkout traffic, not just more data volume.

If those are off, the specific fixes below may need adjusting, but the underlying failure modes are the same for basically any "call a payment processor, then write a row" design.

---

## Short answer

No — as described, this design does not hold up, and it's not really about missing retry logic. The core problem is structural: **you have two systems (Stripe, Postgres) that need to agree on the outcome of one business event, and nothing makes them agree.** Retries are one symptom of that; there are several others that will bite you before retries do.

---

## The actual problem: no atomicity across Stripe + Postgres

`callStripe()` then `writeTransactionRow()` is two independent operations with no shared transaction. There are four possible outcomes, and your design as described only handles one of them cleanly:

| Stripe call | DB write | What happens today (implied) | Real-world impact |
|---|---|---|---|
| Succeeds | Succeeds | Works | Fine |
| Succeeds | Fails (DB down, constraint violation, pool exhausted, process crash) | Customer is charged, **you have no record of it** | Support tickets, manual Stripe dashboard reconciliation, potential chargebacks because you can't prove what the charge was for |
| Fails | N/A | You presumably don't write a row | Fine, *if* you're sure the charge really failed |
| **Times out / connection drops** | N/A (never reached) | You don't know if Stripe processed it | This is the dangerous one — see below |

The timeout case is the one that actually causes damage at scale. A request can time out on your side (load balancer timeout, Node event loop stall, network blip) *after* Stripe has already processed the charge. If your retry logic just calls Stripe again with the same parameters, you charge the customer twice. If you retry with no idempotency key, this isn't a corner case — it's the expected outcome of any retry-on-timeout strategy over a payment API.

**This is the single biggest gap: is every call to Stripe's charge/PaymentIntent creation using a client-generated `Idempotency-Key`?** If not, nothing else in this review matters until that's fixed — it's a prerequisite for safe retries, not an enhancement to them.

---

## Specific failure modes to check for in your actual code

1. **No idempotency key on the Stripe call.** Without `Idempotency-Key: <uuid>` on `stripe.charges.create` / `paymentIntents.create`, any retry (yours, a client-side double-click, a proxy replay) is a genuinely new charge attempt from Stripe's perspective.

2. **DB write failure after a successful charge is silently swallowed or only logged.** Per your own error-handling standard, a caught exception must be logged and rethrown or turned into an explicit error state — but even done "correctly," if the failure surfaces as a 500 to the client, the client doesn't know they were charged. There is no such thing as a safe place to fail after `stripe.charges.create()` succeeds unless you have a reconciliation path.

3. **No local "intent" record before calling Stripe.** If you write the transaction row *after* the Stripe call, a crash between the two steps (process killed, container OOM-killed, deploy rollout) leaves an orphaned charge with zero trace in your system, and no code path — not even a retry — knows to look for it. Writing a `pending` row *before* the Stripe call, then updating it to `succeeded`/`failed` after, at least gives you something to reconcile against.

4. **No webhook consumption.** Stripe's API response is not the only source of truth — network issues can lose the *response* to a successful charge on your end. Stripe's webhooks (`payment_intent.succeeded`, `charge.failed`, `charge.refunded`, `charge.dispute.created`, etc.) are the actual source of truth and are the standard mechanism for closing the gap between "we called Stripe" and "we know what happened." Without a webhook handler reconciling into your `transactions` table, you're relying entirely on your own request/response path never dropping a packet.

5. **No idempotency at your own API boundary.** Separate from the Stripe idempotency key: what happens if the client's HTTP request itself is retried (mobile app on flaky network, browser retry, load balancer retry)? Does your endpoint accept a client-supplied request ID and dedupe before it even reaches the Stripe call?

6. **Retry strategy, if any exists.** Blind retry-on-any-error is actively dangerous for payments: a 4xx from Stripe (card declined, invalid params) should never be retried; a 5xx or timeout might be retryable *but only with the idempotency key intact*. If retries use unbounded/no backoff, a Stripe outage turns into a self-inflicted retry storm against both Stripe and your DB.

7. **Transaction status has no explicit state machine.** "Write a transaction record" implies one write. What are the actual states — `pending`, `succeeded`, `failed`, `refunded`, `disputed`? If status is inferred rather than modeled, reconciliation code and support tooling end up re-deriving state from raw data every time, inconsistently.

8. **Amount/currency handling.** Not asked about, but common in Node+Stripe integrations: are amounts stored as floats anywhere, or as integer minor units end-to-end (cents)? A float anywhere in the money path (JS `number`, Postgres `real`/`double precision`) is a correctness bug waiting to happen, independent of retries.

9. **Webhook signature verification**, if webhooks are added: must use `stripe.webhooks.constructEvent` with the raw request body and signing secret — a common Node/Express+body-parser mistake is JSON-parsing the body before signature verification, which breaks the signature check silently or gets bypassed entirely.

---

## What "holds up at scale" actually requires

In priority order — items 1–3 are correctness fixes you need regardless of scale; 4–5 are what specifically breaks *as volume grows*.

1. **Idempotency keys on every Stripe mutation call.** Generate one per logical attempt (not per HTTP retry — the same logical charge attempt reuses the same key across retries).

2. **Write-ahead transaction record.** Insert a `pending` row (with your own idempotency key attached) before calling Stripe. Update it to a terminal state after. This turns "did we ever try to charge this?" into a DB query instead of a mystery.

3. **Webhooks as the reconciliation source of truth**, not just the synchronous API response. Your synchronous path optimistically updates state for a fast user response; the webhook handler is what actually confirms/corrects it. Handle webhook events idempotently (Stripe will redeliver) and out of order (a `succeeded` event can arrive before your synchronous write completes).

4. **A reconciliation job.** Periodically diff Stripe's charge list (or `Balance Transaction` list) against your `transactions` table for a trailing window, and alert on mismatches. This is what actually catches the failure modes above in production — you will not catch every partial-failure case with in-request logic alone, and at scale you need a systematic backstop, not just careful request handling.

5. **Explicit, bounded retry policy** with exponential backoff + jitter, capped attempts, and a clear split between retryable (network, 5xx, timeout) and non-retryable (card decline, validation error) Stripe errors. On exhaustion, land the transaction in a `failed_needs_review` state rather than silently dropping it — don't return a generic error and forget it.

6. **DB write must be resilient independent of Stripe's success.** If the Postgres write fails after a successful charge, that failure needs to escalate loudly (paged alert, dead-letter table, or queue) — not just a 500 to the caller. This is the one gap that directly causes "customer charged, no record" if left unaddressed, and it's the hardest one to unwind after the fact.

7. **Concurrency safety on the DB side.** At scale, watch for lock contention on hot rows (e.g., a customer or account balance row updated by every transaction) and make sure the idempotency-key uniqueness constraint is enforced at the DB level (unique index), not just checked-then-inserted in application code — check-then-insert has a race window under concurrent load.

---

## Bottom line

- **What works today (as described):** the happy path — Stripe succeeds, DB write succeeds.
- **What's broken:** everything outside the happy path. No idempotency key means retries can double-charge. No write-ahead record means a crash between the two calls loses the transaction entirely. No webhook consumption means you have no way to detect or correct when your own synchronous path lies to you (times out on a request that actually succeeded). No reconciliation job means these failures accumulate silently instead of surfacing.
- This isn't a "your retry logic is incomplete" problem — it's a "the design assumes two independent systems will always agree, and nothing enforces that" problem. Fixing retries without fixing idempotency and reconciliation will make the design *feel* more robust while leaving the double-charge risk in place.

If you can point me at the actual service code (the charge-creation handler, the DB write, and anything webhook-related if it exists), I can give you a concrete, file-level review instead of a pattern-level one — that would let me confirm which of the above are already handled versus actually missing.
