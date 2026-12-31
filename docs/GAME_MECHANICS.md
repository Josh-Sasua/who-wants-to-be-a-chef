# Game Mechanics, Progression & Competition

**Implementation Status:** Game design rules documented in `CHEF-002`. Concrete formula tuning (`XP` curves, rating `K`-factors) is marked **Proposed** and will be finalized during `CHEF-004` (Domain Modeling) before implementing `CHEF-013`–`CHEF-017`.

---

## 1. Dual Progression Economy (Confirmed Principle)

To ensure educational curiosity and competitive fairness never conflict, the platform maintains **two strictly separate progression axes**:

| Metric | Earned Through | Used For | Can Decrease? |
|---|---|---|---|
| **Learning XP & Level** | Lesson quizzes, recipe mastery, daily challenges, review sessions | Player level, profile prestige, learning leaderboards | **Never** |
| **Competitive Rating** | Asynchronous 1v1 ranked matches | Matchmaking pairing, competitive & seasonal leaderboards | **Yes** (Elo/Glicko-style skill adjustment) |

---

## 2. Regional Learning & Recipe Unlocking (`CHEF-014`)

### Confirmed Rules
- Content launches with an **interactive world map** featuring **Italy's 20 regions** (`20 recipes per region = 400 recipes`).
- Progression combines **regional exploration** and **difficulty tiers** (e.g., *Apprentice / Easy* -> *Sous-Chef / Medium* -> *Executive Chef / Hard*).
- Completing a recipe's learning module **permanently unlocks** that recipe in the Recipe Book.
- Users can replay completed quizzes at any time to reinforce memory and reach 100% **Recipe Mastery** without risking previously unlocked recipes.

### Proposed Progression Flow
- New players (including Guests) start with foundational starter recipes unlocked so the Recipe Book is immediately useful, then unlock subsequent recipes in a region by passing preceding recipe quizzes (`>= 70%` accuracy) and reaching regional XP milestones.
- Recipe Mastery Tiers (*Bronze -> Silver -> Gold / Mastered*) reflect cumulative coverage across a recipe's ~15 questions across multiple question types.

---

## 3. Quiz Engine Mechanics (`CHEF-013`)

### Confirmed Question Formats
1. **Multiple Choice** (4 localized options, 1 correct)
2. **True / False** (culinary myth-busting & food science facts)
3. **Cooking Step Ordering** (arrange 3–5 key steps into valid culinary sequence)
4. **Missing Ingredient** (identify essential traditional ingredient or valid substitute)
5. **Temperature Identification** (safe internal temp, baking temp, oil smoke/frying temp)
6. **Cooking Time Identification** (prep/resting/simmering windows)
7. **Mistake Identification** (diagnose why a sauce split, dough failed to rise, or pasta turned gummy)
8. **Image-Based Questions** *(Planned Future Extension)*

### Educational Feedback Loop
Every submitted answer immediately returns:
- Correctness verdict (`correct: boolean`)
- Authoritative localized **educational explanation** (*why* the culinary technique or temperature matters)
- Reference link to the related recipe, step, or technique card.

---

## 4. Asynchronous 1v1 Multiplayer (`CHEF-017`)

### Confirmed Rules
- **Modes:** Direct **Friend Challenge** (unranked or ranked per configuration) and **Random Matchmaking** (paired by similar Competitive Rating and language/unlocked pool rules).
- **Turn-Based Asynchronous Structure:** Players do not need to be online simultaneously. Each match consists of a fixed number of rounds (Proposed: **3 rounds × 3 questions = 9 questions**, identical question seed for both players to guarantee fairness).
- **Match Expiration:** Inactive turns expire automatically after a bounded window (Proposed: **48 hours** per turn), awarding a forfeit win or cancelling unaccepted invites cleanly.
- **Anti-Cheat & Integrity:** Questions are served one-by-one (or per timed turn), evaluated exclusively on the server, and protected against duplicate/replay submissions via idempotency keys.

```mermaid
stateDiagram-v2
    [*] --> PENDING_OPPONENT : Match created (Random Queue or Friend Invite)
    PENDING_OPPONENT --> EXPIRED : Invite timeout (no opponent joined)
    PENDING_OPPONENT --> IN_PROGRESS : Opponent joins / Round 1 opens
    IN_PROGRESS --> IN_PROGRESS : Turn submitted (Idempotent, server-scored)
    IN_PROGRESS --> COMPLETED : Final round finished by both players
    IN_PROGRESS --> FORFEITED : Active turn timer expires
    COMPLETED --> [*] : Update Competitive Ratings & Match History
    FORFEITED --> [*] : Apply Forfeit Outcome & Match History
```

---

## 5. Gamification & Leaderboards (`CHEF-015`, `CHEF-016`)

- **Daily Challenges:** Curated daily quiz set (e.g., *"Regional Pasta Science"* or *"Baking Temperatures"*) granting bonus XP.
- **Daily Streaks:** Consecutive calendar days with at least one completed learning or daily quiz (evaluated consistently against user timezone / UTC policy defined in `CHEF-004`).
- **Achievements & Badges:** Milestone awards (first recipe unlocked, first Italian region completed, 7-day streak, mistake-recovery master, 10 fair-play 1v1 matches).
- **Leaderboards:** **Global**, **National**, **Friends**, and time-boxed **Seasonal** boards, always surfacing the player's own rank alongside top contenders, keeping **Competitive Rating** and **Learning XP** in distinct views.
