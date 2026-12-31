# Backend Architecture & Development Standards

**Implementation Status:** Standards established in `CHEF-002`. Spring Boot bootstrap is scheduled for `CHEF-006` (`backend/` currently contains only `.gitkeep`).

---

## 1. Preliminary Technology Targets

- **Language:** Java 21 LTS (records, sealed interfaces, pattern matching, virtual-thread readiness)
- **Framework:** Spring Boot 4.2.x (preliminary until verified in `CHEF-006`, see `ADR-002`)
- **Core Modules:** Spring Web MVC (REST), Spring Security, Spring Data JPA (Hibernate), Jakarta Bean Validation, Flyway (`flyway-database-postgresql`), Springdoc OpenAPI
- **Database:** PostgreSQL 18 (local host port `5433` -> container `5432`)
- **Build Tooling:** **Maven Wrapper** (`backend/mvnw` and `backend/mvnw.cmd`) so builds do not require globally installed Maven (`ADR-004`)
- **Testing:** JUnit 5, Mockito, AssertJ, Spring Boot Test, Testcontainers (`postgresql:18`)

> **Pre-Bootstrap Verification (`CHEF-006`):** Confirm project-scoped JDK 21 resolution (`java -version` and `javac -version` = 21.x) without altering global `JAVA_HOME`, and verify Spring Boot 4.2.x + Flyway compatibility with PostgreSQL 18. See [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md).

---

## 2. Package-by-Feature Organization

The package tree, internal layers, and ports are in [BACKEND_MODULES.md](./architecture/BACKEND_MODULES.md). Allowed dependencies are in [MODULE_DEPENDENCIES.md](./architecture/MODULE_DEPENDENCIES.md). The base package `com.whowantstobeachef` is preliminary until `CHEF-006`.

---

## 3. Mandatory Coding Standards (Confirmed)

1. **Clear Module Boundaries:** Modules expose only facades, immutable DTOs, and events to sibling features. Never inject another feature's JPA repository directly.
2. **Constructor Injection Only:** Declare dependencies as `private final` fields injected via a single constructor. Never use field `@Autowired` or setter injection.
3. **Strict DTO Boundary:** Never accept or return JPA `@Entity` classes in `@RestController` signatures. Map explicitly to Java `record` DTOs tailored to each use case.
4. **Centralized Exception Handling:** A single `@RestControllerAdvice` translates domain exceptions (`ResourceNotFoundException`, `DomainRuleViolationException`, `IdempotencyConflictException`, `QuotaExceededException`) and validation failures into RFC 9457 `ProblemDetail` payloads ([API.md](./API.md)).
5. **Mandatory Input Validation:** Annotate request records and parameters with Jakarta Bean Validation (`@NotBlank`, `@Size`, `@Min`, `@Max`, `@Valid`) and enforce domain invariants inside domain services/constructors.
6. **Explicit Transaction Management:** Annotate query services with `@Transactional(readOnly = true)` at class or method level, and open narrow read-write `@Transactional` scopes strictly around unit-of-work state mutations. Never call external HTTP providers (such as an optional AI endpoint) inside an open database transaction.
7. **Bounded Pagination:** Every list query accepts bounded `Pageable` / cursor parameters with a hard server-side max page size (`<= 50`).
8. **Server-Authoritative Gameplay & Idempotency:** Correct answers, explanations (before submission), scoring formulas, and rating calculations never trust client claims. Require idempotency keys on quiz answers, match turns, and guest migration ([SECURITY.md](./SECURITY.md)).
9. **Zero Hardcoded Secrets:** Credentials, signing keys, and optional AI tokens are injected exclusively via environment variables mapped in `application.yml` (`${VAR_NAME}`).
