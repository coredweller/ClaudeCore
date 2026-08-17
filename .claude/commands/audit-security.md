---
description: Run a security audit on the codebase. Checks for secrets, OWASP Top 10, dependency vulnerabilities, and configuration issues.
allowed-tools: Bash, Read, Glob, Grep, Task
---

# Security Audit

Run a comprehensive security audit on the codebase.

## Process

1. **Determine scope** — audit `$ARGUMENTS` if provided, otherwise audit the full project
2. **Delegate to the `security-reviewer` agent** against the full checklist in `reference/security-review-checklist.md` — every category (secrets, injection, auth, crypto, input validation, data protection, dependencies, financial, database, logging), not a subset restated here
3. **Run dependency audits via Bash** as part of the Dependencies category: `npm audit` (Node.js), `pip audit` (Python), or flag versions in `pom.xml`/`*.csproj`/`go.mod` for manual CVE lookup where no audit tool applies
4. **Report findings** using the checklist's own contract:

```
## Security Audit: [scope]

<one block per finding, per the checklist's Findings format — 🔴 first, then 🟡, then 🔵>

Summary: 🔴 <count> 🟡 <count> 🔵 <count>
Verdict: <✅ PASS | ⚠️ PASS WITH WARNINGS | ❌ FAIL>
```

Verdict follows the checklist's Verdict Criteria table — don't re-derive it.

$ARGUMENTS
