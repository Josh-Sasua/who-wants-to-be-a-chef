# Product & Engineering Backlog

- **Allowed Statuses:** `BACKLOG` | `READY` | `IN_PROGRESS` | `BLOCKED` | `IN_REVIEW` | `DONE`
- **Priority Levels:** `P0` (Critical foundation/core loop) | `P1` (Core MVP feature) | `P2` (Release/expansion polish)

---

## Summary Board

Statuses describe the `develop` branch. On a feature branch, a ticket marked `DONE` is complete only after its merge into `develop`.

**Stage** is when a ticket must be ready. Stages are defined in [ROADMAP.md](./ROADMAP.md). Everything except "Post-MVP" is part of the initial production release.

| ID | Title | Priority | Status | Stage | Depends On |
|---|---|---|---|---|---|
| `CHEF-001` | Development Environment Assessment | P0 | `DONE` | Foundation | — |
| `CHEF-002` | Project Foundation and Documentation | P0 | `DONE` | Foundation | `CHEF-001` |
| `CHEF-003` | Git Repository Initialization | P0 | `DONE` | Foundation | `CHEF-002` |
| `CHEF-004` | Architecture and Domain Modeling | P0 | `DONE` | Foundation | `CHEF-002`, `CHEF-003` |
| `CHEF-005` | Database Design | P0 | `READY` | Foundation | `CHEF-004` |
| `CHEF-006` | Backend Bootstrap | P0 | `BACKLOG` | Foundation | `CHEF-004`, `CHEF-005` |
| `CHEF-007` | Frontend Bootstrap | P0 | `BACKLOG` | Foundation | `CHEF-004` |
| `CHEF-008` | Local Infrastructure | P0 | `BACKLOG` | Foundation | `CHEF-005`, `CHEF-006` |
| `CHEF-009` | Authentication | P0 | `BACKLOG` | Vertical slice | `CHEF-006`, `CHEF-007`, `CHEF-008` |
| `CHEF-010` | User Profiles | P1 | `BACKLOG` | Internal alpha | `CHEF-009` |
| `CHEF-011` | Recipe Management | P0 | `BACKLOG` | Vertical slice | `CHEF-006`, `CHEF-007`, `CHEF-008`, `CHEF-012`, `CHEF-044` |
| `CHEF-012` | Internationalization | P0 | `BACKLOG` | Foundation | `CHEF-006`, `CHEF-007` |
| `CHEF-013` | Quiz Engine | P0 | `BACKLOG` | Vertical slice | `CHEF-009`, `CHEF-011`, `CHEF-012` |
| `CHEF-014` | Learning Progression | P0 | `BACKLOG` | Vertical slice | `CHEF-011`, `CHEF-013`, `CHEF-035` |
| `CHEF-015` | Gamification | P1 | `BACKLOG` | Internal alpha | `CHEF-010`, `CHEF-014`, `CHEF-029` |
| `CHEF-016` | Leaderboards | P1 | `BACKLOG` | Public beta | `CHEF-010`, `CHEF-014`, `CHEF-034`, `CHEF-046` |
| `CHEF-017` | Asynchronous Multiplayer | P1 | `BACKLOG` | Public beta | `CHEF-013`, `CHEF-014`, `CHEF-034`, `CHEF-036`, `CHEF-046` |
| `CHEF-018` | AI Assistant | P1 | `BACKLOG` | Public beta | `CHEF-011`, `CHEF-012`, `CHEF-014`, `CHEF-035` |
| `CHEF-019` | Visual Identity | P1 | `BACKLOG` | Public beta | `CHEF-044` |
| `CHEF-020` | Italian Recipe Content | P1 | `BACKLOG` | Public beta | `CHEF-014`, `CHEF-026`, `CHEF-027` |
| `CHEF-021` | Android Integration | P1 | `BACKLOG` | Internal alpha | `CHEF-007`, `CHEF-044` |
| `CHEF-022` | Deployment | P1 | `BACKLOG` | Internal alpha | `CHEF-006`, `CHEF-007`, `CHEF-008` |
| `CHEF-023` | Google Play Publication | P2 | `BACKLOG` | Production | `CHEF-020`, `CHEF-021`, `CHEF-022`, `CHEF-038`, `CHEF-039`, `CHEF-041` |
| `CHEF-024` | Backoffice Foundation | P1 | `BACKLOG` | Internal alpha | `CHEF-007`, `CHEF-025` |
| `CHEF-025` | Administrative Authorization | P0 | `BACKLOG` | Internal alpha | `CHEF-009` |
| `CHEF-026` | Content Management | P1 | `BACKLOG` | Internal alpha | `CHEF-011`, `CHEF-013`, `CHEF-014`, `CHEF-024`, `CHEF-028` |
| `CHEF-027` | Bulk Content Import | P1 | `BACKLOG` | Public beta | `CHEF-026`, `CHEF-028` |
| `CHEF-028` | Media Storage | P1 | `BACKLOG` | Internal alpha | `CHEF-008`, `CHEF-025` |
| `CHEF-029` | Virtual Economy | P1 | `BACKLOG` | Internal alpha | `CHEF-009`, `CHEF-035` |
| `CHEF-030` | Cosmetic Inventory and Shop | P1 | `BACKLOG` | Public beta | `CHEF-010`, `CHEF-029` |
| `CHEF-031` | Shopping List | P1 | `BACKLOG` | Public beta | `CHEF-011`, `CHEF-014` |
| `CHEF-032` | Pantry Matching | P1 | `BACKLOG` | Public beta | `CHEF-011`, `CHEF-014` |
| `CHEF-033` | Guided Cooking | P1 | `BACKLOG` | Internal alpha | `CHEF-011`, `CHEF-014` |
| `CHEF-034` | Social Features | P1 | `BACKLOG` | Public beta | `CHEF-010`, `CHEF-036` |
| `CHEF-035` | Dynamic Configuration | P0 | `BACKLOG` | Foundation | `CHEF-006`, `CHEF-008` |
| `CHEF-036` | Notification System | P1 | `BACKLOG` | Public beta | `CHEF-010` |
| `CHEF-037` | Privacy-aware Analytics | P2 | `BACKLOG` | Public beta | `CHEF-009` |
| `CHEF-038` | Security and Privacy Review | P0 | `BACKLOG` | Public beta | `CHEF-022`, `CHEF-025`, `CHEF-041` |
| `CHEF-039` | Accessibility Review | P1 | `BACKLOG` | Public beta | `CHEF-045` |
| `CHEF-040` | Performance Review | P1 | `BACKLOG` | Public beta | `CHEF-022`, `CHEF-045` |
| `CHEF-041` | Account Deletion and Data Retention | P0 | `BACKLOG` | Public beta | `CHEF-009`, `CHEF-010` |
| `CHEF-042` | Premium Foundations | P2 | `BACKLOG` | Post-MVP | `CHEF-018`, `CHEF-029` |
| `CHEF-043` | Community Content | P2 | `BACKLOG` | Post-MVP | `CHEF-026`, `CHEF-049` |
| `CHEF-044` | Foundational Design System | P0 | `BACKLOG` | Foundation | `CHEF-007` |
| `CHEF-045` | First Vertical Slice | P0 | `BACKLOG` | Vertical slice | `CHEF-009`, `CHEF-011`, `CHEF-012`, `CHEF-013`, `CHEF-014`, `CHEF-044` |
| `CHEF-046` | Competitive Rating and Seasons | P1 | `BACKLOG` | Public beta | `CHEF-009`, `CHEF-035` |
| `CHEF-047` | Personalized Learning | P1 | `BACKLOG` | Internal alpha | `CHEF-014` |
| `CHEF-048` | Personal Recipe Book | P1 | `BACKLOG` | Internal alpha | `CHEF-010`, `CHEF-011` |
| `CHEF-049` | Moderation and Reporting | P1 | `BACKLOG` | Public beta | `CHEF-024`, `CHEF-025`, `CHEF-034` |
| `CHEF-050` | Offline Recipe Book | P2 | `BACKLOG` | Post-MVP | `CHEF-011`, `CHEF-042` |
| `CHEF-051` | Global Mastery | P1 | `BACKLOG` | Public beta | `CHEF-014`, `CHEF-030`, `CHEF-035` |
| `CHEF-052` | Catalog Editions and Completion Achievements | P1 | `BACKLOG` | Public beta | `CHEF-015`, `CHEF-026` |
| `CHEF-053` | Post-Catalog Activities | P2 | `BACKLOG` | Post-MVP | `CHEF-015`, `CHEF-047`, `CHEF-051`, `CHEF-052` |

External prerequisites: owner reference photographs for `CHEF-019`, and Android Studio for `CHEF-021`.

---

## Implementation Order

Ticket numbers are identifiers, not an order. This sequence respects every dependency and stage. Tickets next to each other can often run in parallel.

1. **Foundation:** `CHEF-001` → `CHEF-002` → `CHEF-003` → `CHEF-004` → `CHEF-005` → `CHEF-006` → `CHEF-007` → `CHEF-008` → `CHEF-012` → `CHEF-035` → `CHEF-044`
2. **Vertical slice:** `CHEF-009` → `CHEF-011` → `CHEF-013` → `CHEF-014` → `CHEF-045`
3. **Internal alpha:** `CHEF-025` → `CHEF-010` → `CHEF-021` → `CHEF-022` → `CHEF-024` → `CHEF-028` → `CHEF-026` → `CHEF-029` → `CHEF-015` → `CHEF-033` → `CHEF-047` → `CHEF-048`
4. **Public beta:** `CHEF-041` → `CHEF-038` → `CHEF-018` → `CHEF-019` → `CHEF-027` → `CHEF-020` → `CHEF-030` → `CHEF-031` → `CHEF-032` → `CHEF-036` → `CHEF-034` → `CHEF-039` → `CHEF-040` → `CHEF-046` → `CHEF-016` → `CHEF-017` → `CHEF-049` → `CHEF-051` → `CHEF-052` → `CHEF-037`
5. **Production:** `CHEF-023`
6. **Post-MVP:** `CHEF-053` → `CHEF-042` → `CHEF-043` → `CHEF-050`

Some tickets are delivered in steps:

| Ticket | First step | Completed in |
|---|---|---|
| `CHEF-009` | Guest sessions for the vertical slice | Internal alpha: registration, upgrade, recovery |
| `CHEF-013` | Four question types for the vertical slice | Internal alpha: all ten |
| `CHEF-018` | Static assistance | Production, optional: generative AI |
| `CHEF-020` | One or two regions for the beta | Production: 400 recipes |
| `CHEF-022` | Private test environment for the alpha | Production |
| `CHEF-035` | Read-only defaults | Internal alpha: editing in the Backoffice |
| `CHEF-052` | Editions and regional completion | Production: Italian edition finalized with 400 recipes |

A ticket is `DONE` only when all its steps are complete.

### Changes to existing dependencies

- `CHEF-014` no longer waits for `CHEF-010`: guests can learn without a profile.
- `CHEF-017` no longer waits for leaderboards. It needs rating (`CHEF-046`), friends, and notifications.
- `CHEF-019` no longer blocks `CHEF-021`. The base design moves forward to `CHEF-044`, before any feature screen.
- `CHEF-022` can start early, so the alpha has a private environment.

---

## Detailed Ticket Specifications

### `CHEF-001` — Development Environment Assessment
- **Status:** `DONE` | **Priority:** `P0` | **Dependencies:** None
- **Acceptance Criteria (Verified):** Read-only audit of OS, shells, Node/npm, JDK/Maven, Docker/PostgreSQL, Git, and VS Code extensions completed without altering system settings; blockers and compatibility rules documented.

### `CHEF-002` — Project Foundation and Documentation
- **Status:** `DONE` | **Priority:** `P0` | **Dependencies:** `CHEF-001`
- **Acceptance Criteria:** Isolated monorepo directories created; root portable configs (`.gitignore`, `.gitattributes`, `.editorconfig`, `.env.example`, `.vscode/extensions.json`) generated; persistent Copilot instructions and all 23 `docs/` files populated without placeholders, secrets, Git init, or global tool changes.

### `CHEF-003` — Git Repository Initialization
- **Status:** `DONE` | **Priority:** `P0` | **Dependencies:** `CHEF-002`
- **Preliminary Acceptance Criteria:** Initialize local Git repository in `who-wants-to-be-a-chef`; configure **repository-local** `user.name` and `user.email` without modifying global Git config; verify `.gitignore`/`.gitattributes` rules; create clean initial commit (and remote binding only if explicitly requested by owner).

### `CHEF-004` — Architecture and Domain Modeling
- **Status:** `DONE` | **Priority:** `P0` | **Dependencies:** `CHEF-002`, `CHEF-003`
- **Preliminary Acceptance Criteria:** Finalize bounded-context interfaces, domain aggregates, XP/mastery progression formulas, competitive rating math, streak timezone policy, and polymorphic quiz question contracts; record updates in `ARCHITECTURE.md`, `GAME_MECHANICS.md`, and `DECISIONS.md`.

### `CHEF-005` — Database Design
- **Status:** `READY` | **Priority:** `P0` | **Dependencies:** `CHEF-004`
- **Preliminary Acceptance Criteria:** Produce complete logical/physical relational table specifications, constraints, `*_translations` tables, recipe/question versioning columns, nutrition/allergen provenance columns, and index definitions in `DATABASE.md` and `database/`. Questions have no mandatory recipe key; recipe versions, question links, configuration snapshots, skill credits, mastery awards, and catalog editions are covered. Season ratings and daily reward counters are covered.

### `CHEF-006` — Backend Bootstrap
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-004`, `CHEF-005`
- **Preliminary Acceptance Criteria:** Verify project-scoped JDK 21 without modifying global `JAVA_HOME`; verify Spring Boot 4.2.x compatibility and record the exact version in `ADR-002`; scaffold Spring Boot in `backend/` with Maven Wrapper (`mvnw`/`mvnw.cmd`), baseline Flyway migration, RFC 9457 error handling, `/api/v1/health`, OpenAPI config, and passing JUnit + Testcontainers PostgreSQL 18 smoke test. No empty module packages or placeholder services are created.

### `CHEF-007` — Frontend Bootstrap
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-004`
- **Preliminary Acceptance Criteria:** Verify project-scoped Node 24 LTS (`>=24.15.0`) without changing global Node; scaffold Angular 22 + compatible TypeScript + Ionic 9 standalone shell in `frontend/` (no Nx); wire SCSS design tokens, responsive navigation shell, centralized error interceptor, and passing unit/build checks via `npm.cmd` or Git Bash. The workspace contains `chef-app`, `chef-backoffice`, and `shared` as described in [FRONTEND_STRUCTURE.md](./architecture/FRONTEND_STRUCTURE.md); both apps build separately.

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
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-006`, `CHEF-007`, `CHEF-008`, `CHEF-012`, `CHEF-044`
- **Preliminary Acceptance Criteria:** Implement country/region/category browsing, multi-filter search, favorite toggling, dynamic serving-size ingredient recalculation, ordered cooking steps, equipment/temperatures, techniques, common mistakes, substitutions, allergens, dietary filters, and provenance-tagged nutrition views.

### `CHEF-012` — Internationalization
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-006`, `CHEF-007`
- **Preliminary Acceptance Criteria:** Complete runtime UI switching (`it`/`en`), `Accept-Language`/profile locale negotiation on `/api/v1`, localized `ProblemDetail` error mapping, locale-aware number/unit formatting, and automated `it`/`en` translation parity checks.

### `CHEF-013` — Quiz Engine
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-009`, `CHEF-011`, `CHEF-012`
- **Preliminary Acceptance Criteria:** Support all ten question types in [QUESTION_TYPES.md](./game/QUESTION_TYPES.md), chef helps, accessible alternatives, localized prompts/options/explanations, recipe/step/technique links, idempotent answer submission, and 100% server-authoritative evaluation with zero answer leakage. General questions work without a recipe, and recipe questions are selected by recipe version.

### `CHEF-014` — Learning Progression
- **Status:** `BACKLOG` | **Priority:** `P0` | **Dependencies:** `CHEF-011`, `CHEF-013`, `CHEF-035`
- **Preliminary Acceptance Criteria:** Implement regional and difficulty-gated learning paths, XP earning, recipe stars and mastery, permanent access to unlocked recipes in the Recipe Book, and repeatable lesson review mode. Each available region has one open starter recipe; skill ranks count distinct lessons; XP keeps accumulating at level 50; first-completion rewards are never repeated.

### `CHEF-015` — Gamification
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-010`, `CHEF-014`, `CHEF-029`
- **Preliminary Acceptance Criteria:** Implement daily challenges, daily streak tracking, achievement/badge unlocking engine, regional completion indicators, and the interactive world map featuring Italy's 20 regions.

### `CHEF-016` — Leaderboards
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-010`, `CHEF-014`, `CHEF-034`, `CHEF-046`
- **Preliminary Acceptance Criteria:** Implement paginated Global, National, Friends, and Seasonal leaderboards plus personal rank lookup, maintaining strict separation between Learning XP boards and Competitive Rating boards.

### `CHEF-017` — Asynchronous Multiplayer
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-013`, `CHEF-014`, `CHEF-034`, `CHEF-036`, `CHEF-046`
- **Preliminary Acceptance Criteria:** Implement friend challenges and random matchmaking, turn-based asynchronous quiz rounds, match expiration handling, duplicate-submission idempotency, server-side match scoring, competitive rating updates, and match history. Extended time works outside ranked mode, and answers stay hidden until both players finish the round. All daily limits in [MULTIPLAYER.md](./game/MULTIPLAYER.md#applying-the-limits) hold with simultaneous settlements.

### `CHEF-018` — AI Assistant
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-011`, `CHEF-012`, `CHEF-014`, `CHEF-035`
- **Preliminary Acceptance Criteria:** Implement Cheferino & Cheferina contextual assistant with backend-only `AiChefPort`, configurable quotas, full operation without generative AI when `AI_ASSISTANT_ENABLED=false` using curated static tips, food-safety/allergen guardrails, and explicit UI labeling between verified recipe facts and AI suggestions. With a monthly budget of 0 EUR, no paid request reaches a provider.

### `CHEF-019` — Visual Identity
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-044`
- **Preliminary Acceptance Criteria:** Produce and integrate original app logo, icon set, badge artwork, interactive Italy/world SVG map styling, and original **Cheferino** and **Cheferina** character illustrations across Web and mobile shells.

### `CHEF-020` — Italian Recipe Content
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-014`, `CHEF-026`, `CHEF-027`
- **Preliminary Acceptance Criteria:** Author, validate, and seed all **20 Italian regions × 20 recipes = 400 original recipes** across the 9 categories and **15 to 25 questions per recipe** (about 6,000 to 10,000, each localized in `it` and `en`) with verified allergen and nutrition source metadata.

### `CHEF-021` — Android Integration
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-007`, `CHEF-044`
- **Preliminary Acceptance Criteria:** Install/configure Android Studio & SDK; add Capacitor 9 Android platform (`frontend/android`); configure app icons, splash screens, safe-area insets, deep links, hardware back-button behavior, encrypted token storage, and verify APK/AAB runs on emulator/device. The Android package contains no Backoffice code.

### `CHEF-022` — Deployment
- **Status:** `BACKLOG` | **Priority:** `P1` | **Dependencies:** `CHEF-006`, `CHEF-007`, `CHEF-008`
- **Preliminary Acceptance Criteria:** Configure zero/low-cost production hosting for Web frontend, Spring Boot API, and PostgreSQL 18 with automated backups, HTTPS/TLS, environment secrets, health monitoring, and GitHub Actions release workflows.

### `CHEF-023` — Google Play Publication
- **Status:** `BACKLOG` | **Priority:** `P2` | **Dependencies:** `CHEF-020`, `CHEF-021`, `CHEF-022`, `CHEF-038`, `CHEF-039`, `CHEF-041`
- **Preliminary Acceptance Criteria:** Complete privacy policy, data-safety declarations, content rating questionnaire, localized store listings (`it`/`en`), screenshots, signed release `.aab`, internal/closed test track validation, and Google Play production submission readiness.

### `CHEF-024` — Backoffice Foundation
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Internal alpha | **Dependencies:** `CHEF-007`, `CHEF-025`
- **Scope:** Desktop shell for staff in the structure approved in `ADR-015`: sign-in, navigation, permission-based menus, dashboard, audit view.
- **Preliminary Acceptance Criteria:** Staff can sign in; a `USER` gets `403` from every admin endpoint; no admin code is in the player bundle.
- **Specification:** [BACKOFFICE.md](./admin/BACKOFFICE.md)

### `CHEF-025` — Administrative Authorization
- **Status:** `BACKLOG` | **Priority:** `P0` | **Stage:** Internal alpha | **Dependencies:** `CHEF-009`
- **Scope:** Roles, permissions, resource rules, audit, and first `SUPER_ADMIN` provisioning.
- **Preliminary Acceptance Criteria:** The full matrix is covered by automated tests; no default credentials exist; the last `SUPER_ADMIN` cannot be removed; provisioning works only once. Self-approval is possible only for `SUPER_ADMIN` and creates a dedicated audit entry.
- **Specification:** [ROLE_PERMISSION_MATRIX.md](./admin/ROLE_PERMISSION_MATRIX.md)

### `CHEF-026` — Content Management
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Internal alpha | **Dependencies:** `CHEF-011`, `CHEF-013`, `CHEF-014`, `CHEF-024`, `CHEF-028`
- **Scope:** Editors for recipes, ingredients, techniques, and the ten question types; workflow, versions, translations, preview, rollback, withdrawal.
- **Preliminary Acceptance Criteria:** All transitions and checks work; publishing never changes active sessions; unreachable lessons block publication.
- **Specification:** [CONTENT_LIFECYCLE.md](./admin/CONTENT_LIFECYCLE.md)

### `CHEF-027` — Bulk Content Import
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-026`, `CHEF-028`
- **Scope:** JSON, Excel, CSV, and ZIP import with dry run, preview, report, and revert.
- **Preliminary Acceptance Criteria:** A dry run writes no content; repeating a job creates no duplicates; nothing is published; unsafe archives are rejected.
- **Specification:** [BULK_IMPORT.md](./admin/BULK_IMPORT.md)

### `CHEF-028` — Media Storage
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Internal alpha | **Dependencies:** `CHEF-008`, `CHEF-025`
- **Scope:** Media metadata, upload checks, renditions, rights, storage adapters, protected delivery.
- **Preliminary Acceptance Criteria:** Location data is removed; instructional images are refused to users with a locked recipe; adapters can be exchanged by configuration.
- **Specification:** [MEDIA_MANAGEMENT.md](./product/MEDIA_MANAGEMENT.md)

### `CHEF-029` — Virtual Economy
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Internal alpha | **Dependencies:** `CHEF-009`, `CHEF-035`
- **Scope:** Wallet, immutable ledger, reward sources, administrative corrections.
- **Preliminary Acceptance Criteria:** Concurrent requests never create a negative balance or a double reward; balance equals the ledger sum.
- **Specification:** [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md)

### `CHEF-030` — Cosmetic Inventory and Shop
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-010`, `CHEF-029`
- **Scope:** Cosmetic catalog, purchases, inventory, equipment slots, titles, emotes.
- **Preliminary Acceptance Criteria:** Purchases are atomic and idempotent; only owned items can be equipped; no item changes gameplay.
- **Specification:** [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md)

### `CHEF-031` — Shopping List
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-011`, `CHEF-014`
- **Scope:** Lists from several recipes, aggregation, manual items, overrides, synchronization.
- **Preliminary Acceptance Criteria:** All documented aggregation examples pass; incompatible units stay separate; the list is free.
- **Specification:** [SHOPPING_LIST.md](./product/SHOPPING_LIST.md)

### `CHEF-032` — Pantry Matching
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-011`, `CHEF-014`
- **Scope:** Pantry, safety filters, deterministic score, missing ingredients, substitutions.
- **Preliminary Acceptance Criteria:** All documented examples pass; a declared allergen always excludes the recipe unless a verified substitute removes it.
- **Specification:** [PANTRY_MATCHING.md](./product/PANTRY_MATCHING.md)

### `CHEF-033` — Guided Cooking
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Internal alpha | **Dependencies:** `CHEF-011`, `CHEF-014`
- **Scope:** "Cook with Me": steps, several timers, wake lock, pause, restore, local cache of the active recipe.
- **Preliminary Acceptance Criteria:** Timers are correct after closing the app; the step is restored; locked recipes are refused by the backend.
- **Specification:** [GUIDED_COOKING.md](./product/GUIDED_COOKING.md)

### `CHEF-034` — Social Features
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-010`, `CHEF-036`
- **Scope:** Search, friend code, QR, invitations, requests, blocking, predefined messages, head-to-head.
- **Preliminary Acceptance Criteria:** Blocks work in every direction and feature; there is no free text between users; guests are refused.
- **Specification:** [SOCIAL_FEATURES.md](./product/SOCIAL_FEATURES.md)

### `CHEF-035` — Dynamic Configuration
- **Status:** `BACKLOG` | **Priority:** `P0` | **Stage:** Foundation | **Dependencies:** `CHEF-006`, `CHEF-008`
- **Scope:** Typed, versioned configuration with validation, effective dates, rollback, flags, and snapshots.
- **Preliminary Acceptance Criteria:** Invalid values are rejected; active sessions keep their version; every change is audited. The first step provides read-only defaults for the vertical slice.
- **Specification:** [GAME_CONFIGURATION.md](./admin/GAME_CONFIGURATION.md)

### `CHEF-036` — Notification System
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-010`
- **Scope:** In-app inbox, preferences, local notifications, optional push adapter.
- **Preliminary Acceptance Criteria:** The app works without push; preferences are respected; texts are localized.
- **Specification:** [MODULE_BOUNDARIES.md](./domain/MODULE_BOUNDARIES.md)

### `CHEF-037` — Privacy-aware Analytics
- **Status:** `BACKLOG` | **Priority:** `P2` | **Stage:** Public beta | **Dependencies:** `CHEF-009`
- **Scope:** Minimal product metrics for learning, balancing, and stability.
- **Preliminary Acceptance Criteria:** No personal content or allergies are collected; consent rules are defined first; the app works with analytics off.
- **Specification:** [SECURITY.md](./SECURITY.md)

### `CHEF-038` — Security and Privacy Review
- **Status:** `BACKLOG` | **Priority:** `P0` | **Stage:** Public beta | **Dependencies:** `CHEF-022`, `CHEF-025`, `CHEF-041`
- **Scope:** Threat review, dependency and secret checks, access tests, privacy documentation with specialist input.
- **Preliminary Acceptance Criteria:** No open critical or high findings before the public beta; legal topics are assigned to a specialist.
- **Specification:** [SECURITY.md](./SECURITY.md)

### `CHEF-039` — Accessibility Review
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-045`
- **Scope:** Review of keyboard, screen reader, contrast, touch targets, question alternatives, and time limits.
- **Preliminary Acceptance Criteria:** All ten question types work without drag-and-drop; the decision on timed matches is recorded.
- **Specification:** [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md)

### `CHEF-040` — Performance Review
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-022`, `CHEF-045`
- **Scope:** Measurements of API, queries, startup, images, and leaderboards with realistic data.
- **Preliminary Acceptance Criteria:** Budgets are agreed and measured with 400 recipes and 10000 questions; problems have a plan.
- **Specification:** [TESTING.md](./TESTING.md)

### `CHEF-041` — Account Deletion and Data Retention
- **Status:** `BACKLOG` | **Priority:** `P0` | **Stage:** Public beta | **Dependencies:** `CHEF-009`, `CHEF-010`
- **Scope:** Export, deletion with grace period, anonymization, guest expiry.
- **Preliminary Acceptance Criteria:** Every module deletes or anonymizes its data; opponents keep an anonymous history; retention jobs can run twice safely.
- **Specification:** [USER_PROFILES.md](./product/USER_PROFILES.md)

### `CHEF-042` — Premium Foundations
- **Status:** `BACKLOG` | **Priority:** `P2` | **Stage:** Post-MVP | **Dependencies:** `CHEF-018`, `CHEF-029`
- **Scope:** Entitlement grants and quota tiers without a payment provider.
- **Preliminary Acceptance Criteria:** Core features never require an entitlement; plans can be granted manually for tests.
- **Specification:** [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md)

### `CHEF-043` — Community Content
- **Status:** `BACKLOG` | **Priority:** `P2` | **Stage:** Post-MVP | **Dependencies:** `CHEF-026`, `CHEF-049`
- **Scope:** Recipe submissions, ratings, comments, reports.
- **Preliminary Acceptance Criteria:** Submissions enter the editorial workflow as drafts; nothing is public before review.
- **Specification:** [BUSINESS_REQUIREMENTS.md](./BUSINESS_REQUIREMENTS.md)

### `CHEF-044` — Foundational Design System
- **Status:** `BACKLOG` | **Priority:** `P0` | **Stage:** Foundation | **Dependencies:** `CHEF-007`
- **Scope:** Tokens, light and dark themes, typography, base components, layouts, and placeholder characters, before feature screens.
- **Preliminary Acceptance Criteria:** Components pass automated accessibility checks; no fixed colors in features; mobile and desktop layouts work. Final brand assets stay in `CHEF-019`.
- **Specification:** [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md)

### `CHEF-045` — First Vertical Slice
- **Status:** `BACKLOG` | **Priority:** `P0` | **Stage:** Vertical slice | **Dependencies:** `CHEF-009`, `CHEF-011`, `CHEF-012`, `CHEF-013`, `CHEF-014`, `CHEF-044`
- **Scope:** End-to-end integration: guest access, small catalog, one complete lesson, validation, explanations, XP, unlock, recipe book, two languages.
- **Preliminary Acceptance Criteria:** The end-to-end test passes in `it` and `en`; repeated requests do not duplicate XP; no answer is visible before submission. Uses about 5 reviewed sample recipes.
- **Specification:** [ROADMAP.md](./ROADMAP.md)

### `CHEF-046` — Competitive Rating and Seasons
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-009`, `CHEF-035`
- **Scope:** Elo, divisions, placement, seasons, reset, anti-abuse.
- **Preliminary Acceptance Criteria:** All documented rating examples pass; settlement and reset run once per user. A match is settled in the season in which it started; late results never change the next season; the documented transition example passes, also with concurrent settlements.
- **Specification:** [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md)

### `CHEF-047` — Personalized Learning
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Internal alpha | **Dependencies:** `CHEF-014`
- **Scope:** Performance statistics and recommendations with reasons.
- **Preliminary Acceptance Criteria:** Results are deterministic; small samples give no weakness; every suggestion shows its reason.
- **Specification:** [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md)

### `CHEF-048` — Personal Recipe Book
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Internal alpha | **Dependencies:** `CHEF-010`, `CHEF-011`
- **Scope:** Favorites, collections, recently viewed, notes, adjustments, cooking history.
- **Preliminary Acceptance Criteria:** Verified recipes never change; notes are private; adjusted values are labelled.
- **Specification:** [RECIPE_BOOK.md](./product/RECIPE_BOOK.md)

### `CHEF-049` — Moderation and Reporting
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-024`, `CHEF-025`, `CHEF-034`
- **Scope:** Reports, moderation queue, actions, appeals, ranking exclusions.
- **Preliminary Acceptance Criteria:** Moderators cannot act on staff; every action is audited; the reporter stays anonymous.
- **Specification:** [BACKOFFICE.md](./admin/BACKOFFICE.md)

### `CHEF-050` — Offline Recipe Book
- **Status:** `BACKLOG` | **Priority:** `P2` | **Stage:** Post-MVP | **Dependencies:** `CHEF-011`, `CHEF-042`
- **Scope:** Downloaded recipes for use without a connection. Possible Premium feature.
- **Preliminary Acceptance Criteria:** Only unlocked recipes can be downloaded; withdrawn content is removed at the next connection.
- **Specification:** [RECIPE_BOOK.md](./product/RECIPE_BOOK.md)

### `CHEF-051` — Global Mastery
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-014`, `CHEF-030`, `CHEF-035`
- **Scope:** Configurable mastery track after level 50, permanent awards, cosmetic rewards, progress display.
- **Preliminary Acceptance Criteria:** Documented thresholds pass; one XP award can cross several tiers without duplicates; a new tier needs only configuration; threshold changes and a simulated level 100 expansion remove no award and pay no XP twice; XP earned at level 50 before this ticket is counted. Every tenth tier grants its cosmetic once, and an expansion to level 100 leaves the next mastery threshold unchanged.
- **Specification:** [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md)

### `CHEF-052` — Catalog Editions and Completion Achievements
- **Status:** `BACKLOG` | **Priority:** `P1` | **Stage:** Public beta | **Dependencies:** `CHEF-015`, `CHEF-026`
- **Scope:** Editions for regions and countries, completion and perfect achievements, current percentages.
- **Preliminary Acceptance Criteria:** Only finalized editions pay rewards; adding recipes changes percentages but no award; `ITALIAN_CUISINE_MASTERY` and `PERFECT_ITALIAN_CUISINE_MASTERY` need all 400 recipes; another country needs only data. Both Italian achievements pay 500 coins and their exclusive cosmetic once.
- **Specification:** [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md#8-regional-and-country-completion)

### `CHEF-053` — Post-Catalog Activities
- **Status:** `BACKLOG` | **Priority:** `P2` | **Stage:** Post-MVP | **Dependencies:** `CHEF-015`, `CHEF-047`, `CHEF-051`, `CHEF-052`
- **Scope:** Weekly review challenges, themed quizzes, gastronomic and seasonal cooking events, advanced mastery challenges, periodic catalog expansions.
- **Preliminary Acceptance Criteria:** Each activity is configured with dates and existing question or recipe data; rewards respect the existing limits and give no competitive advantage; earlier achievements never change. Split this ticket when the work is planned.
- **Specification:** [ROADMAP.md](./ROADMAP.md#keeping-players-after-the-catalog)
