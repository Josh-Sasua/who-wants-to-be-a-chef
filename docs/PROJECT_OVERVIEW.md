# Project Overview — Who Wants to Be a Chef?

- **Project Identifier:** `who-wants-to-be-a-chef`
- **Name:** provisional until a trademark review (OD-23).
- **Implementation State:** Documentation and repository foundation only. Zero application code implemented yet. See [PROJECT_STATUS.md](./PROJECT_STATUS.md).

---

## 1. Product Vision (Confirmed)

**Who Wants to Be a Chef?** is a gamified cooking education platform combined with a rich, interactive culinary reference book. Its core purpose is to teach people *how and why* cooking techniques work—not merely list static ingredients—through:

1. **Interactive Quizzes:** Multi-format culinary challenges with immediate educational explanations.
2. **Guided Recipes:** Step-by-step interactive cooking mode with portion scaling, temperatures, equipment, common mistakes, substitutions, nutrition, and allergens.
3. **Progressive Learning:** Difficulty-gated and regionally structured culinary mastery across an interactive map.
4. **Asynchronous Competition:** Turn-based 1v1 quiz matches, seasonal rankings, and daily streaks.

---

## 2. Target Platforms & Languages (Confirmed)

| Dimension | Initial MVP Target | Secondary Target | Future Expansion |
|---|---|---|---|
| **Platforms** | **Android** (primary, via Capacitor) | **Web** (responsive SPA/PWA-ready) | **iOS** (via Capacitor) |
| **Languages** | **Italian (`it`)**, **English (`en`)** | — | Additional locales via translation tables/bundles |
| **Culinary Scope** | **Italy** — 20 regions × 20 recipes = **400 recipes** (15 to 25 questions per recipe, in both languages) | — | Additional countries and world cuisines |

---

## 3. Core Value Pillars

- **Learn by Playing, Cook for Real:** Unlocked recipes remain permanently accessible in the interactive recipe book, turning game progression into a practical kitchen companion.
- **Original Visual Identity:** Custom UI theme, iconography, interactive regional map, and two original cartoon chef mascots—**Cheferino** and **Cheferina** (to be illustrated from reference photographs provided later by the project owner; see [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) and [AI_ASSISTANT.md](./AI_ASSISTANT.md)).
- **Zero-Cost-First Sustainability:** Zero recurring costs are an initial target for local development and early MVP stages, not a permanent guarantee; no AI API is mandatory (see [COST_MANAGEMENT.md](./COST_MANAGEMENT.md)).
- **Cross-Machine Portability:** Self-contained monorepo configuration transferable across developer workstations via GitHub without global OS tool pollution (see [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md)).

---

## 4. Scope Boundaries

### Confirmed in Scope (Phased Roadmap)
- Guest access with seamless progress migration to registered accounts.
- User profiles, XP, levels, achievements, streaks, and separate competitive ratings.
- Complete structured recipe book (9 categories, scalable servings, techniques, allergens, nutrition).
- Quiz engine with ten question types (15 to 25 questions per recipe, localized `it`/`en`) and server-authoritative scoring.
- Chef Coins and cosmetics without gameplay advantages, missions, and streaks.
- Friends, guided cooking, shopping list, and pantry matching.
- Desktop Backoffice for content, moderation, and configuration.
- Regional/difficulty learning progression on an interactive map (starting with Italy's 20 regions).
- Asynchronous turn-based 1v1 multiplayer and multi-scope leaderboards.
- Provider-independent, backend-only optional AI Chef assistant (**Cheferino** & **Cheferina**) with static fallback.

### Explicitly Deferred / Out of Initial MVP Scope
- **Payment processing & subscriptions:** Optional premium tier is a future monetization direction; no billing integration in MVP.
- **Community & user-generated content:** User recipe submissions, moderation queues, ratings, comments, and reporting are documented as future extensions in [BUSINESS_REQUIREMENTS.md](./BUSINESS_REQUIREMENTS.md) and excluded from MVP implementation.
- **Offline recipe access:** Future enhancement; online features require backend connectivity.
- **Microservices & Nx:** Excluded in favor of a simple monorepo and modular monolith ([DECISIONS.md](./DECISIONS.md)).
- **iOS build & App Store release:** Deferred until Android and Web milestones stabilize.

---

## 5. Authoritative Documentation Index

- Functional scope: [BUSINESS_REQUIREMENTS.md](./BUSINESS_REQUIREMENTS.md)
- System design: [ARCHITECTURE.md](./ARCHITECTURE.md)
- Data model: [DATABASE.md](./DATABASE.md)
- REST contracts: [API.md](./API.md)
- Requirements by identifier: [REQUIREMENTS_TRACEABILITY.md](./REQUIREMENTS_TRACEABILITY.md)
- Domain: [DOMAIN_MODEL.md](./domain/DOMAIN_MODEL.md), [DOMAIN_GLOSSARY.md](./domain/DOMAIN_GLOSSARY.md), [BUSINESS_RULES.md](./domain/BUSINESS_RULES.md)
- Game loops & scoring: [GAME_MECHANICS.md](./GAME_MECHANICS.md)
- Execution plan & status: [ROADMAP.md](./ROADMAP.md), [BACKLOG.md](./BACKLOG.md), [PROJECT_STATUS.md](./PROJECT_STATUS.md), [SESSION_HANDOFF.md](./SESSION_HANDOFF.md)
