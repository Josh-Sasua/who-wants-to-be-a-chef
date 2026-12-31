# Question Types

**Status:** Planned, not implemented. The ten types are **confirmed**. Payloads, limits, and tolerances are **proposed** and become the contract in `CHEF-013`.

General rules on validation, scoring, helps, and visibility are in [QUIZ_ENGINE.md](./QUIZ_ENGINE.md) and are not repeated here.

## 1. Common Contract

Every delivered question has this envelope. `presentation` changes by type.

```json
{
  "sessionQuestionId": "0d6f1c1e-0000-4000-8000-000000000001",
  "position": 3,
  "type": "MULTIPLE_CHOICE",
  "locale": "en",
  "prompt": "Why is some pasta water added to the sauce?",
  "media": [],
  "availableHelps": ["ASK_CHEFERINO", "ASK_CHEFERINA", "REMOVE_TWO"],
  "presentation": {}
}
```

Every submission is `POST` with an `Idempotency-Key` header and a body of `{"type": "...", "answer": {...}}`. When the mode allows it, the response is:

```json
{
  "correct": true,
  "correctAnswer": { "optionId": "b" },
  "explanation": "The starch in the water binds fat and water into a stable sauce.",
  "feedback": null
}
```

Rules shared by all types:

- **Identifiers:** option identifiers are opaque and random per delivered question. Their order gives no hint. Short identifiers are used below only for readability.
- **Localization:** prompt, options, explanation, and hints need complete `it` and `en` texts before publication. Identifiers and numbers are shared by all languages.
- **Versioning:** a change to the prompt meaning, options, answer, tolerance, or media creates a new version. So does a translation fix, because published versions are immutable.
- **Private definition:** the "Private definition" blocks below never leave the backend before the answer is allowed to be seen.

## 2. MULTIPLE_CHOICE

One correct option out of three to six, normally four.

- **Configuration:** options, correct option, shuffle flag.
- **Validation:** the option belongs to the question and equals the correct one.
- **Tolerance and partial feedback:** none.
- **Accessibility:** radio group with a visible label for each option.
- **Explanation:** says why the answer is right and why the most tempting distractor is wrong.

Presentation:

```json
{ "options": [ { "id": "a", "text": "To cool the sauce" }, { "id": "b", "text": "To bind the sauce with starch" }, { "id": "c", "text": "To add colour" }, { "id": "d", "text": "To stop the cooking" } ] }
```

Answer and private definition:

```json
{ "answer": { "optionId": "b" }, "privateDefinition": { "correctOptionId": "b" } }
```

## 3. TRUE_FALSE

- **Configuration:** one statement and its truth value.
- **Validation:** boolean equality.
- **Tolerance and partial feedback:** none. `REMOVE_TWO` is not available.
- **Accessibility:** two labelled buttons, never only color or icon.
- **Explanation:** corrects the misconception, not just "false".

Presentation:

```json
{ "statement": "Adding oil to the water stops pasta from sticking." }
```

Answer and private definition:

```json
{ "answer": { "value": false }, "privateDefinition": { "value": false } }
```

## 4. STEP_ORDERING

Three to six steps to put in order.

- **Configuration:** steps and one or more accepted orders, because some steps can be swapped in a real kitchen.
- **Validation:** same set of identifiers with no duplicates, equal to one accepted order.
- **Partial feedback:** number of steps in the right position.
- **Accessibility:** move up and move down buttons, with the new position announced.
- **Explanation:** says why the order matters.

Presentation:

```json
{ "steps": [ { "id": "s1", "text": "Drain the pasta" }, { "id": "s2", "text": "Render the guanciale" }, { "id": "s3", "text": "Mix in the eggs off the heat" } ] }
```

Answer and private definition:

```json
{ "answer": { "orderedStepIds": ["s2", "s1", "s3"] }, "privateDefinition": { "acceptedOrders": [["s2", "s1", "s3"]] } }
```

The delivered order must never equal an accepted order.

## 5. MISSING_INGREDIENT

Choose from a virtual pantry the ingredient that completes the recipe.

- **Configuration:** visible ingredients, pantry candidates, accepted ingredients.
- **Validation:** the chosen candidate is accepted. Several candidates may be accepted when tradition allows it, but the user chooses one.
- **Tolerance and partial feedback:** none.
- **Accessibility:** searchable list as an alternative to the pantry illustration.
- **Explanation:** describes the role of the ingredient in the dish.

Presentation:

```json
{ "knownIngredients": ["Spaghetti", "Egg yolks", "Black pepper", "Pecorino Romano"], "pantry": [ { "id": "p1", "text": "Cream" }, { "id": "p2", "text": "Guanciale" }, { "id": "p3", "text": "Onion" }, { "id": "p4", "text": "Butter" } ] }
```

Answer and private definition:

```json
{ "answer": { "ingredientOptionId": "p2" }, "privateDefinition": { "acceptedOptionIds": ["p2"] } }
```

## 6. TEMPERATURE_SELECTION

Set a temperature on an interactive dial.

- **Configuration:** scale, dial limits, step, target range.
- **Validation:** convert to Celsius and check the inclusive range. The value must be inside the dial limits and on a valid step.
- **Accepted range:** `[min, max]` in Celsius, set per question. The recommended default for ovens is the target plus or minus 10 °C. For **food safety** questions the tolerance is one-sided: values below the safe minimum are always wrong.
- **Partial feedback:** "too low" or "too high".
- **Accessibility:** numeric field and plus and minus buttons. The value is announced with its unit.
- **Explanation:** says what happens below and above the range.

Presentation:

```json
{ "unit": "CELSIUS", "min": 100, "max": 280, "step": 5, "initial": 100 }
```

Answer and private definition:

```json
{ "answer": { "value": 180, "unit": "CELSIUS" }, "privateDefinition": { "acceptedMinCelsius": 170, "acceptedMaxCelsius": 190 } }
```

The dial starts at a value outside the accepted range. Both players in a match use the same unit.

## 7. COOKING_TIME_SELECTION

Set a duration on an interactive timer.

- **Configuration:** limits, step, accepted range in seconds.
- **Validation:** inclusive range on a valid step.
- **Accepted range:** set per question. The recommended default is plus or minus 10% of the target, and at least one timer step.
- **Partial feedback:** "too short" or "too long".
- **Accessibility:** hours and minutes fields.
- **Explanation:** gives the visual sign of doneness, not only the time.

Presentation:

```json
{ "minSeconds": 0, "maxSeconds": 3600, "stepSeconds": 60, "initialSeconds": 0 }
```

Answer and private definition:

```json
{ "answer": { "seconds": 1080 }, "privateDefinition": { "acceptedMinSeconds": 960, "acceptedMaxSeconds": 1200 } }
```

## 8. MISTAKE_IDENTIFICATION

Find the cause of a cooking failure or the wrong step in a procedure.

- **Configuration:** scenario, candidate causes, correct cause.
- **Validation:** same as multiple choice.
- **Tolerance and partial feedback:** none.
- **Accessibility:** radio group. If an image shows the failure, the scenario text must also describe it.
- **Explanation:** says how to prevent the mistake and, when possible, how to fix it.

Presentation:

```json
{ "scenario": "The carbonara sauce turned into scrambled eggs.", "causes": [ { "id": "c1", "text": "Too much pepper" }, { "id": "c2", "text": "Eggs added over high heat" }, { "id": "c3", "text": "Pasta cooked al dente" }, { "id": "c4", "text": "Too much cheese" } ] }
```

Answer and private definition:

```json
{ "answer": { "causeId": "c2" }, "privateDefinition": { "correctCauseId": "c2" } }
```

## 9. IMAGE_RECOGNITION

Choose the image that answers the prompt, or identify what an image shows.

- **Configuration:** two to six media references with rights information, correct image.
- **Validation:** the option belongs to the question and equals the correct one.
- **Tolerance and partial feedback:** none.
- **Accessibility:** neutral alternative text that describes visible features. If an image cannot be described without giving the answer, the question needs a non-visual variant in the same variant group.
- **Explanation:** points out the visual features that identify the answer.
- **Security:** file names, URLs, and metadata must not contain the answer.

Presentation:

```json
{ "images": [ { "id": "i1", "mediaRef": "m-7f21", "alt": "Round pasta with a smooth surface" }, { "id": "i2", "mediaRef": "m-1b90", "alt": "Short tube with ridges and straight ends" } ] }
```

Answer and private definition:

```json
{ "answer": { "imageId": "i2" }, "privateDefinition": { "correctImageId": "i2" } }
```

## 10. MATCHING

Match items between two columns.

- **Configuration:** three to five left items, at least as many right items, the correct pairs.
- **Validation:** every left item appears once, no right item is reused, and all pairs are correct.
- **Partial feedback:** number of correct pairs.
- **Accessibility:** one select control per left item instead of drawing lines.
- **Explanation:** gives a short reason for each pair.

Presentation:

```json
{ "left": [ { "id": "l1", "text": "Focaccia di Recco" }, { "id": "l2", "text": "Cannoli" }, { "id": "l3", "text": "Cacio e pepe" } ], "right": [ { "id": "r1", "text": "Lazio" }, { "id": "r2", "text": "Liguria" }, { "id": "r3", "text": "Sicily" } ] }
```

Answer and private definition:

```json
{ "answer": { "pairs": [ { "leftId": "l1", "rightId": "r2" }, { "leftId": "l2", "rightId": "r3" }, { "leftId": "l3", "rightId": "r1" } ] }, "privateDefinition": { "pairs": { "l1": "r2", "l2": "r3", "l3": "r1" } } }
```

## 11. MULTIPLE_SELECTION

Select every correct option.

- **Configuration:** four to eight options, two or more correct, and a flag that decides whether the number of correct options is shown.
- **Validation:** exact set equality. Duplicates are rejected.
- **Partial feedback:** correct, missing, and extra selections.
- **Accessibility:** checkbox group. The prompt says that several answers are possible.
- **Explanation:** covers every correct option and each tempting wrong one.
- `REMOVE_TWO` is not available, because it would reveal too much about the set.

Presentation:

```json
{ "options": [ { "id": "o1", "text": "Milk" }, { "id": "o2", "text": "Eggs" }, { "id": "o3", "text": "Rice" }, { "id": "o4", "text": "Wheat flour" } ], "showCorrectCount": false }
```

Answer and private definition:

```json
{ "answer": { "optionIds": ["o1", "o2", "o4"] }, "privateDefinition": { "correctOptionIds": ["o1", "o2", "o4"] } }
```

## 12. Summary

| Type | `REMOVE_TWO` | Range | Informative partial feedback | Suited to 20-second matches |
|---|---|---|---|---|
| `MULTIPLE_CHOICE` | Yes, 4 or more options | No | No | Yes |
| `TRUE_FALSE` | No | No | No | Yes |
| `STEP_ORDERING` | No | No | Yes | Up to 4 short steps |
| `MISSING_INGREDIENT` | Yes, 4 or more candidates | No | No | Yes |
| `TEMPERATURE_SELECTION` | No | Yes | Direction | Yes |
| `COOKING_TIME_SELECTION` | No | Yes | Direction | Yes |
| `MISTAKE_IDENTIFICATION` | Yes, 4 or more causes | No | No | Short scenarios |
| `IMAGE_RECOGNITION` | Yes, 4 or more images | No | No | Yes, after preloading |
| `MATCHING` | No | No | Yes | Up to 3 pairs |
| `MULTIPLE_SELECTION` | No | No | Yes | Up to 5 options |

The last column is a **proposed** `multiplayerEligible` rule, checked when a question is published.
