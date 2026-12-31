# Shopping List

**Status:** Planned, not implemented. The basic list is free and stays free.

## 1. Features

- Add one or more recipes, each with its own servings. Locked recipes are allowed, because their ingredients are visible.
- Merge compatible quantities.
- Add manual items as free text, private to the user.
- Check, uncheck, edit, and remove items.
- Exclude ingredients that are already in the [pantry](./PANTRY_MATCHING.md), on request.

## 2. Aggregation

Two entries merge when they have the same ingredient, the same preparation-independent form (for example "fresh" or "dried"), and convertible units.

| Entries | Result | Reason |
|---|---|---|
| 500 g flour + 0.25 kg flour | 750 g flour | Same dimension |
| 100 ml milk + 103 g milk, density 1.03 | 200 ml milk | Verified density: 103 g is 100 ml |
| 2 onions + 150 g onion, no average weight | Two lines under "Onion" | Not convertible |
| Salt to taste + 10 g salt | 10 g salt, plus "to taste" | No number to add |
| Fresh basil + dried basil | Two items | Different forms |

Rules:

1. Scale each recipe first, then convert to the base unit, add, and round only the displayed total, always **upward** to a practical amount.
2. Keep the contribution of each recipe, so that changing servings or removing a recipe recalculates the total.
3. A manual change is stored as an override. If a recipe changes later, the app shows both values instead of overwriting the user's choice.
4. Checked items stay checked if the total falls. If it rises, the app shows the extra amount still to buy.

## 3. Synchronization

Registered users see the same list on every device. Changes carry a version for each item; on conflict the latest change wins, and a checked state is never lost silently. Guests keep one list on the server, tied to their device.

## 4. Future Premium

Intelligent meal planning, optimization of quantities and shops, and shared lists are possible future Premium features. They must not remove anything from the basic list.
