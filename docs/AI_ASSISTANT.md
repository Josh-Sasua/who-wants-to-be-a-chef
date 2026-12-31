# AI Chef Assistant — Cheferino & Cheferina

**Implementation Status:** Architecture, character concept, and safety guardrails defined in `CHEF-002`. Backend/UI implementation is scheduled for `CHEF-018`, and original character artwork is scheduled for `CHEF-019`.

---

## 1. Character Concept (Confirmed)

The assistant is personified by two original cartoon chef characters:
- **Cheferino**
- **Cheferina**

Both characters will be illustrated as original brand assets based on reference photographs provided later by the project owner (`CHEF-019`). Users may interact with either character (or see both in complementary culinary roles) for friendly, approachable kitchen guidance.

---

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
4. **Configurable Usage Quotas:** Per-user/per-day request caps (`AI_DAILY_REQUEST_LIMIT_PER_USER`), strict payload length limits, and HTTP timeouts prevent runaway billing (`ADR-006`, [COST_MANAGEMENT.md](./COST_MANAGEMENT.md)).

---

## 4. Food Safety, Allergen & Provenance Guardrails (Mandatory)

1. **Explicit Provenance Labeling:** Every response in the UI must visually and textually distinguish:
   - **Verified Recipe Information** (sourced from curated database fields: ingredients, official allergens, cooking steps, safe temperatures).
   - **AI-Generated Suggestion** (clearly badged as an automated culinary suggestion requiring user judgment).
2. **Allergen Protection:** AI prompts are grounded with the user's selected dietary/allergen filters and the recipe's verified allergens. Any substitution suggestion **must** carry an explicit reminder to verify product labels for hidden allergens.
3. **Food Safety Red Lines:** System instructions and deterministic guardrails prohibit recommending unsafe minimum internal temperatures for poultry/meat/seafood/eggs, unsafe canning/botulism-prone storage practices, or consumption of spoiled ingredients.
4. **Scope Containment:** Cheferino and Cheferina answer **only** culinary, recipe, ingredient, and kitchen-technique questions; off-topic, medical, or prompt-injection requests are politely declined.
