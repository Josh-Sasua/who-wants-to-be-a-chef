# Leaderboards

**Status:** Planned, not implemented. Metrics, filters, and own position are **confirmed**. Tie-breaking, eligibility thresholds, and storage are **proposed**.

## 1. Metrics and Filters

| Leaderboard | Value | Global, national, friends | Weekly, monthly | Seasonal | All-time |
|---|---|---|---|---|---|
| Competitive rating | Current or final rating | Yes | No | Yes | Peak rating |
| Learning XP | XP earned in the period | Yes | Yes | Yes | Yes |
| Three-star mastery | Recipes that reached three stars | Yes | Yes | Yes | Yes |
| Regional mastery | Three-star recipes in one region | Yes | No | No | Yes |

A rating is a level, not an amount earned, so weekly and monthly rating leaderboards would be misleading.

## 2. Periods

Leaderboard periods use UTC so that everyone competes in the same window: ISO weeks from Monday, calendar months, and rating seasons. Personal streaks use the user's timezone instead ([GAMIFICATION.md](./GAMIFICATION.md)).

Period values come from immutable ledger entries, not from the difference between totals.

## 3. Order and Ties

1. Higher value.
2. Rating: more wins in the season. Other metrics: the value was reached earlier.
3. Stable user identifier, only to keep pages consistent.

Players equal on criteria 1 and 2 share the same rank (1, 2, 2, 4).

## 4. Own Position

Every response includes the user's own entry, even outside the top 100, with rank, value, and the neighbors just above and below. Users who are not eligible get the reason, for example "Complete 7 more ranked matches".

## 5. Eligibility and Privacy

- Guests can view leaderboards but do not appear in them.
- The rating leaderboard requires 10 completed ranked matches in the season.
- National leaderboards include only users who chose to show a country. The country is never inferred from the IP address.
- Entries show only username, avatar, title, flag if public, and value.
- Users can opt out of public leaderboards and still see their own position privately.
- Blocked users do not see each other in friends leaderboards.
- Suspended or excluded accounts are removed from live rankings at once.

## 6. Snapshots

When a season is `CLOSED`, at the latest 7 days after its end, one immutable snapshot stores rank, value, and division for rewards. During the grace period, the old leaderboard shows provisional results and the new one is already active ([COMPETITIVE_RATING.md](./COMPETITIVE_RATING.md#5-seasons)). If an account is later excluded for cheating, the snapshot keeps an audited correction, and rewards already given to others do not change. Deleted accounts are anonymized.

## 7. Implementation Notes

Start with indexed PostgreSQL queries over per-period totals updated in the settlement transaction. Add caching only if measurements in `CHEF-040` show a need. No external ranking service is required.
