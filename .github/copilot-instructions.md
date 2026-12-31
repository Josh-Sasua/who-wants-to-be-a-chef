# Copilot Persistent Project Instructions — Who Wants to Be a Chef?

## Project Identity & Communication Rules
- **Project:** Who Wants to Be a Chef? (`who-wants-to-be-a-chef`)
- **User communication language:** Italian (unless the user explicitly requests otherwise).
- **Technical artifact language:** English for all code, identifiers, comments, commit messages, file names, and technical documentation.

## Mandatory 12-Step Session Protocol
Every AI coding session **must** execute this workflow in order:

1. **Read** [docs/PROJECT_OVERVIEW.md](../docs/PROJECT_OVERVIEW.md) to align with product vision, platforms, and scope boundaries.
2. **Read** [docs/PROJECT_STATUS.md](../docs/PROJECT_STATUS.md) to verify what is actually implemented versus planned.
3. **Read** [docs/SESSION_HANDOFF.md](../docs/SESSION_HANDOFF.md) to capture current phase, latest verified state, blockers, and next action.
4. **Read** relevant architecture and domain specs, starting from [docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md) and topic-specific docs in `docs/`: `domain/`, `game/`, `product/`, `admin/`, and `architecture/`. Find the requirements of a ticket in [docs/REQUIREMENTS_TRACEABILITY.md](../docs/REQUIREMENTS_TRACEABILITY.md).
5. **Read** applicable path-specific instructions in `.github/instructions/`:
   - [frontend.instructions.md](./instructions/frontend.instructions.md)
   - [backend.instructions.md](./instructions/backend.instructions.md)
   - [database.instructions.md](./instructions/database.instructions.md)
   - [testing.instructions.md](./instructions/testing.instructions.md)
   - [documentation.instructions.md](./instructions/documentation.instructions.md)
6. **Review** existing architectural and environment decisions in [docs/DECISIONS.md](../docs/DECISIONS.md). Never treat a `PROPOSED` ADR or an open decision (`OD-xx`) as approved.
7. **Identify** the active ticket in [docs/BACKLOG.md](../docs/BACKLOG.md) and confirm its scope and acceptance criteria before acting.
8. **Analyze** existing implementation and configuration files before proposing or applying changes.
9. **Avoid** unrelated modifications, speculative refactoring, or unrequested dependencies.
10. **Update** affected documentation (`PROJECT_STATUS.md`, `SESSION_HANDOFF.md`, `BACKLOG.md`, `CHANGELOG.md`, `DECISIONS.md`, and relevant technical docs) after completing changes.
11. **Report** executed tests, validation checks, and unverified areas honestly.
12. **Never** mark incomplete tasks as `DONE` and **never** invent completed work, credentials, accounts, or infrastructure URLs.

## Non-Negotiable Environment & Portability Guardrails
- Keep the repository **100% portable** across machines: no personal paths, usernames, emails, secrets, or machine-specific hardcoded configs.
- **Never** modify global host configuration: global Node.js version, global `JAVA_HOME`, PowerShell Execution Policy, global Git config, global VS Code settings, or external Docker/PostgreSQL instances.
- Use project-scoped tooling: Maven Wrapper (`./mvnw` / `mvnw.cmd`), `npm.cmd` or Git Bash when PowerShell script execution is restricted, and local PostgreSQL container host port `5433` (configured via `.env`, template in [`.env.example`](../.env.example)).
- Do **not** introduce Nx, microservices, or mandatory paid external AI dependencies.

## Epistemic Discipline
All documentation and status reports must explicitly distinguish between:
- **Confirmed requirements** | **Proposed requirements** | **Technical decisions** | **Open questions** | **Implemented functionality** | **Planned functionality**.
