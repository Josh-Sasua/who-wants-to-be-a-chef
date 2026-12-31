# Entity Relationships

**Status:** Conceptual input for `CHEF-005`. These diagrams show meaning and cardinality. They do not define tables, column types, or indexes. General database standards remain in [DATABASE.md](../DATABASE.md).

Dotted lines cross a module boundary: they are references by identifier. Whether they become foreign keys is decided in `CHEF-005`.

## 1. Culinary Catalog

```mermaid
erDiagram
    COUNTRY ||--o{ REGION : contains
    REGION ||--o{ RECIPE : "origin of"
    RECIPE ||--o{ RECIPE_VERSION : "published as"
    RECIPE_VERSION ||--|{ RECIPE_TRANSLATION : "localized in"
    RECIPE_VERSION ||--|{ RECIPE_STEP : "ordered steps"
    RECIPE_STEP ||--|{ RECIPE_STEP_TRANSLATION : "localized in"
    RECIPE_VERSION ||--|{ RECIPE_INGREDIENT : uses
    INGREDIENT ||--o{ RECIPE_INGREDIENT : "used in"
    MEASUREMENT_UNIT ||--o{ RECIPE_INGREDIENT : "measured in"
    RECIPE_INGREDIENT ||--o{ SUBSTITUTION : "can be replaced by"
    RECIPE_STEP }o--o{ RECIPE_INGREDIENT : needs
    RECIPE_VERSION ||--o{ RECIPE_MISTAKE : warns
```

## 2. Skills, Safety, and Media

```mermaid
erDiagram
    COOKING_SKILL ||--o{ COOKING_TECHNIQUE : groups
    RECIPE_VERSION }o--o{ COOKING_TECHNIQUE : applies
    RECIPE_VERSION }o--o{ COOKING_SKILL : teaches
    RECIPE_VERSION ||--o| NUTRITION_FACTS : "has, with source"
    RECIPE_VERSION ||--o{ ALLERGEN_DECLARATION : "declares, with source"
    INGREDIENT ||--o{ INGREDIENT_ALLERGEN : contains
    RECIPE_VERSION }o--o{ EQUIPMENT : requires
    MEDIA_ASSET ||--|{ MEDIA_VERSION : "versioned as"
    MEDIA_VERSION ||--o{ MEDIA_RENDITION : "resized as"
    RECIPE_VERSION }o..o{ MEDIA_VERSION : shows
    RECIPE_STEP }o..o{ MEDIA_VERSION : illustrates
```

## 3. Questions and Lessons

```mermaid
erDiagram
    QUESTION ||--|{ QUESTION_VERSION : "published as"
    QUESTION_VERSION ||--|{ QUESTION_TRANSLATION : "localized in"
    QUESTION_VERSION ||--o{ ANSWER_OPTION : offers
    QUESTION_VERSION ||--|| ANSWER_DEFINITION : "private answer"
    QUESTION_VERSION ||--o{ HINT : has
    USER_ACCOUNT ||..o{ LESSON_SESSION : starts
    LESSON_DEFINITION ||--o{ LESSON_SESSION : "played as"
    RECIPE_VERSION ||..o{ LESSON_SESSION : "pinned in"
    LESSON_SESSION ||--|{ SESSION_QUESTION : "asks ten"
    QUESTION_VERSION ||..o{ SESSION_QUESTION : "pinned in"
    SESSION_QUESTION ||--o{ QUESTION_ATTEMPT : "answered by"
    LESSON_SESSION ||--o{ HELP_USAGE : uses
```

### Question links

A question version can have no recipe at all. Every link is a separate record.

```mermaid
erDiagram
    QUESTION_VERSION ||--o{ QUESTION_RECIPE_LINK : "checked against"
    RECIPE_VERSION ||..o{ QUESTION_RECIPE_LINK : "used by"
    RECIPE_STEP |o..o{ QUESTION_RECIPE_LINK : "may point to"
    QUESTION_VERSION ||--o{ QUESTION_SKILL_LINK : trains
    COOKING_SKILL ||..o{ QUESTION_SKILL_LINK : "trained by"
    QUESTION_VERSION ||--|{ QUESTION_CATEGORY_LINK : "classified by"
    KNOWLEDGE_CATEGORY ||--o{ QUESTION_CATEGORY_LINK : groups
    QUESTION_VERSION ||--o{ QUESTION_INGREDIENT_LINK : "asks about"
    INGREDIENT ||..o{ QUESTION_INGREDIENT_LINK : "asked in"
```

## 4. Learning Progress

```mermaid
erDiagram
    LEARNING_PATH ||--|{ LESSON_DEFINITION : orders
    LESSON_DEFINITION ||--o| PREREQUISITE_EXPRESSION : requires
    RECIPE ||..|| LESSON_DEFINITION : "taught by"
    USER_ACCOUNT ||..o{ RECIPE_PROGRESS : has
    RECIPE ||..o{ RECIPE_PROGRESS : "tracked in"
    USER_ACCOUNT ||..o{ REGION_PROGRESS : has
    USER_ACCOUNT ||..o{ SKILL_PROGRESS : has
    SKILL_PROGRESS ||--o{ SKILL_LESSON_CREDIT : "counts distinct"
    LESSON_DEFINITION ||--o{ SKILL_LESSON_CREDIT : "credited once"
    USER_ACCOUNT ||..o{ QUESTION_MASTERY : has
    USER_ACCOUNT ||..o{ PERFORMANCE_STAT : has
    USER_ACCOUNT ||..|| PLAYER_PROGRESS : has
    PLAYER_PROGRESS ||--o{ XP_ENTRY : "sum of"
    PLAYER_PROGRESS ||--o{ MASTERY_AWARD : "keeps"
```

### Catalog editions

```mermaid
erDiagram
    COUNTRY ||--o{ CATALOG_EDITION : "published in"
    REGION |o--o{ CATALOG_EDITION : "may limit"
    CATALOG_EDITION ||--|{ EDITION_RECIPE : "fixed list"
    RECIPE ||--o{ EDITION_RECIPE : "part of"
    CATALOG_EDITION ||..o{ EDITION_COMPLETION : "completed as"
    USER_ACCOUNT ||..o{ EDITION_COMPLETION : earns
```

## 5. Users and Social

```mermaid
erDiagram
    USER_ACCOUNT ||..|| USER_PROFILE : presents
    USER_ACCOUNT ||--o| CREDENTIAL : "signs in with"
    USER_ACCOUNT ||--o{ REFRESH_SESSION : opens
    USER_ACCOUNT ||--o{ ROLE_ASSIGNMENT : has
    USER_ACCOUNT ||..o{ FRIEND_REQUEST : sends
    USER_ACCOUNT ||..o{ FRIENDSHIP : "takes part in"
    USER_ACCOUNT ||..o{ USER_BLOCK : creates
    USER_ACCOUNT ||..o{ REPORT : files
    REPORT ||--o{ MODERATION_ACTION : "leads to"
```

## 6. Multiplayer and Rating

```mermaid
erDiagram
    MATCH ||--|{ MATCH_PARTICIPANT : "between two"
    USER_ACCOUNT ||..o{ MATCH_PARTICIPANT : plays
    MATCH ||--|{ ROUND : "up to six"
    ROUND ||--|{ ROUND_QUESTION : "three each"
    QUESTION_VERSION ||..o{ ROUND_QUESTION : "pinned in"
    ROUND_QUESTION ||--o{ MATCH_ANSWER : "answered by"
    SEASON ||..o{ MATCH : "fixed at start"
    USER_ACCOUNT ||..o{ SEASON_RATING : "one per season"
    SEASON ||--o{ SEASON_RATING : contains
    SEASON_RATING ||--o{ RATING_CHANGE : "history of"
    MATCH ||..o{ RATING_CHANGE : "settled as"
    SEASON ||..o| LEADERBOARD_SNAPSHOT : "frozen in"
```

## 7. Economy and Gamification

```mermaid
erDiagram
    USER_ACCOUNT ||..|| WALLET : owns
    WALLET ||--o{ LEDGER_ENTRY : "sum of"
    COSMETIC_ITEM ||--o{ INVENTORY_ITEM : "owned as"
    USER_ACCOUNT ||..o{ INVENTORY_ITEM : owns
    USER_ACCOUNT ||..o| LOADOUT : equips
    LOADOUT }o--o{ INVENTORY_ITEM : "uses by slot"
    USER_ACCOUNT ||..o| STREAK : keeps
    STREAK ||--o{ STREAK_DAY : "one per date"
    MISSION_DEFINITION ||--o{ MISSION_ASSIGNMENT : "assigned as"
    ACHIEVEMENT ||--o{ USER_ACHIEVEMENT : "awarded as"
    USER_ACCOUNT ||..o{ USER_ACHIEVEMENT : earns
```

## 8. Kitchen and Assistant

```mermaid
erDiagram
    USER_ACCOUNT ||..o{ COOKING_SESSION : cooks
    RECIPE_VERSION ||..o{ COOKING_SESSION : "pinned in"
    COOKING_SESSION ||--o{ SESSION_TIMER : runs
    USER_ACCOUNT ||..o{ SHOPPING_LIST : keeps
    SHOPPING_LIST ||--o{ SHOPPING_ITEM : contains
    USER_ACCOUNT ||..o| PANTRY : has
    PANTRY ||--o{ PANTRY_ITEM : contains
    USER_ACCOUNT ||..o{ RECIPE_COLLECTION : creates
    RECIPE_COLLECTION }o..o{ RECIPE : groups
    USER_ACCOUNT ||..o{ CONVERSATION : starts
    CONVERSATION ||--o{ CONVERSATION_MESSAGE : contains
    USER_ACCOUNT ||..o{ AI_USAGE : consumes
```

## 9. Administration

```mermaid
erDiagram
    CONTENT_REVISION ||--o{ REVIEW_DECISION : receives
    CONTENT_REVISION ||--o| PUBLICATION : "becomes"
    IMPORT_JOB ||--o{ IMPORT_ISSUE : reports
    IMPORT_JOB ||--o{ CONTENT_REVISION : "creates drafts"
    CONFIGURATION_SET ||--|{ CONFIGURATION_VERSION : "versioned as"
    USER_ACCOUNT ||..o{ AUDIT_ENTRY : "acts in"
```

## 10. Uniqueness Rules for CHEF-005

| Data | Must be unique |
|---|---|
| Profile | Username, compared without case |
| Translation | `(parent, locale)` |
| Published version | `(content, version)` |
| Active lesson session | One per `(user, recipe)` |
| Question attempt | `(session question, phase)` |
| Match answer | `(round question, user)` |
| Skill credit | `(user, skill, lesson)` |
| Mastery award | `(user, tier)` |
| Edition completion | `(user, edition, perfect flag)` |
| Question and recipe link | `(question version, recipe version)` |
| Starter recipe | One per region |
| Rating change | `(match, user)` |
| Season rating | `(user, season)` |
| Season snapshot and reward | `(season)` and `(season, user)` |
| Daily reward counter | `(user, local date, limit type)` |
| XP and coin entries | `(user, source key)` |
| Streak day | `(user, local date)` |
| Inventory | `(user, item)` |
| Achievement award | `(user, achievement)` |
| Friendship | Unordered pair of users |
| Client command | `(user, idempotency key)` |
