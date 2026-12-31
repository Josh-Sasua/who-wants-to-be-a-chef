# Module Dependencies

**Status:** Approved (`ADR-014`). Responsibilities are in [MODULE_BOUNDARIES.md](../domain/MODULE_BOUNDARIES.md).

## 1. Rules

1. A module depends only on modules listed **above** it in the matrix. This makes cycles impossible.
2. "Depends on" means it imports the public interface or events of the other module.
3. Every module can use the `shared` kernel, which depends on nothing and contains no business rules.
4. If a lower module needs a decision from a higher one, it defines a **port** and the higher module implements it. `catalog` does this with `RecipeAccessPort`, implemented by `learning`.
5. A new dependency requires a change to this document in the same pull request.

## 2. Allowed Dependencies

| # | Module | Depends on |
|---|---|---|
| 1 | `audit` | none |
| 2 | `configuration` | `audit` |
| 3 | `identity` | `audit`, `configuration` |
| 4 | `entitlement` | `configuration` |
| 5 | `media` | `audit`, `configuration` |
| 6 | `economy` | `audit`, `configuration`, `identity`, `media` |
| 7 | `profile` | `configuration`, `economy`, `identity`, `media` |
| 8 | `notification` | `configuration`, `identity`, `profile` |
| 9 | `catalog` | `configuration`, `media` |
| 10 | `quiz` | `catalog`, `configuration`, `media` |
| 11 | `progression` | `configuration`, `economy` |
| 12 | `learning` | `catalog`, `configuration`, `economy`, `identity`, `profile`, `progression`, `quiz` |
| 13 | `rating` | `audit`, `configuration`, `identity` |
| 14 | `social` | `identity`, `notification`, `profile` |
| 15 | `multiplayer` | `catalog`, `configuration`, `economy`, `identity`, `learning`, `notification`, `progression`, `quiz`, `rating`, `social` |
| 16 | `leaderboard` | `configuration`, `economy`, `identity`, `learning`, `profile`, `progression`, `rating`, `social` |
| 17 | `kitchen` | `catalog`, `configuration`, `identity`, `learning`, `profile` |
| 18 | `gamification` | `catalog`, `configuration`, `economy`, `kitchen`, `learning`, `multiplayer`, `notification`, `profile`, `progression`, `rating` |
| 19 | `assistant` | `catalog`, `configuration`, `entitlement`, `identity`, `kitchen`, `learning`, `multiplayer`, `profile` |
| 20 | `content` | `assistant`, `audit`, `catalog`, `configuration`, `identity`, `learning`, `media`, `quiz` |
| 21 | `moderation` | `audit`, `identity`, `leaderboard`, `notification`, `profile`, `social` |
| 22 | `admin` | `assistant`, `audit`, `configuration`, `content`, `economy`, `gamification`, `identity`, `moderation`, `profile` |
| 23 | `community` | `catalog`, `content`, `identity`, `media`, `moderation` |

## 3. Matrix

Rows use columns. Column numbers are the module numbers above. An **X** can appear only to the left of the diagonal (`-`).

| Module | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 `audit` | - |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| 2 `configuration` | X | - |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| 3 `identity` | X | X | - |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| 4 `entitlement` |   | X |   | - |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| 5 `media` | X | X |   |   | - |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| 6 `economy` | X | X | X |   | X | - |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| 7 `profile` |   | X | X |   | X | X | - |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| 8 `notification` |   | X | X |   |   |   | X | - |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| 9 `catalog` |   | X |   |   | X |   |   |   | - |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| 10 `quiz` |   | X |   |   | X |   |   |   | X | - |   |   |   |   |   |   |   |   |   |   |   |   |   |
| 11 `progression` |   | X |   |   |   | X |   |   |   |   | - |   |   |   |   |   |   |   |   |   |   |   |   |
| 12 `learning` |   | X | X |   |   | X | X |   | X | X | X | - |   |   |   |   |   |   |   |   |   |   |   |
| 13 `rating` | X | X | X |   |   |   |   |   |   |   |   |   | - |   |   |   |   |   |   |   |   |   |   |
| 14 `social` |   |   | X |   |   |   | X | X |   |   |   |   |   | - |   |   |   |   |   |   |   |   |   |
| 15 `multiplayer` |   | X | X |   |   | X |   | X | X | X | X | X | X | X | - |   |   |   |   |   |   |   |   |
| 16 `leaderboard` |   | X | X |   |   | X | X |   |   |   | X | X | X | X |   | - |   |   |   |   |   |   |   |
| 17 `kitchen` |   | X | X |   |   |   | X |   | X |   |   | X |   |   |   |   | - |   |   |   |   |   |   |
| 18 `gamification` |   | X |   |   |   | X | X | X | X |   | X | X | X |   | X |   | X | - |   |   |   |   |   |
| 19 `assistant` |   | X | X | X |   |   | X |   | X |   |   | X |   |   | X |   | X |   | - |   |   |   |   |
| 20 `content` | X | X | X |   | X |   |   |   | X | X |   | X |   |   |   |   |   |   | X | - |   |   |   |
| 21 `moderation` | X |   | X |   |   |   | X | X |   |   |   |   |   | X |   | X |   |   |   |   | - |   |   |
| 22 `admin` | X | X | X |   |   | X | X |   |   |   |   |   |   |   |   |   |   | X | X | X | X | - |   |
| 23 `community` |   |   | X |   | X |   |   |   | X |   |   |   |   |   |   |   |   |   |   | X | X |   | - |

The matrix was checked for cycles when it was generated. In the code, an automated architecture test must check the same rules (`CHEF-006`).

## 4. Overview

Only the main dependencies are drawn, to keep the diagram readable.

```mermaid
flowchart BT
    subgraph Foundation
        audit
        configuration --> audit
        identity --> configuration
        media --> configuration
        economy --> identity
        profile --> economy
        notification --> profile
    end
    subgraph Knowledge
        catalog --> media
        quiz --> catalog
    end
    subgraph Play
        progression --> economy
        learning --> quiz
        learning --> progression
        multiplayer --> learning
        multiplayer --> rating
        multiplayer --> social
        leaderboard --> rating
        leaderboard --> learning
        gamification --> multiplayer
        gamification --> kitchen
    end
    subgraph Assistance
        kitchen --> learning
        assistant --> kitchen
    end
    subgraph Administration
        content --> learning
        moderation --> leaderboard
        admin --> content
        admin --> moderation
    end
```

## 5. Decisions Behind the Direction

| Question | Decision | Reason |
|---|---|---|
| Does `rating` listen to match events? | No. `multiplayer` calls `rating.settle` | Matchmaking needs the rating, so the opposite direction would create a cycle. Settlement must also be atomic |
| Who gives level-up coins? | `progression` calls `economy` | Same transaction as the XP |
| Who gives missions and achievements? | `gamification` reacts to events | Learning does not need to know about missions |
| Who decides whether a recipe is locked? | `learning`, through a port | `catalog` stays independent of progress |
| Who sends guest expiry warnings? | `notification` listens to `identity` | `identity` stays at the bottom |
| Who publishes? | `content` calls `catalog`, `quiz`, `learning`, `media`, and `assistant` | Each module owns its content; only the workflow is shared |
| Who deletes user data? | `identity` calls `UserDataPort` from `shared` | Each module deletes its own data without new dependencies |
