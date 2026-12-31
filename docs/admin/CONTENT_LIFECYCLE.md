# Content Lifecycle

**Status:** Planned, not implemented. Applies to recipes, questions, ingredients, techniques, assistant tips, and media. The technical side of versions is in [VERSIONING_STRATEGY.md](../architecture/VERSIONING_STRATEGY.md).

## 1. States

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> IN_REVIEW : submit
    IN_REVIEW --> DRAFT : return with comments
    IN_REVIEW --> APPROVED : approve
    APPROVED --> DRAFT : reopen for corrections
    APPROVED --> PUBLISHED : publish
    PUBLISHED --> ARCHIVED : retire or replaced by a new version
    ARCHIVED --> [*]
```

The state belongs to a **revision**. A published recipe can have a new draft in progress at the same time, and users keep seeing the published version until the draft is published.

```mermaid
flowchart LR
    V1["Version 1: PUBLISHED"] -->|"create draft"| D2["Revision 2: DRAFT"]
    D2 --> R2["IN_REVIEW, then APPROVED"]
    R2 -->|"publish"| V2["Version 2: PUBLISHED"]
    V2 -.->|"same transaction"| A1["Version 1: ARCHIVED"]
    A1 -.->|"still readable by active sessions and history"| H["Sessions, matches, attempts"]
```

## 2. Transitions

| Transition | Permission | Conditions |
|---|---|---|
| Submit | `content:submit` | Required fields are complete |
| Return | `content:review` | Comment is mandatory |
| Approve | `content:review` | Not the author, except the audited `SUPER_ADMIN` exception; safety verified where needed |
| Reopen | `content:edit` | Approval is cancelled |
| Publish | `content:publish` | All publication checks pass |
| Archive | `content:archive` | No published lesson becomes unreachable |

## 3. Publication Checks

1. Complete `it` and `en` texts, including alternative texts and explanations.
2. References to existing published items.
3. Allergens and nutrition have a source, or are marked unknown or estimated.
4. Media have valid rights.
5. **Recipe:** at least one step and one ingredient, valid units and scaling rules, preview images confirmed.
6. **Question:** valid answer definition, at least one category, options without duplicates. Scope `RECIPE` also needs a recipe version; scope `GENERAL` does not.
7. **Lesson:** 15 to 25 published questions confirmed for the **new** recipe version, covering the cooking sequence, and at least 10 in different variant groups.
8. **Learning graph:** no cycle, everything reachable, one starter recipe per available region ([LEARNING_SYSTEM.md](../game/LEARNING_SYSTEM.md#31-validation-at-publication)).

A release groups several revisions and publishes them all or none, for example a recipe with its questions.

## 4. Rollback

Rollback publishes a **new version** with the content of an earlier one. History is never rewritten, and versions always increase. The normal checks run again, because references can have changed.

## 5. Emergency Withdrawal

For a food safety error, a wrong allergen, or a rights problem:

- One authorized person can withdraw immediately, with a reason. The action is audited.
- The content disappears from every view, including unlocked recipes and offline sessions at their next connection.
- Active lessons replace the affected question. If a whole recipe is withdrawn, the session closes without penalty.
- Active matches: an unanswered question is replaced for **both** players. If one player has already answered it, it is cancelled for both.
- Progress, stars, XP, and unlocks are preserved. If the recipe returns, the user has access again.
- Users who viewed or cooked a recipe with a safety error can be notified **(proposed)**.

Withdrawal is a separate flag on a published version, not a normal state, so it cannot be confused with archiving.

## 6. Effects on User Progress

| Change | Effect |
|---|---|
| New recipe version | Unlocks and stars stay; first-completion rewards are not paid again |
| Question corrected | Past attempts keep their result and version |
| Question answer was wrong | No automatic recalculation. An administrator can grant a correction, which is audited |
| Prerequisites changed | Applies only to lessons not yet reached |
| Recipe archived | Users who unlocked it keep reading it; it no longer counts for new regional completions |
| Region or country gets more recipes | Earned completions stay; the current percentage changes ([editions](../game/MASTERY_SYSTEM.md#8-regional-and-country-completion)) |
