---
applyTo: "**/*.md,docs/**,.github/**"
---

# Documentation & Persistent Memory Instructions

Authoritative specification: [docs/PROJECT_OVERVIEW.md](../../docs/PROJECT_OVERVIEW.md), [docs/PROJECT_STATUS.md](../../docs/PROJECT_STATUS.md), and [docs/SESSION_HANDOFF.md](../../docs/SESSION_HANDOFF.md).

## Single Source of Truth & Link Hygiene
- Write all technical documentation in **English**.
- Maintain **one authoritative document per topic** and link to it using **relative Markdown paths** (`./FILE.md`, `../docs/FILE.md`) rather than duplicating specifications across multiple files.
- Verify that every internal relative link resolves to an existing file in the repository.
- Use **Mermaid** diagrams (`flowchart`, `sequenceDiagram`, `erDiagram`, `stateDiagram-v2`) where visual structure clarifies architecture, schemas, or state machines.

## Epistemic Honesty & Classification
Every specification and status update must clearly separate:
- **Confirmed requirements** (agreed product/environment constraints)
- **Proposed requirements** (recommended design awaiting validation)
- **Technical decisions** (recorded in [docs/DECISIONS.md](../../docs/DECISIONS.md) with status `PROPOSED`, `ACCEPTED`, `PRELIMINARY`, `SUPERSEDED`, or `DEPRECATED`)
- **Open questions** (explicitly tracked items needing owner input)
- **Implemented functionality** (verified code existing in the repository)
- **Planned functionality** (scheduled in [docs/BACKLOG.md](../../docs/BACKLOG.md), not yet built)

## Privacy, Portability & Anti-Hallucination Rules
- **Never** invent completed work, test runs, external subscriptions, production URLs, email addresses, usernames, or credentials.
- **Never** commit machine-specific absolute paths (`C:\Users\...`, `/Users/...`) as required project settings; document portable environment-variable or untracked local-override patterns instead.
- Whenever a ticket changes state or architectural assumptions evolve, update [docs/PROJECT_STATUS.md](../../docs/PROJECT_STATUS.md), [docs/SESSION_HANDOFF.md](../../docs/SESSION_HANDOFF.md), [docs/BACKLOG.md](../../docs/BACKLOG.md), and [docs/CHANGELOG.md](../../docs/CHANGELOG.md) in the same session.
