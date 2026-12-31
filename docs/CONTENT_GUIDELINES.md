# Culinary Content & Quiz Authoring Guidelines

**Implementation Status:** Editorial, structural, and safety standards defined in `CHEF-002`. Actual authoring and seeding of the 400 Italian recipes and 6,000 to 10,000 quiz questions are scheduled for `CHEF-020` (**do not generate bulk recipe/quiz datasets prematurely**).

---

## 1. Initial Content Scope (Confirmed)

- **Country:** Italy (`IT`)
- **Regions:** All **20 official Italian regions**:
  Abruzzo, Basilicata, Calabria, Campania, Emilia-Romagna, Friuli-Venezia Giulia, Lazio, Liguria, Lombardia, Marche, Molise, Piemonte, Puglia, Sardegna, Sicilia, Trentino-Alto Adige, Toscana, Umbria, Valle d'Aosta, Veneto.
- **Volume:** **20 representative traditional/iconic recipes per region** = **400 recipes**.
- **Categories (9 Mandatory):**
  `APPETIZERS`, `FIRST_COURSES`, `MAIN_COURSES`, `SIDE_DISHES`, `DESSERTS`, `BREAD_AND_BAKERY`, `PIZZA_AND_FOCACCIA`, `STREET_FOOD`, `SINGLE_COURSE_MEALS`.
- **Quiz Coverage:** **15 to 25 questions per recipe**, about **6,000 to 10,000** in total. Translations do not count as separate questions. Every single recipe and question authored in both **Italian (`it`)** and **English (`en`)**.

---

## 2. Culinary Authenticity & Copyright Originality

1. **Original Text Only:** Every recipe description, historical note, ordered cooking step, technique tip, common mistake explanation, and quiz question must be **originally written** for *Who Wants to Be a Chef?*. Never copy-paste verbatim prose from copyrighted cookbooks or culinary websites (ingredient lists and factual temperatures are facts, whereas expressive prose is protected).
2. **Respect Regional Tradition & Honest Variations:** Represent canonical regional preparations faithfully (e.g., guanciale and pecorino in traditional Laziale preparations), while documenting common practical substitutions explicitly under `alternative_ingredients` rather than silently altering the base recipe.
3. **Actionable Precision:** Cooking steps must specify concrete sensory cues, equipment, times, and temperatures (e.g., *"Simmer gently at ~85–90 °C for 25 minutes until reduced by a third"* rather than *"Cook until done"*).

---

## 3. Quiz Question Quality Standards

1. **Pedagogical Value:** Every question must teach transferable culinary reasoning (technique, food chemistry, timing, temperature control, mistake prevention)—not arbitrary trivia.
2. **Plausible Distractors:** Incorrect multiple-choice options must reflect realistic kitchen misconceptions rather than joke answers, making the post-answer **educational explanation** genuinely illuminating.
3. **Unambiguous Single Truth:** Correct answers (especially temperatures and times) must avoid overlapping ranges across options (e.g., do not offer both `180 °C` and `185 °C` if both work in practice; contrast `180 °C` against `90 °C`, `120 °C`, `260 °C`).
4. **Traceability:** Link each question to its parent `recipe_id` and, whenever applicable, to the exact `recipe_step_id` and/or `cooking_technique_id`.

---

## 4. Allergens, Dietary Tags & Nutrition Provenance

- Declare allergens consistently against the **14 major EU food allergens** (cereals containing gluten, crustaceans, eggs, fish, peanuts, soybeans, milk/lactose, tree nuts, celery, mustard, sesame, sulphites, lupin, molluscs).
- Dietary tags (`VEGETARIAN`, `VEGAN`, `GLUTEN_FREE`, `LACTOSE_FREE`, etc.) must be derived/verified strictly against all base ingredients—never guessed.
- Every nutrition and allergen record must carry explicit `source_type` and `is_estimated` metadata as specified in [DATABASE.md](./DATABASE.md).
