# Development Roadmap

**Current Position:** Phase 0 — Foundation complete (`CHEF-001`, `CHEF-002`, and `CHEF-003` `DONE`); `CHEF-004` is `READY`.

Detailed ticket dependencies, priorities, and acceptance criteria live in [BACKLOG.md](./BACKLOG.md).

---

## Phased Delivery Overview

```mermaid
flowchart LR
    P0["Phase 0: Foundation<br/>(CHEF-001..003)"]
    P1["Phase 1: Design & Bootstrap<br/>(CHEF-004..008)"]
    P2["Phase 2: Identity, Recipes & i18n<br/>(CHEF-009..012)"]
    P3["Phase 3: Learning & Gamification<br/>(CHEF-013..015)"]
    P4["Phase 4: Social, Competitive & AI<br/>(CHEF-016..018)"]
    P5["Phase 5: Brand, Content & Release<br/>(CHEF-019..023)"]

    P0 --> P1 --> P2 --> P3 --> P4 --> P5
```

---

## Phase Breakdown

### Phase 0 — Assessment, Foundation & Version Control (`CHEF-001`–`CHEF-003`)
- **Goal:** Establish a clean, portable, isolated workspace with persistent AI/developer documentation and local-identity Git initialization.
- **Tickets:** `CHEF-001` (`DONE`), `CHEF-002` (`DONE`), `CHEF-003` (`DONE`).

### Phase 1 — Domain Architecture, Database Design & Stack Bootstrap (`CHEF-004`–`CHEF-008`)
- **Goal:** Finalize domain aggregates and physical PostgreSQL schema, stand up Docker Compose PostgreSQL 18 on host port `5433`, and bootstrap the Spring Boot (4.2.x preliminary; Java 21 + Maven Wrapper) and Angular 22 + Ionic 9 projects with project-scoped toolchains.
- **Tickets:** `CHEF-004` (`READY`), `CHEF-005`, `CHEF-006`, `CHEF-007`, `CHEF-008`.

### Phase 2 — Core Platform: Auth, Profiles, Recipe Book & i18n (`CHEF-009`–`CHEF-012`)
- **Goal:** Deliver guest + registered user flows (including seamless guest progress migration), user profiles, full bilingual (`it`/`en`) localization infrastructure, and the searchable, portion-adjustable interactive Recipe Book.
- **Tickets:** `CHEF-009`, `CHEF-010`, `CHEF-011`, `CHEF-012`.

### Phase 3 — Educational Core: Quiz Engine, Learning Paths & Gamification (`CHEF-013`–`CHEF-015`)
- **Goal:** Implement the 7-format server-authoritative quiz engine, regional/difficulty learning progression with permanent recipe unlocking, daily challenges, streaks, achievements, and the interactive map.
- **Tickets:** `CHEF-013`, `CHEF-014`, `CHEF-015`.

### Phase 4 — Competition & Optional AI Chef Assistant (`CHEF-016`–`CHEF-018`)
- **Goal:** Add XP and Competitive Rating leaderboards, asynchronous turn-based 1v1 matches (friends & random matchmaking), and the provider-independent **Cheferino & Cheferina** assistant with static fallback and food-safety guardrails.
- **Tickets:** `CHEF-016`, `CHEF-017`, `CHEF-018`.

### Phase 5 — Visual Identity, 400 Italian Recipes, Android & Launch (`CHEF-019`–`CHEF-023`)
- **Goal:** Integrate original brand assets and mascot illustrations, author and validate the full 20-region × 20-recipe Italian catalog (~6,000 bilingual quiz questions), package the Capacitor 9 Android app, deploy zero/low-cost production infrastructure, and prepare Google Play publication.
- **Tickets:** `CHEF-019`, `CHEF-020`, `CHEF-021`, `CHEF-022`, `CHEF-023`.

---

## Post-MVP Horizons (Unscheduled)
- **Offline Recipe Access:** Recipe availability without backend connectivity.
- **Community Module:** User-submitted recipes, moderation workflows, ratings, comments, reporting.
- **World Culinary Expansion:** Additional countries, cuisines, and languages beyond `it`/`en`.
- **iOS App Store Release & Optional Premium Subscription.**
