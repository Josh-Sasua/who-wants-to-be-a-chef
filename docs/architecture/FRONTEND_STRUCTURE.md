# Frontend Structure

**Status:** Approved structure (`ADR-015`). No Angular files exist. Scaffolding belongs to `CHEF-007`. Coding rules are in [FRONTEND.md](../FRONTEND.md).

## 1. Workspace

One Angular CLI workspace, without Nx, with two applications and one library:

```text
frontend/
├── angular.json, package.json, tsconfig.json
├── capacitor.config.ts                # CHEF-021, packages chef-app only
├── android/                           # generated in CHEF-021
└── projects/
    ├── chef-app/                      # player app: Android and Web
    │   ├── public/
    │   └── src/
    │       ├── app/
    │       │   ├── app.config.ts, app.routes.ts
    │       │   ├── core/              # auth, api, i18n, platform, layout
    │       │   └── features/          # see section 2
    │       ├── assets/                # i18n/it.json, i18n/en.json, map, characters
    │       ├── environments/
    │       └── styles/                # Ionic theme built on shared tokens
    ├── chef-backoffice/               # staff app: desktop Web
    │   └── src/
    │       ├── app/
    │       │   ├── app.config.ts, app.routes.ts
    │       │   ├── core/              # staff auth, admin api, layout
    │       │   └── features/          # dashboard, users, content, media, imports, configuration, moderation, audit
    │       ├── assets/i18n/
    │       ├── environments/
    │       └── styles/
    └── shared/                        # library, no routes and no application state
        └── src/lib/
            ├── tokens/                # colors, spacing, typography
            ├── ui/                    # base components without Ionic
            ├── questions/             # one renderer per question type
            ├── contracts/             # API types used by both apps
            └── util/                  # pipes, i18n and format helpers
```

Folders are created when their first ticket needs them.

### Responsibilities

| | `chef-app` | `chef-backoffice` | `shared` |
|---|---|---|---|
| Users | Guests and players | Staff | |
| Interface | Ionic, mobile first | Desktop, no Ionic | Plain Angular components |
| Routes | Own `app.routes.ts` | Own `app.routes.ts` | None |
| API types | Player endpoints | `/admin` types stay here | Only types used by both |
| Environments | API address, public flags | API address of the admin API | None |
| Build | `ng build chef-app` | `ng build chef-backoffice` | Built with each app |
| Deployment | Public Web and Android | Separate address, own CSP | Never alone |

Environment files are public after the build, so they must never contain secrets.

### Keeping administration out of Android

1. Capacitor's `webDir` points only to the build output of `chef-app`. The exact path is confirmed in `CHEF-007`.
2. `chef-app` cannot import from `chef-backoffice`, and the opposite. A lint rule checks it.
3. `shared` must not contain administrative types or texts.
4. A CI check searches the `chef-app` output for the marker `/api/v1/admin` and fails if it finds it.

Both apps use one `package.json` and lock file, so Angular is upgraded together. They are built and released independently.

## 2. Features and Routes of the Player App

| Route | Feature | Access | Layout |
|---|---|---|---|
| `/welcome` | `onboarding` | Everyone | Full screen |
| `/auth/...` | `auth` | Everyone | Full screen |
| `/map` | `learning-map` | Guest, user | Tabs |
| `/learn/:recipeSlug` | `lesson` | Guest, user | Full screen |
| `/recipes`, `/recipes/:slug` | `recipe-book` | Guest, user | Tabs |
| `/cook/:sessionId` | `guided-cooking` | Guest, user | Full screen |
| `/kitchen/shopping`, `/kitchen/pantry` | `kitchen` | Guest, user | Tabs |
| `/play`, `/play/:matchId` | `multiplayer` | User; training also for guests | Tabs, full screen |
| `/leaderboards` | `leaderboards` | Guest reads, user takes part | Tabs |
| `/friends` | `social` | User | Tabs |
| `/missions`, `/achievements` | `gamification` | Guest, user | Tabs |
| `/shop`, `/wardrobe` | `economy` | Guest, user | Tabs |
| `/profile`, `/settings` | `profile` | Guest, user | Tabs |

The five main tabs are Learn, Recipes, Play, Leaderboards, and Profile, as in [DESIGN_SYSTEM.md](../DESIGN_SYSTEM.md). Kitchen opens from Recipes, and missions, shop, and friends from Profile.

```mermaid
flowchart TD
    subgraph App["chef-app"]
        AR["routes"] --> AF["features (lazy)"]
        AF --> AC["core"]
    end
    subgraph Back["chef-backoffice"]
        BR["routes"] --> BF["features (lazy)"]
        BF --> BC["core"]
    end
    AF --> S["shared: tokens, ui, questions, contracts, util"]
    BF --> S
    AC --> S
    BC --> S
    App --> CAP["Capacitor: Android"]
    App --> WEB["Public Web"]
    Back --> ADM["Staff Web"]
```

**Rules:** a feature never imports another feature. Common parts move to `shared` if both apps need them, otherwise to `core`. `core` never imports features.

## 3. Inside a Feature

```text
features/lesson/
├── lesson.routes.ts
├── data/lesson.api.ts             # HTTP calls and API types
├── state/lesson.store.ts          # signals and actions
├── pages/lesson-page/
├── components/                    # used only here
└── testing/                       # builders and fakes
```

- **State:** one service with signals per feature, provided by the route, so it is destroyed on exit. Only session, language, and user summary are global. No external state library.
- **RxJS** is used for HTTP, search with delay, and cancellation.
- **Question renderers:** one component per question type, chosen by a type registry. They receive the public question and emit an answer. They live in the shared library so that the Backoffice preview is identical.

## 4. Guards

| Guard | Purpose |
|---|---|
| `sessionGuard` | Creates or restores a guest or user session |
| `registeredGuard` | Suggests registration to guests |
| `pendingAnswerGuard` | Confirms before leaving a running match question |
| `staffGuard` (Backoffice) | Needs a staff permission |

Guards improve navigation. They are not a security control.

## 5. Translations

- Keys follow `feature.area.element`, for example `lesson.result.passed`.
- `it.json` and `en.json` must have the same keys, checked by a test.
- Backend error codes map to `errors.<CODE>`.
- Content from the API arrives already localized.

## 6. Tests

| Type | Focus |
|---|---|
| Store | State after success, error, retry |
| Component | Inputs, outputs, keyboard, accessible names |
| Question renderers | Each type, including the alternative to drag-and-drop |
| Translations | Same keys, no empty text |
| End to end | Vertical slice: guest, lesson, unlock, recipe, language change |
