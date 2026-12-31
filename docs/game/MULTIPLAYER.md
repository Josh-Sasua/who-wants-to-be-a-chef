# Asynchronous Multiplayer

**Status:** Planned, not implemented. This document replaces the earlier proposal of 3 rounds and 48-hour turns.

Related: [COMPETITIVE_RATING.md](./COMPETITIVE_RATING.md), [QUIZ_ENGINE.md](./QUIZ_ENGINE.md), [SOCIAL_FEATURES.md](../product/SOCIAL_FEATURES.md).

## 1. Confirmed Format

- Two participants, six rounds, three questions per round: 18 questions per player.
- 20 seconds per question and 24 hours per turn.
- Players alternate in choosing the category from three random options per round.
- Both players get the same questions, with options shuffled independently.
- One point per correct answer, zero otherwise. Draws are allowed.
- No chef helps.

| Mode | Questions | Rating | Access |
|---|---|---|---|
| `RANKED` | Full published catalog, difficulty adapted to rating | Yes | Registered |
| `FRIENDLY` | Selectable categories and difficulty | No | Registered friends |
| `CASUAL` | Knowledge and unlocked content shared by both players, plus general questions | No | Registered |
| `TRAINING` | Configurable difficulty, virtual opponent | No | Everyone, guests included |

**Categories:** appetizers, first courses, main courses, side dishes, desserts, pizza and bakery, cooking techniques, ingredients, temperatures and cooking, regional cuisine, gastronomic culture, food safety.

Recipe categories map to match categories: bread and bakery plus pizza and focaccia become "pizza and bakery". Street food and single-course meals have no direct match. Their questions can appear under "regional cuisine". This does not change their category in the recipe book.

## 2. Turn Structure

A turn is everything a player does before the opponent must act. Players finish the round opened by the opponent and then open the next one.

| Turn | Player | Actions |
|---|---|---|
| 1 | A | Choose category 1, play round 1 |
| 2 | B | Play round 1, choose category 2, play round 2 |
| 3 | A | Play round 2, choose category 3, play round 3 |
| 4 | B | Play round 3, choose category 4, play round 4 |
| 5 | A | Play round 4, choose category 5, play round 5 |
| 6 | B | Play round 5, choose category 6, play round 6 |
| 7 | A | Play round 6 |

Each player chooses three categories. A match lasts at most 7 x 24 hours. The starting player is random.

This structure matches every approved rule (`ADR-010`). One consequence: turns 2 to 6 contain six questions in two rounds, while turns 1 and 7 contain three.

## 3. State Machines

```mermaid
stateDiagram-v2
    [*] --> SEARCHING : join queue
    [*] --> INVITED : direct challenge
    SEARCHING --> ACTIVE : opponent found
    SEARCHING --> CANCELLED : player leaves or queue timeout
    INVITED --> ACTIVE : accepted
    INVITED --> DECLINED : declined
    INVITED --> EXPIRED : no reply in 24 hours
    ACTIVE --> COMPLETED : both players finish round 6
    ACTIVE --> FORFEITED : turn expires or player resigns
    ACTIVE --> VOIDED : content withdrawal or system fault
    COMPLETED --> SETTLED : rating and rewards applied
    FORFEITED --> SETTLED : rating and rewards applied
    SETTLED --> [*]
    CANCELLED --> [*]
    DECLINED --> [*]
    EXPIRED --> [*]
    VOIDED --> [*]
```

```mermaid
stateDiagram-v2
    [*] --> AWAITING_CATEGORY
    AWAITING_CATEGORY --> FIRST_PLAYER : category chosen, 3 questions pinned
    FIRST_PLAYER --> SECOND_PLAYER : first player answers 3 questions
    SECOND_PLAYER --> REVEALED : second player answers 3 questions
    REVEALED --> [*]
```

```mermaid
stateDiagram-v2
    [*] --> READY
    READY --> DELIVERED : server sends question and stores deadline
    DELIVERED --> ANSWERED : valid answer before deadline
    DELIVERED --> TIMED_OUT : deadline passed, zero points
    ANSWERED --> [*]
    TIMED_OUT --> [*]
```

## 4. Server Rules

- **Turn ownership:** `currentPlayerId` and `turnDeadline` are stored on the match. Any other player receives `409`.
- **Category options:** the server draws three categories that have enough eligible questions and stores them, so reloading does not change them.
- **Question selection:** done once per round, pinning `questionId` and `questionVersion` for both players. Questions seen by either player in the last 30 days are avoided when the pool allows it **(proposed)**.
- **Delivery:** one question at a time. The next is sent only after the current one is answered or times out.
- **Timer:** `deadline = deliveredAt + limit`, measured by the server. The limit is 20 seconds, or the extended time of that player outside ranked mode. A network grace of up to 2 seconds applies to acceptance only **(proposed)**. The client timer is only visual.
- **Reconnection:** the same question is returned with the time left. Closing the app does not stop the timer.
- **Media:** images are preloaded through opaque references before the timer starts.
- **Duplicates:** a unique constraint on `(roundQuestionId, playerId)` and an idempotency key. A retry returns the first result.
- **Concurrency:** each command locks the match row or checks its version. Expiration and submission compete for the same lock, so only one wins.
- **Expiration:** evaluated on every access and by a scheduled job. It does not need a permanently running game server.

### Abandonment

- An expired turn or a resignation is a forfeit: the other player wins.
- Unplayed questions of the forfeiting player count as zero.
- If the winner has answered at least one full round, they get normal win settlement. Otherwise only the loser is settled **(proposed)**, which discourages farming through accounts that never play.
- Points already earned remain visible in the history.

### Virtual opponent (proposed)

In `TRAINING`, a seeded random generator gives the virtual opponent a success probability per difficulty, for example 45%, 65%, or 85%. It is always labelled as virtual, has no rating, and never appears in leaderboards.

## 5. Answer Visibility

If a player sees the correct answer before the opponent plays, they can share it. Therefore:

1. During a turn, the app only confirms that the answer was recorded.
2. When **both** players finish the round, both see verdicts, correct answers, and explanations for that round.
3. If the match ends early, nobody can benefit from the answers any more. Visibility then follows this table:

| Situation | Completed rounds | Open round | Rounds never started |
|---|---|---|---|
| Turn expired or player resigned | Visible to both | Each player sees the questions they were shown, after settlement | Never shown |
| Match voided | Visible to both | Not shown, because the content may be withdrawn | Never shown |
| Challenge expired or declined | None exist | None exist | Never shown |

The first player still knows the questions, so sharing the *questions* cannot be prevented technically. Random pools and repeat limits reduce its value.

`RANKED` uses the full catalog, so it can show questions about recipes the player has not unlocked. Explanations are shown, but they never link to or quote the restricted procedure. If an explanation depends on a restricted step, editors must write a separate short explanation for matches.

## 6. Fairness Across Languages

- A question is eligible only if its `it` and `en` translations are complete and approved.
- Both players use the same `questionVersion`. A translation is part of the version.
- Units, tolerances, and media are the same for both.
- The locale is fixed for each player at the start of a round.

**Extended time:** in `TRAINING`, `FRIENDLY`, and `CASUAL`, a user can enable extended time of 1.5 or 2 times the normal limit **(factors proposed)**. It is a personal setting, fixed when the match starts, and applies only to that player. The opponent sees that the mode allows it, not who uses it. `RANKED` always uses 20 seconds. This can exclude some users from ranked play, so `CHEF-039` must review it with a specialist.

## 7. Matchmaking

- **Ranked:** start within ±100 rating and widen by 50 every hour, up to ±400 **(proposed)**. Question difficulty follows the average rating of the two players.
- **Casual:** the pool is questions on recipes unlocked by both, plus general categories. If it is too small, starter recipes are used.
- **Friendly:** the challenger chooses at least three categories and the difficulty.
- The same two players can start at most 3 ranked matches against each other within 24 hours.
- Blocked users are never matched.
- A player can have at most 10 active matches. Training matches do not count **(proposed)**. At the limit, new matches and challenges wait until one ends; active ones continue.
- After three ranked forfeits within 7 days, ranked matchmaking is suspended for 24 hours. Active matches and other modes stay available. A forfeit counts toward one suspension only **(proposed)**.

## 8. Settlement

A finished match is settled once, in one transaction: result, rating (`RANKED` only), XP, and coins. The unique key is `match:{matchId}:{userId}`. A ranked match belongs to the season in which it started ([COMPETITIVE_RATING.md](./COMPETITIVE_RATING.md#5-seasons)). See [DATA_FLOWS.md](../architecture/DATA_FLOWS.md#3-reward-settlement).

| Result | XP | Coins |
|---|---|---|
| Victory | 25 | 15 |
| Draw | 15 | 0 |
| Completed defeat | 10 | 0 |
| Forfeiting player | 0 | 0 |

| Mode | Rewards | Rating |
|---|---|---|
| `RANKED` | Yes | Yes |
| `CASUAL` | Yes, at most 200 XP a day | No |
| `FRIENDLY` | Only the first 3 matches settled each day | No |
| `TRAINING` | None | Never |

At most **5 victories a day pay coins**, counted across ranked, casual, and friendly together.

### Applying the limits

1. Limits are counted per user, on the user's local date at settlement. The timezone rules in [GAMIFICATION.md](./GAMIFICATION.md#12-timezones-and-daylight-saving) prevent an extra day.
2. Matches count in the order in which they are settled. The daily counters are updated in the settlement transaction, so simultaneous results cannot exceed a limit.
3. If a casual reward would exceed 200 XP, only the remaining part is paid. With 190 XP already earned, a victory pays 10 XP.
4. A friendly match that settles without a reward for a player, because of a forfeit, does not use one of their three.
5. A limit never stops play. The match still counts for the result, history, statistics, and, in ranked, the rating. The app says before the match when no reward is available.

**Examples for one day**

| Already today | New result | XP | Coins |
|---|---|---|---|
| 5 paid victories, 100 casual XP | Casual victory | 25 | 0 |
| 5 paid victories | Ranked victory | 25 | 0, the rating changes normally |
| 3 friendly matches paid | Friendly victory | 0 | 0 |
| 190 casual XP, 2 paid victories | Casual victory | 10 | 15 |

## 9. Match History

The history keeps participants, mode, score per round, categories, result, rating change, and question versions. When an account is deleted, the opponent's history shows an anonymous player.
