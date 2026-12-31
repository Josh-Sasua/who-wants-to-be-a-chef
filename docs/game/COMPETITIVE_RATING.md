# Competitive Rating

**Status:** Planned, not implemented. **Approved as preliminary values:** starting rating 1000, K-factor 32, floor 0, the formulas below, divisions, three-month seasons, and the reset halfway toward 1000. All are configurable. Items marked **(proposed)** still need approval.

## 1. Divisions

| Division | Rating |
|---|---|
| Bronze | 0–799 |
| Silver | 800–999 |
| Gold | 1000–1199 |
| Platinum | 1200–1399 |
| Diamond | 1400–1599 |
| Master | 1600–1799 |
| Grandmaster | 1800–1999 |
| Legend | 2000 and above |

A starting rating of 1000 places every new player at the bottom of Gold, so a first defeat demotes them to Silver. **(proposed)** The app shows "Placement" instead of a division until 10 ranked matches are complete. This changes only the display: the calculation is the same from the first match.

## 2. Formula

- Expected score: `E = 1 / (1 + 10^((opponentRating - ownRating) / 400))`
- Match score `S`: 1 for a win, 0.5 for a draw, 0 for a loss or forfeit. The point margin does not matter.
- Change: `delta = roundHalfAwayFromZero(K x (S - E))`
- New rating: `max(0, rating + delta)`

Both changes use the ratings **of the season to which the match belongs**, at the moment of settlement, read under lock in ascending user order to avoid deadlocks.

**K is 32 for every player.** Before rounding and the floor, one player gains exactly what the other loses.

## 3. Worked Examples

| Case | Player A | Player B | E of A | A | B |
|---|---|---|---|---|---|
| Equal ratings, A wins | 1000 | 1000 | 0.5000 | +16 → 1016 | −16 → 984 |
| Underdog A wins | 1000 | 1200 | 0.2403 | +24 → 1024 | −24 → 1176 |
| Favorite A wins | 1200 | 1000 | 0.7597 | +8 → 1208 | −8 → 992 |
| Draw | 1000 | 1200 | 0.2403 | +8 → 1008 | −8 → 1192 |
| A abandons | 1100 | 1050 | 0.5715 | −18 → 1082 | +18 → 1068 |
| Favorite A wins, higher ratings | 1700 | 1500 | 0.7597 | +8 → 1708 | −8 → 1492 |
| Slight underdog A wins | 1000 | 1100 | 0.3599 | +20 → 1020 | −20 → 1080 |

All rows use K = 32.

**Floor:** a player with 10 points who loses to a player with 300 loses `32 x 0.1585 = 5.07`, rounded to 5, and has 5. A player with 3 points in a similar case would stop at 0.

## 4. Abandonment

A forfeit counts as a loss, without an additional rating penalty. Three ranked forfeits within 7 days suspend ranked matchmaking for 24 hours. Rewards and the conditions for the winner are in [MULTIPLAYER.md](./MULTIPLAYER.md#abandonment).

## 5. Seasons

- A season lasts three months. **(proposed)** It follows calendar quarters in UTC.
- **A ranked match belongs to the season in which it starts**, that is, when it becomes `ACTIVE`. The season is stored on the match and never changes. Time spent waiting in the queue does not count.
- Matches still open at the end of a season have up to **7 days** to finish.
- Partial reset: `newRating = round(1000 + (oldRating - 1000) x 0.5)`

| Before | After | Division after |
|---|---|---|
| 700 | 850 | Silver |
| 1000 | 1000 | Gold |
| 1240 | 1120 | Gold |
| 1650 | 1325 | Platinum |
| 2100 | 1550 | Diamond |

### 5.1 One rating per season

Every player has a separate `SeasonRating` for each season. This is what keeps late results away from the new season.

| Value | Meaning | Changes |
|---|---|---|
| `openingRating` | Rating at the start of the season | Never |
| `rating` | Current result of this season | With every match of this season, also in the grace period |
| `cutoffRating` | Rating at the exact end of the season | Only while the season is `ACTIVE` |

### 5.2 Season states

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED
    SCHEDULED --> ACTIVE : start time T0
    ACTIVE --> CLOSING : end time T1, next season becomes ACTIVE
    CLOSING --> CLOSED : no open match left, at the latest T1 + 7 days
    CLOSED --> [*]
```

| Phase | New ranked matches | Late results of the old season | Leaderboard of the old season |
|---|---|---|---|
| `ACTIVE` | Belong to this season | None | Live |
| `CLOSING` | Belong to the **next** season, already `ACTIVE` | Change `rating` of the old season only | Shown as "provisional results" |
| `CLOSED` | Belong to the next season | Not possible | Final snapshot |

### 5.3 Transition

1. **At T1**, one transaction moves the old season to `CLOSING` and the next one to `ACTIVE`. There is no pause between seasons. From now on, `cutoffRating` values are fixed.
2. **Opening rating:** `openingRating = reset(cutoffRating)`, using the most recent season the player took part in. It is created once per user and season, when first needed. A player without an earlier season starts at 1000. Skipping a season does not cause a second reset.
3. **Grace period:** open matches continue with their normal turns. Results change only the old season.
4. **Closing:** the season becomes `CLOSED` when none of its matches is open or waiting for settlement, at the latest 7 days after T1. A match lasts at most 7 turns of 24 hours, so a normal match always ends in time. A match that is still open, for example after a technical pause, is voided without rating change or rewards. Finished matches waiting for settlement are never voided: the season waits for them.
5. **Snapshot:** `leaderboard` creates one immutable final snapshot from the final `rating` values.
6. **Rewards:** cosmetics are granted from the snapshot, by final division, to players with at least 10 completed ranked matches **(proposed)**. The key is `season-reward:{season}:{user}`.

### 5.4 Example

| Moment | Season 1 | Season 2 |
|---|---|---|
| Just before T1 | Rating 1190 (Gold), one open match | Not started |
| T1 | `cutoffRating` = 1190 | `openingRating` = 1095 |
| Day 2: wins a new match against 1095 | 1190 | 1095 + 16 = 1111 |
| Day 5: wins the old match against 1190 | 1190 + 16 = **1206 (Platinum)** | 1111, **unchanged** |
| After closing | Snapshot 1206, Platinum reward | 1111 |

The late victory counts for the final result and reward of season 1, but not for the opening of season 2. The same is true for a late defeat.

### 5.5 Consequences

- The opening rating is known immediately, does not depend on the order of late results, and never changes under a player who is already playing.
- **Trade-off:** results in the grace period do not influence the next opening rating. The effect is small, because the reset would halve it: at most 16 points for each late match.
- Delaying a losing match does not avoid it: the result still counts in the final ranking and rewards.

## 6. Anti-abuse

- Registered accounts only, with a verified email.
- At most 3 ranked matches between the same two players within 24 hours. Friends cannot choose each other in ranked.
- At most 10 active matches, and a suspension after three forfeits (section 4).
- Flag for review: repeated fast forfeits, one-sided series between two accounts, and answer times that are not humanly plausible.
- Moderators can exclude an account from rankings. Every correction is a new audited rating entry; history is never edited.

## 7. Idempotent Settlement

Each change is an immutable `RatingChange` with a unique `(matchId, userId)`. It stores the season, the rating before and after, E, K, and the configuration version. A repeated settlement finds the existing row and changes nothing.

**Order between settlement and season end**

- Every rating settlement takes a shared lock on the season of the match. The change to `CLOSING` or `CLOSED` takes an exclusive lock.
- Each settlement is therefore clearly before or after T1. Before, it updates `rating` and `cutoffRating`. After, it updates only `rating`.
- A match that finished before T1 but is settled later, for example after a retry, counts as a late result.
- A settlement for a `CLOSED` season is refused and reported as an error.
- A player can have an old and a new match settled at the same time. They use different `SeasonRating` rows, so they cannot affect each other.

| Operation | Unique key |
|---|---|
| Rating change | `(match, user)` |
| Season rating | `(user, season)` |
| Final snapshot | `(season)` |
| Season reward | `(season, user)` |
