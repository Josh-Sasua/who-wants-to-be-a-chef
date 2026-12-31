# Changelog

All notable architectural, documentation, and implementation milestones for **Who Wants to Be a Chef?** (`who-wants-to-be-a-chef`) are recorded in this file.

---

## [Unreleased]

### Changed — `CHEF-003` (2026-12-31, Done)
- Initialized the local Git repository on `main`, configured a repository-local identity, and created the initial foundation commit.
- Configured the public GitHub repository as `origin` and published `main` and `develop`.
- Documented the Git branching strategy and Conventional Commits in [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md#6-git-workflow).
- Corrected `ADR-006`: removed offline and permanent zero-cost guarantees; core functionality works without generative AI, online features require backend connectivity, and offline recipe access is a future enhancement.
- Corrected `ADR-002`: architecture remains accepted; the exact Spring Boot version is preliminary until `CHEF-006`.
- Aligned affected documents with both corrections and marked `CHEF-002` as `DONE`.
- Extended [`.gitignore`](../.gitignore) with private key and certificate patterns.
- Replaced trailing-space line breaks in Markdown headers with lists.

### Added — `CHEF-002` (2026-12-31, Done)
- Created isolated monorepo directory structure (`frontend/`, `backend/`, `database/`, `infra/`, `assets/`, `docs/`, `.github/instructions/`, `.github/workflows/`, `.vscode/`).
- Added portable root configuration files: [`README.md`](../README.md), [`.gitignore`](../.gitignore), [`.gitattributes`](../.gitattributes), [`.editorconfig`](../.editorconfig), [`.env.example`](../.env.example) (defaulting local PostgreSQL container host port to `5433` and `AI_ASSISTANT_ENABLED=false`), and [`.vscode/extensions.json`](../.vscode/extensions.json).
- Established persistent AI coding memory via [`.github/copilot-instructions.md`](../.github/copilot-instructions.md) and path-scoped instruction files (`frontend`, `backend`, `database`, `testing`, `documentation`).
- Authored all 23 single-source-of-truth project documents in `docs/` covering vision, functional requirements, modular monolith & Angular/Ionic/Capacitor architecture, PostgreSQL 18 conceptual ER schema, REST `/api/v1` standards, game mechanics, Cheferino & Cheferina AI safety/fallback rules, bilingual (`it`/`en`) i18n, security, testing, portable development setup, cost management, culinary content rules, ADRs (`ADR-001`–`ADR-008`), roadmap, and backlog (`CHEF-001`–`CHEF-023`).

### Assessed — `CHEF-001` (2026-12-31, Done)
- Completed read-only development environment assessment and recorded project-scoped toolchain and portability decisions in [DECISIONS.md](./DECISIONS.md) and [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md).
