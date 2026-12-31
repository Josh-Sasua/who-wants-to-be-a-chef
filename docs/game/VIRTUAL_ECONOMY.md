# Virtual Economy

**Status:** Planned, not implemented. Rewards and prices are approved as **preliminary**. Chef Coins are the only currency. They have no real-money value, cannot be bought in the MVP, and buy cosmetics and streak freezes only: **no pay-to-win**.

## 1. Rewards

| Source | Coins | Frequency |
|---|---|---|
| Lesson completion | 10 | First pass of each recipe |
| Perfect lesson | 20 | First perfect of each recipe |
| Daily mission | 25 | Three per day |
| All daily missions | 50 | Once per day |
| Weekly mission | 150 | Two per week |
| Multiplayer victory | 15 | At most 5 paid victories per day across ranked, casual, and friendly. Friendly pays only for the first 3 matches |
| Region completion | 500 | Once per region |
| Level up | 100 | Once per level, 49 in total |
| Achievement | 50–500 | Once each |
| Italian cuisine achievements | 500 each | Once each, with an exclusive title or legendary uniform ([MASTERY_SYSTEM.md](./MASTERY_SYSTEM.md#8-regional-and-country-completion)) |
| Streak milestones | See [GAMIFICATION.md](./GAMIFICATION.md#13-milestones) | Once each |

## 2. Prices

| Item | Coins |
|---|---|
| Emote | 150 |
| Chef hat | 200 |
| Profile frame | 300 |
| Profile background | 400 |
| Chef uniform | 500 |
| Rare accessory | 1000 |
| Legendary uniform | 3000 |
| Streak freeze | 200 |

## 3. Model

| Element | Rule |
|---|---|
| `Wallet` | One per user. Holds the balance and a version. Balance is never negative (application check and database constraint) |
| `LedgerEntry` | Immutable. Signed amount, reason, source key, balance after, configuration version, time |
| `CosmeticItem` | Catalog item with slot, rarity, price, and availability. Unavailable items stay owned |
| `InventoryItem` | Unique per `(userId, itemId)`, with the acquisition source |
| `Loadout` | One owned item per slot: hat, uniform, accessory, frame, background, title. Emotes use a separate list |

Guests have the same wallet, inventory, and loadout as registered users and can spend their coins. Registration keeps the account, so nothing is copied or lost ([USER_PROFILES.md](../product/USER_PROFILES.md#4-registration-of-a-guest)).

**Invariants**

1. The balance always equals the sum of the ledger entries.
2. `(walletId, sourceKey)` is unique, so the same reward cannot be paid twice.
3. Entries are never updated or deleted. A mistake is corrected with a new entry that references the original.
4. An item can be equipped only if owned and only in its slot.
5. Clients never send amounts or prices.

## 4. Purchase

```mermaid
sequenceDiagram
    participant C as Client
    participant E as economy
    participant DB as PostgreSQL
    C->>E: POST purchase (itemId, expectedPrice) + Idempotency-Key
    E->>DB: Begin, lock wallet
    E->>DB: Check key, availability, ownership, price, balance
    alt Valid
        E->>DB: Insert debit entry, update balance, insert inventory item
        E->>DB: Commit
        E-->>C: 200 with item and balance
    else Not valid
        E->>DB: Roll back
        E-->>C: 409 with a stable error code
    end
```

`expectedPrice` is only a safeguard: if the price has changed, the purchase fails and the client shows the new price.

**Corrections and refunds:** purchases are final for users. An administrator can refund with a reason: a compensating credit, removal of the item, and an audit record in one transaction. If a wrong reward was already spent, the correction debits at most the current balance and records the remainder for review.

## 5. Simulation

Same model and profiles as [LEVELS_AND_XP.md](./LEVELS_AND_XP.md#5-simulation). It includes lessons, perfect lessons, missions, level-ups, regions, and victories. It **excludes** achievements and streak milestones, so real income would be higher. These are estimates, **not real user data**.

| Total coins earned | 6 months (day 182) | 1 year | 2 years |
|---|---|---|---|
| Casual | 7194 | 13357 | 24873 |
| Regular | 37246 | 71049 | 125699 |
| Highly active | 62910 | 99075 | 171250 |

### Purchasing power after six months

If nothing was spent, each profile could buy **one** of these rows:

| Purchase | Casual | Regular | Highly active |
|---|---|---|---|
| Chef hats (200) | 35 | 186 | 314 |
| Uniforms (500) | 14 | 74 | 125 |
| Rare accessories (1000) | 7 | 37 | 62 |
| Legendary uniforms (3000) | 2 | 12 | 20 |
| Complete sets of the seven listed items (5550) | 1.3 | 6.7 | 11.3 |
| Streak freezes (200) | 35 | 186 | 314 |

One-time sources over a full career: 4900 from levels, 10000 from regions, up to 12000 from lessons, 1200 from streaks, and roughly 20000 from achievements with the proposed distribution. The two Italian cuisine achievements add 1000, included in the achievements. Mastery tiers give no coins.

**Effect of the match limits:** none on these tables. The most active profile wins about two matches a day. The maximum from matches is 75 coins a day.

## 6. Findings

1. **Too many coins for engaged players.** After six months a regular player can buy about seven complete sets, and a highly active one eleven.
2. **Daily missions are the main source:** up to 125 coins a day, against 10 to 30 for a new lesson.
3. **The gap is wide.** A regular player earns about five times as much as a casual one in six months.
4. **There are few sinks.** A freeze costs less than two days of missions, so for regular players it is almost free.

**Exploitation scenarios**

| Scenario | Protection | Remaining risk |
|---|---|---|
| Repeating lessons | Coins only for first pass and first perfect | None known |
| Winning against a second account | 5 paid victories a day, 200 casual XP a day, 3 friendly matches, repeated-opponent limit in ranked | At most 75 coins and 200 casual XP a day. Monitor it |
| Restarting streaks | Milestones paid once | None known |
| Many guest accounts | Coins and items cannot be transferred or merged; guests cannot play for match rewards | None known |
| Changing timezone for more missions | One change every 7 days | One extra mission set per change |
| Republished recipes | Reward keys use the stable recipe | None known |

## 7. Plan for the Alpha

The approved values stay unchanged. The alpha measures coins created, coins spent, and median balance per week, by source. Only then are rewards or prices changed, before the public beta.

Recommendations for that review: prepare enough items for launch, since a regular player earns about 71000 coins in the first year; consider raising rare and legendary prices; and add seasonal cosmetics as a recurring sink. Changing prices after release feels like a loss to users.
