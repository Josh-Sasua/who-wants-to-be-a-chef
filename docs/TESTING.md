# Testing Strategy & Verification Standards

**Implementation Status:** Testing strategy defined in `CHEF-002`. Test suites will be introduced alongside application bootstrap in `CHEF-006` (Backend) and `CHEF-007` (Frontend).

---

## 1. Testing Pyramid & Responsibilities

```mermaid
flowchart TB
    E2E["Critical User Journey Smoke / E2E Tests<br/>(Guest -> Quiz -> Unlock -> Register Migration)"]
    Integ["Integration & Slice Tests<br/>(Spring Boot + Testcontainers PostgreSQL 18 + Flyway)"]
    Unit["Fast Unit & Component Tests<br/>(Domain Calculators, Quiz Evaluator, Angular Signals/Components)"]

    Unit --> Integ --> E2E
```

### 1.1 Unit Tests (Highest Volume, Sub-Second Feedback)
- **Backend (`JUnit 5` + `Mockito` + `AssertJ`):**
  - Ingredient portion scaling and rounding edge cases (unscalable units, fractional servings).
  - Quiz answer evaluation across all ten question types.
  - Learning XP awards, recipe mastery state transitions, and streak boundary rules.
  - Competitive 1v1 rating calculations and turn expiration state transitions.
  - AI Assistant quota checks, static fallback routing when `AI_ASSISTANT_ENABLED=false`, and food-safety guardrail filters.
- **Frontend (Angular Test Runner):**
  - Signal stores/facades, typed reactive form validators, error-mapping interceptors, and interactive presentational components (step ordering, serving adjuster, Verified-vs-AI badges).

### 1.2 Integration Tests (`Spring Boot Test` + `Testcontainers`)
- Spin up disposable **PostgreSQL 18** containers via Testcontainers so tests remain **100% portable across developer machines and GitHub Actions** without touching local port `5433` data.
- Verify:
  - Clean execution of all **Flyway** migrations from an empty schema + Hibernate `ddl-auto=validate`.
  - Localized repository queries (`it` / `en`), pagination bounds, and composite filter queries.
  - Security filter chains (Public vs. Guest vs. Registered User authorization).
  - Transactional atomicity and idempotency conflict handling (`409` vs. safe replay `200`).

### 1.3 Content & Localization Integrity Checks (`CHEF-012`, `CHEF-020`)
- Automated validation ensuring UI translation files (`it.json`, `en.json`) have identical key sets and zero blank values.
- Seed/content validation verifying every published recipe has complete `it` and `en` translations, valid category/region references, allergen/nutrition provenance metadata, and valid quiz answer definitions.

---

### 1.4 Rules That Need Numeric Tests

The worked examples in the documentation are the first test cases: [XP](./game/LEVELS_AND_XP.md), [rating](./game/COMPETITIVE_RATING.md#3-worked-examples), [pantry](./product/PANTRY_MATCHING.md#4-worked-examples), [scaling](./product/INGREDIENTS_AND_MEASUREMENTS.md#2-scaling), and [shopping list](./product/SHOPPING_LIST.md#2-aggregation). Each requirement names its test type in [REQUIREMENTS_TRACEABILITY.md](./REQUIREMENTS_TRACEABILITY.md).

---

## 2. Verification Rules for Developers & AI Agents

1. **Focused Execution First:** Run targeted tests covering modified modules first (`./mvnw test -Dtest=...` or `npm.cmd test`), then full module verification before marking a ticket `IN_REVIEW` or `DONE`.
2. **Behavior Over Implementation:** Never write tautological tests for getters, constants, or framework internals; test observable inputs, outputs, invariants, and failure paths.
3. **Honest Reporting:** Always distinguish **PASSED**, **FAILED**, and **NOT RUN** (for example, if Docker Engine is stopped and Testcontainers cannot start). Never claim unexecuted tests passed.
