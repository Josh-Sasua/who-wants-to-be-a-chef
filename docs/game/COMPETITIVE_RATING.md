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

Both changes use the ratings **at the moment of settlement**, read under lock in ascending user order to avoid deadlocks.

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

## 4. Abandonment (proposed)

A forfeit counts as a loss. There is no additional rating penalty for a single case, because connection problems are common. Three forfeits in 7 days block ranked matchmaking for 24 hours. The winner's settlement conditions are in [MULTIPLAYER.md](./MULTIPLAYER.md#abandonment).

## 5. Seasons

- A season lasts three months. **(proposed)** It follows calendar quarters in UTC.
- Matches settle in the season in which they finish. At season end, active ranked matches have up to 7 days to finish before the final snapshot.
- Partial reset: `newRating = round(1000 + (oldRating - 1000) x 0.5)`

| Before | After | Division after |
|---|---|---|
| 700 | 850 | Silver |
| 1000 | 1000 | Gold |
| 1240 | 1120 | Gold |
| 1650 | 1325 | Platinum |
| 2100 | 1550 | Diamond |

- The reset runs once per user and season (`season-reset:{season}:{user}`), after an immutable snapshot.
- Players with no ranked matches in the season are not reset again.
- Cosmetic rewards depend on the final division and need at least 10 completed ranked matches.

## 6. Anti-abuse (proposed)

- Registered accounts only, with a verified email.
- At most 3 ranked matches between the same two players in 24 hours. Friends cannot choose each other in ranked.
- Flag for review: repeated fast forfeits, one-sided series between two accounts, and answer times that are not humanly plausible.
- Moderators can exclude an account from rankings. Every correction is a new audited rating entry; history is never edited.

## 7. Idempotent Settlement

Each change is an immutable `RatingChange` with a unique `(matchId, userId)`, storing the rating before and after, K, E, and the configuration version. A repeated settlement finds the existing row and changes nothing.
