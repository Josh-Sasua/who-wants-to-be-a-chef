# Levels and Experience

**Status:** Planned, not implemented. Values are approved as **preliminary balancing values** and must be configurable ([GAME_CONFIGURATION.md](../admin/GAME_CONFIGURATION.md)). Items marked **(proposed)** still need approval. Progress after level 50 is in [MASTERY_SYSTEM.md](./MASTERY_SYSTEM.md).

XP is never lost and is independent of the [competitive rating](./COMPETITIVE_RATING.md) (`ADR-008`).

## 1. Titles

| Levels | English | Italian (proposed wording) |
|---|---|---|
| 1–5 | Dishwasher | Lavapiatti |
| 6–10 | Kitchen Assistant | Aiuto Cucina |
| 11–15 | Apprentice | Apprendista |
| 16–20 | Cook | Cuoco |
| 21–25 | Chef de Partie | Capo Partita |
| 26–30 | Sous Chef | Sous Chef |
| 31–35 | Head Chef | Chef di Cucina |
| 36–40 | Executive Chef | Executive Chef |
| 41–45 | Master Chef | Maestro di Cucina |
| 46–49 | Culinary Legend | Leggenda Culinaria |
| 50 | God of Cooking | Dio della Cucina |

## 2. Approved XP Rewards

| Source | XP |
|---|---|
| Correct first answer | 10 |
| Correct recovery answer | 3 |
| First successful lesson completion | 50 |
| Perfect lesson | 30 |
| New cooking skill | 40 |
| Daily mission | 50 |
| Regional completion | 500 |
| Multiplayer victory | 25 |
| Completed multiplayer defeat | 10 |

A multiplayer draw gives 15 XP. A forfeiting player and training matches give none. Daily limits are in [MULTIPLAYER.md](./MULTIPLAYER.md#8-settlement).

| Difficulty | Beginner | Easy | Intermediate | Advanced | Expert | Master |
|---|---|---|---|---|---|---|
| Multiplier | 1.0 | 1.2 | 1.5 | 2.0 | 2.5 | 3.0 |

| Repetition of the same lesson | Rate |
|---|---|
| First attempt | 100% |
| Repetition within 24 hours | 10% |
| Review after 24 hours | 25% |
| Personal record improvement | Additional bonus |

## 3. Calculation Rules

### 3.1 Order

For each question: `base XP x difficulty x help factor x repetition rate`.

1. **Base:** 10 for a first attempt, 3 for a recovery answer, 0 if wrong.
2. **Difficulty:** the recipe multiplier. It applies to question XP, completion, perfect, and record bonuses, but not to skills, missions, regions, or multiplayer.
3. **Help factor:** 0.5 if any help was used on the question, otherwise 1. Several helps do not stack further.
4. **Repetition rate:** question XP only. 10% if the last completed session of that recipe ended less than 24 hours ago, otherwise 25%.
5. **Daily cap:** at most 200 XP per local day from repeated sessions. The cap applies **only** to repeatable question XP. First attempts, first completion, first perfect, record bonuses, skills, and regions are never limited, so a user who fails a new lesson and passes it later the same day still gets the full completion bonus.

### 3.2 Rounding (proposed)

Use exact decimal arithmetic. Sum each ledger line (first answers, recovery, completion, perfect, record), then round once per line, half up. Rounding per question would distort small values: ten answers at `10 x 1.2 x 10%` are worth 12 XP, not `10 x 1 = 10`.

### 3.3 One-time and repeatable rewards

| Reward | Frequency | Idempotency key |
|---|---|---|
| Question XP | Every session, at the repetition rate | `lesson-session:{id}` |
| Completion bonus | Once per user and recipe | `lesson-first-pass:{user}:{recipe}` |
| Perfect bonus | Once per user and recipe | `lesson-perfect:{user}:{recipe}` |
| Record bonus | 5 XP x difficulty per correct answer above the best score already rewarded, never on the first attempt | `lesson-record:{user}:{recipe}:{score}` |
| New skill | Once per user and skill, at rank `BASIC` | `skill:{user}:{skill}` |
| Region | Once per user and region | `region:{user}:{region}` |
| Mission | Once per assigned mission | `mission:{assignment}` |
| Match | Once per user and match | `match:{match}:{user}` |

The record bonus is bounded: across all sessions a recipe can pay for at most ten additional correct answers. It is not reduced by the repetition rate.

These keys use the stable recipe identifier. A new content version or translation therefore never pays a first completion, perfect, or record bonus again.

### 3.4 Worked example

Intermediate recipe (1.5), first attempt, 8 correct with one help, 2 mistakes both recovered:

- First answers: `(7 x 10 + 1 x 10 x 0.5) x 1.5 = 112.5`, rounded to 113.
- Recovery: `2 x 3 x 1.5 = 9`.
- Completion: `50 x 1.5 = 75`.
- **Total: 197 XP**, 80%, two stars.

Perfect review of the same recipe two days later, without helps:

- Questions: `100 x 1.5 x 25% = 37.5`, rounded to 38.
- Perfect: `30 x 1.5 = 45`.
- Record: `2 x 5 x 1.5 = 15`.
- **Total: 98 XP**, three stars.

### 3.5 Maximum level

At level 50, XP keeps accumulating and moves the player through [global mastery](./MASTERY_SYSTEM.md). No XP is discarded, and no further level-up coins are paid. The same page explains how the maximum can later rise to 100 without paying twice for the same XP.

## 4. Level Table

The seven milestones are approved; the levels between them are derived. Each level needs more XP than the previous one, and **every approved milestone is matched exactly**. Within a segment, the increment grows linearly:

| Transition to levels | First increment | Step |
|---|---|---|
| 2–5 | 160 | 60 |
| 6–10 | 380 | 60 |
| 11–20 | 670 | 40 |
| 21–30 | 1140 | 80 |
| 31–40 | 1920 | 40 |
| 41–50 | 2340 | 80 |

The table is the configured source of truth. The formula only documents how it was generated. Approved milestones are in bold.

| Level | XP to reach from previous | Cumulative XP | Level | XP to reach from previous | Cumulative XP |
|---|---|---|---|---|---|
| **1** | 0 | **0** | 26 | 1540 | 20040 |
| 2 | 160 | 160 | 27 | 1620 | 21660 |
| 3 | 220 | 380 | 28 | 1700 | 23360 |
| 4 | 280 | 660 | 29 | 1780 | 25140 |
| **5** | 340 | **1000** | **30** | 1860 | **27000** |
| 6 | 380 | 1380 | 31 | 1920 | 28920 |
| 7 | 440 | 1820 | 32 | 1960 | 30880 |
| 8 | 500 | 2320 | 33 | 2000 | 32880 |
| 9 | 560 | 2880 | 34 | 2040 | 34920 |
| **10** | 620 | **3500** | 35 | 2080 | 37000 |
| 11 | 670 | 4170 | 36 | 2120 | 39120 |
| 12 | 710 | 4880 | 37 | 2160 | 41280 |
| 13 | 750 | 5630 | 38 | 2200 | 43480 |
| 14 | 790 | 6420 | 39 | 2240 | 45720 |
| 15 | 830 | 7250 | **40** | 2280 | **48000** |
| 16 | 870 | 8120 | 41 | 2340 | 50340 |
| 17 | 910 | 9030 | 42 | 2420 | 52760 |
| 18 | 950 | 9980 | 43 | 2500 | 55260 |
| 19 | 990 | 10970 | 44 | 2580 | 57840 |
| **20** | 1030 | **12000** | 45 | 2660 | 60500 |
| 21 | 1140 | 13140 | 46 | 2740 | 63240 |
| 22 | 1220 | 14360 | 47 | 2820 | 66060 |
| 23 | 1300 | 15660 | 48 | 2900 | 68960 |
| 24 | 1380 | 17040 | 49 | 2980 | 71940 |
| 25 | 1460 | 18500 | **50** | 3060 | **75000** |

## 5. Simulation

In-memory model of the approved rules, average of 60 random runs per profile. These are planning estimates, **not real user data**.

**Assumptions**

- 400 recipes from easiest to hardest: 60 Beginner, 100 Easy, 120 Intermediate, 72 Advanced, 32 Expert, 16 Master (average multiplier 1.58).
- An imperfect first attempt has two mistakes, both recovered. Reviews happen after 24 hours and first target imperfect recipes.
- One new skill every 10 recipes (40 in total), and one region every 20.
- Half of the matches are won. Achievements and streak rewards are not included.
- Helps are not used. New content is not added.

| Profile | Active days | New lessons per active day | First-attempt perfect rate | Reviews per day (perfect rate) | Daily missions | Matches per day | Weekly missions |
|---|---|---|---|---|---|---|---|
| Casual | 3 of 7 | 1 | 20% | 0 | 1 | 0 | 0 |
| Regular | 6 of 7 | 1 | 35% | 1 (60%) | 3 | 1 | 1 |
| Highly active | 7 of 7 | 3 | 50% | 3 (70%) | 3 | 4 | 2 |

### Days to each level

| Profile | 10 | 20 | 30 | 40 | 50 | Recipes passed at level 50 |
|---|---|---|---|---|---|---|
| Casual | 42 | 127 | 265 | 442 | 650 | 283 |
| Regular | 12 | 37 | 80 | 137 | 207 | 178 |
| Highly active | 5 | 14 | 29 | 50 | 73 | 219 |

The first version of this simulation gave 708, 215, and 77 days for level 50. The new model adds reviews that fix mistakes, with record and perfect bonuses, so progress is slightly faster. The rewards did not change.

The daily match limits do not change these results: the most active profile wins about two matches a day and earns about 70 XP from them, below the limits of 5 paid victories and 200 casual XP.

### Where the XP comes from until level 50

| Profile | Lessons | Reviews | Perfect and record bonuses | Missions | Matches | Regions | Skills |
|---|---|---|---|---|---|---|---|
| Casual | 52902 | 0 | 0 | 14140 | 0 | 7000 | 1120 |
| Regular | 31373 | 4651 | 4701 | 26728 | 3118 | 4050 | 684 |
| Highly active | 42451 | 6131 | 5266 | 10950 | 5110 | 5000 | 840 |

Yearly potential: up to 54750 XP from daily missions. Matches give 17.5 XP on average, so 1 a day is about 6400 XP and 4 a day about 25600 XP.

### After the catalog

| Profile | Catalog passed on day | XP at that point | XP per day afterwards |
|---|---|---|---|
| Casual | 923 | about 123000 | about 22 |
| Regular | 465 | about 202000 | about 186 |
| Highly active | 134 | about 167000 | about 335 |

Mastery tiers and dates are in [MASTERY_SYSTEM.md](./MASTERY_SYSTEM.md#7-simulation).

### How much XP does the catalog contain?

| Source | XP |
|---|---|
| 400 perfect first attempts: `180 x 1.58 x 400` | 113760 |
| 20 regions | 10000 |
| 40 skills | 1600 |
| **Maximum from content, once** | **125360** |

**About the earlier figure of 125000 XP.** It was correct, but easy to misread:

- It is a **maximum** for perfect play and an assumed difficulty mix. With the perfect rates above, lessons alone give about 91500 (casual) to 99900 XP (highly active) on first attempts.
- It covers content only. Missions, matches, and reviews come on top and have no limit over time.
- It was compared with 75000 XP for level 50. With mastery, the scale continues. By coincidence, 125360 is almost exactly the 125000 XP of Mastery V. Perfect play of the whole catalog alone would reach Mastery V.
- Content alone therefore cannot carry a player beyond Mastery V. Later tiers depend on missions, reviews, matches, and new recipes.

## 6. Anti-farming Review

| Attempt | Result |
|---|---|
| Repeat an easy recipe 60 times a day | `60 x 10 = 600` XP without a cap, **200** with it. Level 50 would take 375 days instead of 125 |
| Fail on purpose, then collect recovery, record, and perfect bonuses (Beginner recipe, second session after 24 hours) | `30 + 50 + 30 + 50 + 25 = 185` XP, against `180 + 25 = 205` for playing honestly. Not worthwhile |
| Lower the score and beat it again | No bonus: only scores above the best already rewarded pay |
| Repeat one lesson to raise a skill | No credit: lessons are counted once |
| Wait for a new recipe version | No first-completion reward |
| Arrange casual matches between two accounts | At most 200 XP a day, which is 8 victories. Together with reviews (200) and daily missions (150), that is 550 XP a day |
| Arrange friendly matches | At most 3 paid matches, or 75 XP a day |
| Arrange ranked matches | At most 3 against the same opponent in 24 hours, and friends cannot choose each other |

## 7. Balancing Risks

1. **Level 50 comes before the catalog is finished** for regular and highly active players. This is accepted for the alpha (OD-17) and is reviewed with real data before the beta.
2. **Missions are the second source** of XP for regular players, after lessons.
3. **Fewer recipes at launch slow progress.** Level gates must match the published catalog.
4. **Order matters.** Prerequisites must stop beginners from starting with Master recipes, which pay three times as much.
5. **After the catalog, casual players almost stop.** New recipes and the post-MVP activities in [ROADMAP.md](../ROADMAP.md#6-post-mvp) are the main remedies.
6. **Ranked matches have no daily XP limit.** They are limited by opponents and turn length. Monitor them in the beta.
