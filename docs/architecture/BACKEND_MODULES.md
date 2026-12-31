# Backend Modules and Structure

**Status:** Target structure. No Java files exist. Scaffolding belongs to `CHEF-006`. Coding rules are in [BACKEND.md](../BACKEND.md), responsibilities in [MODULE_BOUNDARIES.md](../domain/MODULE_BOUNDARIES.md), and dependencies in [MODULE_DEPENDENCIES.md](./MODULE_DEPENDENCIES.md).

## 1. Package Tree

`com.whowantstobeachef` remains a preliminary name until `CHEF-006`.

```text
backend/
├── mvnw, mvnw.cmd, .mvn/
├── pom.xml
└── src/
    ├── main/java/com/whowantstobeachef/
    │   ├── ChefApplication.java
    │   ├── shared/            # kernel: ids, clock, errors, paging, i18n types, outbox, ports
    │   ├── audit/
    │   ├── configuration/
    │   ├── identity/
    │   ├── entitlement/
    │   ├── media/
    │   ├── economy/
    │   ├── profile/
    │   ├── notification/
    │   ├── catalog/
    │   ├── quiz/
    │   ├── progression/
    │   ├── learning/
    │   ├── rating/
    │   ├── social/
    │   ├── multiplayer/
    │   ├── leaderboard/
    │   ├── gamification/
    │   ├── kitchen/
    │   ├── assistant/
    │   ├── content/
    │   ├── moderation/
    │   └── admin/
    ├── main/resources/
    │   ├── application.yml, application-local.yml
    │   ├── db/migration/      # Flyway, from CHEF-006
    │   └── messages/          # server-side texts: emails, notifications (it, en)
    └── test/java/com/whowantstobeachef/
        ├── architecture/      # module and cycle checks
        ├── support/           # containers, fixtures, fixed clock
        └── <module>/          # same structure as main
```

This tree is the **target**, not a scaffolding list:

- `CHEF-006` creates only the application class, `shared`, and what its own tests need.
- A module package is created by the first ticket that puts working code in it. `community` therefore appears only after the MVP.
- No empty packages, placeholder services, or interfaces without a real second side are allowed. The ports in section 3 are created with their first implementation.

## 2. Inside a Module

Example: `learning`.

```text
learning/
├── LearningFacade.java            # public interface
├── RecommendationFacade.java
├── LessonResultView.java          # public DTO (record)
├── events/                        # public events: LessonCompleted, RecipeUnlocked
└── internal/
    ├── web/                       # controllers, request and response records
    ├── application/               # use cases, transactions
    ├── domain/                    # aggregates, value objects, calculators
    └── persistence/               # JPA entities, repositories, mappers
```

- Other modules can import only the root package and `events`. Everything in `internal` is private, and a test enforces it.
- Controllers call application services, never repositories.
- **Domain and JPA:** simple modules use the JPA entity as the domain object. `learning`, `multiplayer`, `rating`, and `economy` keep calculators as pure classes. A full separate mapping is used only where it brings a real benefit.
- Interfaces exist only for module boundaries and external systems, not for every service.

## 3. Ports

| Port | Owner | Implemented by |
|---|---|---|
| `RecipeAccessPort` | `catalog` | `learning` |
| `UserDataPort` (export and delete) | `shared` | Every module with user data |
| `MediaStoragePort` | `media` | File system, S3-compatible |
| `AiChefPort` | `assistant` | Disabled (default), provider adapters |
| `PushPort` | `notification` | Disabled (default), provider adapter |
| `MailPort` | `identity` | Local log, SMTP |

`RecipeAccessPort` lets `catalog` return locked or full recipes without depending on `learning`.

## 4. Boundaries

- Cross-module references use typed identifiers.
- DTOs are records. The locked and the full recipe are different records, as are the public question and the private answer.
- Transactions start in application services. A facade call from another module joins the current transaction, which is how rewards stay atomic.
- External calls (AI, email, storage) never run inside a database transaction.

## 5. Module Verification

`CHEF-006` chooses between Spring Modulith and ArchUnit for the automatic checks. Spring Modulith also offers an event outbox, but its compatibility with the chosen Spring Boot version must be verified first. This is a proposal, not an accepted dependency.

## 6. Tests

| Level | Location | Content |
|---|---|---|
| Unit | `<module>/domain` | XP, Elo, streaks, scaling, evaluator for each question type |
| Module | `<module>` | Facade and database with Testcontainers |
| Concurrency | `multiplayer`, `economy`, `learning` | Two requests at once, retries, expiration against submission |
| API | `<module>/web` | Permissions, validation, error format, locked fields |
| Architecture | `architecture` | Dependencies, cycles, access to `internal` |

## 7. Other Top-Level Folders

```text
database/
├── design/          # logical and physical design from CHEF-005
└── seed/            # small sample dataset for development, reviewed content only
infra/
├── compose.yaml     # PostgreSQL on host port 5433 (CHEF-008)
└── README.md
assets/
├── brand/           # logo and icons (CHEF-019)
├── characters/      # Cheferino and Cheferina
└── licenses/        # rights for fonts and images
```

Flyway migrations stay in the backend, because they are part of its release.
