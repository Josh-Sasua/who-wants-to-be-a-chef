# System Architecture

**Implementation Status:** Blueprint from `CHEF-002`, extended with the domain model of `CHEF-004` (in review). No runtime services are implemented yet.

Related decisions: [DECISIONS.md](./DECISIONS.md) (`ADR-001` through `ADR-021`).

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
    Staff["Staff (Desktop Browser)"]

    subgraph Monorepo["Who Wants to Be a Chef? Platform"]
        FE["Frontend SPA / Mobile Shell<br/>(Angular 22 + Ionic 9 + Capacitor 9)"]
        BE["Backend Modular Monolith<br/>(Java 21 + Spring Boot REST API)"]
        BO["Backoffice<br/>(Angular, separate application)"]
        MS["Media storage<br/>(provider-independent)"]
        DB[("PostgreSQL 18<br/>Relational Store + Flyway")]
    end

    AIProvider["Optional External LLM Provider<br/>(Disabled by default; pluggable via adapter)"]

    PlayerAndroid --> FE
    PlayerWeb --> FE
    Staff --> BO
    BO -->|"HTTPS JSON (/api/v1/admin)"| BE
    BE --> MS
    FE -->|"HTTPS JSON (/api/v1)"| BE
    BE -->|"JDBC / JPA"| DB
    BE -.->|"Optional HTTPS (Server-only, quota-guarded)"| AIProvider
```

---

## 3. Backend

One deployable application with 23 logical modules in a fixed dependency order. They are built step by step, not scaffolded in advance. Main groups:

```mermaid
flowchart BT
    K["Foundation: audit, configuration, identity, entitlement, media, economy, profile, notification"]
    C["Knowledge: catalog, quiz"] --> K
    L["Learning: progression, learning"] --> C
    M["Competition: rating, social, multiplayer, leaderboard"] --> L
    G["Motivation: gamification"] --> M
    H["Kitchen and help: kitchen, assistant"] --> L
    H --> M
    G --> H
    A["Administration: content, moderation, admin"] --> H
    A --> M
    A --> G
```

- Responsibilities: [MODULE_BOUNDARIES.md](./domain/MODULE_BOUNDARIES.md)
- Dependencies: [MODULE_DEPENDENCIES.md](./architecture/MODULE_DEPENDENCIES.md)
- Packages: [BACKEND_MODULES.md](./architecture/BACKEND_MODULES.md)
- Domain: [DOMAIN_MODEL.md](./domain/DOMAIN_MODEL.md)

---

## 4. Frontend

One Angular workspace with the player application (`chef-app`, for Android and Web), the Backoffice (`chef-backoffice`), and a `shared` library. Structure, routes, guards, and state are in [FRONTEND_STRUCTURE.md](./architecture/FRONTEND_STRUCTURE.md).

---

## 5. Main Flows

- XP, coins, rating, and unlocks are saved in one transaction. Missions, achievements, and notifications follow through an outbox: [DATA_FLOWS.md](./architecture/DATA_FLOWS.md).
- Published content is immutable: [VERSIONING_STRATEGY.md](./architecture/VERSIONING_STRATEGY.md).
- Game values are versioned configuration: [GAME_CONFIGURATION.md](./admin/GAME_CONFIGURATION.md).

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
