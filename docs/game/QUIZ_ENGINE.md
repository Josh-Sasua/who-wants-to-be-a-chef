# Quiz Engine

**Status:** Planned, not implemented. Specifications of each question type are in [QUESTION_TYPES.md](./QUESTION_TYPES.md).

The `quiz` module owns questions, versions, evaluation, and hints. It does not know why a question is asked: lessons belong to `learning` and matches to `multiplayer`. Both use the same evaluator.

## 1. Question Model

| Part | Visibility | Content |
|---|---|---|
| Metadata | Internal | Type, difficulty, scope, associations (below), `sequenceStage`, `variantGroupId` |
| Presentation | Public | Localized prompt, options, media, units, input limits |
| Answer definition | **Private until allowed** | Correct answer, tolerances |
| Explanation | **Private until allowed** | Localized educational explanation and recovery explanation |
| Hints | Private until requested | Localized, verified `ASK_CHEFERINO` and `ASK_CHEFERINA` texts |

The two halves are different types in code (`QuestionPresentation` and `AnswerDefinition`), so a controller cannot serialize the answer by accident. Metadata that would reveal an answer is not sent to clients.

Published question versions are immutable. Sessions and matches store `questionId` and `questionVersion` ([VERSIONING_STRATEGY.md](../architecture/VERSIONING_STRATEGY.md)). Italian and English are translations of one question, never two questions.

**Catalog target:** 15 to 25 questions per recipe, about 6000 to 10000 in total. General questions are additional.

### 1.1 Associations

A question can exist without a recipe. Its `scope` is `RECIPE` or `GENERAL`, and every link is optional unless the table says otherwise.

| Link | Cardinality | Rule |
|---|---|---|
| Recipe | 0 to many | At least one for `RECIPE`, with the **recipe version** it was checked against, and optionally a step |
| Cooking skill and technique | 0 to many | Used for skill statistics |
| Ingredient | 0 to many | Used for ingredient knowledge |
| Knowledge category | 1 to many | Food safety, ingredients, techniques, temperatures and cooking, gastronomic culture, regional cuisine, or a dish category |
| Region | 0 to many | Used for regional statistics |

```mermaid
flowchart LR
    G["General question: safe temperature for poultry"] --> C1["Category: food safety"]
    G --> S1["Skill: meat cooking"]
    R["Recipe question: when to add the eggs"] --> C2["Category: first courses"]
    R --> V["Carbonara, version 3, step 5"]
    R --> S2["Skill: emulsification"]
```

- General questions are used in matches, training, missions, and recommendations. A lesson uses one only if an editor links it to the recipe.
- The 15 to 25 questions of a recipe are those with a confirmed link to its current version.
- Links between a question version and a recipe version are only added, never changed. See [VERSIONING_STRATEGY.md](../architecture/VERSIONING_STRATEGY.md#2-content-model).

## 2. Submission Flow

```mermaid
sequenceDiagram
    actor U as User
    participant C as Client
    participant L as learning or multiplayer
    participant Q as quiz evaluator
    participant DB as PostgreSQL
    U->>C: Answer
    C->>L: POST answer + Idempotency-Key
    L->>DB: Lock session, check key, ownership, state, current question
    alt Key already used with the same payload
        L-->>C: Original response
    else Key reused with a different payload
        L-->>C: 409 Conflict
    else New answer
        L->>Q: evaluate(questionVersion, answer)
        Q-->>L: correct, normalized answer
        L->>DB: Save attempt (unique per session question and phase)
        L-->>C: Result allowed by the current mode
    end
```

## 3. Validation

1. Schema: the answer matches the question type.
2. Membership: every option identifier belongs to this delivered question.
3. State: it is the current question of an active session owned by the user.
4. Evaluation: compare with the private definition and its tolerance.

An invalid payload returns `400` and does not consume the attempt. A valid wrong answer consumes it.

## 4. Scoring

- **All-or-nothing (proposed):** a question is correct or incorrect. This keeps lesson bands and the approved "one point per correct answer" rule exact.
- Partial correctness, such as "3 of 4 steps in place", is shown as learning feedback after the answer is revealed. It has no effect on score or XP.
- If partial scoring is introduced later, the 69–70% and 79–80% boundaries must be redefined for fractional scores.

## 5. Chef Help

| Help | Effect |
|---|---|
| `ASK_CHEFERINO` | Technical hint |
| `ASK_CHEFERINA` | Reasoning and educational guidance |
| `REMOVE_TWO` | Removes two incorrect options |

- Each help can be used once per lesson session, on first attempts only **(proposed)**.
- Any help reduces the XP of that question by 50%.
- Hints are localized, verified content. No generative AI is involved.
- Helps are unavailable in ranked, friendly, and casual matches, and cannot be bought with real money.
- `REMOVE_TWO` works only for single-answer questions with at least four options, so at least two remain. The server chooses and stores the removed options. Otherwise the help is disabled and not consumed.

**Several helps on one question** reduce its XP **once**, by 50%. The reduction does not stack.

**Stars** are not affected by helps. A perfect score with helps earns three stars.

## 6. When Answers Become Visible

| Context | Verdict | Correct answer and explanation |
|---|---|---|
| Lesson, first attempt | Immediately | Immediately. Recovery prefers a different variant of the question |
| Lesson, recovery | Immediately | Immediately |
| Training match | Immediately | Immediately |
| Ranked, friendly, casual | After both players finish the round | After both players finish the round ([MULTIPLAYER.md](./MULTIPLAYER.md#5-answer-visibility)) |

If a missed question has no variant, recovery repeats it with a new option order. That is acceptable because recovery never changes the score.

## 7. Interactions and Accessibility

| Interaction | Used by | Accessible alternative |
|---|---|---|
| Oven temperature dial | `TEMPERATURE_SELECTION` | Numeric field with plus and minus buttons |
| Cooking timer | `COOKING_TIME_SELECTION` | Hours and minutes fields |
| Drag-and-drop ordering | `STEP_ORDERING` | "Move up" and "Move down" buttons with announced position |
| Virtual pantry | `MISSING_INGREDIENT` | Searchable list with radio buttons or checkboxes |
| Image gallery | `IMAGE_RECOGNITION` | Selectable list with neutral alternative text |
| Matching columns | `MATCHING` | One select control per left-hand item |

Alternative text must describe the image without naming the answer. Every interaction works with a keyboard and a screen reader, and color is never the only signal.
