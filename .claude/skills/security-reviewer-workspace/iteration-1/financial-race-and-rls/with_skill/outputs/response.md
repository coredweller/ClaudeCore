# Security Review

**Scope:** `f:/Projects/AI/ClaudeCore/.claude/skills/security-reviewer-workspace/iteration-1/financial-race-and-rls/input.txt` (source identifies itself as `accounts/transfer.ts` and `invoices/list.ts`)

## Findings

🔴 Rule: financial-/-transaction-security/money-race-condition
File: accounts/transfer.ts:3
Issue: `transferFunds` reads `balance` (line 3), checks it in application code (line 4), then issues two separate `UPDATE` statements (lines 7-8) — with no DB transaction, no row lock (`SELECT ... FOR UPDATE`), and no atomic conditional update. Two concurrent transfers from the same account both read the same pre-debit balance, both pass the `balance < amountCents` check, and both proceed to debit — driving the balance negative (a classic TOCTOU double-spend). The two `UPDATE`s also aren't wrapped in one transaction, so a crash or error between line 7 and line 8 leaves funds debited from the source and never credited to the destination.
Fix: Wrap the whole operation in a single DB transaction and either lock the source row first (`SELECT balance FROM accounts WHERE id = $1 FOR UPDATE`) or use a single atomic conditional update (`UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1`, then check the affected-row count) so a concurrent transfer can't pass the check against a stale balance.

🔴 Rule: input-validation-&-output-encoding/missing-input-validation
File: accounts/transfer.ts:4
Issue: `amountCents` is used directly in the balance check and both `UPDATE` statements with no validation that it is a positive integer. A negative `amountCents` always makes `balance < amountCents` false, so the check passes trivially — then `balance - amountCents` *increases* the source account and `balance + amountCents` *decreases* the destination account, silently reversing the transfer and letting a caller mint or destroy funds on demand.
Fix: Validate `amountCents` is an integer `> 0` before use (reject with a 400/validation error otherwise); do this at the API boundary as well as defensively inside `transferFunds`.

🔴 Rule: database-security/missing-rls
File: invoices/list.ts:13
Issue: `invoices` is called out as a multi-tenant table, and `getInvoicesForTenant` accepts a `tenantId` argument — but the argument is never used. The query `SELECT * FROM invoices` has no `WHERE` clause scoping to the tenant and there is no Row Level Security policy visible enforcing isolation at the database layer, so every caller receives every tenant's invoices regardless of which `tenantId` they passed.
Fix: Add `WHERE tenant_id = $1` bound to `tenantId`, and add a Postgres RLS policy on `invoices` (e.g. `CREATE POLICY tenant_isolation ON invoices USING (tenant_id = current_setting('app.tenant_id')::uuid)` with `ALTER TABLE invoices ENABLE ROW LEVEL SECURITY`) as defense-in-depth so a future query that forgets the `WHERE` clause still can't leak cross-tenant rows.

🟡 Rule: financial-/-transaction-security/missing-audit-log
File: accounts/transfer.ts:7
Issue: `transferFunds` moves money between two accounts with no audit trail — no record of who initiated the transfer, which accounts were involved, the amount, or the outcome.
Fix: Write an audit/ledger entry (actor, source account, destination account, amount, timestamp, result) inside the same transaction as the balance updates so the record can't diverge from what actually happened.

## Recommendations

1. The check-then-act pattern in `transferFunds` (finding 1) is a common shape — search for other balance/inventory-mutating functions in the codebase for the same missing-lock/missing-transaction pattern rather than treating this as an isolated fix.
2. `getInvoicesForTenant` accepting an unused `tenantId` (finding 3) suggests tenant scoping may have been dropped elsewhere too — audit other queries against multi-tenant tables for the same gap, and confirm whether RLS is enabled anywhere in this schema at all (no migration/schema file was in scope to check).

## Verdict: ❌ FAIL

Three blocking (🔴) findings: a financial race condition with no locking/transaction, an unvalidated transfer amount that allows direction reversal, and a multi-tenant table returned with no tenant scoping or RLS. Plus one hardening warning (🟡) for the absence of an audit trail on money movement.
