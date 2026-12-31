# Architectural & Technical Decisions (ADR Log)

Statuses: `ACCEPTED` | `PRELIMINARY` | `SUPERSEDED` | `DEPRECATED`

---

## ADR-001: Simple Monorepo Without Nx
- **Status:** `ACCEPTED`
- **Context:** The project comprises one Angular/Ionic frontend, one Maven-based Spring Boot backend, database/infra definitions, and shared documentation, and must remain lightweight and portable across machines.
- **Decision:** Use a plain directory-based monorepo (`frontend/`, `backend/`, `database/`, `infra/`, `assets/`, `docs/`) without introducing Nx.
- **Rationale:** Backend builds use Maven Wrapper while frontend builds use Angular CLI; Nx adds extra Node plugin coupling and upgrade friction without multi-app frontend sharing needs.

## ADR-002: Modular Monolith Backend & Versioned REST API
- **Status:** `ACCEPTED` for the architecture; the exact Spring Boot version is `PRELIMINARY` until compatibility verification in `CHEF-006`
- **Context:** Solo/small-team personal project with an initial target of zero recurring infrastructure cost while covering rich domains (auth, recipes, learning, quizzes, 1v1 multiplayer, leaderboards, optional AI).
- **Decision:** Build a single Spring Boot (Java 21) modular monolith organized by feature package, exposing versioned REST endpoints under `/api/v1` with server-authoritative game logic. Spring Boot 4.2.x is the preliminary version target; `CHEF-006` must verify compatibility and record the exact version here.
- **Rationale:** Avoids distributed network overhead, the hosting footprint of multiple services, and cross-service transaction complexity while keeping clean internal module boundaries.

## ADR-003: Cross-Platform Client Strategy (Angular 22 + Ionic 9 + Capacitor 9)
- **Status:** `PRELIMINARY` *(versions subject to compatibility check in `CHEF-007`)*
- **Context:** Primary target is Android, secondary target is Web, and future target is iOS, with strong TypeScript and maintainable component architecture.
- **Decision:** Target Angular 22 (Standalone components, Signals, `@if`/`@for`/`@switch`, strict TypeScript `>=6.0 <6.1`), Ionic 9, and Capacitor 9; defer Android Studio/SDK installation until `CHEF-021`.
- **Rationale:** Delivers a single mobile-first codebase for Android and Web while allowing early phases (`CHEF-007`–`CHEF-020`) to iterate rapidly in Web/responsive mobile viewports before native packaging.

## ADR-004: Strictly Project-Scoped Toolchains (Zero Global Host Mutation)
- **Status:** `ACCEPTED`
- **Context:** Development machines may host other projects requiring older global Node.js (e.g., Node 22.22.0), older global `JAVA_HOME` (e.g., JRE 17), or `Restricted` PowerShell Execution Policy.
- **Decision:** Never alter global Node.js, global `JAVA_HOME`, global `PATH`, PowerShell Execution Policy, or global Git/VS Code settings. Use Maven Wrapper (`mvnw`/`mvnw.cmd`), Git Bash or `npm.cmd`/`npx.cmd`, repo-local Git identity (`CHEF-003`), and session/IDE-local untracked JDK 21 and Node 24 LTS (`>=24.15.0`) path overrides.
- **Rationale:** Protects coexisting projects on any developer workstation and guarantees clean portability across machines via GitHub.

## ADR-005: PostgreSQL 18 with Flyway & Local Host Port 5433
- **Status:** `ACCEPTED`
- **Context:** Relational integrity is essential for localized recipes, unit conversions, quiz versioning, and user progression; port `5432` is frequently occupied by local PostgreSQL installations.
- **Decision:** Standardize on PostgreSQL 18 managed exclusively via Flyway migrations, binding the local Docker Compose container to host port `5433` (`5433:5432`) by default via `.env`, and using Testcontainers for automated integration tests.
- **Rationale:** Prevents local port collisions, enforces reproducible schema evolution, and keeps integration tests self-contained.

## ADR-006: Optional, Provider-Independent Backend AI Adapter
- **Status:** `ACCEPTED`
- **Context:** Cheferino and Cheferina provide contextual cooking help, but core functionality must not depend on generative AI, provider credentials must never reach the frontend, and the initial budget target is zero recurring costs.
- **Decision:** Isolate AI integration behind a backend-only `AiChefPort` disabled by default (`AI_ASSISTANT_ENABLED=false`), backed by curated static culinary guidance in PostgreSQL, configurable quotas, food-safety/allergen filters, and explicit UI badges separating verified recipe data from AI suggestions.
- **Rationale:** Core functionality works without generative AI or an AI vendor, while a provider can be enabled safely later.
- **Scope and Limits:**
  - Core functionality must work without generative AI.
  - Backend connectivity is required for online features, including the curated static guidance served from PostgreSQL.
  - Offline recipe access is a future enhancement, not part of this decision or the MVP.
  - Zero recurring costs are an initial target, not a permanent guarantee; see [COST_MANAGEMENT.md](./COST_MANAGEMENT.md).

## ADR-007: Table-Based Content Localization (`*_translations`)
- **Status:** `ACCEPTED`
- **Context:** Launch requires ~400 recipes and ~6,000 quiz questions in Italian (`it`) and English (`en`), with future expansion to additional languages and countries.
- **Decision:** Store translatable domain fields in normalized `*_translations` tables keyed by `(entity_id, locale_code)` and UI chrome strings in `frontend/src/assets/i18n/{locale}.json`.
- **Rationale:** Preserves relational integrity, indexing, and future language extensibility without schema-altering column proliferation.

## ADR-008: Dual Progression Metrics (Learning XP vs. Competitive Rating)
- **Status:** `ACCEPTED`
- **Context:** Combining cumulative study effort with 1v1 matchmaking skill in a single score punishes experimentation or distorts fair matchmaking.
- **Decision:** Maintain monotonic **Learning XP** (progression, levels, recipe mastery) completely separate from skill-based **Competitive Rating** (asynchronous 1v1 matchmaking and ranked leaderboards).
- **Rationale:** Encourages risk-free learning and recipe exploration alongside fair competitive play.
