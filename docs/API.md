# REST API Standards & Contract Design

**Implementation Status:** API conventions and preliminary resource map defined in `CHEF-002`. Concrete OpenAPI 3.1 schemas and Spring controllers begin in `CHEF-006` and subsequent feature tickets.

---

## 1. General Conventions

- **Base Path & Versioning:** All REST endpoints are versioned under `/api/v1` (e.g., `GET /api/v1/recipes`). Breaking contract changes require a new version namespace (`/api/v2`) once mobile clients are published (`ADR-002`).
- **Content Type:** `application/json; charset=utf-8` for requests and responses; `application/problem+json` for errors.
- **Naming:** Plural `kebab-case` resource nouns (`/api/v1/learning-paths`, `/api/v1/quiz-sessions`, `/api/v1/match-invitations`); `camelCase` JSON property names; ISO 8601 UTC timestamps (`2026-12-31T12:00:00Z`).
- **Localization Negotiation:** Clients send `Accept-Language` (`it` or `en`, falling back to user profile preference, then `en`/`it` default as configured) or explicit `?lang=it` when previewing localized content.
- **Documentation:** Springdoc OpenAPI auto-generates interactive Swagger UI / OpenAPI JSON in local/dev profiles (disabled or access-restricted in production).

---

## 2. Standard Pagination, Sorting & Filtering

Collection endpoints **never** return unbounded tables. Standard query parameters:

- `page` (0-based integer, default `0`)
- `size` (integer, default `20`, maximum `50`)
- `sort` (`field,asc|desc` against an explicit server-side allowlist per endpoint)

Standard paginated response envelope:

```json
{
  "items": [],
  "page": 0,
  "size": 20,
  "totalElements": 400,
  "totalPages": 20,
  "hasNext": true
}
```

---

## 3. Error Model (RFC 9457 Problem Details)

All `4xx` and `5xx` responses use Spring's RFC 9457 `ProblemDetail` structure with stable machine-readable `errorCode` extensions so the frontend can localize user messages cleanly:

```json
{
  "type": "https://problems.whowantstobeachef.local/validation-error",
  "title": "Request validation failed",
  "status": 400,
  "detail": "One or more fields failed validation.",
  "instance": "/api/v1/auth/register",
  "errorCode": "VALIDATION_FAILED",
  "fieldErrors": [
    { "field": "username", "code": "SIZE", "message": "Must be between 3 and 24 characters" }
  ],
  "timestamp": "2026-12-31T12:00:00Z"
}
```

Internal stack traces, SQL states, and table/constraint names are **never** serialized to API consumers.

---

## 4. Idempotency & Authoritative Game Commands

State-mutating gameplay and account-merge commands require an `Idempotency-Key: <UUID>` HTTP header (or embedded `clientSubmissionId` UUID):

- `POST /api/v1/quiz-sessions/{sessionId}/submissions` (prevents double XP on flaky mobile networks)
- `POST /api/v1/matches/{matchId}/turns` (prevents duplicate multiplayer turn submissions)
- `POST /api/v1/auth/migrate-guest` (ensures guest progress merges safely once)

Replaying the same key with the same payload returns the original `200 OK` result without re-applying side effects; reusing the same key with a different payload returns `409 Conflict`.

---

## 5. Preliminary Resource Map (Planned)

| Domain Module | Preliminary Base Endpoints | Auth Level | Ticket |
|---|---|---|---|
| System Health | `GET /api/v1/health` | Public | `CHEF-006` |
| Authentication | `POST /api/v1/auth/guest`, `/register`, `/login`, `/refresh`, `/logout`, `/password-recovery`, `/migrate-guest` | Public / Guest / User | `CHEF-009` |
| User Profile | `GET/PATCH /api/v1/me`, `GET /api/v1/users/{username}/summary` | Guest / User | `CHEF-010` |
| Geography & Recipes | `GET /api/v1/countries`, `/countries/{code}/regions`, `/recipes`, `/recipes/{slug}`, `POST/DELETE /api/v1/me/favorites/{recipeId}` | Guest / User (unlock-aware) | `CHEF-011` |
| Learning Paths | `GET /api/v1/learning/map`, `/learning/regions/{regionSlug}` | Guest / User | `CHEF-014` |
| Quiz Engine | `POST /api/v1/quiz-sessions`, `POST /api/v1/quiz-sessions/{id}/submissions` | Guest / User | `CHEF-013` |
| Gamification | `GET /api/v1/me/daily-challenges`, `/me/streaks`, `/me/achievements` | Guest / User | `CHEF-015` |
| Leaderboards | `GET /api/v1/leaderboards/{scope}` (`global`, `national`, `friends`, `seasonal`) | Guest (read) / User | `CHEF-016` |
| Multiplayer | `POST /api/v1/matches`, `GET /api/v1/matches`, `POST /api/v1/matches/{id}/turns` | Registered User (Proposed) | `CHEF-017` |
| AI Chef Assistant | `GET /api/v1/assistant/capabilities`, `POST /api/v1/assistant/ask` | Guest (static) / User (quota) | `CHEF-018` |
