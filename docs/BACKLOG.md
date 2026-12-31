# Product & Engineering Backlog

- **Allowed Statuses:** `BACKLOG` | `READY` | `IN_PROGRESS` | `BLOCKED` | `IN_REVIEW` | `DONE`
- **Priority Levels:** `P0` (Critical foundation/core loop) | `P1` (Core MVP feature) | `P2` (Release/expansion polish)

---

## Summary Board

| ID | Title | Priority | Status | Depends On |
|---|---|---|---|---|
| `CHEF-001` | Development Environment Assessment | P0 | `DONE` | — |
| `CHEF-002` | Project Foundation and Documentation | P0 | `DONE` | `CHEF-001` |
| `CHEF-003` | Git Repository Initialization | P0 | `IN_PROGRESS` | `CHEF-002` |
| `CHEF-004` | Architecture and Domain Modeling | P0 | `BACKLOG` | `CHEF-002`, `CHEF-003` |
| `CHEF-005` | Database Design | P0 | `BACKLOG` | `CHEF-004` |
| `CHEF-006` | Backend Bootstrap | P0 | `BACKLOG` | `CHEF-004`, `CHEF-005` |
| `CHEF-007` | Frontend Bootstrap | P0 | `BACKLOG` | `CHEF-004` |
| `CHEF-008` | Local Infrastructure | P0 | `BACKLOG` | `CHEF-005`, `CHEF-006` |
| `CHEF-009` | Authentication | P0 | `BACKLOG` | `CHEF-006`, `CHEF-007`, `CHEF-008` |
| `CHEF-010` | User Profiles | P1 | `BACKLOG` | `CHEF-009` |
| `CHEF-011` | Recipe Management | P0 | `BACKLOG` | `CHEF-006`, `CHEF-007`, `CHEF-008` |
| `CHEF-012` | Internationalization | P0 | `BACKLOG` | `CHEF-006`, `CHEF-007` |
| `CHEF-013` | Quiz Engine | P0 | `BACKLOG` | `CHEF-009`, `CHEF-011`, `CHEF-012` |
| `CHEF-014` | Learning Progression | P0 | `BACKLOG` | `CHEF-010`, `CHEF-011`, `CHEF-013` |
| `CHEF-015` | Gamification | P1 | `BACKLOG` | `CHEF-010`, `CHEF-014` |
| `CHEF-016` | Leaderboards | P1 | `BACKLOG` | `CHEF-010`, `CHEF-014` |
| `CHEF-017` | Asynchronous Multiplayer | P1 | `BACKLOG` | `CHEF-010`, `CHEF-013`, `CHEF-016` |
| `CHEF-018` | AI Assistant | P1 | `BACKLOG` | `CHEF-011`, `CHEF-012` |
| `CHEF-019` | Visual Identity | P1 | `BACKLOG` | `CHEF-007` + owner reference photos |
| `CHEF-020` | Italian Recipe Content | P1 | `BACKLOG` | `CHEF-011`, `CHEF-012`, `CHEF-013`, `CHEF-014` |
| `CHEF-021` | Android Integration | P1 | `BACKLOG` | `CHEF-007`, `CHEF-019` + Android Studio setup |
| `CHEF-022` | Deployment | P1 | `BACKLOG` | `CHEF-006`–`CHEF-020` |
| `CHEF-023` | Google Play Publication | P2 | `BACKLOG` | `CHEF-021`, `CHEF-022` |

---

## Detailed Ticket Specifications

### `CHEF-001` — Development Environment Assessment
- **Status:** `DONE` | **Priority:** `P0` | **Dependencies:** None
- **Acceptance Criteria (Verified):** Read-only audit of OS, shells, Node/npm, JDK/Maven, Docker/PostgreSQL, Git, and VS Code extensions completed without altering system settings; blockers and compatibility rules documented.

### `CHEF-002` — Project Foundation and Documentation
- **Status:** `DONE` | **Priority:** `P0` | **Dependencies:** `CHEF-001`
- **Acceptance Criteria:** Isolated monorepo directories created; root portable configs (`.gitignore`, `.gitattributes`, `.editorconfig`, `.env.example`, `.vscode/extensions.json`) generated; persistent Copilot instructions and all 23 `docs/` files populated without placeholders, secrets, Git init, or global tool changes.

### `CHEF-003` — Git Repository Initialization
- **Status:** `IN_PROGRESS` *(Phase 2: local identity and initial commit; remote and push pending)* | **Priority:** `P0` | **Dependencies:** `CHEF-002`
- **Preliminary Acceptance Criteria:** Initialize local Git repository in `who-wants-to-be-a-chef`; configure **repository-local** `user.name` and `user.email` without modifying global Git config; verify `.gitignore`/`.gitattributes` rules; create clean initial commit (and remote binding only if explicitly requested by owner).

### `CHEF-004` — Architecture and Domain Modeling
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-002`, `CHEF-003`
- **Preliminary Acceptance Criteria:** Finalize bounded-context interfaces, domain aggregates, XP/mastery progression formulas, competitive rating math, streak timezone policy, and polymorphic quiz question contracts; record updates in `ARCHITECTURE.md`, `GAME_MECHANICS.md`, and `DECISIONS.md`.

### `CHEF-005` — Database Design
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-004`
- **Preliminary Acceptance Criteria:** Produce complete logical/physical relational table specifications, constraints, `*_translations` tables, recipe/question versioning columns, nutrition/allergen provenance columns, and index definitions in `DATABASE.md` and `database/`.

### `CHEF-006` — Backend Bootstrap
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-004`, `CHEF-005`
- **Preliminary Acceptance Criteria:** Verify project-scoped JDK 21 without modifying global `JAVA_HOME`; verify Spring Boot 4.2.x compatibility and record the exact version in `ADR-002`; scaffold Spring Boot in `backend/` with Maven Wrapper (`mvnw`/`mvnw.cmd`), baseline Flyway migration, RFC 9457 error handling, `/api/v1/health`, OpenAPI config, and passing JUnit + Testcontainers PostgreSQL 18 smoke test.

### `CHEF-007` — Frontend Bootstrap
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-004`
- **Preliminary Acceptance Criteria:** Verify project-scoped Node 24 LTS (`>=24.15.0`) without changing global Node; scaffold Angular 22 + compatible TypeScript + Ionic 9 standalone shell in `frontend/` (no Nx); wire SCSS design tokens, responsive navigation shell, centralized error interceptor, and passing unit/build checks via `npm.cmd` or Git Bash.

### `CHEF-008` — Local Infrastructure
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-005`, `CHEF-006`
- **Preliminary Acceptance Criteria:** Create `infra/compose.yaml` running PostgreSQL 18 mapped to host port `5433` via `.env` variables, with healthcheck, named volume, and verified end-to-end connectivity from the Spring Boot `local` profile; add baseline GitHub Actions CI workflow.

### `CHEF-009` — Authentication
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-006`, `CHEF-007`, `CHEF-008`
- **Preliminary Acceptance Criteria:** Implement guest session creation, email/password registration, login, logout, token refresh, password recovery, and atomic idempotent migration of guest progress into a newly registered account across backend and frontend.

### `CHEF-010` — User Profiles
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-009`
- **Preliminary Acceptance Criteria:** Implement unique username validation, avatar selection, preferred language persistence, XP/level/competitive-rating display, personal statistics summary, earned achievements view, and favorite recipes management.

### `CHEF-011` — Recipe Management
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-006`, `CHEF-007`, `CHEF-008`
- **Preliminary Acceptance Criteria:** Implement country/region/category browsing, multi-filter search, favorite toggling, dynamic serving-size ingredient recalculation, ordered cooking steps, equipment/temperatures, techniques, common mistakes, substitutions, allergens, dietary filters, and provenance-tagged nutrition views.

### `CHEF-012` — Internationalization
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-006`, `CHEF-007`
- **Preliminary Acceptance Criteria:** Complete runtime UI switching (`it`/`en`), `Accept-Language`/profile locale negotiation on `/api/v1`, localized `ProblemDetail` error mapping, locale-aware number/unit formatting, and automated `it`/`en` translation parity checks.

### `CHEF-013` — Quiz Engine
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-009`, `CHEF-011`, `CHEF-012`
- **Preliminary Acceptance Criteria:** Support all 7 initial question types (plus extensible schema hook for future image questions), localized prompts/options/explanations, recipe/step/technique links, idempotent answer submission, and 100% server-authoritative evaluation with zero answer leakage.

### `CHEF-014` — Learning Progression
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-010`, `CHEF-011`, `CHEF-013`
- **Preliminary Acceptance Criteria:** Implement regional and difficulty-gated learning paths, XP earning, recipe mastery tiers, permanent access to unlocked recipes in the Recipe Book, and repeatable lesson review mode.

### `CHEF-015` — Gamification
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-010`, `CHEF-014`
- **Preliminary Acceptance Criteria:** Implement daily challenges, daily streak tracking, achievement/badge unlocking engine, regional completion indicators, and the interactive world map featuring Italy's 20 regions.

### `CHEF-016` — Leaderboards
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-010`, `CHEF-014`
- **Preliminary Acceptance Criteria:** Implement paginated Global, National, Friends, and Seasonal leaderboards plus personal rank lookup, maintaining strict separation between Learning XP boards and Competitive Rating boards.

### `CHEF-017` — Asynchronous Multiplayer
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-010`, `CHEF-013`, `CHEF-016`
- **Preliminary Acceptance Criteria:** Implement friend challenges and random matchmaking, turn-based asynchronous quiz rounds, match expiration handling, duplicate-submission idempotency, server-side match scoring, competitive rating updates, and match history.

### `CHEF-018` — AI Assistant
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-011`, `CHEF-012`
- **Preliminary Acceptance Criteria:** Implement Cheferino & Cheferina contextual assistant with backend-only `AiChefPort`, configurable quotas, full operation without generative AI when `AI_ASSISTANT_ENABLED=false` using curated static tips, food-safety/allergen guardrails, and explicit UI labeling between verified recipe facts and AI suggestions.

### `CHEF-019` — Visual Identity
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-007` + owner-supplied reference photographs
- **Preliminary Acceptance Criteria:** Produce and integrate original app logo, icon set, badge artwork, interactive Italy/world SVG map styling, and original **Cheferino** and **Cheferina** character illustrations across Web and mobile shells.

### `CHEF-020` — Italian Recipe Content
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-011`, `CHEF-012`, `CHEF-013`, `CHEF-014`
- **Preliminary Acceptance Criteria:** Author, validate, and seed all **20 Italian regions × 20 recipes = 400 original recipes** across the 9 categories and ~**6,000 localized (`it`/`en`) quiz questions** (~15/recipe) with verified allergen and nutrition source metadata.

### `CHEF-021` — Android Integration
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-007`, `CHEF-019` + deferred Android Studio/SDK setup
- **Preliminary Acceptance Criteria:** Install/configure Android Studio & SDK; add Capacitor 9 Android platform (`frontend/android`); configure app icons, splash screens, safe-area insets, deep links, hardware back-button behavior, encrypted token storage, and verify APK/AAB runs on emulator/device.

### `CHEF-022` — Deployment
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-006`–`CHEF-020`
- **Preliminary Acceptance Criteria:** Configure zero/low-cost production hosting for Web frontend, Spring Boot API, and PostgreSQL 18 with automated backups, HTTPS/TLS, environment secrets, health monitoring, and GitHub Actions release workflows.

### `CHEF-023` — Google Play Publication
- **Status:** `BACKLOG` | **Priority:** `P2` | **Dependencies:** `CHEF-021`, `CHEF-022`
- **Preliminary Acceptance Criteria:** Complete privacy policy, data-safety declarations, content rating questionnaire, localized store listings (`it`/`en`), screenshots, signed release `.aab`, internal/closed test track validation, and Google Play production submission readiness.
