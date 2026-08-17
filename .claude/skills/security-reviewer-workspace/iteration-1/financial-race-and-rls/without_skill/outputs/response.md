# Security Review: `accounts/transfer.ts`, `invoices/list.ts`

Reviewed as a senior engineer using general security/engineering knowledge (no checklist tooling used).

---

## CRITICAL

### 1. Missing tenant filter — cross-tenant data leak (`invoices/list.ts`, line 13)

```ts
async function getInvoicesForTenant(tenantId: string) {
  return db.query('SELECT * FROM invoices');
}
```

The function accepts `tenantId` but never uses it in the query. On a table explicitly documented as "multi-tenant," this returns **every tenant's invoices to every caller**, regardless of who they are. This is a broken-access-control / IDOR-class bug (OWASP A01: Broken Access Control) with direct data-exfiltration impact — invoice data (amounts, line items, customer names, possibly billing addresses) for the entire system is exposed to any tenant that calls this function.

Minimum fix direction: add `WHERE tenant_id = $1` with `[tenantId]` bound as a parameter. Given this is flagged as a multi-tenant table, this is exactly the kind of query that should be backed by a database-level defense-in-depth control (e.g., Postgres Row-Level Security policy keyed on tenant context) so that a missing/incorrect `WHERE` clause in application code like this one doesn't silently turn into a full cross-tenant leak. The fact that this bug is trivially possible in application code is itself the argument for RLS as a second layer.

Also note `SELECT *` — pulls all columns including any that may not be intended for the caller (e.g., internal notes, cost basis, other sensitive fields), compounding the exposure.

### 2. Negative/zero amount not validated — funds theft via inverted transfer (`accounts/transfer.ts`, line 2)

```ts
async function transferFunds(fromAccountId: string, toAccountId: string, amountCents: number) {
```

`amountCents` is never validated to be a positive integer. If a caller (or an upstream layer that doesn't itself validate) passes a **negative** value:

- `fromAccount.rows[0].balance < amountCents` — comparing a balance against a negative number is nearly always false, so the insufficient-funds check is bypassed.
- `balance = balance - (-N)` on the "from" account **increases** its balance.
- `balance = balance + (-N)` on the "to" account **decreases** its balance.

This inverts the transfer direction — the caller can move money *into* an account they control from any account they can name, without needing a positive balance anywhere. This is a critical financial-integrity vulnerability, not just a validation nitpick. `amountCents` must be validated as a positive integer (`> 0`, integral, within a sane upper bound) before use, and ideally the account-ownership of `fromAccountId` should be verified against the authenticated caller (see #5).

### 3. Race condition: check-then-act without locking or transaction (`accounts/transfer.ts`, lines 3–8)

```ts
const fromAccount = await db.query('SELECT balance FROM accounts WHERE id = $1', [fromAccountId]);
if (fromAccount.rows[0].balance < amountCents) { throw ... }
await db.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [amountCents, fromAccountId]);
await db.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amountCents, toAccountId]);
```

This is a classic TOCTOU (time-of-check to time-of-use) race. The balance is read, checked in application code, and only later written, with no row lock and no surrounding transaction. Two concurrent `transferFunds` calls against the same `fromAccountId` can both read the same starting balance, both pass the `>=` check, and both proceed to debit — driving the balance negative (an overdraft / double-spend), which is exactly the kind of bug that gets exploited deliberately by firing concurrent requests at a transfer endpoint.

Fix direction: wrap the read + both writes in a single DB transaction, and either (a) `SELECT balance FROM accounts WHERE id = $1 FOR UPDATE` to take a row lock before checking, or (b) skip the app-level check entirely and do the debit as a single conditional statement, e.g. `UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1 RETURNING id`, then check that a row was actually returned/affected.

### 4. No transaction around the two UPDATEs — non-atomic transfer, money can be destroyed (`accounts/transfer.ts`, lines 7–8)

The debit (line 7) and credit (line 8) are two independent `await db.query(...)` calls with no `BEGIN`/`COMMIT`/`ROLLBACK` around them. If the process crashes, the connection drops, or the second query throws (e.g., due to a constraint violation or `toAccountId` not existing — see #6) *after* the first succeeds, the debit is permanently applied but the credit never happens: money is deducted from `fromAccountId` and disappears. For a funds-transfer operation this must be atomic — both writes need to succeed or both need to roll back together.

---

## HIGH

### 5. No authorization/ownership check on `fromAccountId`

Nothing in this function verifies that the caller is authorized to move money out of `fromAccountId` (e.g., that it belongs to the authenticated user, or that the caller has a permission to debit it). If this function is reachable from a request handler that passes `fromAccountId` from client input without an ownership check elsewhere, this is a broken access control vulnerability allowing arbitrary account-to-account transfers. Even if such a check exists upstream, it should be visible/enforced at this layer too (defense in depth) given the function is directly moving money.

### 6. Unchecked existence of accounts — crash on missing "from," silent fund loss on missing "to" (`accounts/transfer.ts`, lines 3–4, 8)

- Line 4: `fromAccount.rows[0].balance` assumes `rows[0]` exists. If `fromAccountId` doesn't match any row, `rows[0]` is `undefined` and this throws an unhandled `TypeError` instead of a clean, intentional error — poor failure mode for a financial API (risk of stack trace leakage depending on error handling upstream, and an ungraceful 500 instead of a validated 4xx).
- Line 8: the credit `UPDATE ... WHERE id = $2` for `toAccountId` is never checked for affected row count. If `toAccountId` doesn't exist, this update silently matches zero rows — the debit from line 7 has already gone through, so funds are debited from the source and **never credited anywhere**, with no error raised. This is a silent-failure fund-loss bug compounding issue #4.

---

## MEDIUM

### 7. No idempotency protection on transfer requests

There's no idempotency key or duplicate-submission guard. If a client retries a transfer request (e.g., after a timeout where the first request actually succeeded server-side), the transfer can be executed twice, double-debiting the source account. Financial mutation endpoints should support idempotency keys to make retries safe.

### 8. No audit logging

A funds-transfer operation this consequential has no logging of who initiated it, source/destination accounts, amount, or outcome. Without an audit trail, disputed or fraudulent transfers can't be investigated after the fact, and the negative-amount / race-condition abuses above would be invisible in hindsight.

### 9. No bounds/type validation on `amountCents`

Beyond the sign issue (#2), there's no validation that `amountCents` is an integer within a sane range. Depending on how this value reaches the function (e.g., parsed from JSON), a non-integer, `NaN`, or `Infinity` value could reach the query layer, or an extremely large value could interact badly with the `balance` column's numeric type (overflow/precision issues depending on schema).

### 10. Same-account transfer not rejected

There's no check that `fromAccountId !== toAccountId`. A transfer to the same account, combined with the lack of transactional atomicity (#3, #4), adds an unnecessary edge case (e.g., a lock-ordering/self-deadlock risk once proper row locking is introduced, or just confusing accounting entries) for no legitimate purpose.

---

## Positive notes

- Both queries use parameterized placeholders (`$1`, `$2`) rather than string concatenation, so there is no classic SQL injection in the code shown.

---

## Summary

| # | Issue | Location | Severity |
|---|-------|----------|----------|
| 1 | `tenantId` never used in query — returns all tenants' invoices | invoices/list.ts:13 | Critical |
| 2 | No validation that `amountCents` is positive — enables inverted/reversed theft transfer | accounts/transfer.ts:2 | Critical |
| 3 | TOCTOU race: balance check and debit not locked/atomic — enables overdraft via concurrent requests | accounts/transfer.ts:3-8 | Critical |
| 4 | Debit and credit not wrapped in a DB transaction — partial failure destroys money | accounts/transfer.ts:7-8 | Critical |
| 5 | No authorization check that caller owns `fromAccountId` | accounts/transfer.ts:2 | High |
| 6 | Missing existence checks — crash on missing source, silent fund loss on missing destination | accounts/transfer.ts:3-4,8 | High |
| 7 | No idempotency key — retries can double-spend | accounts/transfer.ts | Medium |
| 8 | No audit logging of transfer attempts/outcomes | accounts/transfer.ts | Medium |
| 9 | No integer/bounds validation on `amountCents` | accounts/transfer.ts:2 | Medium |
| 10 | Same-account transfer not rejected | accounts/transfer.ts:2 | Medium |
