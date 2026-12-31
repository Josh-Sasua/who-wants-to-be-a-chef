# Requirements Traceability

**Status:** Nothing listed here is implemented yet. Source: product decisions approved in the `CHEF-004` task, and earlier confirmed requirements.

- **Confirmed:** approved by the product owner. Numeric values can still be preliminary.
- **Proposed:** technical recommendation that needs approval.
- **Future:** approved direction outside the MVP.

Identifiers are permanent: do not reuse or renumber them. Add new requirements at the end of their group. When a ticket is completed, link the real tests here.

**Total: 197 requirements** in 31 groups: 182 confirmed, 2 proposed, 13 future.

Tickets that support requirements but do not own one: `CHEF-022`, `CHEF-023`, `CHEF-039`, `CHEF-040`, `CHEF-044`, `CHEF-045`, `CHEF-050`. They deliver integration, quality, or release work and are described in [BACKLOG.md](./BACKLOG.md).

## AUTH — Authentication

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| AUTH-01 | Guest access without registration | Confirmed | `identity` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-009` | A new user starts a lesson without an account | E2E |
| AUTH-02 | Registration, login, logout | Confirmed | `identity` | [SECURITY.md](./SECURITY.md) | `CHEF-009` | Sessions can be created and revoked | Integration |
| AUTH-03 | Password recovery | Confirmed | `identity` | [SECURITY.md](./SECURITY.md) | `CHEF-009` | Single-use, expiring token; no account disclosure | Integration |
| AUTH-04 | Guest registration preserves progress, atomically and once | Confirmed | `identity` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-009` | Same user, same progress after retries and concurrent requests | Concurrency |
| AUTH-05 | Guest upgraded in place | Confirmed | `identity` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-009` | User identifier does not change | Integration |
| AUTH-06 | Sign-in to an existing account from a guest session is explicit | Confirmed | `identity` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-009` | Warning shown; no silent merge | E2E |
| AUTH-07 | Guests deleted after 90 days of inactivity, with notice where feasible | Confirmed | `identity` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-041` | Job is repeatable; activity resets the period | Integration |
| AUTH-08 | Future social login | Future | `identity` | [SECURITY.md](./SECURITY.md) | `CHEF-009` | Provider can be added without changing accounts | Design review |
| AUTH-09 | No automatic merge into an existing account; clear warning | Confirmed | `identity` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-009` | Switching needs confirmation; no data is copied | E2E |
| AUTH-10 | Guests earn coins and use training only | Confirmed | `identity` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-009` | Other modes return 403; coins are kept after registration | API security |

## USER — User Profiles

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| USER-01 | Unique public username | Confirmed | `profile` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-010` | Case-insensitive uniqueness under concurrency | Concurrency |
| USER-02 | Preferred language | Confirmed | `profile` | [INTERNATIONALIZATION.md](./INTERNATIONALIZATION.md) | `CHEF-010` | Change applies without reinstalling | E2E |
| USER-03 | Optional country flag | Confirmed | `profile` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-010` | Never inferred; can be removed | Integration |
| USER-04 | Avatar, equipped cosmetics, and titles | Confirmed | `economy` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-030` | Only owned items are shown | Integration |
| USER-05 | Statistics | Confirmed | `profile` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-010` | Values match the ledgers | Integration |
| USER-06 | Account deletion | Confirmed | `identity` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-041` | All modules delete or anonymize data | Integration |

## RECIPE — Recipes and Recipe Book

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| RECIPE-01 | Country, region, and recipe hierarchy that supports new countries | Confirmed | `catalog` | [DATABASE.md](./DATABASE.md) | `CHEF-011` | A second country needs no schema change | Integration |
| RECIPE-02 | Nine recipe categories | Confirmed | `catalog` | [CONTENT_GUIDELINES.md](./CONTENT_GUIDELINES.md) | `CHEF-011` | Each recipe has one category | Unit |
| RECIPE-03 | Complete recipe information | Confirmed | `catalog` | [RECIPE_BOOK.md](./product/RECIPE_BOOK.md) | `CHEF-011` | All listed fields are available in both languages | Integration |
| RECIPE-04 | Search and filters | Confirmed | `catalog` | [RECIPE_BOOK.md](./product/RECIPE_BOOK.md) | `CHEF-011` | Filters combine correctly and are paginated | Integration |
| RECIPE-05 | Locked recipes show a preview only | Confirmed | `catalog` | [RECIPE_BOOK.md](./product/RECIPE_BOOK.md) | `CHEF-011` | Restricted fields are absent from the response | API security |
| RECIPE-06 | "How to unlock this recipe?" | Confirmed | `learning` | [RECIPE_BOOK.md](./product/RECIPE_BOOK.md) | `CHEF-014` | Missing conditions and next action are returned | Integration |
| RECIPE-07 | Unlocked recipes stay available | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | Rule or content changes never relock | Integration |
| RECIPE-08 | Adjustable servings with scaling rules | Confirmed | `catalog` | [INGREDIENTS_AND_MEASUREMENTS.md](./product/INGREDIENTS_AND_MEASUREMENTS.md) | `CHEF-011` | Documented examples pass | Unit |
| RECIPE-09 | Unit conversion with dimension checks and density | Confirmed | `catalog` | [INGREDIENTS_AND_MEASUREMENTS.md](./product/INGREDIENTS_AND_MEASUREMENTS.md) | `CHEF-011` | Invalid conversions are refused | Unit |
| RECIPE-10 | Cooking time not scaled linearly | Confirmed | `catalog` | [INGREDIENTS_AND_MEASUREMENTS.md](./product/INGREDIENTS_AND_MEASUREMENTS.md) | `CHEF-011` | Only verified advice is shown | Unit |
| RECIPE-11 | Nutrition with source and assumptions | Confirmed | `catalog` | [INGREDIENTS_AND_MEASUREMENTS.md](./product/INGREDIENTS_AND_MEASUREMENTS.md) | `CHEF-011` | Estimates are labelled | Integration |
| RECIPE-12 | Allergens and diets shown separately | Confirmed | `catalog` | [INGREDIENTS_AND_MEASUREMENTS.md](./product/INGREDIENTS_AND_MEASUREMENTS.md) | `CHEF-011` | Unknown is never shown as "free from" | Unit |
| RECIPE-13 | Favorites, collections, recent, history, notes, adjustments, cooked mark | Confirmed | `kitchen` | [RECIPE_BOOK.md](./product/RECIPE_BOOK.md) | `CHEF-048` | Private to the user; original recipe unchanged | Integration |
| RECIPE-14 | Personal and community photographs | Future | `media` | [MEDIA_MANAGEMENT.md](./product/MEDIA_MANAGEMENT.md) | `CHEF-043` | Moderated before publication | Design review |

## QUIZ — Quiz Engine

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| QUIZ-01 | Ten question types | Confirmed | `quiz` | [QUESTION_TYPES.md](./game/QUESTION_TYPES.md) | `CHEF-013` | Each type is evaluated by the backend | Unit |
| QUIZ-02 | 15 to 25 questions per recipe | Confirmed | `quiz` | [CONTENT_LIFECYCLE.md](./admin/CONTENT_LIFECYCLE.md) | `CHEF-020` | Publication check enforces the range | Integration |
| QUIZ-03 | Translations are not separate questions | Confirmed | `quiz` | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) | `CHEF-013` | One identifier for both languages | Unit |
| QUIZ-04 | Answers never sent before they may be seen | Confirmed | `quiz` | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) | `CHEF-013` | Contract test finds no private field | API security |
| QUIZ-05 | Educational explanation for every question | Confirmed | `quiz` | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) | `CHEF-013` | Missing explanation blocks publication | Integration |
| QUIZ-06 | Interactive dial, timer, ordering, pantry, gallery, matching | Confirmed | `quiz` | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) | `CHEF-013` | Each interaction works on touch and mouse | Component |
| QUIZ-07 | Accessible alternatives to gestures | Confirmed | `quiz` | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) | `CHEF-013` | All types work with keyboard and screen reader | Accessibility |
| QUIZ-08 | Three chef helps, once per lesson, one 50% XP reduction, no effect on stars | Confirmed | `learning` | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) | `CHEF-013` | Second use is refused; XP halved | Unit |
| QUIZ-09 | Hints are verified content, not generative AI | Confirmed | `quiz` | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) | `CHEF-013` | Works with AI disabled | Integration |
| QUIZ-10 | Duplicate submissions have no effect | Confirmed | `learning` | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) | `CHEF-013` | Retry returns the first result | Concurrency |
| QUIZ-11 | All-or-nothing scoring | Proposed | `quiz` | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) | `CHEF-013` | Scores are multiples of 10% | Unit |
| QUIZ-12 | General questions without a recipe | Confirmed | `quiz` | [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md) | `CHEF-013` | A question with only a category can be published and played | Integration |
| QUIZ-13 | Recipe questions reference the recipe version | Confirmed | `quiz` | [VERSIONING_STRATEGY.md](./architecture/VERSIONING_STRATEGY.md) | `CHEF-013` | A lesson never mixes recipe and question versions that were not confirmed together | Integration |

## LEARN — Learning

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| LEARN-01 | Hybrid progression: level, regions, skills | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | All three are visible and independent | Integration |
| LEARN-02 | Skills reusable across recipes and countries | Confirmed | `catalog` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | One skill is linked to recipes of several regions | Integration |
| LEARN-03 | Flexible prerequisites with cycle and reachability checks | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | Invalid graphs block publication | Unit |
| LEARN-04 | One fully unlocked starter recipe per available region | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | A new guest sees them | E2E |
| LEARN-05 | Ten questions in cooking sequence with variants | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | No two variants in a session; stage order kept | Unit |
| LEARN-06 | Pass at 70%, stars at 70, 80, 100 | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | Boundary values are correct | Unit |
| LEARN-07 | Adaptive recovery keeps the first score | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | Recovered mistakes never give three stars | Unit |
| LEARN-08 | No time limit, energy, lives, or paid retries | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | None exists in rules or API | Design review |
| LEARN-09 | Personalized deterministic recommendations | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-047` | Same data gives same result and reason | Unit |
| LEARN-10 | Regional completion, based on finalized editions | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | Granted once, never revoked | Unit |
| LEARN-11 | Skill milestones after 1, 3, and 8 distinct lessons | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | Repetitions, versions, and languages add no credit | Unit |
| LEARN-12 | Stable lesson identity | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | Progress survives a new recipe version | Integration |
| LEARN-13 | Small catalogs stay playable | Confirmed | `learning` | [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md) | `CHEF-014` | One region with one recipe can be played | Integration |

## XP — Experience and Levels

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| XP-01 | Approved XP rewards and multipliers | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | Documented examples pass | Unit |
| XP-02 | 50 levels with approved milestones | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | Milestones match exactly | Unit |
| XP-03 | Localized titles | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | Both languages present | Unit |
| XP-04 | Reduced rewards for repetition | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | 10% below 24 hours, 25% afterwards | Unit |
| XP-05 | XP is never lost for wrong answers | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | No negative learning entries | Unit |
| XP-06 | More levels possible later | Confirmed | `configuration` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-035` | A longer table works without code changes | Integration |
| XP-07 | Daily cap for repeated lessons | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | Cap applies per local day | Unit |
| XP-08 | Difficulty applies to question XP and lesson bonuses | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | Missions and matches are not multiplied | Unit |
| XP-09 | Record bonus paid once per score | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | A score already rewarded pays nothing | Unit |
| XP-10 | First-completion rewards once per recipe, across versions | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | A new version pays nothing again | Integration |
| XP-11 | Daily cap does not limit first-time rewards | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | A first pass after repetitions pays in full | Unit |
| XP-12 | Perfect bonus once per user and stable recipe | Confirmed | `progression` | [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md) | `CHEF-014` | New versions and translations pay nothing again | Integration |

## STREAK — Streaks

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| STREAK-01 | Timezone-aware daily streak | Confirmed | `gamification` | [GAMIFICATION.md](./game/GAMIFICATION.md) | `CHEF-015` | Timezone and daylight-saving cases pass | Unit |
| STREAK-02 | Automatic freeze, two at most | Confirmed | `gamification` | [GAMIFICATION.md](./game/GAMIFICATION.md) | `CHEF-015` | Freeze used once per missed day | Unit |
| STREAK-03 | Milestone rewards | Confirmed | `gamification` | [GAMIFICATION.md](./game/GAMIFICATION.md) | `CHEF-015` | Each milestone is paid once | Integration |

## MISSION — Missions

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| MISSION-01 | Three personalized daily missions and bonus | Confirmed | `gamification` | [GAMIFICATION.md](./game/GAMIFICATION.md) | `CHEF-015` | Only feasible missions; bonus once | Unit |
| MISSION-02 | Two weekly missions | Confirmed | `gamification` | [GAMIFICATION.md](./game/GAMIFICATION.md) | `CHEF-015` | Number follows configuration | Integration |

## ACH — Achievements

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| ACH-01 | About 100 achievements, standard and secret | Confirmed | `gamification` | [GAMIFICATION.md](./game/GAMIFICATION.md) | `CHEF-015` | Secret conditions are not exposed | API security |
| ACH-02 | Configurable conditions | Confirmed | `gamification` | [GAMIFICATION.md](./game/GAMIFICATION.md) | `CHEF-015` | New achievement without code change | Integration |

## MULTI — Multiplayer

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| MULTI-01 | Ranked, friendly, casual, and training modes | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | Each mode uses its own question pool | Integration |
| MULTI-02 | Six rounds of three questions, 20 seconds, 24-hour turns | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | Full match can be simulated | Integration |
| MULTI-03 | Alternating choice among three categories | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | Options do not change on reload | Unit |
| MULTI-04 | Same questions and versions for both, shuffled options | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | Versions are identical | Integration |
| MULTI-05 | Server timers, expiration, abandonment, reconnection | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | Late answers score zero; reload keeps the time | Concurrency |
| MULTI-06 | Protected answers until sharing is harmless | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | First player cannot see answers early | API security |
| MULTI-07 | Draws allowed | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | Equal points give a draw | Unit |
| MULTI-08 | Match history | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | Rounds and result are stored | Integration |
| MULTI-09 | Guests only in training | Confirmed | `multiplayer` | [USER_PROFILES.md](./product/USER_PROFILES.md) | `CHEF-017` | Other modes return 403 | API security |
| MULTI-10 | Extended time outside ranked mode | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | Ranked always uses 20 seconds | Integration |
| MULTI-11 | Rewards in ranked and casual, limited in friendly | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | Limits hold with repeated matches | Integration |
| MULTI-12 | Ranked questions on locked recipes reveal no procedure | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | No restricted text in responses | API security |
| MULTI-13 | Match rewards: victory, draw, defeat, forfeit, training | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | Every case in the reward table passes | Unit |
| MULTI-14 | At most 5 paid victories a day across modes | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | The sixth victory pays XP but no coins | Concurrency |
| MULTI-15 | At most 3 paid friendly matches a day | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | The fourth pays nothing and can still be played | Integration |
| MULTI-16 | At most 200 XP a day from casual matches | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | The last reward is reduced to the remaining amount | Unit |
| MULTI-17 | At most 10 active matches | Confirmed | `multiplayer` | [MULTIPLAYER.md](./game/MULTIPLAYER.md) | `CHEF-017` | An eleventh cannot start | Concurrency |

## ELO — Competitive Rating

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| ELO-01 | Elo from 1000, separate from XP | Confirmed | `rating` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | Documented examples pass | Unit |
| ELO-02 | Eight divisions | Confirmed | `rating` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | Boundary values are correct | Unit |
| ELO-03 | Three-month seasons with partial reset | Confirmed | `rating` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | Reset runs once per user | Integration |
| ELO-04 | Seasonal cosmetic rewards | Confirmed | `leaderboard` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | Based on the snapshot | Integration |
| ELO-05 | Settlement happens once | Confirmed | `rating` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | Repeated settlement changes nothing | Concurrency |
| ELO-06 | K-factor 32, floor 0, reset halfway toward 1000 | Confirmed | `rating` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | Documented examples pass; values come from configuration | Unit |
| ELO-07 | 24-hour suspension after three ranked forfeits in 7 days | Confirmed | `rating` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | Other modes and active matches stay available | Unit |
| ELO-08 | At most 3 ranked matches per opponent within 24 hours | Confirmed | `multiplayer` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | A fourth pairing is not created | Integration |
| ELO-09 | Matches belong to the season in which they start | Confirmed | `rating` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | The stored season never changes | Integration |
| ELO-10 | Grace period of up to 7 days, then final snapshot and rewards | Confirmed | `rating` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | Snapshot and rewards are created once | Integration |
| ELO-11 | Late results never change a newer season | Confirmed | `rating` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | The documented example passes with concurrent settlements | Concurrency |
| ELO-12 | Placement display for the first 10 matches | Proposed | `rating` | [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md) | `CHEF-046` | The calculation does not change | Component |

## RANK — Leaderboards

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| RANK-01 | Rating, XP, three-star, and regional leaderboards | Confirmed | `leaderboard` | [LEADERBOARDS.md](./game/LEADERBOARDS.md) | `CHEF-016` | Values match their sources | Integration |
| RANK-02 | Global, national, friends, and period filters | Confirmed | `leaderboard` | [LEADERBOARDS.md](./game/LEADERBOARDS.md) | `CHEF-016` | Only valid combinations are offered | Integration |
| RANK-03 | Own position, also outside the top 100 | Confirmed | `leaderboard` | [LEADERBOARDS.md](./game/LEADERBOARDS.md) | `CHEF-016` | Rank is correct at any position | Integration |
| RANK-04 | Ties, eligibility, privacy, snapshots, exclusions | Confirmed | `leaderboard` | [LEADERBOARDS.md](./game/LEADERBOARDS.md) | `CHEF-016` | Opt-out and exclusions apply | Integration |

## SOCIAL — Social Features

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| SOCIAL-01 | Friends by username, code, QR, invitation | Confirmed | `social` | [SOCIAL_FEATURES.md](./product/SOCIAL_FEATURES.md) | `CHEF-034` | Each method creates one request | Integration |
| SOCIAL-02 | Direct challenges and head-to-head | Confirmed | `multiplayer` | [SOCIAL_FEATURES.md](./product/SOCIAL_FEATURES.md) | `CHEF-034` | Statistics match the history | Integration |
| SOCIAL-03 | Blocking and reporting | Confirmed | `social` | [SOCIAL_FEATURES.md](./product/SOCIAL_FEATURES.md) | `CHEF-049` | Block applies to every feature | Integration |
| SOCIAL-04 | Predefined messages and emotes, no free chat | Confirmed | `social` | [SOCIAL_FEATURES.md](./product/SOCIAL_FEATURES.md) | `CHEF-034` | API accepts only catalog identifiers | API security |

## ECON — Virtual Economy

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| ECON-01 | Chef Coins as single currency | Confirmed | `economy` | [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md) | `CHEF-029` | Approved rewards are applied | Unit |
| ECON-02 | Wallet and immutable ledger | Confirmed | `economy` | [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md) | `CHEF-029` | Balance equals the sum | Integration |
| ECON-03 | No negative balance or duplicate reward | Confirmed | `economy` | [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md) | `CHEF-029` | Holds with concurrent requests | Concurrency |
| ECON-04 | Cosmetic shop, inventory, and slots | Confirmed | `economy` | [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md) | `CHEF-030` | Purchase is atomic | Integration |
| ECON-05 | No pay-to-win | Confirmed | `economy` | [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md) | `CHEF-030` | No item affects game rules | Design review |
| ECON-06 | Corrections and refunds are audited | Confirmed | `economy` | [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md) | `CHEF-029` | Compensating entry and audit record | Integration |
| ECON-07 | Streak freeze for 200 coins, two at most | Confirmed | `economy` | [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md) | `CHEF-030` | A third freeze cannot be bought | Integration |
| ECON-08 | Coin creation measured in the alpha | Confirmed | `economy` | [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md) | `CHEF-037` | Weekly report by source is available | Integration |
| ECON-09 | Guests spend coins and keep wallet, items, and loadout | Confirmed | `economy` | [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md) | `CHEF-030` | Registration changes none of them | Integration |

## COOK — Guided Cooking

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| COOK-01 | Step-by-step mode with media, ingredients, and mistakes | Confirmed | `kitchen` | [GUIDED_COOKING.md](./product/GUIDED_COOKING.md) | `CHEF-033` | Quantities match the servings | E2E |
| COOK-02 | Several timers with notifications | Confirmed | `kitchen` | [GUIDED_COOKING.md](./product/GUIDED_COOKING.md) | `CHEF-033` | Correct after closing the app | Device |
| COOK-03 | Pause, resume, and saved step | Confirmed | `kitchen` | [GUIDED_COOKING.md](./product/GUIDED_COOKING.md) | `CHEF-033` | Restored on reopening | Device |
| COOK-04 | Optional wake lock and large targets | Confirmed | `kitchen` | [GUIDED_COOKING.md](./product/GUIDED_COOKING.md) | `CHEF-033` | Works or degrades by platform | Device |
| COOK-05 | Future voice controls | Future | `kitchen` | [GUIDED_COOKING.md](./product/GUIDED_COOKING.md) | `CHEF-033` | Actions have named commands | Design review |

## SHOP — Shopping List

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| SHOP-01 | Aggregation from several recipes | Confirmed | `kitchen` | [SHOPPING_LIST.md](./product/SHOPPING_LIST.md) | `CHEF-031` | Documented examples pass | Unit |
| SHOP-02 | Manual items, checks, and servings | Confirmed | `kitchen` | [SHOPPING_LIST.md](./product/SHOPPING_LIST.md) | `CHEF-031` | Overrides are kept | Integration |
| SHOP-03 | Basic list always free | Confirmed | `kitchen` | [SHOPPING_LIST.md](./product/SHOPPING_LIST.md) | `CHEF-031` | No entitlement check | Unit |

## PANTRY — Pantry Matching

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| PANTRY-01 | Recipes ordered by compatibility | Confirmed | `kitchen` | [PANTRY_MATCHING.md](./product/PANTRY_MATCHING.md) | `CHEF-032` | Documented examples pass | Unit |
| PANTRY-02 | Allergens, diets, substitutions, and locks considered | Confirmed | `kitchen` | [PANTRY_MATCHING.md](./product/PANTRY_MATCHING.md) | `CHEF-032` | Allergen always excludes | Unit |

## AI — Chef Assistant

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| AI-01 | Cheferino and Cheferina with eight expressions | Confirmed | `assistant` | [AI_ASSISTANT.md](./AI_ASSISTANT.md) | `CHEF-019` | Each character has all expressions | Visual review |
| AI-02 | Unlimited static assistance without AI | Confirmed | `assistant` | [AI_ASSISTANT.md](./AI_ASSISTANT.md) | `CHEF-018` | Works with AI disabled | Integration |
| AI-03 | Optional generative conversation, backend only | Confirmed | `assistant` | [AI_ASSISTANT.md](./AI_ASSISTANT.md) | `CHEF-018` | No key in clients; provider can change | Contract |
| AI-04 | Quotas and spending limits | Confirmed | `assistant` | [AI_ASSISTANT.md](./AI_ASSISTANT.md) | `CHEF-018` | Limits stop calls and trigger the fallback | Integration |
| AI-05 | Quota values: 0, 5, and 50 per day | Confirmed | `assistant` | [AI_ASSISTANT.md](./AI_ASSISTANT.md) | `CHEF-018` | Values come from configuration | Unit |
| AI-06 | Recipe changes only after user confirmation | Confirmed | `assistant` | [AI_ASSISTANT.md](./AI_ASSISTANT.md) | `CHEF-018` | Nothing changes without confirmation | E2E |
| AI-07 | No locked content or competitive answers revealed | Confirmed | `assistant` | [AI_ASSISTANT.md](./AI_ASSISTANT.md) | `CHEF-018` | Restricted data never enters the context | API security |
| AI-08 | Data minimization and privacy controls | Confirmed | `assistant` | [AI_ASSISTANT.md](./AI_ASSISTANT.md) | `CHEF-018` | Allergies are sent only with consent | Integration |
| AI-09 | Photograph analysis never certifies safety | Future | `assistant` | [AI_ASSISTANT.md](./AI_ASSISTANT.md) | `CHEF-018` | Rule recorded for the future feature | Design review |
| AI-10 | No paid request with a budget of zero | Confirmed | `assistant` | [AI_ASSISTANT.md](./AI_ASSISTANT.md) | `CHEF-018` | The provider adapter is never called | Contract |

## ADMIN — Backoffice

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| ADMIN-01 | Desktop Backoffice as a separate Angular application, without Nx | Confirmed | `admin` | [BACKOFFICE.md](./admin/BACKOFFICE.md) | `CHEF-024` | Not included in the player app | Build check |
| ADMIN-02 | Eight roles, backend permissions | Confirmed | `identity` | [ROLE_PERMISSION_MATRIX.md](./admin/ROLE_PERMISSION_MATRIX.md) | `CHEF-025` | Every cell of the matrix is tested | API security |
| ADMIN-03 | Secure first SUPER_ADMIN, no default credentials | Confirmed | `identity` | [BACKOFFICE.md](./admin/BACKOFFICE.md) | `CHEF-025` | Command works only once | Integration |
| ADMIN-04 | User management and moderation | Confirmed | `moderation` | [BACKOFFICE.md](./admin/BACKOFFICE.md) | `CHEF-049` | Staff are protected; actions audited | Integration |
| ADMIN-05 | Audit history | Confirmed | `audit` | [BACKOFFICE.md](./admin/BACKOFFICE.md) | `CHEF-025` | Entries cannot be changed | Integration |
| ADMIN-06 | Dashboard and usage monitoring | Confirmed | `admin` | [BACKOFFICE.md](./admin/BACKOFFICE.md) | `CHEF-024` | No unnecessary personal data | Integration |
| ADMIN-07 | Audited self-approval for SUPER_ADMIN only | Confirmed | `content` | [ROLE_PERMISSION_MATRIX.md](./admin/ROLE_PERMISSION_MATRIX.md) | `CHEF-025` | Other roles are refused; audit entry exists | API security |
| ADMIN-08 | No administrative code in the Android app | Confirmed | `admin` | [FRONTEND_STRUCTURE.md](./architecture/FRONTEND_STRUCTURE.md) | `CHEF-024` | CI check of the player bundle | Build check |

## CONTENT — Content Management

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| CONTENT-01 | Draft, review, approval, publication, archive | Confirmed | `content` | [CONTENT_LIFECYCLE.md](./admin/CONTENT_LIFECYCLE.md) | `CHEF-026` | Only allowed transitions work | Integration |
| CONTENT-02 | Immutable versions, rollback, and history | Confirmed | `content` | [VERSIONING_STRATEGY.md](./architecture/VERSIONING_STRATEGY.md) | `CHEF-026` | Active sessions do not change | Integration |
| CONTENT-03 | Emergency withdrawal | Confirmed | `content` | [CONTENT_LIFECYCLE.md](./admin/CONTENT_LIFECYCLE.md) | `CHEF-026` | Hidden at once; progress kept | Integration |
| CONTENT-04 | Quiz editor, translations, and previews | Confirmed | `content` | [BACKOFFICE.md](./admin/BACKOFFICE.md) | `CHEF-026` | Preview equals the player view | Component |
| CONTENT-05 | Import from JSON, Excel, CSV, ZIP with dry run | Confirmed | `content` | [BULK_IMPORT.md](./admin/BULK_IMPORT.md) | `CHEF-027` | Dry run writes no content | Integration |
| CONTENT-06 | Imported and AI content needs human review | Confirmed | `content` | [BULK_IMPORT.md](./admin/BULK_IMPORT.md) | `CHEF-027` | Import never publishes | Integration |
| CONTENT-07 | 400 recipes from 20 regions | Confirmed | `content` | [CONTENT_GUIDELINES.md](./CONTENT_GUIDELINES.md) | `CHEF-020` | 20 published recipes per region | Content check |

## MEDIA — Media

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| MEDIA-01 | Galleries, zoom, step and comparison images | Confirmed | `media` | [MEDIA_MANAGEMENT.md](./product/MEDIA_MANAGEMENT.md) | `CHEF-028` | Works with touch, mouse, and keyboard | Component |
| MEDIA-02 | Metadata separate from storage, provider-independent | Confirmed | `media` | [MEDIA_MANAGEMENT.md](./product/MEDIA_MANAGEMENT.md) | `CHEF-028` | Adapters can be exchanged | Contract |
| MEDIA-03 | Alternative text, attribution, and rights | Confirmed | `media` | [MEDIA_MANAGEMENT.md](./product/MEDIA_MANAGEMENT.md) | `CHEF-028` | Missing data blocks publication | Integration |

## CONFIG — Dynamic Configuration

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| CONFIG-01 | Versioned game, economy, and AI parameters | Confirmed | `configuration` | [GAME_CONFIGURATION.md](./admin/GAME_CONFIGURATION.md) | `CHEF-035` | Validation, dates, and rollback work | Integration |
| CONFIG-02 | Snapshots for active sessions | Confirmed | `configuration` | [GAME_CONFIGURATION.md](./admin/GAME_CONFIGURATION.md) | `CHEF-035` | Rules do not change during a session | Integration |
| CONFIG-03 | No executable rules | Confirmed | `configuration` | [GAME_CONFIGURATION.md](./admin/GAME_CONFIGURATION.md) | `CHEF-035` | Only typed values are accepted | Unit |
| CONFIG-04 | Audited exceptions for security and content safety | Confirmed | `configuration` | [GAME_CONFIGURATION.md](./admin/GAME_CONFIGURATION.md) | `CHEF-035` | Active sessions are protected without losing rewards | Integration |

## NOTIF — Notifications

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| NOTIF-01 | Turn, timer, and account notifications | Confirmed | `notification` | [MODULE_BOUNDARIES.md](./domain/MODULE_BOUNDARIES.md) | `CHEF-036` | Preferences respected; app works without push | Device |

## I18N — Localization

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| I18N-01 | Italian and English everywhere | Confirmed | `shared` | [INTERNATIONALIZATION.md](./INTERNATIONALIZATION.md) | `CHEF-012` | Same keys; publication needs both | Unit |
| I18N-02 | New languages without redesign | Confirmed | `shared` | [INTERNATIONALIZATION.md](./INTERNATIONALIZATION.md) | `CHEF-012` | A test language works by data only | Integration |

## SEC — Security and Privacy

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| SEC-01 | Rate limits, validation, and secret management | Confirmed | `shared` | [SECURITY.md](./SECURITY.md) | `CHEF-038` | Verified before the public beta | Security review |
| SEC-02 | Safe uploads | Confirmed | `media` | [MEDIA_MANAGEMENT.md](./product/MEDIA_MANAGEMENT.md) | `CHEF-028` | Malicious samples are refused | Security test |
| SEC-03 | Retention and privacy by design | Confirmed | `identity` | [SECURITY.md](./SECURITY.md) | `CHEF-041` | Periods are defined and applied | Integration |

## PLAT — Platforms

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| PLAT-01 | Android first, responsive Web | Confirmed | `frontend` | [FRONTEND_STRUCTURE.md](./architecture/FRONTEND_STRUCTURE.md) | `CHEF-021` | Main flows pass on both | E2E |
| PLAT-02 | Future iOS | Future | `frontend` | [FRONTEND_STRUCTURE.md](./architecture/FRONTEND_STRUCTURE.md) | `CHEF-021` | No Android-only code outside platform wrappers | Design review |
| PLAT-03 | Product name and titles provisional until a trademark review | Confirmed | `frontend` | [DECISIONS.md](./DECISIONS.md) | `CHEF-019` | No legal clearance is claimed; names come from translations | Design review |

## PREM — Premium

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| PREM-01 | Core features always free | Confirmed | `entitlement` | [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md) | `CHEF-042` | No core feature checks an entitlement | Unit |
| PREM-02 | No payments in the MVP, provider-independent | Confirmed | `entitlement` | [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md) | `CHEF-042` | No payment code exists | Design review |
| PREM-03 | Possible Premium features and prices | Future | `entitlement` | [COST_MANAGEMENT.md](./COST_MANAGEMENT.md) | `CHEF-042` | Owner approval first | Design review |

## COMM — Community

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| COMM-01 | User recipes, ratings, and comments | Future | `community` | [BUSINESS_REQUIREMENTS.md](./BUSINESS_REQUIREMENTS.md) | `CHEF-043` | Nothing public before review | Design review |

## MASTERY — Global Mastery

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| MASTERY-01 | XP at the maximum level is never discarded | Confirmed | `progression` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-014` | Lifetime XP grows after level 50 | Unit |
| MASTERY-02 | Permanent mastery tiers without reset | Confirmed | `progression` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-051` | Level, recipes, achievements, and skills do not change | Integration |
| MASTERY-03 | No competitive advantage | Confirmed | `progression` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-051` | Mastery is not used in matches, XP, or rating | Design review |
| MASTERY-04 | New tiers by configuration only | Confirmed | `configuration` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-051` | A sixth named tier works without code changes | Integration |
| MASTERY-05 | XP and rewards never counted twice | Confirmed | `progression` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-051` | Tiers are paid once, also with concurrent awards | Concurrency |
| MASTERY-06 | Level expansion keeps tiers, partial progress, and the next threshold | Confirmed | `progression` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-051` | Simulated expansion to 100 passes | Integration |
| MASTERY-07 | Cumulative thresholds, then 10000 XP per tier without a maximum | Confirmed | `configuration` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-051` | Documented tiers pass; values come from configuration | Unit |
| MASTERY-08 | Titles and frames for I to V, numbered badge from VI | Confirmed | `economy` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-051` | Each reward is granted once | Integration |
| MASTERY-09 | Exclusive cosmetic every 10 tiers | Confirmed | `economy` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-051` | A missing item is delivered later, once | Integration |

## EDITION — Regional and Country Completion

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| EDITION-01 | Achievement for passing all 400 initial Italian recipes | Confirmed | `gamification` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-052` | 399 recipes are not enough | Integration |
| EDITION-02 | Achievement for three stars on all 400 | Confirmed | `gamification` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-052` | One two-star recipe prevents it | Integration |
| EDITION-03 | New recipes never revoke achievements | Confirmed | `learning` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-052` | Award and date stay after an addition | Integration |
| EDITION-04 | Ownership, completion, and mastery percentages are separate | Confirmed | `learning` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-052` | All three values are returned | Integration |
| EDITION-05 | Other countries and regions by data only | Confirmed | `catalog` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-052` | A test country works without code changes | Integration |
| EDITION-06 | Italian achievements pay 500 coins and an exclusive cosmetic | Confirmed | `gamification` | [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md) | `CHEF-052` | Both rewards are granted once | Integration |

## RETAIN — Post-Catalog Activities

| ID | Requirement | Status | Module | Specification | Ticket | Acceptance criteria | Future test |
|---|---|---|---|---|---|---|---|
| RETAIN-01 | Weekly review challenges | Future | `gamification` | [ROADMAP.md](./ROADMAP.md) | `CHEF-053` | Uses recipes the user already passed | Design review |
| RETAIN-02 | Themed quizzes | Future | `quiz` | [ROADMAP.md](./ROADMAP.md) | `CHEF-053` | Built from existing questions | Design review |
| RETAIN-03 | Gastronomic events | Future | `gamification` | [ROADMAP.md](./ROADMAP.md) | `CHEF-053` | Start and end by configuration | Design review |
| RETAIN-04 | Seasonal cooking events | Future | `gamification` | [ROADMAP.md](./ROADMAP.md) | `CHEF-053` | Start and end by configuration | Design review |
| RETAIN-05 | Advanced mastery challenges | Future | `gamification` | [ROADMAP.md](./ROADMAP.md) | `CHEF-053` | No competitive advantage | Design review |
| RETAIN-06 | Periodic catalog expansions | Future | `catalog` | [ROADMAP.md](./ROADMAP.md) | `CHEF-053` | New editions never revoke achievements | Design review |
