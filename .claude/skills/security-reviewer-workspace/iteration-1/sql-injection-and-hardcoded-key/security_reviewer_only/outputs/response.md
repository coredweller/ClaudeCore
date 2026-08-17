🔴 Rule: secrets-detection/hardcoded-credential
File: billing/config.ts:2
Issue: Stripe live secret key (`sk_live_...` prefix) hardcoded as a source constant, not loaded from an environment variable or secret store
Fix: Remove the literal from source, load it via `process.env.STRIPE_SECRET_KEY` (or equivalent secret manager), and rotate the exposed key since it may already be compromised if this file was ever committed

🔴 Rule: injection-prevention/sql-injection
File: users/search.ts:6
Issue: `req.query.name` is interpolated directly into a SQL string via template literal and executed with `db.raw()`, allowing arbitrary SQL injection (e.g. `' OR '1'='1`, stacked queries, data exfiltration)
Fix: Use a parameterized query (e.g. `db.raw('SELECT * FROM users WHERE name = ?', [req.query.name])` or the query builder's parameter binding) instead of string interpolation

### Verdict: ❌ FAIL

## Recommendations

1. Treat the exposed Stripe key as compromised regardless of the "fake" comment — if this pattern is copy-pasted from a real key anywhere in history, rotate it in the Stripe dashboard and audit `git log -p` for the actual file to confirm no genuine key was ever committed (per `secret-in-history`, out of scope for this diff since only the working-tree snippet was reviewed).
2. `req.query.name` also reaches the database with no server-side input validation (type/length/format) before use; fixing the parameterization above closes the injection vector but validation should still be added as defense-in-depth.
