🔴 Rule: authentication-&-authorization/missing-authz
File: accounts/close.ts:3
Issue: `requireAuth` only verifies the session is valid; it never checks that the authenticated user owns the account identified by `req.params.id`. Any logged-in user can close any other user's account by supplying an arbitrary `id` — classic IDOR.
Fix: After authentication, look up the account and verify `account.ownerId === req.user.id` (or an equivalent ownership/role check) before executing the update; return 403/404 if the caller doesn't own the resource.

🔴 Rule: authentication-&-authorization/csrf
File: accounts/close.ts:3
Issue: `POST /api/accounts/:id/close` is a state-changing request gated only by `requireAuth` (session cookie). No CSRF token is validated and no `SameSite` cookie strategy is shown in scope, so a third-party site can forge this request from an authenticated user's browser (e.g., via an auto-submitting form) and close their account.
Fix: Add CSRF-token validation (e.g., double-submit cookie or synchronizer token) for this and other state-changing routes, or set the session cookie's `SameSite` attribute to `Strict`/`Lax` and verify that is enforced app-wide.

### Verdict: ❌ FAIL

### Recommendations
1. `req.params.id` is passed straight into the parameterized query with no format/existence validation — not independently exploitable here since the query is parameterized, but worth validating early (e.g., numeric/UUID shape check) so malformed IDs fail fast with a clean 400 instead of relying on the UPDATE simply matching zero rows.
2. This 6-line excerpt only shows one route — recommend re-scanning the full `accounts` router (and any other `:id`-scoped mutating routes) for the same missing-ownership-check pattern, since IDOR bugs like this tend to be repeated across sibling endpoints.
