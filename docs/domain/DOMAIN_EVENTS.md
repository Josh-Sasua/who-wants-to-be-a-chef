# Domain Events

**Status:** Proposed, not implemented.

## 1. When Events Are Used

Direct calls are the default. An event is used only when the producer does not need the outcome, or when several modules react to the same fact.

| Need | Mechanism |
|---|---|
| The result must be consistent immediately (XP, coins, rating) | Direct facade call in the same transaction |
| Follow-up that may happen moments later (missions, achievements, notifications) | Event through the outbox |

## 2. Delivery Rules

- Events are written to an outbox table in the producer's transaction and dispatched in process after commit. No message broker is needed.
- Delivery is at least once. Consumers store processed event identifiers and must be idempotent.
- Failed handlers retry with increasing delays. After the last attempt the event is marked failed and shown in the Backoffice.
- Order is guaranteed only per aggregate.
- Events are immutable, versioned, and contain identifiers and facts. They never contain correct answers, tokens, email addresses, or allergies.

Common fields: `eventId`, `type`, `version`, `occurredAt`, `aggregateId`, `userId` (if any).

## 3. Event Catalog

| Event | Producer | Payload (besides common fields) | Consumers |
|---|---|---|---|
| `GuestUpgraded` | `identity` | none | `notification` |
| `GuestExpiryApproaching` | `identity` | expiry date | `notification` |
| `QuestionAnswered` | `learning` | question, dimensions, correct, phase | `gamification` |
| `LessonCompleted` | `learning` | recipe, region, score, stars, first pass, review flag | `gamification` |
| `RecipeUnlocked` | `learning` | recipe | `gamification` |
| `RecipeMastered` | `learning` | recipe, region | `gamification`, `leaderboard` |
| `SkillRankReached` | `learning` | skill, rank | `gamification` |
| `EditionCompleted` | `learning` | region or country, edition, perfect flag | `gamification` |
| `XpAwarded` | `progression` | amount, source | `leaderboard` |
| `LevelReached` | `progression` | level | `gamification` |
| `MasteryTierReached` | `progression` | tier, track version | `gamification` |
| `MatchSettled` | `multiplayer` | match, mode, result per player | `gamification` |
| `RatingChanged` | `rating` | season, before, after | `leaderboard`, `gamification` |
| `SeasonClosed` | `rating` | season, after the last late result | `leaderboard`: snapshot, then rewards |
| `RecipeCooked` | `kitchen` | recipe | `gamification` |
| `ContentPublished` | `content` | type, content, version | None in the MVP; used later for cache refresh |
| `ContentWithdrawn` | `content` | type, content, reason | None in the MVP; active matches are voided by a scheduled check in `multiplayer` |

A consumer depends on the producer module, and never the opposite. This matches the [dependency matrix](../architecture/MODULE_DEPENDENCIES.md).

Account deletion is not an event: `identity` calls `UserDataPort`, implemented by every module with user data, so that a failure is visible and can be retried. Turn notifications are direct calls from `multiplayer` to `notification`.

`identity` cannot call `notification`, because `notification` depends on `identity`. Its two events exist to keep that direction.
