# Module Boundaries

**Status:** Approved (`ADR-014`) as logical boundaries inside one application, not microservices. Allowed dependencies are in [MODULE_DEPENDENCIES.md](../architecture/MODULE_DEPENDENCIES.md). Entities and value objects are in [DOMAIN_MODEL.md](./DOMAIN_MODEL.md#3-entity-catalog), rules in [BUSINESS_RULES.md](./BUSINESS_RULES.md), and events in [DOMAIN_EVENTS.md](./DOMAIN_EVENTS.md).

Rules for every module:

- It owns its tables. No other module reads or writes them.
- It exposes only its public interface (facades, DTOs, events, ports).
- "User" means a guest or registered account acting on **its own** data. Administrative access is defined in [ROLE_PERMISSION_MATRIX.md](../admin/ROLE_PERMISSION_MATRIX.md).

Scope: **MVP** means required by the initial production release. The delivery stage of each part is in [ROADMAP.md](../ROADMAP.md).

## 1. Foundation Modules

### identity (MVP)
- **Purpose:** who the caller is and which roles they have.
- **Responsibilities:** guest sessions, registration, login, tokens, password recovery, roles, account status, deletion request.
- **Owned data:** accounts, credentials (hashed), refresh sessions, reset requests, role assignments.
- **Aggregates:** `UserAccount`, `RefreshSession`, `PasswordResetRequest`.
- **Public interface:** `AccountFacade`, `CurrentUser`, `RoleFacade`.
- **External dependencies:** email delivery for recovery and verification; future OAuth providers.
- **Authorization:** public for registration and login; self for sessions; `SUPER_ADMIN` for role changes.
- **Use cases:** start as guest, register, upgrade guest, sign in, recover password, delete account.

### profile (MVP)
- **Purpose:** the user's public identity and preferences.
- **Responsibilities:** username, locale, timezone, optional country, privacy, dietary preferences and declared allergies, public profile card.
- **Owned data:** profiles, privacy settings, food preferences.
- **Aggregates:** `UserProfile`.
- **Public interface:** `ProfileFacade`, `PublicProfileCard`.
- **External dependencies:** none.
- **Authorization:** self for editing; others see only the public card, subject to privacy and blocks.
- **Use cases:** choose username, change language, hide from leaderboards, view a friend's profile.

### configuration (MVP)
- **Purpose:** versioned values that change behavior without a release.
- **Responsibilities:** typed schemas, validation, effective dates, rollback, feature flags.
- **Owned data:** configuration sets and versions, flags.
- **Aggregates:** `ConfigurationSet`, `FeatureFlag`.
- **Public interface:** `ConfigurationFacade.current(type)` and `.byVersion(type, version)`.
- **External dependencies:** none. Secrets are never stored here.
- **Authorization:** `ADMIN` for game values; `SUPER_ADMIN` for AI budgets and security flags.
- **Use cases:** schedule a season, adjust prices, turn AI off.

### audit (MVP)
- **Purpose:** an append-only record of sensitive actions.
- **Responsibilities:** store actor, action, target, reason, and a redacted change summary.
- **Owned data:** audit entries.
- **Aggregates:** `AuditEntry`.
- **Public interface:** `AuditFacade.record(...)`.
- **External dependencies:** none.
- **Authorization:** written by the system only; read by `ADMIN` and `SUPER_ADMIN`.
- **Use cases:** review who changed a recipe, a role, or a wallet.

### media (MVP)
- **Purpose:** image metadata and storage access.
- **Responsibilities:** upload checks, renditions, rights, alternative text, protected delivery.
- **Owned data:** assets, versions, renditions. Binary files stay in the storage provider.
- **Aggregates:** `MediaAsset`, `MediaVersion`.
- **Public interface:** `MediaFacade`, and the `MediaStoragePort` implemented by adapters.
- **External dependencies:** file system or S3-compatible storage.
- **Authorization:** content roles upload; restricted assets need an access decision from the owning module.
- **Use cases:** upload a gallery, deliver a thumbnail, withdraw an image.

### entitlement (post-MVP, minimal interface in MVP)
- **Purpose:** which optional features a user has, independent of any payment provider.
- **Responsibilities:** answer `hasFeature(user, feature)`.
- **Owned data:** grants with source and validity.
- **Aggregates:** `EntitlementGrant`.
- **Public interface:** `EntitlementFacade`. In the MVP it returns the free plan.
- **External dependencies:** future payment provider adapters.
- **Authorization:** self for reading; system or `SUPER_ADMIN` for grants.
- **Use cases:** choose the AI quota tier.

## 2. Content Modules

### catalog (MVP)
- **Purpose:** verified culinary knowledge.
- **Responsibilities:** countries, regions, recipes, ingredients, techniques, skill definitions, catalog editions, equipment, units, scaling, nutrition, allergens, search.
- **Owned data:** all of the above, with immutable published versions and translations.
- **Aggregates:** `Recipe`, `RecipeVersion`, `Ingredient`, `CookingTechnique`, `CookingSkill`, `Country`, `Equipment`, `MeasurementUnit`.
- **Public interface:** `RecipeFacade`, `IngredientFacade`, `GeographyFacade`, `PortionScaler`, and the `RecipeAccessPort` implemented by `learning`.
- **External dependencies:** none.
- **Authorization:** everyone can read published data, and locked fields are filtered. Content roles edit through `content`.
- **Use cases:** search recipes, view a locked or full recipe, change servings.

### quiz (MVP)
- **Purpose:** questions and their evaluation.
- **Responsibilities:** recipe and general questions, versions, links, options, private answers, hints, selection, evaluation.
- **Owned data:** questions and versions, translations.
- **Aggregates:** `Question`, `QuestionVersion`.
- **Public interface:** `QuestionSelectionFacade`, `AnswerEvaluationFacade`, `HintFacade`. There is no public endpoint that returns questions outside a session.
- **External dependencies:** none.
- **Authorization:** called by `learning` and `multiplayer`; content roles edit through `content`.
- **Use cases:** pick ten questions, evaluate an answer, get a hint.

### content (MVP)
- **Purpose:** the editorial workflow for every type of content.
- **Responsibilities:** drafts, review, approval, publication, withdrawal, rollback, bulk import.
- **Owned data:** revisions, decisions, publications, import jobs.
- **Aggregates:** `ContentRevision`, `Publication`, `ImportJob`.
- **Public interface:** `ContentWorkflowFacade`, `ImportFacade`.
- **External dependencies:** parsers for Excel, CSV, and ZIP.
- **Authorization:** content roles, by transition.
- **Use cases:** submit for review, publish a recipe, run an import dry run.

## 3. Learning and Game Modules

### learning (MVP)
- **Purpose:** what the user can learn next and what they have learned.
- **Responsibilities:** paths, prerequisites, lesson sessions, recovery, stars, unlocking, regional and skill progress, recommendations.
- **Owned data:** path definitions, sessions, attempts, progress.
- **Aggregates:** `LearningPath`, `LessonSession`, `RecipeProgress`, `RegionProgress`, `SkillProgress`, `QuestionMastery`, `PerformanceStat`.
- **Public interface:** `LearningFacade`, `RecipeAccessPolicy`, `RecommendationFacade`.
- **External dependencies:** none.
- **Authorization:** guests and registered users, on their own data.
- **Use cases:** start a lesson, answer, use a help, unlock a recipe, get a suggestion.

### progression (MVP)
- **Purpose:** global XP and levels.
- **Responsibilities:** XP calculation, ledger, level table, level-up rewards, global mastery.
- **Owned data:** player progress, XP entries, mastery awards.
- **Aggregates:** `PlayerProgress`.
- **Public interface:** `ProgressionFacade.award(...)`, `.levelOf(user)`.
- **External dependencies:** none.
- **Authorization:** users read their own; only modules can award.
- **Use cases:** award XP, show level and title.

### economy (MVP)
- **Purpose:** coins and cosmetics.
- **Responsibilities:** wallet, ledger, shop, inventory, equipment.
- **Owned data:** wallets, entries, items, inventories, loadouts.
- **Aggregates:** `Wallet`, `CosmeticItem`, `Inventory`, `Loadout`.
- **Public interface:** `WalletFacade`, `ShopFacade`, `InventoryFacade`.
- **External dependencies:** none.
- **Authorization:** self; `ADMIN` for audited corrections.
- **Use cases:** credit a reward, buy a hat, equip a title.

### gamification (MVP)
- **Purpose:** reasons to come back.
- **Responsibilities:** streaks, freezes, missions, achievements.
- **Owned data:** streaks, assignments, counters, awards, definitions.
- **Aggregates:** `Streak`, `MissionDefinition`, `MissionAssignment`, `Achievement`, `UserAchievement`, `MetricCounter`.
- **Public interface:** `GamificationFacade`.
- **External dependencies:** none.
- **Authorization:** self; `ADMIN` edits definitions.
- **Use cases:** extend a streak, assign missions, award an achievement.

## 4. Competitive and Social Modules

### multiplayer (MVP)
- **Purpose:** asynchronous matches.
- **Responsibilities:** matchmaking, challenges, rounds, turns, timers, expiration, results, history.
- **Owned data:** matches, tickets, challenges.
- **Aggregates:** `Match`, `MatchmakingTicket`, `Challenge`.
- **Public interface:** `MatchFacade`, `ActiveTurnQuery`.
- **External dependencies:** none.
- **Authorization:** participants only. Guests can only use `TRAINING`.
- **Use cases:** join the queue, choose a category, answer, resign, view history.

### rating (MVP)
- **Purpose:** competitive skill.
- **Responsibilities:** Elo, divisions, seasons with grace period, opening ratings, forfeit suspensions.
- **Owned data:** ratings per season, changes, seasons, suspensions.
- **Aggregates:** `SeasonRating`, `Season`, `RankedSuspension`.
- **Public interface:** `RatingFacade.settle(matchResult)`, `.ratingOf(user)`.
- **External dependencies:** none.
- **Authorization:** public rating, subject to privacy; only `multiplayer` can settle.
- **Use cases:** settle a match, close a season.

### leaderboard (MVP)
- **Purpose:** ranked views.
- **Responsibilities:** period totals, ranks, own position, snapshots, exclusions, seasonal rewards.
- **Owned data:** period scores, snapshots, exclusions.
- **Aggregates:** `PeriodScore`, `LeaderboardSnapshot`, `RankingExclusion`.
- **Public interface:** `LeaderboardFacade`.
- **External dependencies:** none.
- **Authorization:** everyone reads; `MODERATOR` excludes accounts.
- **Use cases:** view the national weekly XP ranking.

### social (MVP)
- **Purpose:** relationships between users.
- **Responsibilities:** search, codes, requests, friendships, blocks, predefined messages, head-to-head statistics.
- **Owned data:** friendships, requests, invitations, blocks, message catalog.
- **Aggregates:** `Friendship`, `FriendRequest`, `FriendInvitation`, `UserBlock`, `QuickMessage`.
- **Public interface:** `FriendshipFacade`, `BlockFacade`.
- **External dependencies:** none.
- **Authorization:** registered users.
- **Use cases:** add a friend by QR code, block a user.

Head-to-head statistics are calculated by `multiplayer`, which already knows the results.

## 5. Kitchen and Assistance Modules

### kitchen (MVP)
- **Purpose:** personal tools for real cooking.
- **Responsibilities:** guided cooking, timers, favorites, collections, notes, cooking history, shopping list, pantry matching.
- **Owned data:** all of the above.
- **Aggregates:** `CookingSession`, `RecipeCollection`, `FavoriteRecipe`, `RecipeNote`, `PersonalAdjustment`, `CookingRecord`, `RecentView`, `ShoppingList`, `Pantry`.
- **Public interface:** `CookingFacade`, `ShoppingFacade`, `PantryFacade`, `RecipeBookFacade`.
- **External dependencies:** none.
- **Authorization:** self. Guided cooking requires an unlocked recipe.
- **Use cases:** cook step by step, merge ingredients, find recipes for what is at home.

### assistant (MVP for static help, optional for generative AI)
- **Purpose:** help from Cheferino and Cheferina.
- **Responsibilities:** verified tips, optional conversations, quotas, budgets, safety rules, fallback.
- **Owned data:** tips, conversations, usage.
- **Aggregates:** `Conversation`, `AssistantTip`, `AiUsage`, `RecipeAdjustmentProposal`.
- **Public interface:** `AssistantFacade`, and the `AiChefPort` implemented by adapters.
- **External dependencies:** optional AI provider.
- **Authorization:** everyone for static help; registered users for generative AI.
- **Use cases:** ask for a substitute, recover from a mistake, accept a serving adjustment.

### notification (MVP)
- **Purpose:** tell users what happened.
- **Responsibilities:** in-app inbox, push where available, preferences, quiet hours.
- **Owned data:** notifications, devices, preferences.
- **Aggregates:** `Notification`, `DeviceRegistration`, `NotificationPreference`.
- **Public interface:** `NotificationFacade.notify(...)`.
- **External dependencies:** optional push provider.
- **Authorization:** self.
- **Use cases:** "It is your turn", mission completed, guest account about to expire.

## 6. Administration Modules

### moderation (MVP)
- **Purpose:** keep the community safe.
- **Responsibilities:** reports, warnings, suspensions, ranking exclusions, username resets.
- **Owned data:** reports and actions.
- **Aggregates:** `Report`, `ModerationAction`.
- **Public interface:** `ModerationFacade`.
- **External dependencies:** none.
- **Authorization:** registered users report; `MODERATOR` and above act.
- **Use cases:** report a username, suspend an account.

### admin (MVP)
- **Purpose:** API for the Backoffice.
- **Responsibilities:** combine other facades into administrative use cases and dashboards. It has no business rules of its own.
- **Owned data:** none.
- **Public interface:** `/api/v1/admin/**`.
- **External dependencies:** none.
- **Authorization:** staff roles, checked for each permission.
- **Use cases:** search users, open the dashboard.

### community (post-MVP)
- **Purpose:** recipes, ratings, and comments from users.
- **Aggregates:** `RecipeSubmission`.
- **Authorization:** registered users submit; moderators and reviewers decide.
- Submissions enter the normal editorial workflow as drafts. Nothing is built before the corresponding ticket.
