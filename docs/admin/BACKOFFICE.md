# Administrative Backoffice

**Status:** Planned, not implemented. Desktop first. Permissions are in [ROLE_PERMISSION_MATRIX.md](./ROLE_PERMISSION_MATRIX.md).

## 1. Architecture Options

| Criterion | A. Lazy-loaded area in the player app | B. Separate app in the same Angular CLI workspace |
|---|---|---|
| Maintainability | One app, but player and staff needs mix | Clear separation; shared code needs a library |
| Security | Admin code is delivered inside the Android app and the public site | Admin code is never in the player bundle. It can use its own address, stricter CSP, and network restrictions |
| Code sharing | Immediate | API types, translations, and question preview through a shared library |
| Build | One build | Two builds, one `package.json` and lock file |
| User interface | Ionic is built for touch; dense tables need other components | Desktop components without affecting the player app |
| Release | Every admin fix can need a mobile release | Independent |
| Cost | None | One more static site, possible within free plans |

**Decision: option B** (`ADR-015`, approved). Angular CLI supports several projects in one workspace, so Nx is not needed. The Backoffice is the project `chef-backoffice`, next to `chef-app` and `shared`. The structure, builds, and the checks that keep it out of Android are in [FRONTEND_STRUCTURE.md](../architecture/FRONTEND_STRUCTURE.md#1-workspace).

Hiding code is not a security control. The backend checks every permission.

## 2. Functions

| Area | Functions |
|---|---|
| Dashboard | Content status, active users, failed events, reports, AI spending |
| Users and roles | Search, view, suspend, reinstate, assign roles |
| Recipes, ingredients, techniques | Create, edit, archive, validate |
| Quiz editor | All ten question types, with player preview |
| Translations | Side-by-side `it` and `en`, completeness |
| Media | Galleries, rights, alternative texts |
| Preview | Desktop and mobile, locked and unlocked view |
| Versions | History, comparison, rollback |
| Nutrition and allergens | Values, sources, verification |
| Imports | [Bulk import](./BULK_IMPORT.md) |
| Configuration | [Game, economy, AI](./GAME_CONFIGURATION.md) |
| Monitoring | Usage and AI cost, without personal details |
| Moderation | Report queue, actions, appeals |
| Audit | Search by actor, target, and period |

The quiz preview uses the same components as the player app, from the shared library.

## 3. Authorization Flow

```mermaid
flowchart TD
    R["Request to /api/v1/admin/..."] --> A{"Valid staff session?"}
    A -- No --> E1["401"]
    A -- Yes --> M{"Recent strong authentication for sensitive actions?"}
    M -- No --> E2["403, sign in again"]
    M -- Yes --> P{"Role has the permission?"}
    P -- No --> E3["403, recorded"]
    P -- Yes --> S{"Resource rule met? For example, not reviewing own work"}
    S -- No --> E4["409 or 403 with reason"]
    S -- Yes --> X["Run action and write audit entry in one transaction"]
```

## 4. Security Requirements

- Staff accounts need multi-factor authentication before production **(proposed)**.
- Sessions are short, and sensitive actions ask for authentication again: roles, wallet corrections, AI budgets, emergency withdrawal.
- Permissions are checked by permission name, not by role name.
- The Backoffice shows only the personal data needed for a task. Private notes, allergies, and AI conversations are not visible to staff.
- Exports are limited, audited, and need a reason.

## 5. First Administrator

The project owner is intended to be the first `SUPER_ADMIN`. **No default credentials exist, in any environment.**

Proposed procedure for `CHEF-025`:

1. The owner registers a normal account and verifies the email.
2. A one-time command, run on the server by someone with deployment access, grants the role to that account.
3. The command works only when no `SUPER_ADMIN` exists, and writes an audit entry.
4. Multi-factor authentication must be set up at the next sign-in.

The last active `SUPER_ADMIN` cannot be removed or suspended.

## 6. Moderation

```mermaid
stateDiagram-v2
    [*] --> OPEN
    OPEN --> IN_PROGRESS : moderator takes it
    IN_PROGRESS --> DISMISSED : no violation
    IN_PROGRESS --> ACTIONED : warning, name reset, exclusion, suspension
    ACTIONED --> UNDER_APPEAL : user appeals
    UNDER_APPEAL --> ACTIONED : confirmed
    UNDER_APPEAL --> DISMISSED : reversed
    DISMISSED --> [*]
    ACTIONED --> [*]
```

Moderators cannot act on staff accounts. A different person should handle an appeal when the team is large enough.
