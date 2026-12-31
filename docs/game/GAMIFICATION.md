# Gamification: Streaks, Missions, Achievements

**Status:** Planned, not implemented. Values are approved as **preliminary**. Items marked **(proposed)** need approval.

## 1. Daily Streak

**Confirmed:** a qualifying lesson or review session extends the streak, using the user's timezone. A freeze applies automatically, with at most two stored. Freezes come from missions or Chef Coins.

### 1.1 Rules (proposed)

- A session qualifies when it is `COMPLETED`, whatever its score. Matches and training do not qualify.
- The qualifying date is the server completion time converted to the user's timezone.
- Each user has at most one entry per local date (unique constraint), so a second session changes nothing.
- The streak is evaluated on the next activity or read. No midnight job is required.

Let `gap` be the number of whole calendar days missed between the last qualifying date and the new one:

| Case | Result |
|---|---|
| New date is not after the last one | No change |
| `gap = 0` | Streak + 1 |
| `gap` is at most the stored freezes | Use `gap` freezes, streak + 1. Frozen days do not add to the count |
| `gap` is more than the stored freezes | Streak restarts at 1, freezes are kept |

**Example:** last session on Monday, one freeze, next session on Wednesday. Tuesday uses the freeze, and a streak of 6 becomes 7.

### 1.2 Timezones and daylight saving

- Calculations use calendar dates and IANA timezones, never 24-hour intervals. A 23- or 25-hour day is therefore one normal day.
- Only one manual timezone change is accepted every 7 days, to prevent collecting two dates artificially.
- Traveling west can repeat a local date, which adds nothing. Traveling east across the date line can skip a date. That skipped date is forgiven once per timezone change.

### 1.3 Milestones

| Days | Reward |
|---|---|
| 3 | 50 coins |
| 7 | 150 coins |
| 14 | Exclusive accessory |
| 30 | Exclusive uniform |
| 60 | 1000 coins |
| 100 | Exclusive title |
| 365 | Legendary uniform and medal |

Each milestone pays **once per user**, not once per streak. Otherwise breaking and restarting a streak would earn 50 coins every three days.

## 2. Missions

**Confirmed:** three personalized daily missions at 50 XP and 25 coins each, plus 50 coins for completing all three. Two weekly missions pay 150 coins each. Missions must fit the user's capabilities and available content.

### 2.1 Assignment (proposed)

- Daily missions are assigned on the first access of the local day and do not change until the next day.
- One mission continues the current path, one targets a [weakness](./LEARNING_SYSTEM.md#8-personalized-recommendations), and one is varied.
- A mission is a candidate only if the user can complete it now: guests never get multiplayer missions, and users with no mistakes never get "fix 3 mistakes".
- Two weekly missions are assigned at the start of each ISO week in the user's timezone.
- Progress counts from assignment. Expired missions pay nothing.

| Example | Condition | Target |
|---|---|---|
| Complete a lesson | `LESSON_COMPLETED` | 1 |
| Answer temperature questions | `ANSWER_CORRECT`, dimension `TEMPERATURE` | 5 |
| Review a recipe after 24 hours | `REVIEW_COMPLETED` | 1 |
| Weekly: complete lessons in two regions | `DISTINCT_REGIONS` | 2 |

## 3. Achievements

**Confirmed:** about 100 initial achievements, standard and secret, worth 50 to 500 coins. They cover regions, mastery, multiplayer, consistency, perfect lessons, and special milestones.

### 3.1 Configurable conditions

An achievement is data. Code knows only a small set of metrics and operators, so new achievements need no release.

```json
{
  "code": "PERFECT_LAZIO_5",
  "secret": false,
  "rewardCoins": 100,
  "condition": {
    "allOf": [
      { "metric": "PERFECT_LESSONS", "filter": { "regionCode": "IT-62" }, "operator": "GTE", "value": 5 }
    ]
  }
}
```

- **Metrics:** `LESSONS_PASSED`, `PERFECT_LESSONS`, `RECIPES_MASTERED`, `REGIONS_COMPLETED`, `SKILLS_AT_RANK`, `STREAK_DAYS`, `MATCHES_WON`, `MATCHES_COMPLETED`, `RATING_REACHED`, `PLAYER_LEVEL`, `RECIPES_COOKED`, `MISSIONS_COMPLETED`, `EDITION_PASSED`, `EDITION_PERFECT`, `MASTERY_TIER`.
- **Operators:** `GTE`, `EQ`, combined with `allOf` and `anyOf`, at most two levels deep.
- **Filters:** region, category, difficulty, skill, match mode.
- Free text formulas and scripts are not supported.

The two achievements for the whole Italian catalog, `ITALIAN_CUISINE_MASTERY` and `PERFECT_ITALIAN_CUISINE_MASTERY`, pay 500 coins each plus an exclusive cosmetic. They are defined in [MASTERY_SYSTEM.md](./MASTERY_SYSTEM.md#8-regional-and-country-completion).

### 3.2 Evaluation

- Events update per-user metric counters. Only achievements that use the changed metric are evaluated.
- Awards are unique per `(userId, achievementId)` and are never revoked.
- New achievements are evaluated against existing progress once, in the background.
- Secret achievements show only "Secret achievement" until earned. The API never returns their conditions.

### 3.3 Initial distribution (proposed)

| Group | Count | Coins each |
|---|---|---|
| Regional completion | 20 | 200 |
| Regional mastery | 20 | 300 |
| Learning and perfect lessons | 18 | 50–300 |
| Cooking skills | 14 | 50–200 |
| Multiplayer | 12 | 50–500 |
| Consistency | 8 | 50–500 |
| Special and secret, including the two Italian catalog achievements | 8 | 50–500 |
| **Total** | **100** | |

## 4. Reliability

Streaks, missions, and achievements react to committed events through an outbox ([DATA_FLOWS.md](../architecture/DATA_FLOWS.md)). Processing the same event twice has no effect, because every reward has a unique source key.
