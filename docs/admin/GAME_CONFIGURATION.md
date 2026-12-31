# Dynamic Configuration

**Status:** Planned (`CHEF-035`), not implemented. Current values live in the linked documents, which remain authoritative until the configuration exists.

## 1. Principles

- Configuration is **typed data**. Scripts, expressions, and formulas entered by users are not supported.
- Each group has a schema with types, limits, and rules between fields.
- Secrets and API keys are never configuration. They stay in environment variables.
- Deployment settings, such as the database address, are not here either.

## 2. Groups

| Group | Parameters | Limits checked | Values |
|---|---|---|---|
| `xp` | Rewards, difficulty multipliers, repetition rates, daily cap | Rewards 0–10000, multipliers 0.5–10, rates 0–100% | [XP](../game/LEVELS_AND_XP.md) |
| `levels` | Cumulative XP table, titles | Strictly increasing, starts at 0 | [XP](../game/LEVELS_AND_XP.md#4-level-table) |
| `mastery` | Anchor, tiers, titles, linear step, recurring rewards | Anchor never changes, also when the maximum level changes; thresholds strictly increasing | [Mastery](../game/MASTERY_SYSTEM.md) |
| `lesson` | Questions per session, pass and star thresholds, help penalty | 5–20 questions; thresholds increasing | [Learning](../game/LEARNING_SYSTEM.md) |
| `match` | Rounds, questions per round, question timer, turn duration, rewards, daily limits, active matches, forfeit suspension | 2–10 rounds, 10–120 seconds, extended time up to 3 times, 1–72 hours | [Multiplayer](../game/MULTIPLAYER.md) |
| `rating` | Start value, K-factor, divisions, floor, reset factor | Divisions continuous, no overlap; K 1–100 | [Rating](../game/COMPETITIVE_RATING.md) |
| `season` | Start, end, grace period, rewards | Active periods do not overlap; grace period at least the longest possible match | [Rating](../game/COMPETITIVE_RATING.md#5-seasons) |
| `economy` | Coin rewards, prices, daily limits | Never negative | [Economy](../game/VIRTUAL_ECONOMY.md) |
| `missions` | Definitions, daily and weekly number | Known conditions only | [Gamification](../game/GAMIFICATION.md) |
| `achievements` | Definitions | Known metrics only | [Gamification](../game/GAMIFICATION.md) |
| `streak` | Milestones, maximum freezes | Days increasing | [Gamification](../game/GAMIFICATION.md) |
| `ai` | Quotas, daily and monthly budget, limits | Guest quota 0–100, budget at least 0 | [Assistant](../AI_ASSISTANT.md) |
| `retention` | Guest inactivity, warnings | 30–365 days | [Profiles](../product/USER_PROFILES.md) |
| `flags` | Feature flags | Known keys only | Below |

## 3. Versions

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> VALIDATED : schema and rules pass
    VALIDATED --> DRAFT : edited
    VALIDATED --> SCHEDULED : effective date set
    SCHEDULED --> ACTIVE : date reached
    SCHEDULED --> DRAFT : cancelled before the date
    ACTIVE --> SUPERSEDED : next version becomes active
    SUPERSEDED --> [*]
```

- Published versions are immutable and numbered per group.
- For each group, exactly one version is active at any time. Effective periods cannot overlap.
- **Rollback** creates a new version with the earlier values.
- Every change stores author, reason, and difference in the audit log.
- The default values are part of the code, so the application can start with an empty database.

## 4. Snapshots

An active session keeps the configuration versions it started with. Later changes to rewards, time limits, scoring, difficulty, or progression do not affect it.

| Process | Fixed when | Fixed groups |
|---|---|---|
| Lesson session | It starts | `lesson`, `xp`, `economy`, and the recipe difficulty through the recipe version |
| Match | It becomes active | `match`, `xp`, `economy`, `rating`, the season, and the timer of each player |
| Mission | It is assigned | Condition and reward |
| Season | It starts | Divisions, reset, and rewards |
| Mastery and levels | Not a session: XP is added with the version active at that moment | Awards are permanent |
| Purchase | Current price, checked against `expectedPrice` | |

The rating **values** of the players are read at settlement; the rating **parameters** come from the snapshot.

A snapshot is a set of version numbers, not a copy. The versions are immutable, so they can always be read again. If a new release can no longer read an old configuration version, it must first let the active sessions finish or migrate them without changing results.

### Exceptions

These changes apply immediately, also to active sessions. Each is audited.

| Exception | Effect |
|---|---|
| Emergency content withdrawal | Question replaced or cancelled, or session closed without penalty ([rules](./CONTENT_LIFECYCLE.md#5-emergency-withdrawal)) |
| Security problem | The feature can be paused. Deadlines are extended by the length of the pause |
| AI budget, quota, and activation | Applied to the next request |
| Account suspension | The user's sessions end |

An exception can stop or protect a session. It never lowers rewards already granted.

Ledger entries store the configuration version, so every past reward can be explained.

**Daily reward limits** use the version active at settlement, because they belong to the day and not to the match.

**Level table changes:** levels already reached are never lowered, and the mastery track is not affected. If a new table would give a lower level, the user keeps the current one until the XP reaches the next level.

## 5. Feature Flags

Flags turn whole features on and off (`ranked`, `generativeAi`, `shop`, `social`, `imports`). They can apply to everyone or to staff only. The backend enforces them, and the client receives only the flags it needs. Each flag has an owner and a planned removal date, so that temporary flags do not become permanent.

Turning off `ranked` stops new matches. Active matches can finish.
