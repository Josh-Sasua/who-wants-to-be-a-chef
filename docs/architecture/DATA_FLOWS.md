# Data Flows

**Status:** Approved principles (`ADR-017`), not implemented. Other flows are next to their subject: [quiz submission](../game/QUIZ_ENGINE.md#2-submission-flow), [purchase](../game/VIRTUAL_ECONOMY.md#4-purchase), [guest upgrade](../product/USER_PROFILES.md#4-registration-of-a-guest), [AI fallback](../AI_ASSISTANT.md), and [administrative authorization](../admin/BACKOFFICE.md#3-authorization-flow).

## 1. Command Rules

1. Identify the user and check permission.
2. Validate the input.
3. Look up the `Idempotency-Key`: same payload returns the first response, different payload returns `409`.
4. Lock the aggregate, or check its version.
5. Apply the change, write ledger entries and outbox events, and commit.
6. Dispatch events after the commit.

Idempotency records are kept for 7 days **(proposed)**. Unique source keys in the ledgers protect rewards permanently, even after that.

**Lock order**, to avoid deadlocks: session or match, then season (shared), rating, daily reward counters, player progress, and wallet. When two users are involved, use ascending `userId`.

## 2. Complete a Lesson

```mermaid
sequenceDiagram
    participant C as Client
    participant L as learning
    participant P as progression
    participant E as economy
    participant DB as PostgreSQL
    participant O as Outbox
    C->>L: Last answer
    L->>DB: Begin, lock session
    L->>L: Score, stars, unlock, skills, region
    L->>P: award XP lines
    P->>DB: XP entries, level
    P->>E: level-up coins, if any
    L->>E: lesson coins
    E->>DB: Ledger entries, balance
    L->>O: LessonCompleted, RecipeUnlocked
    L->>DB: Commit
    L-->>C: Result, rewards, unlocked recipe
    O-->>O: Missions, streak, achievements, leaderboards
```

Everything the user sees on the result screen is in one transaction. Missions and achievements arrive moments later and are shown when ready.

## 3. Reward Settlement

```mermaid
flowchart TD
    S["Match COMPLETED or FORFEITED"] --> L["Lock match"]
    L --> Q{"Already SETTLED?"}
    Q -- Yes --> R["Return stored result"]
    Q -- No --> M{"Mode RANKED?"}
    M -- Yes --> E["rating.settle for both players"]
    M -- No --> X["Skip rating"]
    E --> W["XP and coins for both, by source key"]
    X --> W
    W --> T["Mark SETTLED, write MatchSettled"]
    T --> K["Commit"]
```

If anything fails, the whole transaction rolls back and a scheduled job tries again. A partial settlement is not possible.

## 4. Wallet Transactions

```mermaid
flowchart LR
    A["Credit or debit request with source key"] --> B{"Key already exists?"}
    B -- Yes --> C["Return existing entry"]
    B -- No --> D["Lock wallet"]
    D --> E{"New balance below zero?"}
    E -- Yes --> F["Reject"]
    E -- No --> G["Insert entry, update balance"]
```

The key is checked again by the unique constraint, in case two requests arrive together.

## 5. Read a Recipe

```mermaid
sequenceDiagram
    participant C as Client
    participant K as catalog
    participant L as RecipeAccessPort (learning)
    participant M as media
    C->>K: GET recipe
    K->>L: access(user, recipe)
    alt Unlocked
        L-->>K: FULL
        K->>M: Signed addresses for instructional images
        K-->>C: Full recipe
    else Locked
        L-->>K: LOCKED with requirements
        K-->>C: Preview recipe and how to unlock
    end
```

Responses that depend on the user are never stored in shared caches.

## 6. Scheduled Jobs

| Job | Purpose |
|---|---|
| Match expiration | Forfeit expired turns |
| Settlement retry | Finish failed settlements |
| Outbox dispatch | Deliver pending events |
| Session cleanup | Abandon inactive lessons and cooking sessions |
| Guest retention | Warn and delete inactive guests |
| Season change | Open the next season, close the old one after the grace period, snapshot, rewards ([rules](../game/COMPETITIVE_RATING.md#53-transition)) |
| Configuration activation | Apply scheduled versions |

Jobs run inside the application and are safe to run twice. With more than one instance, they need a database lock. Free hosting that suspends idle applications can delay them, so expiration is also checked whenever a match is read.
