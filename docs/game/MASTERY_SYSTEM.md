# Mastery System

**Status:** Planned, not implemented (`CHEF-051`, `CHEF-052`). Principles, thresholds, progression, and rewards are **approved** as configurable initial values. Titles stay provisional until the trademark review (OD-23).

## 1. Seven Different Measures

| Measure | What it describes | Based on | Can decrease |
|---|---|---|---|
| Global player level | Overall experience, 1 to 50 | Lifetime XP | No |
| **Global mastery** | Progress beyond 75000 XP, the threshold of level 50 | Lifetime XP above 75000 | No |
| Recipe mastery | One recipe known perfectly | Three stars | No |
| Regional mastery | Three stars on every recipe of a regional edition | Recipe stars | Award no, percentage yes |
| Country mastery | Three stars on every recipe of a country edition | Recipe stars | Award no, percentage yes |
| Cooking skill mastery | `ADVANCED` rank in a skill | Distinct passed lessons | No |
| Competitive rating | Skill in ranked matches | Elo | Yes |

They never convert into each other. In the user interface, "Mastery" alone always means global mastery. The others name their subject, for example "Lazio mastery".

## 2. Global Mastery Principles

- Standard levels stay 1 to 50, and level 50 initially needs 75000 XP.
- XP earned at the maximum level is never discarded.
- There is no reset or "prestige". Recipes, achievements, skills, and level stay.
- Mastery gives no competitive advantage: no extra XP, coins multiplier, time, helps, or matchmaking effect.

## 3. Model

There is only **one XP total**. Level and mastery are two readings of it:

```mermaid
flowchart LR
    X["Lifetime XP"] --> A{"Below the anchor (75000)?"}
    A -- Yes --> L["Player level from the level table"]
    A -- No --> C["Level 50"]
    C --> M["Mastery XP = lifetime XP - anchor"]
    M --> T["Mastery tier from the track"]
```

| Concept | Meaning | Owner |
|---|---|---|
| `lifetimeXp` | Sum of all XP ledger entries | `progression` |
| `MasteryTrack` | Versioned configuration: anchor, tiers, continuation rule, recurring rewards | `configuration` |
| `MasteryAward` | Permanent record that a user reached a tier. Unique per `(userId, tier)` | `progression` |
| `masteryTier` | `max(highest award, tier calculated from XP)` | `progression` |

The **anchor is always 75000 XP**. It does not depend on the maximum level. No separate mastery XP is stored, so XP is recorded only once.

## 4. Tiers

| Tier | Additional XP after level 50 | Lifetime XP | Provisional title |
|---|---|---|---|
| I | 10000 | 85000 | Bronze Chef |
| II | 20000 | 95000 | Silver Chef |
| III | 30000 | 105000 | Gold Chef |
| IV | 40000 | 115000 | Platinum Chef |
| V | 50000 | 125000 | Diamond Chef |
| VI and beyond | 10000 more per tier, without a maximum | `75000 + 10000 x tier` | None: numbered badge |

The thresholds are **cumulative**: each tier is 10000 XP after the previous one, not the cost of its own tier.

**Names:** Bronze, Silver, Gold, Platinum, and Diamond are also [rating divisions](./COMPETITIVE_RATING.md#1-divisions). To avoid confusion, mastery always shows "Chef" and its own icon, and the two never appear without a label. The titles are subject to the trademark review in OD-23.

### Track configuration

Tiers and rewards are data. Tiers beyond the listed ones follow the linear rule, so no code or configuration change is needed for each new tier.

```json
{
  "track": "GLOBAL",
  "version": 1,
  "anchorXp": 75000,
  "tiers": [
    { "tier": 1, "additionalXp": 10000, "titleKey": "mastery.bronze" },
    { "tier": 2, "additionalXp": 20000, "titleKey": "mastery.silver" },
    { "tier": 3, "additionalXp": 30000, "titleKey": "mastery.gold" },
    { "tier": 4, "additionalXp": 40000, "titleKey": "mastery.platinum" },
    { "tier": 5, "additionalXp": 50000, "titleKey": "mastery.diamond" }
  ],
  "continuation": { "type": "LINEAR", "stepXp": 10000 },
  "recurringRewards": [{ "everyTiers": 10, "rewardKey": "mastery.milestone" }]
}
```

For XP beyond the last listed tier: `tier = lastTier + floor((masteryXp - lastThreshold) / stepXp)`.

Validation: tiers are consecutive, thresholds strictly increase, the step is positive, and the anchor never changes between versions of the track.

### Why linear

An increasing cost (11000, then 1000 more per tier, up to 20000) was evaluated and not adopted:

| Rule | Tier VI | Tier X | Tier XX |
|---|---|---|---|
| **Linear (approved)** | 60000 | 100000 | 200000 |
| Increasing | 61000 | 115000 | 305000 |

Average day on which each tier is reached, from the simulation in section 7:

| Profile | VI linear / increasing | X linear / increasing | XX linear / increasing |
|---|---|---|---|
| Casual | 1469 / 1515 | 3343 / 4032 | 8008 / over 12000 |
| Regular | 345 / 347 | 421 / 447 | 860 / 1456 |
| Highly active | 117 / 117 | 157 / 202 | 456 / 770 |

XP income already falls after the catalog is complete, so tiers become slower without raising their cost. An increasing rule would mostly punish casual players.

## 5. Rewards

| Milestone | Reward |
|---|---|
| Mastery I to V | Exclusive title and profile frame for each tier |
| Mastery VI and beyond | Progressive badge with the tier number |
| Every 10 tiers (X, XX, XXX, ...) | Exclusive cosmetic, in addition to the badge |

- Rewards are cosmetic only. Mastery gives no Chef Coins.
- Each reward is granted once: `mastery:{user}:{tier}`, and `mastery-milestone:{user}:{tier}` for every tenth tier.
- One XP award can cross several tiers. Each is granted, in order, in the same transaction.
- If the cosmetic for a tenth tier has not been designed yet, the tier is granted normally and the item is recorded as owed. It is delivered once, when it becomes available.
- Guests can reach mastery, and keep it when they register.
- Mastery does not appear in rating leaderboards. Lifetime XP already has its own.

## 6. Changes Over Time

| Event | Rule |
|---|---|
| Thresholds become higher | Awards stay. The next tier uses the new thresholds |
| Thresholds become lower | Missing tiers are granted once |
| Configuration rollback | Awards are never removed |
| XP award during a change | Uses the version active when the XP is granted |
| Fraud correction | The only case that can remove an award, through an audited moderation action |

### Expanding levels from 50 to 100

A new maximum level must not move a player's next mastery threshold. After an expansion, levels and mastery therefore advance **side by side**:

1. Publish a new level table. Levels 1 to 50 keep their thresholds. Level 51 starts above 75000 XP.
2. The mastery track does not change: same anchor, tiers, and thresholds.
3. Players immediately get the **level** that their lifetime XP covers, with its title.
4. Levels covered by XP earned **before** the expansion pay no level-up coins. The highest level granted this way is stored, so they cannot be paid later either.
5. Levels reached with XP earned after the expansion pay the normal reward, once.
6. Mastery tiers and partial progress continue without interruption.

**Example with illustrative values:** level 100 needs 250000 XP. A player has 118000 XP.

| | Before | After |
|---|---|---|
| Lifetime XP | 118000 | 118000 |
| Level | 50 | Between 51 and 99, from the new table, without coins for these levels |
| Mastery | IV | IV |
| Progress to Mastery V | 3000 of 10000 | 3000 of 10000 |
| Next mastery threshold | 125000 | 125000 |

**Is the same XP counted twice?** No. It is recorded once and never paid again for the past. After the expansion, one XP award can bring the player closer to a new level and to a new tier. These are two different milestones with different rewards (coins for levels, cosmetics for mastery), and each is granted once.

**Effect for new players:** after an expansion they reach mastery at 75000 XP while still climbing to level 100. The interface must then describe mastery as "beyond 75000 XP", not as "after the last level".

An earlier draft moved the anchor to the new maximum level. It was rejected because the next tier would have moved away from existing players.

## 7. Simulation

Assumptions and method are in [LEVELS_AND_XP.md](./LEVELS_AND_XP.md#5-simulation). These are planning estimates, **not real user data**.

| Average day | Level 50 | I | II | III | IV | V | Catalog passed |
|---|---|---|---|---|---|---|---|
| Casual | 650 | 715 | 780 | 837 | 888 | 1009 | 923 |
| Regular | 207 | 231 | 254 | 278 | 301 | 324 | 465 |
| Highly active | 73 | 81 | 89 | 97 | 103 | 110 | 134 |

| After the catalog is passed | XP per day | Days for each further tier (linear) |
|---|---|---|
| Casual | about 22 | about 455 |
| Regular | about 186 | about 54 |
| Highly active | about 335 | about 30 |

**Findings**

1. Highly active players pass the five named tiers in about 37 days after level 50. The titles may feel too quick for the most engaged group.
2. Casual players reach a new tier about every 15 months after finishing the catalog. New recipes matter more for them than thresholds.
3. The approved values stay unchanged. Compare them with real data before the beta, together with OD-17.
4. Frequent milestones continue later: a regular player reaches Mastery X on about day 421 and XX on about day 860. Cosmetics for every tenth tier must be planned accordingly.

## 8. Regional and Country Completion

### Catalog editions

Achievements refer to a **catalog edition**: a fixed, published list of recipes for a region or country. `IT` edition 1 contains the 400 initial recipes, and each region has an edition with its 20.

| Achievement | Condition | Reward, once per user |
|---|---|---|
| `ITALIAN_CUISINE_MASTERY` | Pass the lessons of all 400 recipes in `IT` edition 1 | 500 Chef Coins and an exclusive title |
| `PERFECT_ITALIAN_CUISINE_MASTERY` | Three stars on all 400 recipes in `IT` edition 1 | 500 Chef Coins and an exclusive legendary uniform |

The first code contains the word "mastery" but means **completion**. The second is country mastery in the sense of section 1. The displayed names should make this clear.

- The exclusive title and uniform cannot be bought. A user who reaches both conditions at once receives both rewards.
- An unlocked starter recipe does **not** count as completed until its lesson is passed.
- The definitions are templates with a country or region code, so `FR` or a new region needs only data.
- Conditions use the metrics `EDITION_PASSED` and `EDITION_PERFECT` ([GAMIFICATION.md](./GAMIFICATION.md#31-configurable-conditions)).

### Rules

1. An edition is **finalized** by an administrator when its recipes are published. Only finalized editions can grant completion rewards. This prevents players from completing a "region" with three recipes during the alpha or beta.
2. A finalized edition never gains recipes. New recipes go into the next edition.
3. An award is stored with its edition and date and is never revoked.
4. The regional reward of 500 XP and 500 coins is paid once per region, whatever the edition.
5. A new recipe version does not change the edition. Editions contain stable recipe identifiers.
6. If a recipe is withdrawn permanently, an audited change removes it from the requirements of the edition. Players who then meet the condition receive the award. Nobody loses one.

### Three different values

| Value | Meaning | After 10 new recipes |
|---|---|---|
| Historical achievement | "Completed Italy, 1st edition, on a date" | Unchanged |
| Current completion percentage | Passed recipes / published recipes | 400 of 410 = 97.6% |
| Current mastery percentage | Three-star recipes / published recipes | 380 of 410 = 92.7% |

The profile shows the achievement and the current percentages side by side, so a lower percentage does not look like a lost award.

```mermaid
stateDiagram-v2
    [*] --> COLLECTING : recipes assigned to the edition
    COLLECTING --> FINALIZED : all published, administrator confirms
    FINALIZED --> FINALIZED : audited removal of a withdrawn recipe
    FINALIZED --> SUPERSEDED : a newer edition is finalized
    SUPERSEDED --> [*]
```

A superseded edition can still be completed, because its recipes remain available.
