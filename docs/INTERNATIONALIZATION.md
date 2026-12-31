# Internationalization (i18n) & Localization Strategy

**Implementation Status:** Strategy defined in `CHEF-002`. Full cross-stack i18n wiring is scheduled across `CHEF-006`, `CHEF-007`, and `CHEF-012`.

---

## 1. Supported Languages (Confirmed)

- **Initial Mandatory Locales:**
  - **Italian (`it`)**
  - **English (`en`)**
- **Future Expansion:** Architecture must allow adding new UI and content locales (e.g., `es`, `fr`, `de`, `ja`) via translation bundles and database rows without refactoring components, REST endpoints, or SQL table schemas.

---

## 2. Two-Layer Localization Architecture

| Layer | Examples | Storage & Mechanism |
|---|---|---|
| **UI Chrome & System Messages** | Navigation tabs, buttons, form labels, validation messages, error codes, accessibility `aria-label`s | JSON/structured translation catalogs in `assets/i18n/{locale}.json` of each application ([FRONTEND_STRUCTURE.md](./architecture/FRONTEND_STRUCTURE.md#1-workspace)) loaded dynamically so users can switch languages at runtime on Android & Web without reinstalling |
| **Dynamic Culinary & Game Content** | Country/region names, recipe titles, steps, ingredients, techniques, common mistakes, quiz questions, options, explanations, achievements | Normalized `*_translations` tables in PostgreSQL keyed by `(entity_id, locale_code)` ([DATABASE.md](./DATABASE.md)) |

---

## 3. Culinary Naming & Cultural Authenticity Rules

1. **Preserve Iconic Culinary Proper Nouns Where Appropriate:** Traditional Italian dish names (e.g., *Spaghetti alla Carbonara*, *Focaccia di Recco*, *Cannoli Siciliani*) retain their authentic name alongside localized subtitles/descriptions in English so learners absorb real culinary vocabulary while understanding every detail. See [CONTENT_GUIDELINES.md](./CONTENT_GUIDELINES.md).
2. **Full Pedagogical Localization:** Every ingredient name, preparation verb, common mistake, allergen label, quiz prompt, answer option, and post-answer explanation **must** be fully written in natural Italian and natural English—never left untranslated or machine-garbled.

---

## 4. Locale Resolution & Formatting Rules

1. **Resolution Precedence:**
   1. Explicit query override (`?lang=it|en`) where supported
   2. Authenticated/Guest user profile `preferredLanguage`
   3. `Accept-Language` / device OS locale (`it-*` -> `it`, `en-*` -> `en`)
   4. Configured fallback (`en` for unsupported non-Italian device locales; `it` default configurable via `.env`)
2. **Completeness Gate:** Automated tests in `CHEF-012` must verify **key parity** between `it.json` and `en.json` (zero missing keys, zero empty placeholders) and database integrity checks must verify that no `PUBLISHED` recipe or quiz question lacks either `it` or `en` translations.
3. **Numbers, Units & Temperatures:**
   - Format decimals according to active locale (`1,5` in `it` vs. `1.5` in `en`) via `Intl.NumberFormat`.
   - Store canonical metric units (`g`, `ml`, `°C`) in the database; optionally display helpful dual temperature cues (`180 °C / 355 °F`) in English recipe/quiz views where educational clarity benefits.
