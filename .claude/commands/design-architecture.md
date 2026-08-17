---
description: Design system architecture with diagrams, API contracts, and deployment topology for a given feature or system
argument-hint: "[system or feature requirements]"
allowed-tools: Bash, Read, Write, Edit
---

# Design System Architecture

Design the architecture for the following system or feature:

**Requirements:** $ARGUMENTS

## Steps
1. Clarify and summarize the requirements and NFRs
2. Create a C4 System Context diagram (Mermaid)
3. Create a component-level architecture diagram (Mermaid)
4. Define key API contracts — use the `openapi-spec-generation` skill
5. Draw sequence diagrams for critical flows (Mermaid)
6. Provide a deployment topology (Docker Compose) for local development
7. Record the key technology decision as a short ADR (Context / Decision / Consequences)
8. Summarize trade-offs and next steps

Use the `architecture-design` skill for diagram and topology templates.
Save output files to a `docs/architecture/` directory.
