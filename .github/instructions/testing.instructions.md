---
applyTo: "**/*.spec.ts,**/*.test.ts,backend/src/test/**"
---

# Automated Testing Instructions

Authoritative specification: [docs/TESTING.md](../../docs/TESTING.md).

## Testing Philosophy
- Write focused, deterministic tests that verify **observable behavior, domain invariants, and edge cases** rather than restating trivial getters, constants, or framework boilerplate.
- Every bug fix or domain rule change must include regression coverage that fails without the change.

## Backend Testing (`backend/src/test/`)
- **Unit tests (JUnit 5 + Mockito):** Fast, isolated verification of domain rules (portion scaling math, XP/mastery progression, Elo/competitive rating deltas, quiz evaluation, AI safety/fallback policies).
- **Slice & integration tests (Spring Boot Test + Testcontainers PostgreSQL 18):** Verify Flyway migrations cleanly apply from scratch, JPA queries/indexes behave accurately, security filters enforce role/guest rules, and idempotency keys reject duplicate quiz/match submissions.
- Never depend on a developer's pre-populated local PostgreSQL instance for automated tests.

## Frontend Testing (`frontend/`)
- **Unit & component tests:** Test Signals-based state stores, reactive forms validation, portion-scaling presentation helpers, translation key presence, and accessible component interactions.
- Mock HTTP boundaries cleanly; verify loading, empty, offline, and RFC 9457 error states.

## Reporting Discipline
- Always run the narrowest relevant test suite via project-scoped runners (`./mvnw test` / `mvnw.cmd test`, `npm.cmd test`) and report exact pass/fail outcomes.
- If an environment constraint (e.g., Docker Desktop not running for Testcontainers) prevents execution, report the test as **NOT RUN / NOT VERIFIED** with the exact reason—never claim it passed.
