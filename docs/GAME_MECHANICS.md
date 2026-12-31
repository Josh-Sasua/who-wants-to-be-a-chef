# Game Mechanics

**Status:** Planned, not implemented. This page is the entry point. Each linked document is authoritative for its topic, and values become configurable in [GAME_CONFIGURATION.md](./admin/GAME_CONFIGURATION.md).

## Principles

1. **Learning first.** Users can always continue learning for free, without lives, energy, or time limits.
2. **Two separate measures.** XP rewards learning and never decreases. The competitive rating measures ranked skill and can go down (`ADR-008`).
3. **The server decides.** Answers, time, scores, and rewards are evaluated by the backend.
4. **No pay-to-win.** Chef Coins buy only cosmetics and streak freezes.
5. **Every reward is paid once** for the same source.
6. **Progress never stops.** After level 50, XP counts toward global mastery, without a reset.

## The Main Loop

```mermaid
flowchart LR
    A["Lesson"] --> B["XP and coins"]
    A --> C["Recipe unlocked"]
    C --> D["Cook it"]
    B --> E["Level and cosmetics"]
    A --> F["Skills and region"]
    F --> G["New lessons"]
    G --> A
    A --> H["Missions and streak"]
    H --> B
    F --> I["Matches"]
```

## Documents

| Topic | Document |
|---|---|
| Paths, prerequisites, lessons, recovery, recommendations | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) |
| XP, 50 levels, titles, simulations | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) |
| Progress after level 50, regional and country completion | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) |
| Questions, evaluation, chef help | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) |
| The ten question types | [QUESTION_TYPES.md](./game/QUESTION_TYPES.md) |
| Asynchronous matches | [MULTIPLAYER.md](./game/MULTIPLAYER.md) |
| Elo, divisions, seasons | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) |
| Rankings | [LEADERBOARDS.md](./game/LEADERBOARDS.md) |
| Streaks, missions, achievements | [GAMIFICATION.md](./game/GAMIFICATION.md) |
| Chef Coins and cosmetics | [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md) |

## Replaced Proposals

These `CHEF-002` proposals are no longer valid: matches of 3 rounds with 48-hour turns, Bronze/Silver/Gold recipe mastery, seven question types, and about 15 questions per recipe.
