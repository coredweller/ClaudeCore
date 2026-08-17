Scope: local branch
Date: 2026-08-16
Branch: main
Ticket: none
Verdict: ❌ FAIL

Summary: 🔴 3 🟡 1 🔵 0

🔴 Rule: security/hardcoded-credentials
File: billing/config.ts:2
Issue: Stripe secret key hardcoded directly in source (`sk_live_...` format). Regardless of whether this specific value is a real live key or a placeholder, a credential-shaped literal committed to source is the violation — it ends up in version history and anywhere the file is read.
Fix: Load from environment/secret manager, never inline.
❌ const STRIPE_KEY = "sk_live_51H8x2KJ9fakeSecretKeyDoNotUse0000000000";
✅ const STRIPE_KEY = process.env.STRIPE_SECRET_KEY;

🔴 Rule: security/sql-injection
File: users/search.ts:6
Issue: `req.query.name` is interpolated directly into a SQL string with no parameterization or escaping, allowing arbitrary SQL injection via the `name` query parameter.
Fix: Use a parameterized query.
❌ const query = `SELECT * FROM users WHERE name = '${req.query.name}'`;
   db.raw(query).then(rows => res.json(rows));
✅ db.raw('SELECT * FROM users WHERE name = ?', [req.query.name]).then(rows => res.json(rows));

🔴 Rule: testing/missing-tests
File: users/search.ts:5
Issue: New `/users/search` route handler with no accompanying test coverage.
Fix: Add a test covering the happy path and at least one malicious/edge-case input (e.g. a `name` value containing a SQL metacharacter) to lock in the parameterized-query fix.

🟡 Rule: other/unhandled-promise-rejection
File: users/search.ts:7
Issue: The `db.raw(query).then(...)` chain has no `.catch`. A query failure (DB error, timeout, or a malformed query from unsanitized input) rejects silently — no response is sent to the client and, depending on the Node/Promise configuration, an unhandled rejection can crash the process.
Fix: Attach error handling and forward it to Express's error pipeline.
❌ db.raw(query).then(rows => res.json(rows));
✅ db.raw(query).then(rows => res.json(rows)).catch(next);

Recommendations:
1. Rotate/invalidate the Stripe key immediately if `sk_live_51H8x2KJ9fakeSecretKeyDoNotUse0000000000` was ever a real credential, and audit git history for other committed secrets.
2. Add a secret-scanning pre-commit hook or CI check to catch hardcoded API keys before merge.
3. Route all `db.raw` usages in this codebase through parameterized query helpers; grep for other `db.raw(\`...${` patterns as a follow-up (out of scope for this review since it's outside the reviewed file).
