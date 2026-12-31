# Mastery System

**Status:** Planned, not implemented (`CHEF-051`, `CHEF-052`). Principles are **confirmed**. Thresholds, titles, and rewards are **preliminary balancing proposals**. Open points: OD-27, OD-28, OD-32 in [DECISIONS.md](../DECISIONS.md#open-product-decisions).

## 1. Seven Different Measures

| Measure | What it describes | Based on | Can decrease |
|---|---|---|---|
| Global player level | Overall experience, 1 to 50 | Lifetime XP | No |
| **Global mastery** | Progress after level 50 | Lifetime XP above 75000 | No |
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

There is only **one XP total**. Level and mastery are two readings of consecutive parts of it:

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
| `MasteryTrack` | Versioned configuration: anchor, tiers, continuation rule | `configuration` |
| `MasteryAward` | Permanent record that a user reached a tier. Unique per `(userId, tier)` | `progression` |
| `masteryTier` | `max(highest award, tier calculated from XP)` | `progression` |

No separate mastery XP is stored, so the same XP cannot be counted twice.

## 4. Tiers

| Tier | Additional XP after level 50 | Lifetime XP | Proposed title |
|---|---|---|---|
| I | 10000 | 85000 | Bronze Chef |
| II | 20000 | 95000 | Silver Chef |
| III | 30000 | 105000 | Gold Chef |
| IV | 40000 | 115000 | Platinum Chef |
| V | 50000 | 125000 | Diamond Chef |
| VI and beyond | Continuation rule | | Diamond Chef, with the tier number |

**How the values are read (OD-27):** "additional cumulative XP" is the total since level 50, so each tier is 10000 XP after the previous one. If each value were instead the cost of its own tier, Mastery V would need 150000 additional XP, three times as much.

**Names:** Bronze, Silver, Gold, Platinum, and Diamond are also [rating divisions](./COMPETITIVE_RATING.md#1-divisions). To avoid confusion, mastery always shows "Chef" and its own icon, and the two never appear without a label. The titles are subject to the trademark review in OD-23.

### Track configuration

New tiers and rules are data. The code knows only the rule types `LINEAR` and `INCREASING`.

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
  "continuation": { "type": "LINEAR", "stepXp": 10000 }
}
```

For XP beyond the last listed tier: `tier = lastTier + floor((masteryXp - lastThreshold) / stepXp)`.

Validation: tiers are consecutive, thresholds strictly increase, the anchor equals the XP of the maximum level, and the step is positive.

### Linear or increasing after Mastery V? (OD-28)

| Rule | Tier VI | Tier X | Tier XX |
|---|---|---|---|
| Linear: 10000 per tier | 60000 | 100000 | 200000 |
| Increasing: 11000, then 1000 more per tier, up to 20000 | 61000 | 115000 | 305000 |

Average day on which each tier is reached, from the simulation in section 7:

| Profile | VI linear / increasing | X linear / increasing | XX linear / increasing |
|---|---|---|---|
| Casual | 1469 / 1515 | 3343 / 4032 | 8008 / over 12000 |
| Regular | 345 / 347 | 421 / 447 | 860 / 1456 |
| Highly active | 117 / 117 | 157 / 202 | 456 / 770 |

**Recommendation: linear.** XP income already falls after the catalog is complete, so tiers become slower without raising their cost. An increasing rule would mostly punish casual players. If alpha data shows that active players advance too fast, the rule can change by configuration.

## 5. Rewards

**(proposed, OD-32)** Each tier gives cosmetics only: a title for tiers I to V, a profile frame, and from tier VI a number on the badge. No Chef Coins, because the [economy](./VIRTUAL_ECONOMY.md) already creates more than players can spend.

- A reward is granted once per tier (`mastery:{user}:{tier}`).
- One XP award can cross several tiers. Each is granted, in order, in the same transaction.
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

XP above 75000 has already been rewarded by mastery. Rewarding the same XP again through new levels would count it twice. The expansion therefore works as follows:

1. Publish a new level table. Levels 1 to 50 keep their thresholds. Level 51 starts above 75000.
2. Publish track version 2. Its anchor is the XP of level 100.
3. Players immediately get the **level** that their lifetime XP covers, with its title. Levels covered by XP earned before the change give no coins. Levels reached later give the normal reward.
4. Earned mastery awards stay, with title and frame.
5. The next new tier is the one after the player's highest award, measured from the new anchor.

**Example with illustrative values:** level 100 needs 250000 XP. A player has 118000 XP and Mastery IV.

| | Before | After |
|---|---|---|
| Lifetime XP | 118000 | 118000 |
| Level | 50 | Between 51 and 99, from the new table |
| Mastery | IV | IV, kept |
| Next mastery tier | V at 125000 XP | V at `250000 + 50000 = 300000` XP |

The player sees level progress first and mastery progress again after level 100. Before publishing, the app must explain why the next mastery tier moved. The change never removes anything already earned.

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
3. The values stay as proposed. Compare them with real data before the beta, together with OD-17.

## 8. Regional and Country Completion

### Catalog editions

Achievements refer to a **catalog edition**: a fixed, published list of recipes for a region or country. `IT` edition 1 contains the 400 initial recipes, and each region has an edition with its 20.

| Achievement | Condition |
|---|---|
| `ITALIAN_CUISINE_MASTERY` | Pass the lessons of all 400 recipes in `IT` edition 1 |
| `PERFECT_ITALIAN_CUISINE_MASTERY` | Three stars on all 400 recipes in `IT` edition 1 |

The first code contains the word "mastery" but means **completion**. The second is country mastery in the sense of section 1. The displayed names should make this clear.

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
