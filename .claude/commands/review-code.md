---
description: Review code for quality, security, and maintainability. Delegates to the appropriate reviewer agent based on the tech stack detected.
allowed-tools: Bash, Read, Glob, Grep, Task
---

# Code Review

Review the specified code for quality, security, and maintainability.

## Process

1. **Detect scope** — determine which files/directories to review from `$ARGUMENTS` (default: recent changes via `git diff`)
2. **Identify tech stack** — based on file extensions and project structure, select the right reviewer:
   - `.java` files → delegate to `spring-reactive-reviewer` agent
   - `.ts` files under NestJS project → delegate to `nestjs-reviewer` agent
   - `.ts`/`.html` files under Angular project → delegate to `code-reviewer` agent
   - `.dart` files → delegate to `riverpod-reviewer` agent
   - `.py` files with LangChain/LangGraph → delegate to `agentic-ai-reviewer` agent
   - `.py` files → delegate to `code-reviewer` agent
   - `.sql` files → delegate to `postgresql-database-reviewer` agent
   - Mixed/other → delegate to `code-reviewer` agent
3. **Run `security-reviewer` agent on the same scope, skipping the rules it duplicates from `code-reviewer`'s own Security/Logging sections** — `hardcoded-credential`, `sql-injection`, `command-injection`, `missing-authz`, `csrf`, `missing-input-validation`, `xss`, `path-traversal`, `new-dependency`, `sensitive-data-logged`. `code-reviewer` already flags these on every review, and a value-assessment eval (`security-reviewer-workspace/iteration-1`) found `security-reviewer` added nothing unique on them across 4 overlap cases. Direct it at the rest of its checklist instead: crypto, deserialization/XXE/NoSQL injection, JWT/session/rate-limit, financial, database/RLS, secret history, file uploads, SSRF, and dependency CVEs.
4. **Deduplicate** — with the skip list above, direct overlap should be rare. If both agents still report a finding at the same `file:line`, keep the more specific one and drop the duplicate (mirrors `code-reviewer`'s own "most specific wins" rule).
5. **Report findings** in this format:

```
## Review: [scope]

### Quality Issues
- [file:line] [severity] [description]

### Security Issues
- [file:line] [severity] [description]

### Summary
- 🔴 <count> 🟡 <count> 🔵 <count>
- Verdict: <✅ PASS | ⚠️ PASS WITH WARNINGS | ❌ FAIL>
```

$ARGUMENTS
