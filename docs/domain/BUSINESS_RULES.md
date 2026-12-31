# Business Rules

**Status:** Planned. This is the index of cross-module invariants. The linked document is authoritative for details and values.

Status column: **C** confirmed, **P** proposed.

## Learning and Quiz

| ID | Rule | Status | Details |
|---|---|---|---|
| BR-01 | Every available region has one starter recipe, fully open from the beginning | C | [Learning](../game/LEARNING_SYSTEM.md#2-two-separate-state-machines) |
| BR-02 | Passing a lesson (70% or more on first attempts) unlocks its recipe | C | [Learning](../game/LEARNING_SYSTEM.md#4-lesson-structure) |
| BR-03 | An unlocked recipe stays unlocked, except for safety withdrawal | C | [Lifecycle](../admin/CONTENT_LIFECYCLE.md) |
| BR-04 | A lesson never requires its own recipe, and every published recipe is reachable | C | [Learning](../game/LEARNING_SYSTEM.md#31-validation-at-publication) |
| BR-05 | Recovery never changes the first-attempt score | C | [Learning](../game/LEARNING_SYSTEM.md#43-adaptive-recovery) |
| BR-06 | A perfect score needs a new perfect attempt | C | [Learning](../game/LEARNING_SYSTEM.md) |
| BR-07 | Correct answers never reach the client before they may be seen | C | [Quiz](../game/QUIZ_ENGINE.md#6-when-answers-become-visible) |
| BR-08 | Each help is used at most once per lesson. Any number of helps on a question halves its XP once and never changes stars | C | [Quiz](../game/QUIZ_ENGINE.md#5-chef-help) |
| BR-09 | Learning has no time limit, energy, lives, or paid retry | C | [Learning](../game/LEARNING_SYSTEM.md#4-lesson-structure) |

## Progression and Economy

| ID | Rule | Status | Details |
|---|---|---|---|
| BR-10 | XP never decreases because of wrong answers | C | [XP](../game/LEVELS_AND_XP.md) |
| BR-11 | XP and competitive rating never affect each other | C | `ADR-008` |
| BR-12 | One reward source pays at most once per user | C | [XP](../game/LEVELS_AND_XP.md#33-one-time-and-repeatable-rewards) |
| BR-13 | The wallet balance is never negative and equals the sum of its ledger | C | [Economy](../game/VIRTUAL_ECONOMY.md#3-model) |
| BR-14 | Coins never buy a learning or competitive advantage | C | [Economy](../game/VIRTUAL_ECONOMY.md) |
| BR-15 | Repeatable question XP is limited to 200 a day; first-time rewards are not limited | C | [XP](../game/LEVELS_AND_XP.md#31-order) |
| BR-16 | A streak has at most one entry per local date and two stored freezes | C | [Gamification](../game/GAMIFICATION.md) |

## Multiplayer and Social

| ID | Rule | Status | Details |
|---|---|---|---|
| BR-17 | Both players get the same question versions | C | [Multiplayer](../game/MULTIPLAYER.md) |
| BR-18 | Only the server measures time and decides points | C | [Multiplayer](../game/MULTIPLAYER.md#4-server-rules) |
| BR-19 | A match is settled once | C | [Rating](../game/COMPETITIVE_RATING.md#7-idempotent-settlement) |
| BR-20 | Answers of a round are visible only after both players finish it, or after the match ends | C | [Multiplayer](../game/MULTIPLAYER.md#5-answer-visibility) |
| BR-21 | Guests can play only training matches, have no friendships or generative AI, and do not appear in leaderboards | C | [Profiles](../product/USER_PROFILES.md) |
| BR-22 | Blocked users cannot find, challenge, or message each other | C | [Social](../product/SOCIAL_FEATURES.md) |
| BR-23 | There is no free text between users in the initial release | C | [Social](../product/SOCIAL_FEATURES.md) |

## Recipes and Kitchen

| ID | Rule | Status | Details |
|---|---|---|---|
| BR-24 | The backend removes restricted fields from locked recipes | C | [Recipe book](../product/RECIPE_BOOK.md#3-locked-recipes) |
| BR-25 | Cooking times do not scale linearly with servings | C | [Measurements](../product/INGREDIENTS_AND_MEASUREMENTS.md) |
| BR-26 | Units of different dimensions convert only with a verified density | C | [Measurements](../product/INGREDIENTS_AND_MEASUREMENTS.md) |
| BR-27 | A recipe with a declared allergen is never suggested as compatible | P | [Pantry](../product/PANTRY_MATCHING.md) |
| BR-28 | Allergens, dietary classifications, and nutrition estimates are shown separately with their source | C | [Measurements](../product/INGREDIENTS_AND_MEASUREMENTS.md#6-nutrition-allergens-and-diets) |

## Content, AI, and Administration

| ID | Rule | Status | Details |
|---|---|---|---|
| BR-29 | A published version never changes | C | [Versioning](../architecture/VERSIONING_STRATEGY.md) |
| BR-30 | Publication requires complete Italian and English texts | C | [Lifecycle](../admin/CONTENT_LIFECYCLE.md) |
| BR-31 | Imported and AI-generated content starts as a draft and needs human review | C | [Import](../admin/BULK_IMPORT.md) |
| BR-32 | Every core feature works without generative AI | C | `ADR-006` |
| BR-33 | The assistant never reveals locked content or answers of active matches | C | [Assistant](../AI_ASSISTANT.md) |
| BR-34 | No default administrator credentials exist | C | [Backoffice](../admin/BACKOFFICE.md#5-first-administrator) |
| BR-35 | The backend checks every permission | C | [Permissions](../admin/ROLE_PERMISSION_MATRIX.md) |
| BR-36 | Active sessions keep the configuration version they started with | C | [Configuration](../admin/GAME_CONFIGURATION.md) |

## Mastery, Versions, and Exceptions

| ID | Rule | Status | Details |
|---|---|---|---|
| BR-37 | XP earned at the maximum level is never discarded and counts toward mastery | C | [Mastery](../game/MASTERY_SYSTEM.md) |
| BR-38 | XP is recorded once, and each level or mastery milestone is paid once. Levels added later pay nothing for past XP | C | [Mastery](../game/MASTERY_SYSTEM.md#6-changes-over-time) |
| BR-39 | Mastery gives no competitive advantage and needs no reset | C | [Mastery](../game/MASTERY_SYSTEM.md#2-global-mastery-principles) |
| BR-40 | New recipes never revoke a regional or country achievement | C | [Mastery](../game/MASTERY_SYSTEM.md#8-regional-and-country-completion) |
| BR-41 | A lesson gives at most one credit per skill and user, across versions and languages | C | [Learning](../game/LEARNING_SYSTEM.md#lesson-identity-and-skill-credit) |
| BR-42 | A question can exist without a recipe; recipe questions name the recipe version | C | [Quiz](../game/QUIZ_ENGINE.md#11-associations) |
| BR-43 | First-completion rewards are paid once per recipe, also across versions | C | [XP](../game/LEVELS_AND_XP.md#33-one-time-and-repeatable-rewards) |
| BR-44 | With an AI budget of zero, no paid request runs | C | [Assistant](../AI_ASSISTANT.md#6-quotas-and-budgets) |
| BR-45 | Only `SUPER_ADMIN` can approve their own content, with a reason and an audit entry | C | [Permissions](../admin/ROLE_PERMISSION_MATRIX.md#5-resource-rules) |
| BR-46 | Guest progress is never merged automatically into an existing account | C | [Profiles](../product/USER_PROFILES.md) |
| BR-47 | A standard level expansion never moves a player's next mastery threshold or partial progress | C | [Mastery](../game/MASTERY_SYSTEM.md#expanding-levels-from-50-to-100) |
| BR-48 | The perfect lesson bonus is paid once per user and stable recipe | C | [XP](../game/LEVELS_AND_XP.md#33-one-time-and-repeatable-rewards) |
| BR-49 | Guests can earn and spend coins; wallet, items, and loadout survive registration | C | [Economy](../game/VIRTUAL_ECONOMY.md#3-model) |
| BR-50 | Daily match limits: 5 paid victories, 3 paid friendly matches, 200 casual XP. They never stop play | C | [Multiplayer](../game/MULTIPLAYER.md#applying-the-limits) |
| BR-51 | At most 10 active matches, and 3 ranked matches against the same opponent within 24 hours | C | [Multiplayer](../game/MULTIPLAYER.md#7-matchmaking) |
| BR-52 | Three ranked forfeits within 7 days suspend ranked matchmaking for 24 hours | C | [Rating](../game/COMPETITIVE_RATING.md#4-abandonment) |
| BR-53 | A ranked match belongs to the season in which it starts | C | [Rating](../game/COMPETITIVE_RATING.md#5-seasons) |
| BR-54 | A late result never changes the rating of a newer season | C | [Rating](../game/COMPETITIVE_RATING.md#53-transition) |
