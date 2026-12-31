# Changelog

All notable architectural, documentation, and implementation milestones for **Who Wants to Be a Chef?** (`who-wants-to-be-a-chef`) are recorded in this file.

---

## [Unreleased]

### Added — `CHEF-004` (2026-12-31, Done with the merge into `develop`)
- Added detailed specifications in `docs/domain/`, `docs/game/`, `docs/product/`, `docs/admin/`, and `docs/architecture/`.
- Added [REQUIREMENTS_TRACEABILITY.md](./REQUIREMENTS_TRACEABILITY.md) with permanent requirement identifiers.
- Added `ADR-009` to `ADR-022`, with registers of resolved and open product decisions.
- Added the [mastery system](./game/MASTERY_SYSTEM.md) after level 50, and catalog editions for regional and country achievements.
- Added tickets `CHEF-024` to `CHEF-053`, delivery stages, and an implementation order.

### Changed — `CHEF-004`
- Replaced earlier proposals: matches now have six rounds and 24-hour turns, there are ten question types, and recipes have 15 to 25 questions.
- Turned `GAME_MECHANICS.md` into an index and moved module, structure, and ER details to the new documents.
- Changed some ticket dependencies, listed in [BACKLOG.md](./BACKLOG.md#changes-to-existing-dependencies).
- Resolved OD-27 to OD-32: cumulative mastery thresholds with unlimited linear tiers, a mastery track that level expansions never move, guest spending, and daily match limits.
- Defined the season transition: matches belong to the season in which they start, with a 7-day grace period and one rating per season.
- Added post-catalog activities to the post-MVP plan.
- Applied the approved decisions OD-01 to OD-26. The main changes are one starter recipe per region, K-factor 32 for everyone, and extended time in all modes except ranked.
- Questions can exist without a recipe, and recipe questions refer to a recipe version.
- Defined one Angular workspace with `chef-app`, `chef-backoffice`, and `shared`.
- Recalculated the progression and economy simulations.
- Set the example AI values in `.env.example` to 5 requests a day and a monthly budget of 0 EUR.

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
