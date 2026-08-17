# Security Review: auth/password.ts

## Scope
File under review: `auth/password.ts` (14 lines) — password hashing, password verification, and reset token generation.

---

## Findings

### 1. Critical — Passwords hashed with MD5 (broken, unsalted, fast hash)
**Location:** `hashPassword()`, line 5

```ts
return crypto.createHash('md5').update(password).digest('hex');
```

MD5 is not an acceptable password hashing algorithm:
- **No salt.** Identical passwords across users (or across systems) produce identical hashes, which enables rainbow-table attacks and instantly reveals which users share a password.
- **Cryptographically broken as a hash function** (collision attacks are practical), though the more relevant issue here is that it's a **general-purpose, non-memory-hard digest**, not a password-hashing KDF.
- **Extremely fast to compute**, including on GPUs/ASICs — billions of MD5 hashes per second are achievable on commodity hardware, making offline brute-force and dictionary attacks against a leaked hash database trivial.
- Because it's unsalted and unkeyed, precomputed rainbow tables for common passwords are widely available and make cracking nearly instantaneous for weak/common passwords.

**Impact:** If the password hash store is ever exfiltrated (via DB compromise, backup leak, injection, etc.), the vast majority of user passwords can be recovered quickly and cheaply. This directly undermines the confidentiality of every user account and enables credential-stuffing attacks against other services (since users reuse passwords).

**Recommendation:** Use a purpose-built, memory-hard/adaptive password hashing algorithm with a per-password random salt and a configurable work factor — e.g., `bcrypt`, `scrypt`, or `argon2id` (Argon2id is the current OWASP-recommended default). The algorithm should be applied via a vetted library (not hand-rolled), and the work factor should be tuned to the target hardware (e.g., bcrypt cost ≥ 12, or Argon2id per OWASP parameter guidance).

---

### 2. Critical — Timing side-channel in password verification
**Location:** `verifyPassword()`, line 9

```ts
return hashPassword(password) === hash;
```

JavaScript's `===` string comparison short-circuits on the first differing character, so comparison time leaks information about how many leading characters of the computed hash match the stored hash. While hex-digest comparison timing leaks are a weaker signal than raw secret comparison, this is still a non-constant-time comparison of security-sensitive material and is a recognized anti-pattern. Combined with finding #1 (MD5 is deterministic and unsalted), an attacker who can measure response timing with enough precision (and enough repeated attempts) could use timing differences to assist in narrowing hash guesses, especially over a local network or in a shared-hosting/co-tenant scenario.

**Recommendation:** Use a constant-time comparison function (e.g., Node's `crypto.timingSafeEqual`, applied to fixed-length buffers of equal length) for any comparison of secrets or derived secret material. Note: if switching to bcrypt/argon2id per finding #1, this concern is largely moot because those libraries provide their own verify function that internally handles constant-time comparison — but if a manual comparison is ever used on hash bytes, it must be constant-time.

---

### 3. Critical — Reset token generated with `Math.random()` (not cryptographically secure)
**Location:** `generateResetToken()`, line 13

```ts
return Math.random().toString(36).slice(2);
```

`Math.random()` in Node.js (and browsers) is **not a cryptographically secure random number generator**. It is typically backed by a fast, non-cryptographic PRNG (e.g., xorshift128+ in V8), whose internal state can, in some cases, be inferred from a sequence of observed outputs, allowing prediction of past or future values.

This is used to generate a **password reset token**, which is a high-value security credential — anyone who can guess or predict a valid reset token can take over any user's account without knowing their password.

Additional problems independent of the RNG choice:
- **Insufficient/uncontrolled entropy.** `Math.random().toString(36).slice(2)` yields roughly 10–11 base-36 characters (~52–57 bits at best, often less due to how floating-point precision maps to `toString(36)`), which is on the low end for a security token and is implementation-dependent rather than a guaranteed entropy budget.
- **No visible expiry, single-use, or binding to a user record** in this snippet — can't confirm from this file alone whether the token is time-limited or invalidated after use, but if this is the entirety of the token's generation logic, that's a gap worth flagging for the surrounding system.

**Recommendation:** Generate reset tokens using a CSPRNG, e.g. `crypto.randomBytes(32).toString('hex')` or `crypto.randomUUID()`/`crypto.randomBytes` with base64url encoding, providing at least 128 bits of entropy. Store only a hash of the token server-side (so a DB leak doesn't directly expose usable tokens), enforce a short expiry (e.g., 15–60 minutes), and invalidate the token after first use.

---

## Summary

| # | Issue | Severity | Location |
|---|-------|----------|----------|
| 1 | MD5 used for password hashing (no salt, fast/crackable) | Critical | `hashPassword()`, line 5 |
| 2 | Non-constant-time hash comparison in verification | Critical | `verifyPassword()`, line 9 |
| 3 | `Math.random()` used to generate password reset tokens (predictable, non-CSPRNG) | Critical | `generateResetToken()`, line 13 |

**Overall assessment:** This module has three independent, critical cryptographic weaknesses, each individually sufficient to compromise user accounts (mass password recovery from a DB leak, timing-assisted guessing, and predictable/guessable reset tokens enabling account takeover). None of the code in this file should be used in production as-is. All three functions need to be replaced with implementations backed by vetted cryptographic primitives (an adaptive password-hashing KDF such as bcrypt/argon2id, a constant-time comparison, and a CSPRNG for token generation) rather than patched incrementally.

*Note: Per task instructions, no fixes were applied — this is findings only.*
