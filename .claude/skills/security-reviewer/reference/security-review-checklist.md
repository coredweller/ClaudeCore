# Security Review Checklist

## Output Contract

Findings use the same severity legend as the general code reviewer, so a pipeline that runs both agents on one scope (e.g. `/review-code`) can merge their output into a single tally without a translation step.

### Legend

| Symbol | Meaning | Verdict weight |
|---|---|---|
| 🔴 | Exploitable vulnerability or exposed secret — blocks merge | Blocker |
| 🟡 | Weakens the security posture without being directly exploitable today (missing defense-in-depth, a hardening gap) | Warning |
| 🔵 | Suggestion — consider hardening | Non-gating |

### Findings

One block per finding, 🔴 first, then 🟡, then 🔵:

```
🔴 Rule: injection/command-injection
File: src/jobs/export.ts:88
Issue: user-controlled filename passed to exec() unsanitized
Fix: use execFile with an argument array, never a shell string
```

- `Rule:` is `<section>/<slug>` — the section heading lowercased with spaces hyphenated, plus the bolded slug on the line that fired. Section headings in this checklist deliberately avoid `&` and `/` so the transform is unambiguous: `## Financial and Transaction Security` + **money-race-condition** → `financial-and-transaction-security/money-race-condition`.
- **One defect, one finding.** When a defect matches two rules, report the more specific one only — double-reporting inflates the counts that decide the verdict. This is not the same as stopping early: **sweep every section for distinct defects** before concluding. A single file often violates rules in more than one section at once (an unauthenticated endpoint that also deserializes untrusted data is both an Authentication and Authorization finding and an Injection Prevention finding) — finding one defect isn't a reason to stop looking for others.
- **If a genuine defect fits no line below, report it as `other/<your-slug>`** and set the severity yourself from the Legend. At most two `other/` findings per review — more than that means the checklist is the problem, not the code; report the two most serious and say so under Recommendations.
- Leading emoji = severity — copy it from the checklist line that fired, never re-judge it.
- `File:` is always `<path>:<line>`, a single line even for a multi-line issue.

### Recommendations (closing section, optional)

1–5 bullets for anything flagged 🔵, anything needing a tool this skill doesn't have (a live CVE feed beyond `npm audit`'s own output, infra-level alerting config), or a systemic pattern spanning many findings. Omit if there's nothing beyond the findings themselves.

## Verdict Criteria

| Findings | Verdict |
|---|---|
| Any 🔴 | ❌ **FAIL** |
| No 🔴, at least one 🟡 | ⚠️ **PASS WITH WARNINGS** |
| No 🔴 or 🟡 (🔵 only, or none) | ✅ **PASS** |

## What Belongs on This Checklist

Every rule below is answerable with this skill's own tools — Read, Grep, Glob, or a command run via Bash (`npm audit`, `pip audit`). If confirming a rule needs something those can't produce — a live pentest, alerting/monitoring config that usually lives outside the repo — it doesn't belong here as a graded rule; note it under Recommendations instead of asserting a verdict you can't back up.

## Secrets Detection (CRITICAL)

- 🔴 **hardcoded-credential** — API keys, passwords, tokens, or connection strings in source, `docker-compose.yml`, or CI config files
- 🔴 **secret-in-history** — a secret was committed and later "removed" but is still reachable via `git log -p` / `git show`
- 🟡 **missing-env-gitignore** — `.env` (or equivalent) not in `.gitignore`

## Injection Prevention (CRITICAL)

- 🔴 **sql-injection** — string concatenation or interpolation into a SQL query instead of a parameterized query
- 🔴 **nosql-injection** — user input built into a MongoDB/Firestore query operator (`$where`, a `$regex` from raw input) unsanitized
- 🔴 **command-injection** — user-controlled data reaching `exec`/`spawn`/a shell string. Trace the value to its source; the defect is rarely visible on the line that calls `exec`.
- 🔴 **unsafe-deserialization** — untrusted data passed to a deserializer that can construct arbitrary objects or execute code (Java `ObjectInputStream`, Python `pickle.loads`, PHP `unserialize`, Node `eval`/`new Function`/`vm.runInThisContext` on user input)
- 🔴 **xxe** — an XML parser with DTD/external-entity resolution left enabled, fed user-supplied XML, SVG, or Office-document input
- 🟡 **raw-orm-query** — an ORM's raw/unsafe query method used with user input instead of its parameterized form

## Authentication and Authorization (CRITICAL)

- 🔴 **plaintext-password** — passwords stored or compared in plaintext instead of hashed with bcrypt/argon2
- 🔴 **broken-jwt-validation** — a JWT accepted without verifying signature, expiry, or issuer (including `alg: none` acceptance)
- 🔴 **missing-authz** — a route checks *who you are* but not *what you own* — IDOR. An authenticated request reaching another user's record by ID; a reversed or absent ownership comparison reads as perfectly normal code, so confirm the check exists **and** points the right way.
- 🔴 **authz-race** — an authorization decision and the action it gates aren't atomic across concurrent requests, so a permission check followed by a separate use (no lock in between) can still execute on a since-revoked or since-expired grant
- 🔴 **csrf** — a state-changing request (not a plain GET) with no CSRF token or `SameSite` cookie strategy
- 🟡 **missing-auth-rate-limit** — no rate limiting on login, registration, or password-reset endpoints
- 🟡 **insecure-session-cookie** — a session cookie missing `httpOnly`, `secure`, or `sameSite`

## Cryptography (HIGH)

- 🔴 **weak-algorithm** — MD5/SHA1/DES/RC4, or AES in ECB mode, used for anything security-sensitive (password hashing, integrity, encryption) — see Common False Positives for non-security uses
- 🔴 **insecure-randomness** — `Math.random()` or another non-CSPRNG used to generate a token, session ID, password-reset code, or key
- 🔴 **hardcoded-key-or-iv** — an encryption key, IV, or salt fixed in source instead of generated per-use or loaded from a secret store
- 🟡 **disabled-cert-validation** — TLS certificate verification disabled, or a trust-everything validator, even meant as temporary

## Input Validation and Output Encoding (HIGH)

- 🔴 **missing-input-validation** — external input used without server-side validation
- 🔴 **xss** — unescaped user input rendered into markup, or no Content-Security-Policy header
- 🔴 **path-traversal** — a user-controlled file path used without canonicalizing and checking it stays under an allowed root
- 🟡 **unsafe-file-upload** — file uploads not validated by type/size/content, or stored inside the webroot
- 🟡 **ssrf** — a URL from user input passed to an HTTP client without an allowlist check

## Data Protection (HIGH)

- 🔴 **pii-not-encrypted** — PII stored at rest without encryption
- 🔴 **stack-trace-exposed** — an error response returns internal details or a stack trace to the client
- 🟡 **missing-security-headers** — HSTS, X-Content-Type-Options, X-Frame-Options, or CSP absent
- 🟡 **permissive-cors** — CORS wildcard (`*`) or a reflected origin in production
- 🟡 **debug-mode-enabled** — a framework debug/verbose-error flag not explicitly gated off in production (`NODE_ENV` check absent, Django `DEBUG=True` uncontrolled, Spring `stacktrace: always`)
- 🔵 **mixed-content** — HTTP resources loaded on an HTTPS page

## Dependencies (HIGH)

Not grep-observable — run `npm audit` / `pip audit` (or the ecosystem equivalent) via Bash before reporting on this category.

- 🔴 **known-cve** — the audit tool reports a critical or high vulnerability with a fix available
- 🟡 **new-dependency** — the diff adds or bumps a package; flag for an audit pass if one hasn't run
- 🔵 **unpinned-dependency** — no lock file, or dependencies not pinned

## Financial and Transaction Security (CRITICAL, when applicable)

- 🔴 **money-race-condition** — a check-then-act balance or inventory update with no row lock or atomic operation
- 🔴 **float-money** — floating-point arithmetic used for currency instead of integer cents or a Decimal type
- 🟡 **missing-audit-log** — a money-movement operation with no audit trail
- 🟡 **missing-financial-rate-limit** — no rate limiting on a financial endpoint

## Database Security (HIGH)

- 🔴 **missing-rls** — a multi-tenant table with no Row Level Security policy
- 🔴 **client-db-access** — direct database access from client code, bypassing the API layer
- 🟡 **overly-permissive-grant** — `GRANT ALL` or an equivalent broad role instead of least privilege

## Logging and Monitoring (MEDIUM)

- 🔴 **sensitive-data-logged** — passwords, tokens, keys, or PII in a log call, including whole request/user/payment objects logged wholesale
- 🟡 **missing-security-event-log** — failed logins, authorization failures, or input-validation errors not logged

## Common False Positives

- Credentials in `.env.example` (placeholder values, not real secrets)
- Test credentials clearly marked in test files
- Public/publishable API keys (e.g., Stripe publishable key)
- SHA256/MD5 used for checksums or cache keys, not password hashing or the integrity of security-sensitive data
- A debug-mode flag gated behind an environment check that defaults to disabled in production
