# Database Architecture & Standards

**Implementation Status:** Conceptual data architecture and engineering standards defined in `CHEF-002`. Logical/physical table refinement is scheduled for `CHEF-005`, and executable Flyway SQL migrations start in `CHEF-006`+. **No SQL migrations exist yet.**

---

## 1. Engine & Local Runtime Conventions

- **Database Engine:** PostgreSQL 18 (relational model with strict ACID guarantees).
- **Local Development Port:** Host port **`5433`** mapped to container port `5432` via environment variables (`POSTGRES_PORT=5433` in [`.env.example`](../.env.example)), avoiding collisions with pre-existing host PostgreSQL installations (`ADR-005`).
- **Schema Management:** **Flyway** (`backend/src/main/resources/db/migration/`). Hibernate `ddl-auto` must be set to `validate` in all non-ephemeral profiles.

---

## 2. Core Data Modeling Standards (Confirmed)

1. **Normalized Relational Core:** Third Normal Form (3NF) for culinary catalog, localization, taxonomy, and user progression; avoid unstructured JSON blobs where relational constraints or queries apply.
2. **Referential Integrity:** Mandatory `PRIMARY KEY`, `FOREIGN KEY` (with explicit `ON DELETE` rules—typically `RESTRICT` for catalog references and `CASCADE` only for owned child rows like translations), `NOT NULL`, and domain `CHECK` constraints.
3. **Identifier Strategy:** `UUID` (v7 or v4) for externally visible entities (`users`, `recipes`, `quiz_questions`, `matches`, `quiz_attempts`) to prevent enumeration and ease offline/idempotent client correlation; compact `SMALLINT`/`INTEGER` or natural ISO codes where appropriate for static lookup tables (`measurement_units`, `locales`).
4. **Separation of Content vs. User State:** Catalog tables (`countries`, `regions`, `recipes`, `ingredients`, `cooking_techniques`, `quiz_questions`) are read-heavy and versioned independently of user-mutable tables (`users`, `user_recipe_progress`, `user_favorites`, `quiz_attempts`, `matches`).
5. **Audit Timestamps:** Every persistent entity table includes `created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP` and `updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP` (stored in UTC).

---

## 3. Domain-Specific Modeling Rules

### 3.1 International Geography & Localization
- Model `countries` (ISO 3166-1 alpha-2 code, map geometry/anchor metadata, active status) and `regions` (`country_id`, slug, display order, active status) generically. Italy and its 20 regions are **seed data**, not schema constants.
- Store all human-readable text in dedicated `*_translations` tables (`recipe_translations`, `recipe_step_translations`, `ingredient_translations`, `technique_translations`, `quiz_question_translations`, `quiz_option_translations`) with composite uniqueness `(parent_id, locale_code)`. Adding a third language requires zero `ALTER TABLE` statements.

### 3.2 Measurement Units & Portion Scaling
- Define canonical `measurement_units` (`g`, `kg`, `ml`, `l`, `tbsp`, `tsp`, `piece`, `pinch`, `to_taste`) with dimension type (`MASS`, `VOLUME`, `COUNT`, `UNSCALED`) and base-unit conversion factor.
- `recipe_ingredients` stores `base_quantity NUMERIC(10,3)` relative to `recipes.base_servings`, rounding policy, and `is_scalable BOOLEAN` (so items like `"a pinch of salt"` do not scale absurdly).

### 3.3 Recipe & Quiz Question Versioning
- Both `recipes` and `quiz_questions` carry `content_version INTEGER NOT NULL DEFAULT 1` and publication status (`DRAFT`, `PUBLISHED`, `DEPRECATED`).
- Historical `quiz_attempts` and `match_rounds` record `(question_id, question_version)` so scoring audits remain valid even if a question's wording, options, or correct answer is revised later.

### 3.4 Nutritional & Allergen Source Provenance
- Nutritional values (`kcal`, `proteins_g`, `carbs_g`, `fats_g`, `fiber_g`, `sodium_mg` per serving/100g) and `recipe_allergens` (aligned with the 14 EU Regulation 1169/2011 major allergens) **must** record provenance metadata:
  - `source_type` (`OFFICIAL_FOOD_COMPOSITION_TABLE`, `CALCULATED_FROM_INGREDIENTS`, `CURATED_ESTIMATE`)
  - `source_reference` (dataset/table identifier)
  - `verified_at` timestamp and `is_estimated BOOLEAN` flag so the UI can display transparent disclaimers.

---

## 4. Indexing Strategy
- Automatic B-tree indexes on all primary and unique constraints.
- Explicit B-tree indexes on **every foreign key column** (PostgreSQL does not auto-index referencing columns).
- Composite indexes for high-frequency queries:
  - Recipe catalog filtering: `(region_id, category, difficulty, status)`
  - Translation lookups: `(recipe_id, locale_code)`, `(question_id, locale_code)`
  - Leaderboard ordering: `(competitive_rating DESC, user_id)` and `(total_xp DESC, user_id)`
  - Matchmaking & active turns: `(status, expires_at)` and `(player_one_id, status)` / `(player_two_id, status)`
  - Idempotency enforcement: `UNIQUE (user_id, idempotency_key)` on command submission logs.

---

## 5. Preliminary Conceptual ER Diagram

```mermaid
erDiagram
    COUNTRIES ||--o{ REGIONS : "contains"
    REGIONS ||--o{ RECIPES : "originates"
    RECIPES ||--o{ RECIPE_TRANSLATIONS : "localized_in"
    RECIPES ||--o{ RECIPE_STEPS : "ordered_by"
    RECIPE_STEPS ||--o{ RECIPE_STEP_TRANSLATIONS : "localized_in"
    RECIPES ||--o{ RECIPE_INGREDIENTS : "requires"
    INGREDIENTS ||--o{ RECIPE_INGREDIENTS : "used_in"
    MEASUREMENT_UNITS ||--o{ RECIPE_INGREDIENTS : "measured_in"
    COOKING_TECHNIQUES ||--o{ RECIPE_TECHNIQUES : "applied_in"
    RECIPES ||--o{ RECIPE_TECHNIQUES : "demonstrates"
    RECIPES ||--o| RECIPE_NUTRITION : "has_provenance_tracked"
    RECIPES ||--o{ RECIPE_ALLERGENS : "declares_provenance_tracked"
    ALLERGENS ||--o{ RECIPE_ALLERGENS : "classified_as"

    RECIPES ||--o{ QUIZ_QUESTIONS : "assessed_by"
    RECIPE_STEPS |o--o{ QUIZ_QUESTIONS : "optionally_targets"
    COOKING_TECHNIQUES |o--o{ QUIZ_QUESTIONS : "optionally_tests"
    QUIZ_QUESTIONS ||--o{ QUIZ_QUESTION_TRANSLATIONS : "localized_in"
    QUIZ_QUESTIONS ||--o{ QUIZ_OPTIONS : "offers"

    USERS ||--o{ USER_RECIPE_PROGRESS : "unlocks_and_masters"
    RECIPES ||--o{ USER_RECIPE_PROGRESS : "tracked_for"
    USERS ||--o{ USER_FAVORITES : "bookmarks"
    RECIPES ||--o{ USER_FAVORITES : "bookmarked_by"
    USERS ||--o{ QUIZ_ATTEMPTS : "submits"
    QUIZ_QUESTIONS ||--o{ QUIZ_ATTEMPTS : "answered_in"
    USERS ||--o{ MATCHES : "competes_in"
    MATCHES ||--o{ MATCH_ROUNDS : "consists_of"
    QUIZ_QUESTIONS ||--o{ MATCH_ROUNDS : "posed_in"
    USERS ||--o{ USER_ACHIEVEMENTS : "earns"
    ACHIEVEMENTS ||--o{ USER_ACHIEVEMENTS : "awarded_as"
```
