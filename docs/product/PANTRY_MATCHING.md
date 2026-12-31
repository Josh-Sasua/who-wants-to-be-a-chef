# Pantry Matching: "What Is in My Fridge?"

**Status:** Planned, not implemented. The formula is **proposed**. It is deterministic and uses no AI.

## 1. Input

The user lists ingredients, with a quantity if known. The app can add a "basic pantry" (water, salt, pepper, oil), which the user confirms.

## 2. Filters Applied First

1. Recipes that contain a declared allergen are **excluded**. A verified substitution can remove the allergen, and the result then says so.
2. Recipes that do not match the selected diet are excluded, with the same exception.
3. If allergen data is unknown, the recipe is excluded when the user has declared allergies.

Filters are not part of the score: a very compatible but unsafe recipe must never appear.

## 3. Formula

For each required ingredient `i`:

- Weight `w`: 3 main, 2 supporting, 1 seasoning.
- Availability `a`: `min(1, available / needed)`. If the user gave no quantity, `a = 1` and the result is marked "quantity not checked".
- If the ingredient is missing but a verified substitute is available: `a = quality x min(1, available / needed)`, using the best substitute.

`score = 100 x sum(w x a) / sum(w)`

Optional ingredients do not change the score. Each one available is used only to break ties.

**Order:** score, then number of missing ingredients, then optional ingredients available, then unlocked before locked, then recipe name. Results below 40 are hidden **(proposed)**.

**Labels:** "Ready to cook" needs every required `a = 1`. "Possible with substitutions" and "Missing N ingredients" cover the rest.

Locked recipes can appear, with their unlock requirements but without the procedure.

## 4. Worked Examples

Carbonara for 4: spaghetti 320 g (w 3), guanciale 150 g (w 3), 4 egg yolks (w 3), pecorino 100 g (w 2), pepper (w 1). Total weight 12. Pancetta can replace guanciale with quality 0.8.

| # | Pantry | Calculation | Result |
|---|---|---|---|
| 1 | Everything in full | `12 / 12` | **100**, ready to cook |
| 2 | Pancetta 150 g instead of guanciale | `(3 + 2.4 + 3 + 2 + 1) / 12` | **95**, possible with substitutions |
| 3 | Everything, but 160 g of spaghetti | `(1.5 + 3 + 3 + 2 + 1) / 12` | **87.5**, missing 160 g of spaghetti (or cook 2 servings) |
| 4 | No pecorino and no pepper | `9 / 12` | **75**, missing 2 ingredients |
| 5 | Everything in full, user allergic to eggs | Filter | **Excluded**, no verified egg substitute |
| 6 | Only spaghetti and pepper | `4 / 12` | **33.3**, hidden because it is below 40 |
| 7 | Everything in full, recipe locked | `12 / 12` | **100**, shown as locked with "How to unlock" |

## 5. Performance

Candidates are selected first by indexed ingredient overlap, then scored in memory. The results use the user's language and are paginated.
