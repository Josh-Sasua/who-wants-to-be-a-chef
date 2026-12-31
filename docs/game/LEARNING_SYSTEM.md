# Learning System

**Status:** Planned, not implemented. Rules are **confirmed** unless marked **(proposed)**. `OD-xx` items are tracked in [DECISIONS.md](../DECISIONS.md#open-product-decisions).

Related: [LEVELS_AND_XP.md](./LEVELS_AND_XP.md), [QUIZ_ENGINE.md](./QUIZ_ENGINE.md), [RECIPE_BOOK.md](../product/RECIPE_BOOK.md).

## 1. Hybrid Progression

| Axis | Meaning | Owner module |
|---|---|---|
| Global player level | Overall experience, 1 to 50 | `progression` |
| Regional progress | Passed recipes per region | `learning` |
| Cooking skills | Reusable techniques, independent of region and country | `learning` (state), `catalog` (definitions) |

Initial skill examples: knife skills, sautéing, emulsification, dough preparation, fermentation, frying, meat cooking, sauce preparation, spice management, food safety, food preservation.

## 2. Two Separate State Machines

A lesson and a recipe are different things. A lesson becomes available when its prerequisites are met. The recipe unlocks when the lesson is passed. No lesson may require its own recipe to be unlocked, which removes the "need access to get access" loop.

```mermaid
stateDiagram-v2
    state "Lesson" as L {
        [*] --> LOCKED
        LOCKED --> AVAILABLE : prerequisites met
        AVAILABLE --> STARTED : first session created
        STARTED --> STARTED : attempt below 70%
        STARTED --> PASSED : attempt of 70% or more
    }
```

```mermaid
stateDiagram-v2
    state "Recipe" as R {
        [*] --> R_LOCKED
        R_LOCKED --> UNLOCKED : lesson passed or starter recipe
        UNLOCKED --> MASTERED : best stars = 3
    }
```

- Every state is monotonic for the user: no transition goes backwards.
- An unlocked recipe stays accessible, except for an emergency withdrawal ([CONTENT_LIFECYCLE.md](../admin/CONTENT_LIFECYCLE.md#5-emergency-withdrawal)).
- Raising prerequisites later never relocks a lesson that a user has already reached.
- **Starter recipes:** every available region has exactly one starter recipe, fully unlocked from the first session with its lesson and complete instructions. With the full catalog, 20 recipes are open and 380 need progression. Passing a starter lesson still grants its rewards.
- **Small catalogs:** a region becomes available only when its starter recipe is published. A development catalog with one region and one recipe is therefore already playable.

## 3. Prerequisite Model

A prerequisite is a typed expression tree stored as validated data, never as executable code.

| Node | Parameters | Satisfied when |
|---|---|---|
| `ALL_OF` | children | every child is satisfied |
| `ANY_OF` | children | at least one child is satisfied |
| `PLAYER_LEVEL` | `minLevel` | player level is at least `minLevel` |
| `RECIPE_PASSED` | `recipeId` | the lesson of that recipe is passed |
| `SKILL_RANK` | `skillId`, `minRank` | skill rank is at least `minRank` |
| `REGION_PASSED_COUNT` | `regionId`, `minCount` | passed recipes in the region, excluding the target, reach `minCount` |

```mermaid
flowchart LR
    S1["Starter: Bruschetta"] --> T1["Tomato sauce pasta"]
    S2["Starter: Focaccia"] --> D1["Pizza dough"]
    T1 --> A1{"ALL_OF"}
    K1["SKILL_RANK sauce preparation >= INTERMEDIATE"] --> A1
    A1 --> R1["Ragù"]
    D1 --> A2{"ANY_OF"}
    T1 --> A2
    A2 --> P1["Pizza Margherita"]
```

### 3.1 Validation at publication

1. **Reference check:** every referenced recipe, skill, and region exists and is published or in the same release.
2. **Mandatory cycle check:** build a graph from `RECIPE_PASSED` nodes reachable only through `ALL_OF`; reject any cycle and report its path.
3. **Reachability check (fixpoint):** start with the starter recipes. Repeatedly add every recipe whose expression is satisfied by the recipes already in the set, together with the skill ranks and regional counts they guarantee. Any published recipe left outside is unreachable and blocks publication. This also handles valid cycles inside `ANY_OF`.
4. **Grind warning:** `PLAYER_LEVEL` can always be reached eventually through reviews and missions, so step 3 treats it as satisfiable. The validator warns when the guaranteed XP of the reachable set is below the required level.
5. **Exactly one starter recipe** per available region.

The check runs on the whole published graph, because withdrawing one recipe can make others unreachable.

## 4. Lesson Structure

1. Recipe introduction and educational context, without the restricted procedure.
2. Ten questions from a pool of 15 to 25 per recipe, following the cooking sequence. All must be confirmed for the recipe version of the session.
3. An explanation after every answer.
4. Final evaluation.
5. Adaptive mistake recovery.
6. Rewards and, where applicable, recipe unlocking.

There is no time limit, energy system, lives, or paid retry.

### 4.1 Question selection (proposed)

- Each question has a `sequenceStage` (ingredients, preparation, cooking, finishing, serving and storage) and an optional `variantGroupId`.
- A session draws at most one question per variant group and presents questions in stage order.
- Within a stage, questions the user previously missed come first, then unseen questions, then a random draw.
- The selection, question versions, and option order are fixed when the session is created.

### 4.2 Evaluation

| First-attempt score | Result | Stars |
|---|---|---|
| 0–69% | Failed | 0 |
| 70–79% | Passed | 1 |
| 80–99% | Passed | 2 |
| 100% | Perfect | 3 |

Questions are scored all-or-nothing (see [QUIZ_ENGINE.md](./QUIZ_ENGINE.md#4-scoring)), so ten questions always produce multiples of 10%.

### 4.3 Adaptive recovery

```mermaid
flowchart TD
    A["Ten first attempts"] --> B["Freeze first-attempt score"]
    B --> C{"Any mistakes?"}
    C -- No --> F["Settle rewards"]
    C -- Yes --> D["Show extra explanation and an alternative variant, or the same question"]
    D --> E{"Correct?"}
    E -- Yes --> G["Recovery XP, record as recovered"]
    E -- No --> H["Show full explanation, record as weak"]
    G --> I{"More mistakes?"}
    H --> I
    I -- Yes --> D
    I -- No --> F
```

- Pass, stars, and unlocking depend only on the frozen first-attempt score.
- Each missed question is offered once in recovery **(proposed)**.
- A perfect result needs a new session with ten correct first attempts.
- Every mistake feeds personalized learning.

## 5. Lesson Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> IN_PROGRESS : start
    IN_PROGRESS --> RECOVERY : tenth answer, with mistakes
    IN_PROGRESS --> COMPLETED : tenth answer, no mistakes
    RECOVERY --> COMPLETED : recovery finished
    IN_PROGRESS --> ABANDONED : inactive for 7 days (proposed)
    RECOVERY --> COMPLETED : inactive for 7 days, settled without the missing recovery answers (proposed)
    COMPLETED --> [*]
    ABANDONED --> [*]
```

- One active session per user and recipe. Starting again resumes it.
- Rewards settle once, on `COMPLETED`.
- An abandoned session gives no rewards, but still counts as the first attempt so that restarting cannot reset the reward rate **(proposed)**.

## 6. How the Measures Relate

| Measure | Definition | Can decrease |
|---|---|---|
| Session score | Correct first attempts in one session | Not applicable |
| Best personal score | Highest session score for a recipe | No |
| Recipe stars | Derived from the best personal score | No |
| Recipe mastery | Reached at 3 stars | No |
| Question mastery (proposed) | `NEW`, `LEARNING`, then `MASTERED` after two correct first attempts in sessions at least 24 hours apart | Yes, a wrong first attempt returns it to `LEARNING` |
| Skill rank | `BASIC` after 1, `INTERMEDIATE` after 3, `ADVANCED` after 8 **distinct** passed lessons that teach the skill | No |
| Skill accuracy | Recent accuracy, used only for recommendations | Yes |

Skill rank and skill accuracy are separate on purpose: prerequisites need a monotonic value, and recommendations need a current one.

Skill ranks use the same words as some recipe difficulties. The user interface always names the skill, for example "Frying: Intermediate".

### Lesson identity and skill credit

- Every recipe has one lesson with a permanent `lessonId`. New recipe versions, new questions, and translations keep the same identifier.
- Passing a lesson creates at most one credit per `(user, skill, lesson)`. Repeating it, in any language or version, adds nothing.
- If a new version teaches an additional skill, a user who already passed the lesson gets that credit only by passing it again.
- If two recipes are merged or one replaces another, the new lesson records which lesson it replaces, and the credit is not given twice.

## 7. Regional Completion

A region is complete when the user has passed every recipe of its finalized **catalog edition**. The achievement and its 500 XP and 500 coins are granted once per region. New recipes lower the current percentage but never revoke the completion. Rules for regions and countries are in [MASTERY_SYSTEM.md](./MASTERY_SYSTEM.md#8-regional-and-country-completion).

## 8. Personalized Recommendations

Performance is tracked by recipe, region, category, technique, ingredient knowledge, question type, temperature, cooking time, and food safety. Recommendations are deterministic and do not use generative AI.

**Proposed rules:**

- Use the last 50 first attempts per dimension, from lessons and training.
- Smoothed accuracy: `accuracy = (correct + 2) / (attempts + 4)`.
- A dimension needs at least 8 attempts on 4 different questions. Below that, the app shows "not enough data".
- A weakness is a smoothed accuracy below 0.70. Order weaknesses by `0.70 - accuracy`, then by oldest practice, then by identifier.

| Priority | Rule | Explanation shown |
|---|---|---|
| 1 | Resume an active session | "You have a lesson in progress" |
| 2 | Food safety weakness | "You missed several food safety questions" |
| 3 | Review a passed recipe that covers the main weakness, last practised over 24 hours ago | "Practise temperatures with this recipe" |
| 4 | Available new lesson that teaches a weak skill | "This lesson trains sauce preparation" |
| 5 | Next available lesson in the current region | "Continue your journey in Lazio" |

Example: 5 correct of 12 temperature questions gives `(5 + 2) / (12 + 4) = 0.44`, which is a weakness. With 1 correct of 3, the sample is too small and nothing is inferred.
