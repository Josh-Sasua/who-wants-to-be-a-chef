# AI Chef Assistant — Cheferino & Cheferina

**Implementation Status:** Architecture, character concept, and safety guardrails defined in `CHEF-002`. Backend/UI implementation is scheduled for `CHEF-018`, and original character artwork is scheduled for `CHEF-019`.

---

## 1. Characters (Confirmed)

| | Cheferino | Cheferina |
|---|---|---|
| Personality | Playful, competitive, technical | Patient, friendly, reassuring |
| Focus | Cooking science and techniques | Substitutions and mistake recovery |

Both can help with every cooking topic. The user chooses the character, and the character changes the tone, never the facts.

**Expressions:** happy, thinking, surprised, embarrassed, sad, celebrating, sleepy, confident. The backend sends an expression code with each answer. Animation and voice are future features.

The artwork will be original, based on reference photographs provided later by the project owner (`CHEF-019`).

## 2. Functional Capabilities (Confirmed)

Within a recipe page or active cooking step, Cheferino and Cheferina assist with:
1. **Recipe-Specific Q&A:** Clarifying terminology, texture cues, or equipment questions for the current dish.
2. **Step-Aware Cooking Assistance:** Contextual guidance anchored to the exact step currently open on screen.
3. **Ingredient Substitutions:** Suggesting culturally respectful or dietary/pantry-driven alternatives when an ingredient is unavailable.
4. **Cooking Mistake Recovery:** Practical rescue advice (e.g., over-salted broth, broken emulsion, dense dough).
5. **Serving & Pan Adjustments:** Advising how cooking vessels or baking times behave when scaling servings up or down.

---

## 3. Provider-Independent Architecture (Confirmed)

```mermaid
flowchart LR
    UI["Frontend Assistant Drawer<br/>(Verified vs. AI Badges)"] -->|"POST /api/v1/assistant/ask"| Ctrl["AssistantController"]
    Ctrl --> Guard["Quota, Auth & Input Guard"]
    Guard --> Curated["Static Culinary Knowledge Base<br/>(Recipe tips, mistakes, substitutions in DB)"]
    Guard --> SafetyIn["Prompt Grounding & Safety Policy"]
    SafetyIn --> Port["AiChefPort (Interface)"]
    Port --> Disabled["NoOp / StaticOnlyAdapter<br/>(Default: AI_ASSISTANT_ENABLED=false)"]
    Port --> External["Configurable LLM Adapter<br/>(Server-only API key, strict timeout)"]
    External --> SafetyOut["Food-Safety & Allergen Post-Filter"]
```

### Mandatory Architectural Rules
1. **Backend-Only Provider Communication:** All prompts, model configurations, and API keys reside exclusively in the Spring Boot backend. The frontend **never** talks directly to an LLM vendor or sees provider keys.
2. **Provider-Agnostic Port (`AiChefPort`):** Swap between disabled/static mode, self-hosted/open-weight endpoints, or commercial APIs via configuration (`AI_PROVIDER`, `AI_MODEL`) without touching domain or frontend code.
3. **Graceful Operation Without AI (`AI_ASSISTANT_ENABLED=false`):** By default in local dev and zero-budget deployments, the application runs cleanly with **zero external AI provider**. In this mode, Cheferino and Cheferina surface curated static tips, common-mistake remedies, technique explanations, and verified substitution tables stored directly in PostgreSQL. This mode still requires backend connectivity; it is not an offline mode.
4. **Configurable Usage Quotas:** Per-user daily limits (section 6), strict payload length limits, and HTTP timeouts prevent runaway billing (`ADR-006`, [COST_MANAGEMENT.md](./COST_MANAGEMENT.md)).

---

## 4. Food Safety, Allergen & Provenance Guardrails (Mandatory)

1. **Explicit Provenance Labeling:** Every response in the UI must visually and textually distinguish:
   - **Verified Recipe Information** (sourced from curated database fields: ingredients, official allergens, cooking steps, safe temperatures).
   - **AI-Generated Suggestion** (clearly badged as an automated culinary suggestion requiring user judgment).
2. **Allergen Protection:** AI prompts are grounded with the user's selected dietary/allergen filters and the recipe's verified allergens. Any substitution suggestion **must** carry an explicit reminder to verify product labels for hidden allergens.
3. **Food Safety Red Lines:** System instructions and deterministic guardrails prohibit recommending unsafe minimum internal temperatures for poultry/meat/seafood/eggs, unsafe canning/botulism-prone storage practices, or consumption of spoiled ingredients.
4. **Scope Containment:** Cheferino and Cheferina answer **only** culinary, recipe, ingredient, and kitchen-technique questions; off-topic, medical, or prompt-injection requests are politely declined.

---

## 5. Request Flow and Fallback

```mermaid
flowchart TD
    Q["Question"] --> T{"Verified tip answers it?"}
    T -- Yes --> S["Static answer, labelled as verified"]
    T -- No --> E{"AI enabled, user registered, consent given?"}
    E -- No --> G["Best related tips"]
    E -- Yes --> B{"Quota and budgets available?"}
    B -- No --> G
    B -- Yes --> C["Build minimal context and check restrictions"]
    C --> P["AiChefPort with timeout"]
    P -- "Error or timeout" --> G
    P -- "Answer" --> F{"Safety check passed?"}
    F -- No --> G
    F -- Yes --> A["Answer labelled as AI suggestion"]
```

A failure never blocks cooking, and a request that fails on our side does not use the quota.

## 6. Quotas and Budgets

| User | Generative requests per day |
|---|---|
| Guest | 0 |
| Registered | 5 |
| Premium (future) | 50 |

- Static assistance is unlimited for everyone.
- Global daily and monthly spending limits stop AI calls for everyone when reached. The cost is reserved before the call and corrected afterwards.
- **The initial monthly budget is 0 EUR, and generative AI is disabled.** With a zero budget, a paid request never runs, even if AI is enabled by mistake: the reservation fails before the provider is contacted. A missing or invalid budget counts as zero.
- The quotas have no effect until the owner approves a budget or a provider without cost. A provider must be registered explicitly as free to run with a zero budget.
- Limits on input length, output length, and requests per minute always apply.

## 7. Context and Privacy

| Data | Sent to the provider |
|---|---|
| Current recipe, step, servings, ingredients | Yes, only the part the user can see |
| Available equipment, learning level | When relevant |
| Dietary preferences, declared allergies | Only with explicit consent, which can be withdrawn |
| Recent messages of this conversation | Yes, limited |
| Name, email, identifiers, location, private notes | Never |

- Users can delete conversations. They are kept for 30 days by default **(proposed)**.
- Allergies are always used by the local safety checks, even without consent to send them.
- Before enabling a provider, check its data use, location, and retention terms. This needs specialist review.

## 8. Limits of the Assistant

- **Locked recipes:** the context contains only the preview, so the procedure cannot be revealed.
- **Active matches:** while the user has an open question in a competitive match, generative answers are paused. Match questions never enter the context.
- **Recipe changes:** the assistant creates a proposal with the differences. It becomes a [personal adjustment](./product/RECIPE_BOOK.md#5-personal-recipe-book) only after the user confirms it, and the verified recipe never changes.
- **Photographs (future):** they can support advice about appearance, but never certify that food is safe.
