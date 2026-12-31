# Business & Functional Requirements

**Implementation Status:** **0% implemented** — all functional modules below represent **planned functionality** scheduled across [BACKLOG.md](./BACKLOG.md).

Each section distinguishes **Confirmed Requirements** (locked product scope), **Proposed Requirements** (recommended behavioral details to refine during domain modeling in `CHEF-004`), and **Deferred / Future Scope**.

---

## 1. Authentication (`CHEF-009`)

### Confirmed Requirements
- **Guest Access:** Users can start learning, browsing unlocked content, and taking quizzes immediately without registration.
- **Account Lifecycle:** Standard email/password registration, login, logout, and password recovery flow.
- **Guest-to-Registered Migration:** Seamless transfer of guest XP, unlocked recipes, mastery state, favorites, and streaks into a newly registered account without data loss.

### Proposed Requirements
- Anonymous device/guest token issued server-side so guest progress is persisted safely and idempotently merged upon registration.
- Explicit conflict prompt if a guest attempts to log into an already-populated registered account rather than registering a new one.

### Deferred / Future Scope
- Social OAuth2/OIDC sign-in (Google, Apple). Architecture must keep identity providers pluggable.

---

## 2. User Profile (`CHEF-010`)

### Confirmed Requirements
- **Identity:** Unique username and selectable avatar.
- **Preferences:** Preferred UI/content language (`it` or `en` initially).
- **Progression & Competitive Metrics:** Learning Experience Points (XP), player level, separate competitive rating/rank, aggregate statistics (quizzes completed, accuracy, streaks, 1v1 record), earned achievements/badges, regional learning progress, and favorite recipes list.

---

## 3. Interactive Recipe Book (`CHEF-011`, `CHEF-020`)

### Confirmed Requirements
- **Geographic Hierarchy:** Countries -> Regions -> Recipes. Initial dataset covers **Italy**, **20 Italian regions**, **20 representative recipes per region** (**400 recipes total**).
- **Mandatory Recipe Categories (9):**
  1. Appetizers
  2. First courses
  3. Main courses
  4. Side dishes
  5. Desserts
  6. Bread and bakery
  7. Pizza and focaccia
  8. Street food
  9. Single-course meals
- **Structured Recipe Attributes:**
  - Difficulty tier
  - Ingredients with base quantities, canonical measurement units, and **adjustable servings** (dynamic recalculation)
  - Preparation time, cooking time, and resting time
  - Explicit cooking temperatures and required kitchen equipment
  - Detailed, sequentially ordered cooking steps
  - Linked culinary techniques, common mistakes (and how to avoid them), and valid alternative ingredients
  - Allergens, dietary restriction tags, and nutritional information (with source tracking; see [DATABASE.md](./DATABASE.md))
- **Discovery & Personalization:** Multi-criteria search and filtering (region, category, difficulty, prep/total time, allergens/dietary tags, unlocked status) plus favorite bookmarking.

---

## 4. Learning System (`CHEF-014`)

### Confirmed Requirements
- **Progressive Unlocking:** Structured learning paths organized by region and difficulty tier.
- **Mastery & Permanence:** Completing lessons/quizzes grants XP and advances recipe mastery; once a recipe is unlocked, the user retains **permanent access** to it in the Recipe Book.
- **Spaced Review:** Ability to replay and review previously completed lessons and recipe quizzes without losing unlocked status.

### Proposed Requirements
- Starter recipes unlocked in each foundational tier (or initial Italian regions) so new learners have immediate variety before unlocking advanced regional specialties. Details to finalize in [GAME_MECHANICS.md](./GAME_MECHANICS.md) / `CHEF-004`.

---

## 5. Quiz Engine (`CHEF-013`)

### Confirmed Requirements
- **Supported Question Types (7 initial + 1 future):**
  1. Multiple-choice questions
  2. True or false
  3. Cooking step ordering
  4. Missing ingredient identification
  5. Temperature identification
  6. Cooking time identification
  7. Mistake identification
  8. *Future:* Image-based questions (schema and API payload polymorphism must accommodate media attachments)
- **Question Metadata:** Localized prompt (`it`, `en`), localized answer options, authoritative correct-answer definition, localized **educational explanation** shown after answering, difficulty level, mandatory related recipe reference, and optional links to a specific cooking step and/or culinary technique.
- **Content Volume Target:** ~**15 questions per recipe** (~**6,000 questions** total across the 400 Italian recipes, fully localized in Italian and English). *Note: Content generation belongs to `CHEF-020`, not earlier engineering tickets.*

---

## 6. Asynchronous Multiplayer (`CHEF-017`)

### Confirmed Requirements
- **Match Formats:** Asynchronous 1v1 turn-based matches supporting both **direct friend challenges** and **random matchmaking**.
- **Lifecycle & Integrity:** Match expiration timers for inactive opponents, complete match history, dedicated competitive rating updates, **server-side score calculation**, and **idempotent protection against duplicate turn submissions**.

---

## 7. Leaderboards (`CHEF-016`)

### Confirmed Requirements
- **Leaderboard Scopes:** Global, National, Friends, and Seasonal leaderboards, plus clear display of the user's personal rank.
- **Metric Separation:** Strict separation between **Learning XP** (effort & educational progression) and **Competitive Rating** (1v1 skill), preventing grinding from distorting competitive matchmaking.

---

## 8. Gamification (`CHEF-015`)

### Confirmed Requirements
- Daily culinary challenges and daily activity streaks.
- Unlockable achievements and visual badges.
- Per-recipe mastery tiers and per-region completion tracking.
- **Interactive World Map:** Zoomable/selectable world map launching with Italy's 20 regions enabled and other countries visually prepared for future expansion.

---

## 9. AI Chef Assistant (`CHEF-018`)

### Confirmed Requirements
- **Original Characters:** **Cheferino** and **Cheferina** (original cartoon chefs to be designed from owner-supplied reference photos in `CHEF-019`).
- **Functional Capabilities:** Answering recipe-specific questions, live cooking assistance, ingredient substitution guidance, cooking mistake recovery, serving-adjustment tips, and context-aware help tied to the active cooking step.
- **Architectural & Safety Mandates:** Provider-independent backend adapter, zero frontend API key exposure, configurable per-user usage quotas, **full graceful operation when no AI provider is configured**, static curated educational tips available without generative AI (backend connectivity required), strict food-safety and allergen warnings, and explicit UI labeling distinguishing **verified recipe data** from **AI-generated suggestions**. See [AI_ASSISTANT.md](./AI_ASSISTANT.md).

---

## 10. Deferred Future Modules (Out of MVP)

### Offline Recipe Access (Planned Post-MVP)
- Access to recipes without backend connectivity. Not scheduled in `CHEF-001`–`CHEF-023`.

### Community Platform (Planned Post-MVP)
- User-generated recipes, structured submission workflows, pre/post-publication moderation, community ratings, comments, and abuse/inaccuracy reporting. Not scheduled in `CHEF-001`–`CHEF-023`.

### Monetization (Planned Post-MVP)
- Optional premium subscription (e.g., expanded AI Chef quotas, cosmetic chef outfits, early expansion packs) without paywalling core safety or basic learning loops. No payment processing in MVP.

---

## 11. Open Functional Questions
1. **Guest Retention Window:** How long should inactive server-side guest profiles be retained before cleanup (e.g., 90 days vs. indefinite while device token remains valid)?
2. **Friend Graph Mechanism:** Should MVP friend connections use shareable invite codes/usernames only, avoiding contact-list permissions? (Recommended: username + invite code).
3. **Reference Photos for Mascots:** Owner-provided reference photographs for **Cheferino** and **Cheferina** will be needed before `CHEF-019` visual asset production.
