---
applyTo: "database/**,backend/src/main/resources/db/**,backend/**/entity/**,backend/**/repository/**"
---

# Database & Schema Migration Instructions

Authoritative specification: [docs/DATABASE.md](../../docs/DATABASE.md).

## Core Principles
- Target **PostgreSQL 18** (containerized on local host port `5433`, mapped to container port `5432`, configured via environment variables).
- Manage all schema evolution exclusively through versioned **Flyway** SQL migrations (`V<version>__<snake_case_description>.sql`); never rely on `hibernate.ddl-auto=update` or `create` outside throwaway test contexts (`validate` in runtime profiles).
- Once a migration is committed and shared, treat it as **immutable**; apply fixes via a new forward migration.

## Modeling & Integrity Standards
- Use `snake_case` naming for tables, columns, indexes, and constraints (`pk_`, `fk_`, `uq_`, `ck_`, `idx_`).
- Enforce **referential integrity** with explicit foreign keys, `NOT NULL` constraints, and domain `CHECK` constraints.
- Define **indexes** deliberately for foreign keys, lookup slugs/codes, filtering attributes (country, region, category, difficulty, dietary/allergen tags), and leaderboard sorting.
- Keep culinary **reference content** (`countries`, `regions`, `recipes`, `quiz_questions`) strictly separated from mutable **user state** (`users`, `user_recipe_progress`, `quiz_attempts`, `matches`).

## Domain-Specific Schema Rules
- Model **internationalization** cleanly via dedicated `*_translations` tables keyed by `(entity_id, locale)` rather than hardcoded per-language columns (`title_it`, `title_en`), allowing expansion beyond `it` and `en`.
- Support **international countries and regions** generically (Italy's 20 regions are initial seed content, not hardcoded schema assumptions).
- Support canonical **measurement units** and conversion metadata so portion scaling remains deterministic.
- Account for **recipe versioning** and **quiz question versioning** so historical match/quiz attempts remain auditable when culinary content is refined.
- Track **source metadata and verification status** for **nutritional** and **allergen** data.
- Include standard **audit timestamps** (`created_at`, `updated_at` in `TIMESTAMPTZ` UTC) on persistent tables.
