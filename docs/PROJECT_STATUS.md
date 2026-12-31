# Project Status — Who Wants to Be a Chef?

- **Last Updated:** 2026-12-31
- **Current Stage:** Technical foundation
- **Implementation:** documentation and Git setup only. **No application code exists.**

## 1. Tickets

| Ticket | Summary | Status |
|---|---|---|
| `CHEF-001` | Development Environment Assessment | `DONE` |
| `CHEF-002` | Project Foundation and Documentation | `DONE` |
| `CHEF-003` | Git Repository Initialization | `DONE` |
| `CHEF-004` | Architecture and Domain Modeling | `IN_REVIEW` |
| `CHEF-005` to `CHEF-052` | Everything else | `BACKLOG` |

Details and order: [BACKLOG.md](./BACKLOG.md). Stages: [ROADMAP.md](./ROADMAP.md).

## 2. What Exists

- Monorepo folders, portable configuration, and Copilot instructions.
- Public GitHub repository with `main` and `develop`; workflow in [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md#6-git-workflow).
- Specifications for domain, game, product, administration, and architecture.
- `CHEF-004` is on the branch `features/CHEF-004`. The product decisions are applied, and the work waits for the final external review and integration approval.

## 3. What Is Only Planned

All application features, the database, Docker Compose, CI, content, and artwork.

## 4. Open Items

- **Decisions:** OD-01 to OD-26 are resolved. OD-27 to OD-32 are open and block no ticket before `CHEF-014` ([DECISIONS.md](./DECISIONS.md#open-product-decisions)).
- **Version checks:** JDK 21 and Spring Boot 4.2.x in `CHEF-006`; Node 24 LTS (`>=24.15.0`), Angular 22, Ionic 9, and TypeScript (`>=6.0 <6.1`) in `CHEF-007`.
- **Environment rules:** `ADR-004` and `ADR-005`. Android Studio is deferred until `CHEF-021`.
- **From the owner:** reference photographs for the characters (`CHEF-019`).
