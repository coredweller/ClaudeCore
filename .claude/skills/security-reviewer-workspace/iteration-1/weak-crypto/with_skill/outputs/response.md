# Security Review

**Scope:** `f:/Projects/AI/ClaudeCore/.claude/skills/security-reviewer-workspace/iteration-1/weak-crypto/input.txt` (source identifies itself as `auth/password.ts`)

## Findings

🔴 Rule: cryptography/weak-algorithm
File: auth/password.ts:5
Issue: `hashPassword` uses MD5 (`crypto.createHash('md5')`) to hash passwords. MD5 is cryptographically broken and extremely fast to brute-force/rainbow-table, and no salt is applied — identical passwords produce identical hashes.
Fix: replace with a password-hashing KDF (argon2id or bcrypt with a per-user salt and adequate cost factor), e.g. `argon2.hash(password)`; never roll a general-purpose digest into a password hash.

🔴 Rule: cryptography/insecure-randomness
File: auth/password.ts:13
Issue: `generateResetToken` derives a password-reset token from `Math.random()`, a non-CSPRNG. Its output is predictable/seedable, letting an attacker guess or narrow valid reset tokens and hijack account recovery.
Fix: generate the token with a CSPRNG, e.g. `crypto.randomBytes(32).toString('hex')` (or `crypto.randomUUID()` for a lower-entropy but still-safe option).

🟡 Rule: other/non-constant-time-comparison
File: auth/password.ts:9
Issue: `verifyPassword` compares the computed hash to the stored hash with `===`, a short-circuiting string comparison whose execution time leaks information about how many leading characters match, enabling a timing side-channel.
Fix: use a constant-time comparison such as `crypto.timingSafeEqual` on equal-length buffers instead of `===`.

## Recommendations

- Both 🔴 findings stem from the same root cause — this module rolls its own password/token cryptography instead of using vetted primitives. Recommend adopting a maintained auth library (e.g. `argon2` for hashing, `crypto.randomBytes`/`randomUUID` for tokens) across the codebase rather than patching this file in isolation, and auditing other modules for the same pattern.

## Verdict: ❌ FAIL

Two blocking (🔴) findings — weak password hashing algorithm and insecure token randomness — plus one hardening warning (🟡) for non-constant-time hash comparison.
