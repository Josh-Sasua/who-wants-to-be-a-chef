# System Architecture

**Implementation Status:** Architectural blueprint established in `CHEF-002` (**preliminary targets**; detailed domain modeling scheduled for `CHEF-004`). Zero runtime services implemented yet.

Related decisions: [DECISIONS.md](./DECISIONS.md) (`ADR-001` through `ADR-008`).

---

## 1. Architectural Style & Guiding Principles

1. **Simple Monorepo (No Nx):** Clear top-level separation (`frontend/`, `backend/`, `database/`, `infra/`, `assets/`, `docs/`) without workspace meta-build overhead (`ADR-001`).
2. **Modular Monolith Backend:** Single deployable Spring Boot service partitioned into cohesive domain packages with strict internal boundaries (`ADR-002`). Avoids distributed-systems complexity and limits hosting costs while preserving clean seams if future extraction is ever needed.
3. **Feature-Based Cross-Platform Frontend:** Single Angular 22 + Ionic 9 codebase packaged for Android (and future iOS) via Capacitor 9 and served directly as a responsive Web app (`ADR-003`).
4. **Server-Authoritative Game Integrity:** Clients render prompts and collect answers; the backend alone holds canonical scoring, XP calculation, streak verification, and competitive rating logic.
5. **Optional AI:** Every core user journey (recipes, learning, quizzes, leaderboards, 1v1 matches) operates deterministically on PostgreSQL without requiring generative AI or paid SaaS APIs. These journeys require backend connectivity; offline recipe access is a future enhancement (`ADR-006`).

---

## 2. System Context Diagram

```mermaid
flowchart TB
    PlayerAndroid["Player (Android App via Capacitor)"]
    PlayerWeb["Player (Web Browser)"]

    subgraph Monorepo["Who Wants to Be a Chef? Platform"]
        FE["Frontend SPA / Mobile Shell<br/>(Angular 22 + Ionic 9 + Capacitor 9)"]
        BE["Backend Modular Monolith<br/>(Java 21 + Spring Boot REST API)"]
        DB[("PostgreSQL 18<br/>Relational Store + Flyway")]
    end

    AIProvider["Optional External LLM Provider<br/>(Disabled by default; pluggable via adapter)"]

    PlayerAndroid --> FE
    PlayerWeb --> FE
    FE -->|"HTTPS JSON (/api/v1)"| BE
    BE -->|"JDBC / JPA"| DB
    BE -.->|"Optional HTTPS (Server-only, quota-guarded)"| AIProvider
```

---

## 3. Backend Modular Monolith Boundaries

Detailed coding rules live in [BACKEND.md](./BACKEND.md). Each feature module owns its REST controllers, DTOs, application services, domain models, and repositories:

```mermaid
flowchart LR
    subgraph API["REST Presentation Layer (/api/v1)"]
        Controllers["Feature Controllers + RFC 9457 Advice"]
    end

    subgraph DomainModules["Application & Domain Modules"]
        Auth["auth<br/>(Guest, JWT, Migration)"]
        Profile["profile<br/>(User, Preferences, Stats)"]
        Recipe["recipe<br/>(Countries, Regions, Recipes, Scaling)"]
        Learning["learning<br/>(Paths, Unlocks, Mastery)"]
        Quiz["quiz<br/>(Question Engine, Evaluation)"]
        Multi["multiplayer<br/>(Async 1v1, Matchmaking, Turns)"]
        Leader["leaderboard<br/>(XP & Rating Rankings)"]
        Gamif["gamification<br/>(Streaks, Daily, Achievements)"]
        Assist["assistant<br/>(Cheferino/Cheferina + Static Fallback)"]
        Shared["shared<br/>(Validation, Pagination, Events, Security)"]
    end

    Controllers --> DomainModules
    Multi --> Quiz
    Learning --> Quiz
    Learning --> Recipe
    Assist --> Recipe
    Gamif -.->|"Domain Events"| Profile
    Leader -.->|"Read Projections"| Profile
```

### Cross-Module Interaction Rules
- Modules communicate synchronously via **public `*Facade` / `*Service` interfaces** or in-process **Spring Application Events** (e.g., `QuizCompletedEvent`, `MatchFinishedEvent`).
- Direct JPA `@ManyToOne` navigation across unrelated bounded contexts (for example, `multiplayer` mutating `recipe` entities) is prohibited; reference cross-module aggregates by typed ID (`UUID`).

---

## 4. Frontend Feature Architecture

Detailed standards live in [FRONTEND.md](./FRONTEND.md).

- `core/` — Singleton guards, auth/error/locale HTTP interceptors, API client configuration, environment tokens, Capacitor platform bridge.
- `shared/` / `ui/` — Design-system tokens, stateless presentational components, pipes, accessibility directives.
- `features/` — Lazy-loaded domain slices:
  - `onboarding-auth/` (guest entry, login, registration, account upgrade)
  - `world-map/` (interactive world/Italy regional progression map)
  - `learning-path/` (regional lessons, mastery progress)
  - `quiz-session/` (interactive 7-type question player & educational feedback)
  - `recipe-book/` (browse, search/filter, portion-adjustable step-by-step guided cooking view)
  - `multiplayer/` (1v1 lobby, turn play, match history)
  - `leaderboards/` (global, national, friends, seasonal tabs)
  - `profile-achievements/` (stats, streaks, badges, settings, language switch)
  - `chef-assistant/` (Cheferino & Cheferina contextual drawer with static/AI badge distinction)

---

## 5. Key Runtime Data Flows

### 5.1 Authoritative Quiz Submission & Progression Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend (Angular/Ionic)
    participant Quiz as Quiz Module (Backend)
    participant Learn as Learning & Gamification
    participant DB as PostgreSQL

    User->>FE: Submit answer + clientAttemptKey (UUID)
    FE->>Quiz: POST /api/v1/quizzes/sessions/{id}/answers (Idempotency-Key)
    Quiz->>DB: Check idempotency record & load question version
    DB-->>Quiz: Question + authoritative answer + explanation
    Quiz->>Quiz: Evaluate correctness & compute XP delta
    Quiz->>Learn: Publish QuizEvaluatedEvent
    Learn->>DB: Persist attempt, XP, mastery, recipe unlock, streak
    Quiz-->>FE: 200 OK (correct, explanation, xpEarned, unlockedRecipes)
    FE-->>User: Render feedback + educational explanation
```

---

## 6. Preliminary Version Compatibility Gate

Before executing `CHEF-006` (Backend Bootstrap) and `CHEF-007` (Frontend Bootstrap), the active session must verify:

| Stack Element | Preliminary Target | Mandatory Compatibility Check |
|---|---|---|
| Node.js (project-scoped) | Node 24 LTS (`>=24.15.0`) | Required by both Angular 22 and Capacitor 9; do **not** alter global Node (`ADR-004`). |
| TypeScript | `>=6.0.0 <6.1.0` | Pin exact range required by Angular 22 peerDependencies; never install `typescript@latest`. |
| Angular / Ionic / Capacitor | `22.x` / `9.x` / `9.x` | Verify `@ionic/angular` 9 peer compatibility with `@angular/core` 22 prior to `npm install`. |
| JDK (project-scoped) | Java 21 LTS | Verify `javac -version` resolves to `21.x` in project shell without changing global `JAVA_HOME` (`ADR-004`). |
| Spring Boot + Flyway | `4.2.x` + PostgreSQL 18 | Verify Spring Boot 4.2 BOM Flyway version includes `flyway-database-postgresql` support for PostgreSQL 18. |
