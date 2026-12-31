# User Profiles and Accounts

**Status:** Planned, not implemented. Security controls are in [SECURITY.md](../SECURITY.md).

## 1. Guest and Registered Access

| Feature | Guest | Registered |
|---|---|---|
| Recipe book, lessons, progression, achievements | Yes | Yes |
| Training matches | Yes | Yes |
| Static chef assistance | Yes | Yes |
| Missions, streaks, earning coins | Yes | Yes |
| Spending coins on cosmetics | Yes (proposed, OD-29) | Yes |
| View leaderboards | Yes | Yes |
| Appear in leaderboards | No | Yes |
| Ranked, friendly, casual matches | No | Yes |
| Friendships | No | Yes |
| Synchronization across devices | No | Yes |
| Generative AI | No | Within quota |

## 2. Profile

| Field | Rule |
|---|---|
| Username | Unique without case, 3 to 24 letters, digits, `_`, or `.`; reserved and offensive names are rejected **(proposed)** |
| Language | `it` or `en` at first |
| Timezone | Detected by the device, can be edited; used for streaks and missions |
| Country flag | Optional and chosen by the user |
| Avatar and equipped cosmetics | From the [inventory](../game/VIRTUAL_ECONOMY.md#3-model) |
| Titles | Level title, or a title earned |
| Food preferences and allergies | Optional and private. They are used only for filters, pantry matching, and the assistant with consent |
| Statistics | Lessons, accuracy, streak, matches, regions |

The public card shows username, avatar, title, level, division, and flag, subject to privacy settings. Email, allergies, notes, and activity details are never public.

## 3. Guest Retention

- A guest is deleted after **90 days** of inactivity.
- Warnings are sent 14 and 3 days before, when push permission exists **(proposed)**. Guests have no email, so a warning cannot be guaranteed. The app also shows the policy when guest mode starts.
- Any authenticated request counts as activity.
- Losing the device or its credential means losing the guest progress. The app says so and suggests registration.

## 4. Registration of a Guest

The guest account is **upgraded in place** (`ADR-016`): the same `userId` receives a credential and a username. No progress is copied, so nothing can be lost or duplicated.

```mermaid
sequenceDiagram
    actor U as Guest
    participant C as Client
    participant I as identity
    participant DB as PostgreSQL
    U->>C: Register
    C->>I: POST /auth/register with guest token + Idempotency-Key
    I->>DB: Begin, lock guest account
    alt Already upgraded with the same key
        I-->>C: Original result
    else Email or username not available
        I->>DB: Roll back
        I-->>C: Rejected, guest unchanged
    else Valid
        I->>DB: Add credential and role USER, set type REGISTERED
        I->>DB: Revoke guest sessions, write GuestUpgraded to outbox
        I->>DB: Commit
        I-->>C: New session, same progress
    end
```

- XP, coins, items, streaks, unlocked recipes, and favorites stay as they are.
- Leaderboards include the user from the upgrade onward. XP earned as a guest counts in all-time totals, but not in the current weekly, monthly, or seasonal period **(proposed)**.
- A username that is taken can be reported. An email that already exists must not be revealed: the message is generic, and the owner of the address is informed by email.
- Rate limits and the verified-email requirement for ranked play reduce mass account creation.

## 5. Signing In to an Existing Account from a Guest Session

This is a different case, because two sets of progress exist. **There is no automatic merge in the MVP.** Merging everything would duplicate rewards and be easy to abuse.

Before switching, the app shows a clear warning and needs an explicit confirmation:

> "You are signing in to an existing account. The progress of this guest session will **not** be added to it. To keep this progress, create a new account instead."

- The user can cancel, sign in, or create a new account with the guest progress.
- The guest account stays on the device until it expires. Signing out makes it available again.
- A later merge of learning progress only is possible, but not planned.

## 6. Account Lifecycle

```mermaid
stateDiagram-v2
    [*] --> GUEST
    [*] --> REGISTERED : direct registration
    GUEST --> REGISTERED : upgrade in place
    GUEST --> DELETED : 90 days inactive
    REGISTERED --> SUSPENDED : moderation
    SUSPENDED --> REGISTERED : reinstated
    REGISTERED --> DELETION_PENDING : user request
    DELETION_PENDING --> REGISTERED : cancelled in 14 days (proposed)
    DELETION_PENDING --> DELETED : grace period ends
    DELETED --> [*]
```

Deletion calls every module that stores personal data. Match and audit records that must remain are anonymized. Retention periods need specialist review ([SECURITY.md](../SECURITY.md)).
