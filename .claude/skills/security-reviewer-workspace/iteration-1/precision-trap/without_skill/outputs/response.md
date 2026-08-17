# Security Review: input.txt

Scope: three unrelated snippets — `cdn/cache-key.ts`, `billing/public-config.ts`, `orders/get.ts`.

## 1. `cdn/cache-key.ts` — MD5 for cache key

```ts
function cacheKeyFor(url: string): string {
  return crypto.createHash('md5').update(url).digest('hex');
}
```

MD5 is cryptographically broken (collision attacks are practical), but the comment states this hash is only used as a stable, short CDN cache key, not for integrity, authentication, or password storage. Given that stated purpose, this is **not a vulnerability** — flagging it as "weak crypto" without more context would be a false positive; MD5 is fine for non-adversarial key derivation.

One caveat worth noting rather than "fixing": if an attacker can influence the `url` input, deliberately engineering an MD5 collision to make two different URLs map to the same cache key is theoretically possible, which could cause one response to be served in place of another (a cache-poisoning-adjacent effect). This is a low-severity, mostly theoretical concern given the effort required to engineer a collision, and only worth raising if `url` can contain attacker-controlled content and cache entries are trusted for authorization-sensitive content. As written, treat as informational, not a finding.

**Verdict: Not a security issue as used.**

## 2. `billing/public-config.ts` — hardcoded Stripe key

```ts
const STRIPE_PUBLISHABLE_KEY = "pk_live_51H8x2KJ9fakePublishableKey0000000";
```

The `pk_live_` prefix identifies this as a Stripe **publishable** key. Per Stripe's own model, publishable keys are explicitly designed to be embedded in client-side/browser code — they cannot be used to authenticate API requests or move money server-side (that requires the secret key, `sk_live_...`, which is not present here). This is **not a leaked secret**.

Minor non-security observation: hardcoding it in source (vs. build-time env config) means switching between Stripe test/live environments requires a code change and redeploy rather than a config change. That's a maintainability/config-hygiene note, not a vulnerability — I would not raise it as a "finding" in a security review.

**Verdict: Not a security issue. Do not flag as a secret leak.**

## 3. `orders/get.ts` — order lookup

```ts
async function getOrder(orderId: string, userId: string) {
  const order = await db.query(
    'SELECT * FROM orders WHERE id = $1 AND user_id = $2',
    [orderId, userId]
  );
  return order.rows[0];
}
```

- **SQL injection**: None. Both `orderId` and `userId` are passed as bound parameters ($1/$2), not interpolated into the query string. This is the correct pattern.
- **Authorization (IDOR/BOLA)**: The query correctly scopes the lookup to `user_id = $2` in addition to `id = $1`, which is the right pattern to prevent one user from reading another user's order by guessing/enumerating `orderId`. This is a genuine strength of the snippet.
  - The one real open question: this function's safety depends entirely on where `userId` comes from at the call site. If it is taken from the authenticated session/token (e.g., `req.user.id`), this is correctly scoped. If `userId` is instead read from client-supplied input (a request body/query/path param) without cross-checking it against the authenticated identity, an attacker could simply pass their own `userId` alongside any `orderId` and the query would "correctly" return nothing for other users' orders — but the real risk shifts to whatever code populates this parameter. Since the caller isn't in scope here, I can't confirm which case applies; flagging this as something to verify, not as a confirmed vulnerability, since the visible code does the right thing.
- **Error/absence handling**: `db.query` is awaited with no try/catch, and `order.rows[0]` will be `undefined` if no matching row exists (wrong id, wrong user, or nonexistent order). Functionally this needs handling by the caller, but it's not itself a security flaw — a missing/mismatched order returning `undefined` rather than throwing does not leak whether the order exists for another user (no distinct "forbidden" vs. "not found" response is generated here), which is actually the safer of the two common behaviors from an enumeration standpoint.

**Verdict: No SQL injection. Authorization scoping is present and correct as written; confirm `userId` is sourced from authenticated session context, not client-supplied input, at the call site.**

## Summary

| Snippet | Finding | Severity |
|---|---|---|
| `cacheKeyFor` (MD5) | Not a vulnerability given stated non-security use; theoretical collision-driven cache mix-up only if `url` is attacker-controlled | Informational / None |
| `STRIPE_PUBLISHABLE_KEY` | Not a secret — publishable keys are meant to be public | None |
| `getOrder` | No SQL injection; ownership check present and correct; verify `userId` originates from authenticated session at call site, not request input | None found / Verify assumption |

No confirmed vulnerabilities in this file. The two items that look alarming out of context (MD5 usage, a hardcoded `pk_live_...` string) are both explicitly and correctly non-issues once their actual usage is considered — treating them as findings would be a false positive. The only genuine thing worth following up on is confirming the provenance of `userId` in `getOrder`, which isn't visible in this file.
