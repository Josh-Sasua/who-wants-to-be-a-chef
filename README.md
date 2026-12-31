# Who Wants to Be a Chef?

- **Project Identifier:** `who-wants-to-be-a-chef`
- **Current Phase:** Phase 0 — Foundation & Persistent Documentation (on `develop`: `CHEF-001` to `CHEF-004` done, `CHEF-005` Database Design next; no application code implemented yet)

**Who Wants to Be a Chef?** is a mobile-first gamified cooking education application and interactive recipe book targeting **Android** (primary), **Web** (secondary), and **iOS** (future). Users learn culinary fundamentals through interactive quizzes, guided step-by-step recipes, structured regional progression, and asynchronous 1v1 competition.

---

## Project Vision at a Glance

- **Dual Core Experience:** Gamified culinary learning path + complete, searchable, portion-adjustable recipe book.
- **Initial Content Target (Planned):** Italian cuisine across all **20 Italian regions**, **20 representative recipes per region** (**400 recipes**), and **15 to 25 quiz questions per recipe** (about **6,000 to 10,000**), available in **Italian** and **English**.
- **Optional AI Chefs (Planned):** Original cartoon characters **Cheferino** and **Cheferina**, backed by a provider-independent, backend-only AI adapter with curated static fallback when AI is disabled and food-safety/allergen guardrails.
- **Cost Discipline:** Zero recurring infrastructure cost is an initial target wherever realistically possible, not a permanent guarantee; no payment gateway in the initial MVP.

---

## Preliminary Technology Stack Targets

> Compatibility checks must be verified prior to bootstrapping application modules (`CHEF-006`, `CHEF-007`). See [docs/DEVELOPMENT_SETUP.md](./docs/DEVELOPMENT_SETUP.md) and [docs/DECISIONS.md](./docs/DECISIONS.md).

| Layer | Preliminary Target | Notes |
|---|---|---|
| Frontend | Angular 22, TypeScript, Ionic 9, Capacitor 9, SCSS | Standalone components, Signals, `@if`/`@for`/`@switch`, i18n (`it`/`en`), no Nx |
| Backend | Java 21, Spring Boot 4.2.x, Maven Wrapper | Modular monolith, Spring Security, Spring Data JPA, Validation, Flyway, OpenAPI |
| Database | PostgreSQL 18 | Containerized on local host port `5433` (`5432` in container) |
| Quality & Ops | JUnit, Mockito, Testcontainers, Docker Compose, GitHub Actions | Portable across development machines via environment variables |

---

## Monorepo Layout

```text
who-wants-to-be-a-chef/
├── .github/                 # Copilot persistent memory, path instructions, CI workflows
├── .vscode/                 # Portable workspace extension recommendations
├── docs/                    # Single-source-of-truth product, architecture, and status docs
├── frontend/                # Angular + Ionic + Capacitor client (bootstrap in CHEF-007)
├── backend/                 # Spring Boot + Maven Wrapper API (bootstrap in CHEF-006)
├── database/                # Database design artifacts & reference seed specs (CHEF-005)
├── infra/                   # Docker Compose & local runtime configs (CHEF-008)
├── assets/                  # Original visual identity & character source assets (CHEF-019)
├── .editorconfig            # Cross-platform formatting rules
├── .env.example             # Portable environment variable template (no real secrets)
├── .gitattributes           # Line-ending and binary normalization rules
├── .gitignore               # Multi-platform ignore rules preserving portability
└── README.md                # Entry-point overview and documentation map
```

---

## Documentation Map

### Project State & Governance (Start Here)
- [Project Overview](./docs/PROJECT_OVERVIEW.md) — Vision, target users, platforms, scope boundaries.
- [Project Status](./docs/PROJECT_STATUS.md) — Concise, factual snapshot of implemented vs. planned work.
- [Session Handoff](./docs/SESSION_HANDOFF.md) — Current ticket, verified state, blockers, and next action.
- [Architecture Decision Records](./docs/DECISIONS.md) — Numbered technical and environment decisions (`ADR-001`+).
- [Roadmap](./docs/ROADMAP.md) & [Backlog](./docs/BACKLOG.md) — Phased delivery plan and tickets `CHEF-001` through `CHEF-053`.
- [Changelog](./docs/CHANGELOG.md) — Chronological record of meaningful repository changes.

### Product & Domain Specifications
- [Business Requirements](./docs/BUSINESS_REQUIREMENTS.md) — Confirmed, proposed, and deferred functional modules.
- [Game Mechanics](./docs/GAME_MECHANICS.md) — XP, mastery, streaks, leaderboards, and asynchronous 1v1 rules.
- [AI Assistant](./docs/AI_ASSISTANT.md) — Cheferino & Cheferina capabilities, provider abstraction, and safety rules.
- [Content Guidelines](./docs/CONTENT_GUIDELINES.md) — Culinary accuracy, 20x20 Italian regional canon, and quiz authoring rules.
- [Design System](./docs/DESIGN_SYSTEM.md) — Original visual identity principles, tokens, layout, and accessibility.
- [Internationalization](./docs/INTERNATIONALIZATION.md) — UI and domain localization strategy (`it`, `en`, extensible).

### Detailed Specifications
- [Requirements Traceability](./docs/REQUIREMENTS_TRACEABILITY.md) — Every requirement with status, ticket, and acceptance criteria.
- **Domain:** [Model](./docs/domain/DOMAIN_MODEL.md), [Module Boundaries](./docs/domain/MODULE_BOUNDARIES.md), [Relationships](./docs/domain/ENTITY_RELATIONSHIPS.md), [Business Rules](./docs/domain/BUSINESS_RULES.md), [Events](./docs/domain/DOMAIN_EVENTS.md), [Glossary](./docs/domain/DOMAIN_GLOSSARY.md).
- **Game:** see the index in [Game Mechanics](./docs/GAME_MECHANICS.md).
- **Product:** see the areas in [Business Requirements](./docs/BUSINESS_REQUIREMENTS.md).
- **Administration:** [Backoffice](./docs/admin/BACKOFFICE.md), [Permissions](./docs/admin/ROLE_PERMISSION_MATRIX.md), [Content Lifecycle](./docs/admin/CONTENT_LIFECYCLE.md), [Bulk Import](./docs/admin/BULK_IMPORT.md), [Configuration](./docs/admin/GAME_CONFIGURATION.md).
- **Architecture:** [Backend Modules](./docs/architecture/BACKEND_MODULES.md), [Frontend Structure](./docs/architecture/FRONTEND_STRUCTURE.md), [Dependencies](./docs/architecture/MODULE_DEPENDENCIES.md), [Data Flows](./docs/architecture/DATA_FLOWS.md), [Versioning](./docs/architecture/VERSIONING_STRATEGY.md).

### Engineering & Operations Specifications
- [Architecture](./docs/ARCHITECTURE.md) — System context, modular monolith boundaries, and data flows.
- [Frontend Standards](./docs/FRONTEND.md) — Angular 22 / Ionic 9 / Capacitor 9 architecture and coding rules.
- [Backend Standards](./docs/BACKEND.md) — Spring Boot (4.2.x preliminary) / Java 21 package-by-feature and service rules.
- [Database Design & Standards](./docs/DATABASE.md) — PostgreSQL 18 conventions, Flyway strategy, and conceptual ER diagram.
- [API Conventions](./docs/API.md) — REST `/api/v1` contracts, pagination, error model, and idempotency.
- [Security](./docs/SECURITY.md) — Authentication, server-authoritative scoring, AI key protection, and OWASP controls.
- [Testing Strategy](./docs/TESTING.md) — Unit, component, integration (Testcontainers), and E2E verification rules.
- [Development Setup](./docs/DEVELOPMENT_SETUP.md) — Portable, project-scoped multi-machine onboarding without global pollution.
- [Deployment](./docs/DEPLOYMENT.md) — CI/CD, Web/API hosting considerations, and Android release pipeline.
- [Cost Management](./docs/COST_MANAGEMENT.md) — Initial zero-recurring-cost target, quotas, and scaling triggers.

### AI Agent Instructions
- [Main Copilot Instructions](./.github/copilot-instructions.md) — Mandatory session startup protocol and guardrails.
