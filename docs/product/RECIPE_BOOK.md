# Recipe Book

**Status:** Planned, not implemented. Editorial quality rules are in [CONTENT_GUIDELINES.md](../CONTENT_GUIDELINES.md).

## 1. Recipe Content

| Group | Fields |
|---|---|
| Identity | Localized name, country, region, category, description, history and cultural context |
| Effort | Difficulty, cost class, preparation, cooking, resting, and total time |
| Ingredients | Servings, ingredients, quantities, units, substitutions ([details](./INGREDIENTS_AND_MEASUREMENTS.md)) |
| Procedure | Equipment, ordered steps, temperatures, timers, techniques, common mistakes, chef suggestions |
| After cooking | Storage instructions, regional variants |
| Safety and health | Nutrition, allergens, dietary classifications |
| Media and sources | Image galleries, content sources |

Total time is calculated: preparation + cooking + resting, unless an editor marks phases that overlap.

## 2. Discovery

Search by name and ingredient. Filter by country, region, category, difficulty, time, cost, allergens to avoid, diet, technique, and unlock status. Results are paginated and use the user's language.

## 3. Locked Recipes

| Shown | Restricted |
|---|---|
| Name, description, history, country, region, category | Complete preparation procedure |
| Photographs that do not reveal instructions | Step photographs and videos |
| Ingredients and quantities | Guided cooking |
| Difficulty, times, cost, nutrition, allergens | Common mistakes, chef suggestions, and step temperatures |
| Unlock requirements | Instructional media |

- The backend decides. The locked response is a **different DTO** without the restricted fields, not a full response with a flag.
- Each media item is marked `PREVIEW` or `INSTRUCTIONAL`. Instructional media uses short-lived signed URLs, issued only after the access check.
- Allergens and dietary data are never hidden, for safety.
- Editors confirm that preview images do not reveal the procedure.

### How to unlock this recipe?

The backend evaluates the prerequisite tree and returns the missing conditions in the user's language, with progress and a link to the next action:

```json
{
  "status": "LOCKED",
  "lessonAvailable": false,
  "requirements": [
    { "type": "RECIPE_PASSED", "label": "Pass the lesson \"Tomato sauce\"", "satisfied": true },
    { "type": "SKILL_RANK", "label": "Practise sauce preparation", "satisfied": false, "current": 1, "required": 3 }
  ],
  "nextAction": { "type": "START_LESSON", "recipeSlug": "amatriciana" }
}
```

For `ANY_OF`, the shortest unmet branch is suggested first.

## 4. Permanent Access

One starter recipe per available region is fully open from the beginning ([LEARNING_SYSTEM.md](../game/LEARNING_SYSTEM.md#2-two-separate-state-machines)).

An unlocked recipe stays available with the latest published version. If a recipe is archived, users who unlocked it keep read access. In an emergency withdrawal the content is hidden from everyone, but the unlock is preserved ([CONTENT_LIFECYCLE.md](../admin/CONTENT_LIFECYCLE.md#5-emergency-withdrawal)).

## 5. Personal Recipe Book

| Feature | Rule |
|---|---|
| Favorites | Locked recipes can also be favorites |
| Collections | Custom names, private; a recipe can be in several |
| Recently viewed | Last 50, can be cleared **(proposed)** |
| Private notes | One per recipe, visible only to the user, never sent to the AI without a request |
| Personal quantity adjustments | A layer over the original. The verified recipe is never changed, and the app labels adjusted values |
| Mark as cooked | Date, servings, optional note. Independent of lesson progress |
| Cooking history | List of cooking records |
| Personal photographs | Future |

When a new recipe version changes an adjusted ingredient, the app asks the user to check the adjustment.

## 6. Online and Offline

The recipe book needs a backend connection. An offline recipe book is a post-MVP feature and a possible Premium benefit (`CHEF-050`). An active cooking session keeps the current recipe on the device ([GUIDED_COOKING.md](./GUIDED_COOKING.md#5-offline-behavior)).
