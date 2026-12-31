---
applyTo: "backend/**"
---

# Backend Coding Instructions

Authoritative specification: [docs/BACKEND.md](../../docs/BACKEND.md), [docs/API.md](../../docs/API.md), and [docs/SECURITY.md](../../docs/SECURITY.md).

## Core Architecture & Stack
- Target **Java 21** and **Spring Boot 4.2.x** (preliminary until verified in `CHEF-006`) built exclusively via **Maven Wrapper** (`./mvnw` / `mvnw.cmd`) without modifying global `JAVA_HOME`.
- Structure the application as a **modular monolith** with **package-by-feature** organization (`auth`, `profile`, `recipe`, `learning`, `quiz`, `multiplayer`, `leaderboard`, `gamification`, `assistant`, `shared`).
- Enforce explicit module boundaries: cross-module interaction goes through well-defined application services or domain events, never cross-feature repository reach-through.

## Dependency Injection, Persistence & Transactions
- Use **constructor injection** exclusively; never use field (`@Autowired`) or setter injection in production code.
- **Never expose JPA entities directly** in REST controllers or external contracts; map explicitly between domain/entities and immutable Java `record` **DTOs**.
- Declare `@Transactional(readOnly = true)` by default on query paths and narrow read-write `@Transactional` boundaries to command methods.

## REST API, Validation & Error Handling
- Prefix versioned endpoints under `/api/v1/...` following [docs/API.md](../../docs/API.md).
- Validate all incoming payloads, path variables, and query parameters with **Jakarta Bean Validation** (`@Valid`, `@Validated`).
- Handle exceptions centrally via `@RestControllerAdvice` returning standardized RFC 9457 (`ProblemDetail`) responses without leaking stack traces or SQL details.
- Enforce **bounded pagination** on all collection endpoints.

## Security, Domain Integrity & AI Isolation
- Treat the backend as **100% authoritative** for quiz answer verification, timer/turn expiration, XP awards, streaks, and multiplayer rating updates.
- Enforce **idempotency** on quiz turn submissions, match creation, and guest-to-registered progress migration to prevent duplicate rewards or replay abuse.
- Keep AI provider integrations behind a provider-agnostic interface (`AiChefPort`), strictly server-side, quota-limited, and gracefully disabled when `AI_ASSISTANT_ENABLED=false`.
- **Never hardcode secrets**; bind sensitive settings from environment variables.
