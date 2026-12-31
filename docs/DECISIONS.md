# Architectural & Technical Decisions (ADR Log)

Statuses: `PROPOSED` (needs product owner approval) | `ACCEPTED` | `PRELIMINARY` | `SUPERSEDED` | `DEPRECATED`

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
- **Context:** Launch requires ~400 recipes and 6,000 to 10,000 quiz questions in Italian (`it`) and English (`en`), with future expansion to additional languages and countries.
- **Decision:** Store translatable domain fields in normalized `*_translations` tables keyed by `(entity_id, locale_code)` and UI chrome strings in the i18n files of each frontend application (paths in [FRONTEND_STRUCTURE.md](./architecture/FRONTEND_STRUCTURE.md)).
- **Rationale:** Preserves relational integrity, indexing, and future language extensibility without schema-altering column proliferation.

## ADR-008: Dual Progression Metrics (Learning XP vs. Competitive Rating)
- **Status:** `ACCEPTED`
- **Context:** Combining cumulative study effort with 1v1 matchmaking skill in a single score punishes experimentation or distorts fair matchmaking.
- **Decision:** Maintain monotonic **Learning XP** (progression, levels, recipe mastery) completely separate from skill-based **Competitive Rating** (asynchronous 1v1 matchmaking and ranked leaderboards).
- **Rationale:** Encourages risk-free learning and recipe exploration alongside fair competitive play.

## ADR-009: Hybrid Learning Progression
- **Status:** `ACCEPTED`
- **Context:** Levels alone do not describe what a user can cook.
- **Decision:** Combine global level, regional progress, and reusable cooking skills. Lesson availability and recipe unlocking are separate states, and prerequisites are typed data checked for cycles and reachability.
- **Rationale:** Skills work across regions and countries, and separate states prevent circular unlock conditions.
- **Details:** [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md)

## ADR-010: Asynchronous Match Format
- **Status:** `ACCEPTED`, including the seven-turn structure and answer visibility
- **Context:** Matches must work without players online at the same time and without permanently running game servers.
- **Decision:** Two players, six rounds of three questions, 20 seconds per question, 24 hours per turn, same questions for both. Time and points are decided by the server. Answers become visible when both players finish the round. Extended time is allowed outside ranked mode.
- **Review of differences:** the turn structure was compared with the approved requirements and has no conflicts. It adds one consequence: turns 2 to 6 contain six questions. Reward limits per mode are defined in OD-31.
- **Rationale:** Simple REST requests and stored deadlines are enough.
- **Details:** [MULTIPLAYER.md](./game/MULTIPLAYER.md)

## ADR-011: Immutable Published Content
- **Status:** `ACCEPTED` in principle; mechanisms are refined in `CHEF-005`
- **Context:** Corrections must not change active lessons, matches, or history.
- **Decision:** Published versions never change. Sessions point to exact versions, and progress points to the stable item. Recipe questions record the recipe version they were checked against.
- **Rationale:** Results stay explainable, and both players always see the same content.
- **Details:** [VERSIONING_STRATEGY.md](./architecture/VERSIONING_STRATEGY.md)

## ADR-012: Elo Rating with Seasons
- **Status:** `ACCEPTED`, with preliminary configurable values. Season transitions are defined in `ADR-022`
- **Context:** Ranked matches need a measure of skill that is independent of XP.
- **Decision:** Use Elo from 1000 with K = 32 for everyone, a floor of 0, and a seasonal reset halfway toward 1000. The earlier proposal of four K-factors was not adopted.
- **Rationale:** Elo is well known, easy to explain, and cheap to compute.
- **Details:** [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md)

## ADR-013: Single Cosmetic Currency with a Ledger
- **Status:** `ACCEPTED`
- **Context:** Rewards must motivate without selling advantages.
- **Decision:** Chef Coins are the only currency and buy only cosmetics and streak freezes. Every change is an immutable ledger entry with a unique source.
- **Rationale:** The ledger prevents double rewards and makes corrections traceable.
- **Details:** [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md)

## ADR-014: Consolidated Modules with One-way Dependencies
- **Status:** `ACCEPTED`
- **Context:** 31 functional areas are too many for separate modules, and free dependencies would create cycles.
- **Decision:** Use 23 modules in a fixed order. A module depends only on modules listed before it, and ports invert the few necessary exceptions. The modules are logical boundaries inside one application. A package is created only when its first ticket needs it.
- **Rationale:** Cycles become impossible and can be tested automatically.
- **Details:** [MODULE_DEPENDENCIES.md](./architecture/MODULE_DEPENDENCIES.md)

## ADR-015: Backoffice as a Separate Application in the Same Workspace
- **Status:** `ACCEPTED`
- **Context:** The Backoffice is for desktop and staff; the player app is for touch and the public.
- **Decision:** Use one Angular CLI workspace in `frontend/` with the projects `chef-app`, `chef-backoffice`, and `shared`, without Nx.
- **Rationale:** Admin code stays out of the Android app, with independent releases and no extra tool.
- **Details:** [BACKOFFICE.md](./admin/BACKOFFICE.md)

## ADR-016: Guest Upgrade in Place
- **Status:** `ACCEPTED`
- **Context:** Registration must keep progress without loss or duplication.
- **Decision:** Registration adds credentials to the guest account, which keeps its identifier. Signing in to a different existing account does not merge data in the MVP.
- **Rationale:** Without copying, the operation is naturally atomic and cannot be used to duplicate rewards.
- **Details:** [USER_PROFILES.md](./product/USER_PROFILES.md)

## ADR-017: Atomic Rewards and Transactional Outbox
- **Status:** `ACCEPTED`
- **Context:** XP, coins, and rating must be exact. Missions and notifications can arrive moments later.
- **Decision:** Settle rewards with direct calls in one transaction. Send other reactions through an outbox table, processed in the application.
- **Rationale:** Reliable without a message broker or additional cost.
- **Details:** [DATA_FLOWS.md](./architecture/DATA_FLOWS.md)

## ADR-018: Typed and Versioned Game Configuration
- **Status:** `ACCEPTED` in principle; the storage design is refined in `CHEF-005`
- **Context:** Balancing needs changes without releases, but not during active sessions.
- **Decision:** Keep game values as validated, versioned data with effective dates and snapshots. Executable rules are not allowed.
- **Rationale:** Safe changes, simple rollback, and explainable rewards.
- **Details:** [GAME_CONFIGURATION.md](./admin/GAME_CONFIGURATION.md)

## ADR-019: Global Mastery After Level 50
- **Status:** `ACCEPTED`; values are configurable, and titles are provisional (OD-23)
- **Context:** Active players reach level 50 long before they finish the catalog, and their XP must keep its value.
- **Decision:** Keep one lifetime XP total. Above 75000 XP, a configurable track gives a permanent mastery tier every 10000 XP, without a maximum, reset, or competitive advantage. The starting point never moves, even if the maximum level rises.
- **Rationale:** With a single total, XP is recorded once. A fixed starting point keeps earned tiers and partial progress when levels are added. A first draft with a moving starting point was rejected for this reason.
- **Details:** [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md)

## ADR-020: Catalog Editions for Completion Achievements
- **Status:** `ACCEPTED` for the outcome (new recipes never revoke achievements); the edition mechanism is refined in `CHEF-005`
- **Context:** The catalog grows, but "completed Italy" must keep its meaning.
- **Decision:** Regional and country achievements refer to a finalized, fixed list of recipes. Current percentages are calculated separately.
- **Rationale:** History stays true, and small catalogs in the alpha and beta cannot grant easy completion rewards.
- **Details:** [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md#8-regional-and-country-completion)

## ADR-021: Questions Independent of Recipes
- **Status:** `ACCEPTED`
- **Context:** Food safety, ingredients, techniques, and culture do not belong to one recipe.
- **Decision:** A question has a scope and optional links to recipes, skills, ingredients, and regions, plus at least one category. The recipe is never a mandatory foreign key of a question.
- **Rationale:** The same engine serves lessons, matches, and training, without artificial recipes.
- **Details:** [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md#11-associations)

## ADR-022: Season Assignment and Transition
- **Status:** `ACCEPTED` for assignment by start time and the 7-day grace period, as decided by the product owner. The mechanism below was defined at their request
- **Context:** Asynchronous matches can end after their season. Their results must count without changing ratings already in use in the new season.
- **Decision:** A ranked match belongs to the season in which it starts. Each user has one rating per season. The next opening rating is calculated from the rating at the exact end of the previous season, and late results change only the old season.
- **Alternatives rejected:** Assigning matches to the season in which they end lets players choose the season. Recalculating the new rating after late results changes matches already played. A pause between seasons stops ranked play for a week.
- **Rationale:** The result does not depend on the order in which late matches finish.
- **Details:** [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md#5-seasons)

---

## Open Product Decisions

There are no open product decisions. OD-01 to OD-32 are resolved below. Add new questions here, with the next free number.

Smaller technical values marked **(proposed)** in the detailed documents can be confirmed in the ticket that implements them.

---

## Resolved Product Decisions

Approved by the product owner on 2026-12-31. The first recommendation is kept as history.

| ID | Question | First recommendation | Approved outcome |
|---|---|---|---|
| OD-01 | Scope of the difficulty multiplier | Question XP, completion, perfect, and record bonuses | Question XP and lesson-related completion bonuses |
| OD-02 | Several helps on one question | One 50% reduction | One 50% reduction, never stacked |
| OD-03 | Helps and stars | No effect | No effect |
| OD-04 | Repetition within 24 hours | 10% | 10% of repeatable XP |
| OD-05 | Personal record bonus | 5 XP x difficulty per additional correct answer | As recommended, never twice for the same score |
| OD-06 | Daily cap for repeated lessons | 200 XP | 200 XP, without limiting first-time progress |
| OD-07 | Starter recipes | Recipe and lesson both open | **One per available region**, fully unlocked: 20 open and 380 to unlock |
| OD-08 | Answer visibility in matches | After both finish the round | As recommended, with rules for expired and abandoned matches |
| OD-09 | Extended time | Training and friendly | **All modes except ranked**; ranked stays at 20 seconds |
| OD-10 | Ranked questions on locked recipes | Allowed, without the procedure | As recommended |
| OD-11 | Rewards by mode | Ranked and casual in full, friendly limited, training none | Ranked and casual pay, friendly is limited, training never affects the rating. Limits in OD-31 |
| OD-12 | Elo parameters | K 40/32/24/16, floor 0, 50% reset | **K 32 for everyone**, floor 0, reset halfway toward 1000, three-month seasons |
| OD-13 | Guest signing in to an existing account | No merge | No automatic merge, clear warning; new registration keeps progress |
| OD-14 | Guest coins and modes | Coins yes, casual no | Guests earn coins and can train; no casual, ranked, or friendly. Spending confirmed in OD-29 |
| OD-15 | Weekly missions | Two | Two, plus three daily |
| OD-16 | Coin income and freeze price | Measure in the alpha; 200 | As recommended; values unchanged until measured |
| OD-17 | Level 50 in about 77 days | Accept for the alpha | Accepted for the alpha, review before the beta |
| OD-18 | Backoffice location | Separate application in the workspace | Approved, without Nx |
| OD-19 | Approval by a single administrator | Audited exception | Audited exception for `SUPER_ADMIN`; the normal workflow stays separate |
| OD-20 | Skill milestones | 1, 3, 8 | Basic 1, Intermediate 3, Advanced 8 **distinct** lessons |
| OD-21 | Street food and single-course meals in matches | Regional cuisine | May appear there; recipe categories do not change |
| OD-22 | AI quotas and budget | 0, 5, 50; budget to be decided | 0, 5, 50; **monthly budget 0 EUR**, AI disabled, no paid request with a zero budget |
| OD-23 | Name and titles | Specialist review | Provisional until a trademark review; no legal clearance claimed |
| OD-24 | Repetition of completion rewards | Once per recipe | Once per recipe, also across content versions. Perfect bonus confirmed in OD-30 |
| OD-25 | Module consolidation | Approve | 23 logical modules approved, not microservices |
| OD-26 | Streak milestones after a broken streak | Once per user | Once per user and milestone |
| OD-27 | Meaning of the mastery thresholds | Totals since level 50 | Cumulative: 85000, 95000, 105000, 115000, and 125000 XP |
| OD-28 | Progress after Mastery V | Linear, 10000 XP each | Linear, without a maximum, configurable. **A level expansion must not move the next threshold**, which replaced the first design |
| OD-29 | Guests spending coins | Yes | Guests earn and spend; wallet, inventory, and equipped items survive registration |
| OD-30 | Repetition of the perfect bonus | Once per recipe | Once per user and stable recipe, across versions and translations |
| OD-31 | Match rewards and limits | Draw 15 XP; training none; 3 friendly; 5 paid victories; 10 casual matches; suspension after 3 forfeits | As recommended, but the casual limit is **200 XP a day**. Also 10 active matches and 3 ranked matches per opponent in 24 hours. The placement display was not decided and stays a proposal |
| OD-32 | Rewards for mastery and Italian achievements | Cosmetics; 500 coins and a title each | I to V: title and frame. From VI: numbered badge. Every 10 tiers: exclusive cosmetic. Italian mastery: 500 coins and title. Perfect: 500 coins and legendary uniform |
