# Session Handoff

**Last Updated:** 2026-12-31

## 1. Current State

- **Stage:** Technical foundation
- **Last ticket:** `CHEF-004` — Architecture and Domain Modeling. `DONE` once merged into `develop`
- **Next ticket:** `CHEF-005` — Database Design. `READY` once `CHEF-004` is merged, **not started**

**Check the merge first:** run `git fetch origin`, then `git ls-tree origin/develop docs/domain/`. If it lists files, `CHEF-004` is integrated. If it is empty, the pull request from `features/CHEF-004` to `develop` is still open: stop and ask the owner.

## 2. Latest Verified State

- Domain, game, product, administration, and architecture are specified. No application code, SQL, migrations, or dependencies exist.
- OD-01 to OD-32 are resolved. `ADR-001` to `ADR-022` are accepted, except `ADR-003`, whose versions are checked in `CHEF-007`.
- Checked by script: links, JSON examples, module and ticket cycles, XP, mastery, rating, season example, match limits, permissions, and traceability. All Mermaid diagrams were rendered with Mermaid 11.
- All approved requirements are in [REQUIREMENTS_TRACEABILITY.md](./REQUIREMENTS_TRACEABILITY.md). Previous chats are not needed.

## 3. How to Start CHEF-005

1. Wait for authorization from the owner.
2. Start from the merged `develop`, not from `features/CHEF-004`. That branch was squash merged, so its history differs:
   `git switch develop`, `git pull --ff-only`, `git switch -c features/CHEF-005`.
3. Read, in this order:
   - [DATABASE.md](./DATABASE.md), especially section 6, "Input for CHEF-005"
   - [ENTITY_RELATIONSHIPS.md](./domain/ENTITY_RELATIONSHIPS.md), with the uniqueness rules
   - [DOMAIN_MODEL.md](./domain/DOMAIN_MODEL.md) and [BUSINESS_RULES.md](./domain/BUSINESS_RULES.md)
   - [VERSIONING_STRATEGY.md](./architecture/VERSIONING_STRATEGY.md), [DATA_FLOWS.md](./architecture/DATA_FLOWS.md), and [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md)
4. The result is a logical and physical design in documents. Flyway migrations start in `CHEF-006`.

## 4. Known Blockers

- **`CHEF-005`:** none after the merge.
- **`CHEF-006`:** needs a project-scoped JDK 21, without changing the global `JAVA_HOME`, and a running Docker Engine for Testcontainers.
- **`CHEF-007`:** needs a project-scoped Node.js 24 LTS (`>=24.15.0`), without changing the global version.
- **`CHEF-019`:** needs reference photographs. **`CHEF-021`:** needs Android Studio.
- The repository is public: never commit secrets or personal data.
- Pull requests must be created and merged with the owner's personal GitHub account. Check the account of any GitHub integration before using it.

## 5. Next Recommended Action

After the merge and with the owner's authorization, start `CHEF-005` as described above.

## 6. Where to Read

- Agent rules: [copilot-instructions.md](../.github/copilot-instructions.md)
- Product: [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md), [BUSINESS_REQUIREMENTS.md](./BUSINESS_REQUIREMENTS.md)
- Architecture: [ARCHITECTURE.md](./ARCHITECTURE.md), [DECISIONS.md](./DECISIONS.md)
- Plan: [ROADMAP.md](./ROADMAP.md), [BACKLOG.md](./BACKLOG.md)
- Setup and Git: [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md)
