# Session Handoff

**Last Updated:** 2026-12-31

## 1. Current State

- **Stage:** Technical foundation
- **Current ticket:** `CHEF-004` — Architecture and Domain Modeling (`IN_REVIEW`)
- **Last completed ticket:** `CHEF-003` — Git Repository Initialization (`DONE`)
- **Branch:** `features/CHEF-004`, created from `develop`

## 2. Latest Verified State

- The domain model and detailed specifications are written. No application code, migrations, or dependencies were added.
- Checked by script: links, JSON examples, module and ticket cycles, XP milestones, rating examples, and requirement coverage. All Mermaid diagrams were rendered with Mermaid 11 without errors.
- The 26 product decisions are applied. `ADR-010` and `ADR-012` to `ADR-017` are accepted, and `ADR-019` to `ADR-021` were added.
- The approved requirements are in [REQUIREMENTS_TRACEABILITY.md](./REQUIREMENTS_TRACEABILITY.md). Previous chats are not needed.

## 3. Pending Tasks

1. Final external review of `CHEF-004` on `features/CHEF-004`. Check publication with `git branch -vv`.
2. Only with owner approval: integrate into `develop` and mark `CHEF-004` as `DONE`.
3. Then start `CHEF-005` on a new branch from `develop`.
4. Answer OD-30 before `CHEF-014`, and the other [open decisions](./DECISIONS.md#open-product-decisions) before their tickets.

## 4. Known Blockers

- **`CHEF-005`:** must not start before `CHEF-004` is integrated.
- **`CHEF-006`:** needs a project-scoped JDK 21, without changing the global `JAVA_HOME`, and a running Docker Engine for Testcontainers.
- **`CHEF-007`:** needs a project-scoped Node.js 24 LTS (`>=24.15.0`), without changing the global version.
- **`CHEF-019`:** needs reference photographs. **`CHEF-021`:** needs Android Studio.
- The repository is public: never commit secrets or personal data.

## 5. Next Recommended Action

Wait for the final review of `CHEF-004`. Do not merge, open a pull request, or start `CHEF-005` without authorization.

## 6. Where to Read

- Agent rules: [copilot-instructions.md](../.github/copilot-instructions.md)
- Product: [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md), [BUSINESS_REQUIREMENTS.md](./BUSINESS_REQUIREMENTS.md)
- Domain: [DOMAIN_MODEL.md](./domain/DOMAIN_MODEL.md), [MODULE_BOUNDARIES.md](./domain/MODULE_BOUNDARIES.md), [ENTITY_RELATIONSHIPS.md](./domain/ENTITY_RELATIONSHIPS.md)
- Architecture: [ARCHITECTURE.md](./ARCHITECTURE.md), [DECISIONS.md](./DECISIONS.md)
- Plan: [ROADMAP.md](./ROADMAP.md), [BACKLOG.md](./BACKLOG.md)
- Setup and Git: [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md)
