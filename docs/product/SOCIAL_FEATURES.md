# Social Features

**Status:** Planned, not implemented. Registered users only.

## 1. Finding Friends

| Method | Behavior |
|---|---|
| Username search | Exact match, or prefix from 3 characters, with rate limits. Users can hide from search |
| Friend code | 8 characters without ambiguous letters. The user can regenerate it, which cancels the old one |
| QR code | Contains the invitation link. It is created on the device |
| Shareable invitation | Link with a random token that expires in 7 days and can be revoked **(proposed)** |

The app does not read the phone's contacts.

## 2. Friendship

```mermaid
stateDiagram-v2
    [*] --> REQUESTED : request sent
    REQUESTED --> FRIENDS : accepted
    REQUESTED --> [*] : declined, withdrawn, or 30 days old
    FRIENDS --> [*] : removed by either user
    REQUESTED --> BLOCKED : blocked
    FRIENDS --> BLOCKED : blocked
    BLOCKED --> [*] : unblocked, friendship is not restored
```

- A friendship is one symmetrical record per pair of users.
- If two users request each other, the second request accepts the first.
- A declined request is not announced to the sender. The same request can be sent again after 30 days **(proposed)**.
- Limits **(proposed)**: 200 friends and 20 new requests per day.

## 3. Challenges and Head-to-Head

Friends can start `FRIENDLY` matches ([MULTIPLAYER.md](../game/MULTIPLAYER.md)). The head-to-head view shows matches played, wins, draws, losses, and the current series. It includes completed friendly and casual matches, plus ranked matches that matched them by chance.

## 4. Messages

There is **no unrestricted chat** in the initial release. Users can send predefined, localized messages and owned emotes inside a match, for example "Good luck!" or "Well played!". The receiver sees them in their own language. Limits: 3 per turn **(proposed)**. Users can mute an opponent.

## 5. Blocking and Reporting

**Blocking** removes the friendship and pending requests, and prevents search, requests, challenges, matchmaking, and messages in both directions. The other user is not told. An active match continues without messages.

**Reporting** covers usernames, suspected cheating, and unwanted behavior. A report has a reason and an optional short note for moderators. Duplicate reports from the same user on the same target are merged. Reported users are never told who reported them. Handling is in [BACKOFFICE.md](../admin/BACKOFFICE.md).

## 6. Privacy

Users choose who can see their profile details (everyone, friends, nobody), whether they appear in search and public leaderboards, and whether friends see recent activity. The default is the public card only.
