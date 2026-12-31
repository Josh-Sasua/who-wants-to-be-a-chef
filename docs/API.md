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

- `POST /api/v1/lesson-sessions/{sessionId}/answers` (prevents double XP on flaky mobile networks)
- `POST /api/v1/matches/{matchId}/answers` and `/category` (prevents duplicate match submissions)
- `POST /api/v1/shop/purchases` (prevents double spending)
- `POST /api/v1/auth/register` (upgrades a guest account safely once)

Replaying the same key with the same payload returns the original `200 OK` result without re-applying side effects; reusing the same key with a different payload returns `409 Conflict`.

---

## 5. Preliminary Resource Map (Planned)

Paths are proposals. Each implementation ticket defines the final OpenAPI contract. Question payloads are in [QUESTION_TYPES.md](./game/QUESTION_TYPES.md).

| Area | Endpoints under `/api/v1` | Access | Ticket |
|---|---|---|---|
| Health | `GET /health` | Public | `CHEF-006` |
| Authentication | `POST /auth/guest`, `/register`, `/login`, `/refresh`, `/logout`, `/password-recovery` | Public, guest | `CHEF-009` |
| Profile | `GET, PATCH /me`; `GET /users/{username}`; `POST /me/export`; `DELETE /me` | Self; public card | `CHEF-010`, `CHEF-041` |
| Recipes | `GET /countries`, `/countries/{code}/regions`, `/recipes`, `/recipes/{slug}`, `/recipes/{slug}/unlock-requirements` | Guest, user; lock rules | `CHEF-011`, `CHEF-014` |
| Learning | `GET /learning/map`, `/learning/regions/{slug}`, `/me/skills`, `/me/recommendations` | Guest, user | `CHEF-014`, `CHEF-047` |
| Lessons | `POST /lesson-sessions`; `GET /lesson-sessions/{id}`; `POST /lesson-sessions/{id}/answers`, `/helps` | Owner | `CHEF-013`, `CHEF-014` |
| Gamification | `GET /me/streak`, `/me/missions`, `/me/achievements` | Self | `CHEF-015` |
| Economy | `GET /me/wallet`, `/shop/items`, `/me/inventory`; `POST /shop/purchases`; `PUT /me/loadout` | Self | `CHEF-029`, `CHEF-030` |
| Matches | `POST /matchmaking`, `/challenges`; `GET /matches`, `/matches/{id}`; `POST /matches/{id}/category`, `/questions/next`, `/answers`, `/resign` | Participants; training for guests | `CHEF-017` |
| Leaderboards | `GET /leaderboards/{metric}?scope=&period=` | Everyone; own position included | `CHEF-016` |
| Social | `GET /friends`; `POST /friend-requests`, `/friend-invitations`, `/blocks`, `/reports` | Registered | `CHEF-034`, `CHEF-049` |
| Kitchen | `/me/favorites`, `/me/collections`, `/me/notes`, `/me/cooking-sessions`, `/me/shopping-list`, `/me/pantry`; `POST /pantry/matches` | Self | `CHEF-031` to `CHEF-033`, `CHEF-048` |
| Assistant | `GET /assistant/capabilities`; `POST /assistant/questions` | Everyone (static), registered (AI) | `CHEF-018` |
| Notifications | `GET /me/notifications`; `PUT /me/notification-preferences` | Self | `CHEF-036` |
| Backoffice | `/admin/**` | Staff permissions | `CHEF-024` to `CHEF-027` |

Sending "next question" is a `POST` because it starts the server timer.
