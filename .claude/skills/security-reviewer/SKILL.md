---
name: security-reviewer
description: Security vulnerability detection and remediation skill. Provides OWASP Top 10 checklists, secret scanning patterns, and security review methodology.
allowed-tools: Bash, Read, Glob, Grep
---

# Security Review Skill

## Purpose

Provides security review methodology, vulnerability checklists, and remediation patterns for application code.

## Process

1. **Load checklist** -- Read the security review checklist for review categories, rule IDs, and severity levels
2. **Scan code** -- Use Grep/Glob to find security-sensitive patterns; use Bash to run dependency audits (`npm audit`/`pip audit`) when the Dependencies category applies -- that category isn't grep-observable
3. **Evaluate** -- Check the code against every applicable checklist section, not just the first rule that fires. A single snippet often violates rules in more than one section at once (an unauthenticated endpoint that also deserializes untrusted data is both an Authentication and Authorization finding and an Injection Prevention finding) -- finding one defect is not a stopping condition. A value-assessment eval (`security-reviewer-workspace/iteration-1/deserialization`) caught this failing: a review flagged the deserialization bug and stopped, missing a missing-authz finding in the same file that its own checklist covers.
4. **Report** -- Output findings using the checklist's Findings format and Verdict Criteria table

For the complete security review checklist and methodology:

Read [reference/security-review-checklist.md](reference/security-review-checklist.md)

## Error Handling

If target files/directories don't exist, report "Target not found" with the paths searched.
If a scan produces no findings, report "No security issues detected" with scope of scan.
