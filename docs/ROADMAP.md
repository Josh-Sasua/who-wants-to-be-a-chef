# Development Roadmap

**Current position:** Foundation. On `develop`, `CHEF-001` to `CHEF-004` are `DONE` and `CHEF-005` is `READY`. Tickets, dependencies, and order are in [BACKLOG.md](./BACKLOG.md).

The complete approved scope stays in the plan. Stages decide **when** something is delivered, not whether.

```mermaid
flowchart LR
    F["1. Foundation"] --> V["2. Vertical slice"] --> A["3. Internal alpha"] --> B["4. Public beta"] --> P["5. Production"] --> X["6. Post-MVP"]
```

## 1. Technical Foundation

**Goal:** domain, database design, project scaffolding, local infrastructure, languages, base design, and default configuration.

**Exit criteria:** both projects build and pass their tests in CI, the module check is active, and the base components work in both languages.

## 2. First Working Vertical Slice

**Goal:** prove the core idea from end to end with little content.

| Included | Not included |
|---|---|
| Guest access | Registration |
| About 5 reviewed sample recipes from one region, one of them the starter | Backoffice: sample content is loaded from reviewed files |
| One complete lesson with 4 question types: `MULTIPLE_CHOICE`, `TRUE_FALSE`, `STEP_ORDERING`, `TEMPERATURE_SELECTION` | The other six types |
| Backend validation, explanations, recovery | Coins, missions, streaks |
| XP, level, recipe unlocking | Multiplayer |
| Recipe book, locked and unlocked | Guided cooking |
| Italian and English | Generative AI |

**Exit criteria:** `CHEF-045` passes. The team tests it with a few people before continuing.

## 3. Internal Alpha

**Goal:** a complete learning product for a small invited group, on Android and Web.

**Adds:** registration, profiles, all question types, Backoffice, content workflow, media, coins, streaks, missions, achievements, personal recipe book, guided cooking, recommendations.

**Content:** 20 to 40 recipes from two regions.

**Exit criteria:** content can be published without developers, and XP and coin data have been compared with the simulations, as decided in OD-16 and OD-17.

## 4. Public Beta

**Goal:** competition, social features, and readiness for unknown users.

**Adds:** matches, rating, leaderboards, friends, notifications, moderation, shop, global mastery, catalog editions, shopping list, pantry, static assistant, brand assets, bulk import, account deletion.

**Content:** at least 100 recipes. Level gates are adjusted to the published catalog.

**Exit criteria:** no open critical or high security findings, account deletion works, accessibility and performance reviews are complete, and moderation can handle reports.

## 5. Initial Production Release

**Goal:** Google Play and public Web.

**Adds:** the remaining content up to 400 recipes, store publication, backups with a tested restore, and optionally generative AI if the owner approves a budget above 0 EUR. The Italian edition with 400 recipes is finalized here, which activates the two country achievements.

The release can happen with fewer recipes only if the product owner decides so.

## 6. Post-MVP

Premium foundations, offline recipe book, community, iOS, social login, voice, more countries and languages.

### Keeping players after the catalog

Players who finish all recipes earn much less XP ([simulation](./game/LEVELS_AND_XP.md#after-the-catalog)). These approved future activities give them new reasons to return (`CHEF-053`). They are not part of the MVP:

- Weekly review challenges.
- Themed quizzes.
- Gastronomic events.
- Seasonal cooking events.
- Advanced mastery challenges.
- Periodic expansions of the recipe catalog, as new [catalog editions](./game/MASTERY_SYSTEM.md#8-regional-and-country-completion).

## Main Risks

| Risk | Response |
|---|---|
| 400 recipes and up to 10,000 questions are mainly editorial work | Start the workflow in the alpha, measure the time per recipe, then plan |
| Very wide scope for a small team | Exit criteria for each stage; no work on later stages before they are met |
| Free hosting may be too small for the beta | Measure in the alpha; agree on a budget before opening |
| Balancing based only on simulations | Configurable values and a review after each stage |
