# Versioning Strategy

**Status:** Principles accepted (`ADR-011`, `ADR-020`, `ADR-021`); storage details are refined in `CHEF-005`. The editorial process is in [CONTENT_LIFECYCLE.md](../admin/CONTENT_LIFECYCLE.md).

## 1. What Is Versioned

| Subject | Version | Changes by |
|---|---|---|
| Recipes, questions, ingredients, techniques, tips | Integer per item | New immutable version |
| Media | Integer per asset | New immutable version |
| Configuration | Integer per group | New immutable version with effective date |
| REST API | `/api/v1` | New path only for breaking changes |
| Import files | `schemaVersion` | Major and minor |
| Domain events | Integer per type | New type version |
| Database | Flyway number | New migration |

## 2. Content Model

A stable identity points to its current published version:

```mermaid
flowchart LR
    R["Recipe (stable id, slug)"] -->|"current"| V3["Version 3"]
    R -.-> V2["Version 2 (archived)"]
    R -.-> V1["Version 1 (archived)"]
    V3 --> M3["Media version 5"]
    S["Active lesson"] --> Q2["Question version 2"]
    Q["Question"] -->|"current"| Q3["Question version 3"]
    Q -.-> Q2
```

- Progress, favorites, collections, unlocks, rewards, and skill credits refer to the **stable id**. A lesson has a permanent `lessonId` that does not depend on versions or languages.
- Sessions, matches, attempts, and cooking sessions refer to an **exact version**. A lesson session stores the recipe version **and** the version of each question.
- A version includes its translations and media references. Fixing a translation therefore creates a new version, marked as a minor change.
- A recipe question records the **recipe version** it was checked against:

```mermaid
flowchart LR
    Q["Question version 2"] -->|"confirmed for"| R3["Recipe version 3"]
    Q -->|"confirmed for"| R4["Recipe version 4"]
    Q5["Question version 3 (corrected)"] -->|"confirmed for"| R4b["Recipe version 5"]
    G["General question version 1"] --> C["Category only, no recipe"]
```

When a new recipe version is prepared, each linked question is handled in one of these ways:

1. **Still correct:** the editor confirms it, which adds a link to the new recipe version.
2. **Not correct any more:** the editor creates a new question version for the new recipe version.
3. **Not relevant:** no link is added, and the question leaves the pool of that recipe.

The recipe, its links, and changed questions are published together. Running lessons keep the old recipe version with the old questions, so they stay consistent.

## 3. Active Sessions

| Situation | Result |
|---|---|
| New version during a lesson | The lesson continues with the pinned version |
| New version during a match | Both players keep the pinned version |
| New version while cooking | The session continues; the app offers the update when it ends |
| Emergency withdrawal | Overrides everything ([rules](../admin/CONTENT_LIFECYCLE.md#5-emergency-withdrawal)) |

## 4. Retention of Versions

Versions referenced by attempts or matches are kept. Versions never used can be removed after one year **(proposed)**. The answer history stores the user's answer and the version, so any result can be explained.

## 5. API Compatibility

Installed Android apps update slowly, so the backend must support older clients:

- Adding optional fields and endpoints is compatible.
- Removing or renaming fields, or making them mandatory, needs a new API version.
- Clients ignore unknown fields. For an unknown question type they send their supported types when they start a session, so the server never sends a question they cannot show.
- The backend publishes the minimum supported app version. Older apps show an update message.
