# Business and Functional Requirements

**Status:** Nothing is implemented. This page summarizes the approved scope. Individual requirements, with status, ticket, and acceptance criteria, are in [REQUIREMENTS_TRACEABILITY.md](./REQUIREMENTS_TRACEABILITY.md).

- **Confirmed** requirements are approved by the product owner. The scope below is confirmed unless stated otherwise.
- The product name and titles are provisional until a trademark review.
- **Proposed** values and open questions are in [DECISIONS.md](./DECISIONS.md#open-product-decisions).

## 1. Accounts and Profiles

Guests can learn, use the recipe book, train, earn achievements, and use static assistance. Registered users can also play ranked matches, appear in leaderboards, add friends, synchronize devices, and use generative AI within quotas. Registration keeps guest progress. Inactive guests are deleted after 90 days. Social login is a future feature. Details: [USER_PROFILES.md](./product/USER_PROFILES.md).

## 2. Learning and Quiz

- Hybrid progression: global level, regional progress, and reusable cooking skills.
- Lessons of ten questions, with explanations, adaptive recovery, stars, and permanent unlocking.
- Ten question types and 15 to 25 questions per recipe: about 6,000 to 10,000 in total, each in Italian and English.
- Three chef helps without generative AI.
- One fully unlocked starter recipe per available region.
- General questions that do not belong to a recipe, for example on food safety.
- Deterministic personal recommendations.

Details: [LEARNING_SYSTEM.md](./game/LEARNING_SYSTEM.md), [QUIZ_ENGINE.md](./game/QUIZ_ENGINE.md).

## 3. Recipe Book and Kitchen

- Italy first: 20 regions with 20 recipes each, 400 in total. New countries must not need a redesign.
- Nine recipe categories: appetizers, first courses, main courses, side dishes, desserts, bread and bakery, pizza and focaccia, street food, single-course meals.
- Complete recipes with servings, techniques, mistakes, substitutions, nutrition, and allergens.
- Locked recipes show a preview and how to unlock them.
- Guided cooking, personal recipe book, shopping list, and pantry matching.

Details: [RECIPE_BOOK.md](./product/RECIPE_BOOK.md), [GUIDED_COOKING.md](./product/GUIDED_COOKING.md), [INGREDIENTS_AND_MEASUREMENTS.md](./product/INGREDIENTS_AND_MEASUREMENTS.md), [SHOPPING_LIST.md](./product/SHOPPING_LIST.md), [PANTRY_MATCHING.md](./product/PANTRY_MATCHING.md), [MEDIA_MANAGEMENT.md](./product/MEDIA_MANAGEMENT.md).

## 4. Competition and Social

- Asynchronous matches between two players: six rounds, 18 questions each, in ranked, friendly, casual, and training modes.
- Elo rating with eight divisions and three-month seasons.
- Leaderboards by rating, XP, three-star recipes, and region.
- Friends by username, code, QR, or invitation. Blocking and reporting. Predefined messages, no free chat.

Details: [MULTIPLAYER.md](./game/MULTIPLAYER.md), [COMPETITIVE_RATING.md](./game/COMPETITIVE_RATING.md), [LEADERBOARDS.md](./game/LEADERBOARDS.md), [SOCIAL_FEATURES.md](./product/SOCIAL_FEATURES.md).

## 5. Motivation

- 50 levels with titles, then permanent global mastery without a reset or competitive advantage.
- Achievements for passing, and for mastering, all 400 initial Italian recipes. New recipes never revoke them.
- Daily streaks with freezes, daily and weekly missions, about 100 achievements.
- Interactive world map that starts with the Italian regions.
- Chef Coins for cosmetics, with no gameplay advantage.

Details: [LEVELS_AND_XP.md](./game/LEVELS_AND_XP.md), [MASTERY_SYSTEM.md](./game/MASTERY_SYSTEM.md), [GAMIFICATION.md](./game/GAMIFICATION.md), [VIRTUAL_ECONOMY.md](./game/VIRTUAL_ECONOMY.md).

## 6. Chef Assistant

Cheferino and Cheferina are original characters. Static assistance is unlimited and needs no AI. Generative conversations are optional, provider-independent, and disabled by default, with an initial budget of 0 EUR. Details: [AI_ASSISTANT.md](./AI_ASSISTANT.md).

## 7. Administration

A desktop Backoffice for content, users, configuration, imports, moderation, and audit, with eight roles. Content goes through draft, review, approval, and publication. Details: [BACKOFFICE.md](./admin/BACKOFFICE.md), [ROLE_PERMISSION_MATRIX.md](./admin/ROLE_PERMISSION_MATRIX.md), [CONTENT_LIFECYCLE.md](./admin/CONTENT_LIFECYCLE.md), [BULK_IMPORT.md](./admin/BULK_IMPORT.md), [GAME_CONFIGURATION.md](./admin/GAME_CONFIGURATION.md).

## 8. After the MVP

| Area | Scope | Ticket |
|---|---|---|
| Community | User recipes, ratings, comments, with moderation | `CHEF-043` |
| Premium | More AI, offline recipe book, meal planning, intelligent shopping lists, extra cosmetics and statistics. Price assumptions: 2.99 EUR a month, 24.99 EUR a year. No payments in the MVP | `CHEF-042` |
| Offline recipe book | Recipes without a connection | `CHEF-050` |
| After the catalog | Weekly review challenges, themed quizzes, gastronomic and seasonal events, advanced mastery challenges, catalog expansions | `CHEF-053` |
| Other | iOS, social login, voice, photograph analysis, more countries and languages | Not scheduled |

Learning content, quizzes, multiplayer, rankings, progression, static assistance, and the basic shopping list always stay free.
