# Domain Model

**Status:** Approved logical modules (`ADR-014`); entity details are refined in `CHEF-005`. Nothing is implemented. Module details are in [MODULE_BOUNDARIES.md](./MODULE_BOUNDARIES.md), relationships in [ENTITY_RELATIONSHIPS.md](./ENTITY_RELATIONSHIPS.md), and terms in [DOMAIN_GLOSSARY.md](./DOMAIN_GLOSSARY.md).

## 1. Modeling Rules

- An **aggregate** is changed through its root and saved in one transaction.
- Aggregates refer to each other by typed identifier (`UserId`, `RecipeId`), not by object.
- Content that users see in a session is an **immutable version**.
- Money-like and score-like values (`XP`, coins, rating) are **ledgers** with a derived total.
- Value objects validate themselves and are immutable.
- Time comes from an injected clock, in UTC. Local dates are derived from the user's timezone.

## 2. Functional Areas and Modules

The 31 functional areas are consolidated into 23 backend modules, plus the shared kernel.

| # | Functional area | Module |
|---|---|---|
| 1 | Identity and Authentication | `identity` |
| 2 | User Profiles | `profile` |
| 3–5 | Geographic, Recipe, Ingredient Catalog | `catalog` |
| 6 | Cooking Techniques and Skills | `catalog` (definitions), `learning` (user ranks) |
| 7 | Learning Paths | `learning` |
| 8 | Quiz Engine | `quiz` |
| 9 | Learning Progression | `learning` (regions, skills), `progression` (XP, levels) |
| 10–12 | Gamification, Achievements, Missions | `gamification` |
| 13 | Multiplayer | `multiplayer` |
| 14 | Competitive Rating | `rating` |
| 15 | Leaderboards | `leaderboard` |
| 16 | Social and Friendship | `social` |
| 17–18 | Virtual Economy, Cosmetic Inventory | `economy` |
| 19 | Recipe Book | `catalog` (content and access rules), `kitchen` (personal data) |
| 20–22 | Guided Cooking, Shopping Lists, Pantry | `kitchen` |
| 23 | AI Cooking Assistant | `assistant` |
| 24 | Notifications | `notification` |
| 25 | Localization | Cross-cutting: shared kernel types and translations inside each owner |
| 26 | Content Management | `content` (workflow, import), `media` (assets) |
| 27 | Administration | `admin` |
| 28 | Application Configuration | `configuration` |
| 29 | Audit and Moderation | `audit`, `moderation` |
| 30 | Future Premium Entitlements | `entitlement` |
| 31 | Future Community Recipes | `community` |

## 3. Entity Catalog

**Bold** marks an aggregate root. *Italic* marks future scope.

| Module | Aggregates and entities | Main value objects |
|---|---|---|
| `identity` | **UserAccount**, Credential, RoleAssignment, **RefreshSession**, **PasswordResetRequest**, *ExternalIdentity* | UserId, EmailAddress, AccountType, Role |
| `profile` | **UserProfile**, PrivacySettings, FoodPreferences | Username, Locale, TimeZoneId, CountryCode |
| `catalog` | **Country**, Region; **CatalogEdition**, EditionRecipe; **Recipe**, **RecipeVersion**, RecipeStep, RecipeIngredient, RecipeMistake, Substitution, RecipeVariant, NutritionFacts, AllergenDeclaration, ContentSource; **Ingredient**; **CookingTechnique**; **CookingSkill**; **Equipment**; **MeasurementUnit** | Quantity, ScalingRule, Temperature, Duration, Difficulty, CostClass, RecipeCategory, LocalizedText, Provenance |
| `quiz` | **Question**, **QuestionVersion**, QuestionRecipeLink, QuestionSkillLink, QuestionCategoryLink, AnswerOption, AnswerDefinition, Hint | QuestionType, Tolerance, SequenceStage, QuizAnswer, EvaluationResult |
| `learning` | **LearningPath**, LessonDefinition; **LessonSession**, SessionQuestion, QuestionAttempt, HelpUsage; **RecipeProgress**; **RegionProgress**; **SkillProgress**, SkillLessonCredit; **EditionCompletion**; **QuestionMastery**; **PerformanceStat** | PrerequisiteExpression, Score, Stars, SkillRank |
| `progression` | **PlayerProgress**, XpEntry, MasteryAward, DailyXpCounter | XpAmount, Level, MasteryTier, RepetitionRate |
| `economy` | **Wallet**, LedgerEntry; **CosmeticItem**; **Inventory**, InventoryItem; **Loadout** | CoinAmount, SourceKey, CosmeticSlot, Rarity |
| `gamification` | **Streak**, StreakDay, StreakFreeze; **MissionDefinition**; **MissionAssignment**; **Achievement**; **UserAchievement**; **MetricCounter** | Condition, MissionTarget, LocalDate |
| `multiplayer` | **Match**, MatchParticipant, Round, RoundQuestion, MatchAnswer; **MatchmakingTicket**; **Challenge** | MatchMode, MatchCategory, TurnDeadline |
| `rating` | **SeasonRating**, RatingChange; **Season**; **RankedSuspension** | Rating, Division, KFactor |
| `leaderboard` | **PeriodScore**, **LeaderboardSnapshot**, SnapshotEntry, **RankingExclusion** | Metric, Period, Scope |
| `social` | **Friendship**, **FriendRequest**, **FriendInvitation**, **UserBlock**, **QuickMessage** | FriendCode |
| `kitchen` | **CookingSession**, SessionTimer; **RecipeCollection**; **FavoriteRecipe**; **RecipeNote**; **PersonalAdjustment**; **CookingRecord**; **RecentView**; **ShoppingList**, ShoppingItem; **Pantry**, PantryItem | TimerState, CompatibilityScore |
| `assistant` | **Conversation**, ConversationMessage; **AssistantTip**; **AiUsage**; **RecipeAdjustmentProposal** | ChefCharacter, Expression, AnswerOrigin |
| `notification` | **Notification**, **DeviceRegistration**, **NotificationPreference** | NotificationType, Channel |
| `media` | **MediaAsset**, **MediaVersion**, MediaRendition | StorageKey, UsageRights, AltText |
| `content` | **ContentRevision**, ReviewDecision, **Publication**, **ImportJob**, ImportIssue | ContentStatus, SchemaVersion |
| `configuration` | **ConfigurationSet**, ConfigurationVersion, **FeatureFlag** | EffectivePeriod |
| `moderation` | **Report**, **ModerationAction** | ReportReason |
| `audit` | **AuditEntry** | Actor, ChangeSummary |
| `entitlement` | **EntitlementGrant** | FeatureKey |
| `admin` | None: coordinates other modules | |
| `community` | ***RecipeSubmission***, *Rating*, *Comment* | |

## 4. Domain Services

| Service | Module | Responsibility |
|---|---|---|
| `AnswerEvaluator` | `quiz` | One strategy per question type |
| `QuestionSelector` | `quiz` | Applies stage, variant, and exposure rules |
| `PrerequisiteEvaluator`, `LearningGraphValidator` | `learning` | Availability, cycles, reachability |
| `RecommendationEngine` | `learning` | Deterministic suggestions with a reason |
| `XpCalculator`, `LevelTable`, `MasteryCalculator` | `progression` | Reward order, rounding, levels, mastery tiers |
| `EloCalculator` | `rating` | Expected score and rating change |
| `StreakCalculator`, `ConditionEvaluator` | `gamification` | Dates, freezes, achievement rules |
| `PortionScaler`, `UnitConverter` | `catalog` | Quantities and units |
| `PantryMatcher`, `ShoppingAggregator` | `kitchen` | Compatibility and merging |
| `RecipeAccessPolicy` | `learning`, through a port owned by `catalog` | Decides locked or full recipe content |

All calculators are pure functions of their input and a configuration version, so they can be tested without a database.

## 5. Example Aggregates

```mermaid
classDiagram
    class LessonSession {
        +LessonSessionId id
        +UserId userId
        +LessonId lessonId
        +RecipeVersionId recipeVersion
        +ConfigSnapshot configSnapshot
        +SessionStatus status
        +Score firstAttemptScore
        +answer(question, answer)
        +useHelp(question, help)
    }
    class SessionQuestion {
        +QuestionId questionId
        +int questionVersion
        +int position
    }
    class QuestionAttempt {
        +AttemptPhase phase
        +boolean correct
    }
    class HelpUsage {
        +HelpType type
    }
    LessonSession "1" *-- "10" SessionQuestion
    SessionQuestion "1" *-- "0..2" QuestionAttempt
    LessonSession "1" *-- "0..3" HelpUsage
```

```mermaid
classDiagram
    class Match {
        +MatchId id
        +MatchMode mode
        +MatchStatus status
        +UserId currentPlayer
        +Instant turnDeadline
        +chooseCategory(player, category)
        +submit(player, question, answer)
        +expire(now)
    }
    class MatchParticipant {
        +UserId userId
        +int points
    }
    class Round {
        +int number
        +MatchCategory category
    }
    class RoundQuestion {
        +QuestionId questionId
        +int questionVersion
    }
    class MatchAnswer {
        +UserId userId
        +Instant deadline
        +boolean correct
    }
    Match "1" *-- "2" MatchParticipant
    Match "1" *-- "1..6" Round
    Round "1" *-- "3" RoundQuestion
    RoundQuestion "1" *-- "0..2" MatchAnswer
```
