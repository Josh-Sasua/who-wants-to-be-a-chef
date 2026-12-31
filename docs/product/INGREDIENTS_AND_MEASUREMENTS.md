# Ingredients, Measurements, and Portions

**Status:** Planned, not implemented. Rules are **confirmed** in scope. Exponents and rounding values are **proposed**.

## 1. Units

| Dimension | Base unit | Examples |
|---|---|---|
| `MASS` | gram | g, kg, oz, lb |
| `VOLUME` | milliliter | ml, l, teaspoon (5 ml), tablespoon (15 ml), cup |
| `COUNT` | piece | piece, clove, slice, leaf |
| `NONE` | none | to taste, a pinch |

- Conversion inside a dimension uses a fixed factor.
- `MASS` to `VOLUME` needs the ingredient's verified density (g/ml).
- `COUNT` to `MASS` needs the ingredient's verified average weight, and is shown as approximate.
- Any other conversion is an error, never a guess.
- A cup is ambiguous between countries, so it is display-only, with its size in milliliters.

Example: 200 ml of olive oil at 0.91 g/ml is `200 x 0.91 = 182 g`. For an ingredient without a density, the app keeps milliliters.

## 2. Scaling

Let `r = desired servings / base servings`.

| Rule | Formula | Use |
|---|---|---|
| `LINEAR` | `q x r` | Most ingredients |
| `NON_LINEAR` | `q x r^e`, with `e` between 0.5 and 1 | Salt, spices, leavening; the editor chooses `e` |
| `FIXED` | `q` | Oil for greasing a pan |
| `INDIVISIBLE` | `q x r`, then rounded to a whole or half | Eggs |
| `TO_TASTE` | no number | Pepper |

Optional ingredients are marked separately and scale with their own rule.

### Examples (base 4 servings, desired 6, `r = 1.5`)

| Ingredient | Base | Rule | Result |
|---|---|---|---|
| Flour | 500 g | `LINEAR` | 750 g |
| Dry yeast | 7 g | `NON_LINEAR`, e = 0.8 | `7 x 1.5^0.8 = 9.68`, shown as 9.7 g |
| Oil for the pan | 10 ml | `FIXED` | 10 ml |
| Eggs | 3 | `INDIVISIBLE`, whole | 4.5, shown as 5, with a note |
| Pepper | to taste | `TO_TASTE` | to taste |

## 3. Rounding

- Scale first, convert next, round last. Stored values are never rounded.
- Defaults: below 10 to one decimal, 10 to 100 to the nearest 1, above 100 to the nearest 5.
- Indivisible quantities round half up, to a minimum of one unit. When rounding changes the amount by more than 10%, the app shows a note.
- Common fractions (¼, ⅓, ½, ⅔, ¾) can be used for spoons and cups.
- Servings go from 1 to 24 **(proposed)**. Editors can set a narrower range for delicate recipes.

## 4. Cooking Time and Equipment

Cooking time is **never** scaled automatically. Each recipe can include verified advice by servings range:

| Servings | Advice |
|---|---|
| 1–3 | "Use a smaller pan and check from minute 25" |
| 4–6 | Original time |
| 7–12 | "Use two pans. Do not double the time" |

Outside a verified range the app shows the original time with a warning. Temperatures do not change with servings, and safe internal temperatures always apply.

## 5. Substitutions

A substitution links a recipe ingredient to an alternative with a ratio, a quality from 0 to 1 (used by [pantry matching](./PANTRY_MATCHING.md)), an effect on the result, and changes to allergens and diets.

## 6. Nutrition, Allergens, and Diets

These are three different kinds of information and are shown separately:

| Information | Nature | Shown as |
|---|---|---|
| Nutrition | Estimate from ingredients | "Estimated values", with source |
| Allergens | Safety declaration by ingredient and recipe | Verified list, with "check product labels" |
| Diet (vegetarian, vegan, and others) | Classification | Badge, never a health claim |

**Nutrition** covers calories, protein, carbohydrates, sugars, fat, saturated fat, fiber, and salt, per 100 g and per serving.

- Per serving: sum of ingredient values divided by servings.
- Per 100 g: `sum / final weight x 100`. The final weight uses a yield factor when known, otherwise the raw weight, and the app states which one.
- Every value stores its source, calculation date, and assumptions, such as discarded oil or missing ingredients.
- If any main ingredient has no data, the total is shown as incomplete.
- Personal changes make the values "recalculated estimates".

**Allergens** use the 14 categories listed in [CONTENT_GUIDELINES.md](../CONTENT_GUIDELINES.md). Unknown is a distinct state and is never shown as "free from". A substitution recalculates allergens before it is shown.

This information does not replace medical advice. Texts and labels need specialist review before release.
