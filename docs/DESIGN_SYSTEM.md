# Design System & Original Visual Identity

**Implementation Status:** Visual direction, token taxonomy, and UX rules defined in `CHEF-002`. Concrete SCSS token implementation starts in `CHEF-007`, and custom character/map illustration assets are scheduled for `CHEF-019`.

---

## 1. Brand & Visual Identity Mandates (Confirmed)

- **100% Original Identity:** All logos, badges, culinary category icons, interactive map illustrations, and chef mascots must be original creations—never copied from television franchises, third-party games, or unlicensed stock packs.
- **Warm Culinary Playfulness + Reference Clarity:**
  - **Game / Map / Quiz surfaces** feel warm, tactile, encouraging, and celebratory without visual clutter.
  - **Recipe Book & Active Cooking Mode** prioritize high legibility at arm's length on a kitchen counter (high contrast, generous font sizes, distraction-free step cards).
- **Original Mascots — Cheferino & Cheferina:**
  - Two friendly cartoon chef characters who guide onboarding, celebrate milestones, explain quiz answers, and personify the optional AI Chef Assistant.
  - Character designs will be created in `CHEF-019` based on reference photographs supplied later by the project owner. Until `CHEF-019`, use clean geometric placeholder avatars labeled clearly as development placeholders.

---

## 2. Design Token Architecture (Proposed for `CHEF-007`)

All colors, spacing, typography, elevation, and motion durations must be defined once as CSS Custom Properties (`--chef-*`) mapped onto Ionic's theme variables (`--ion-color-*`) so components never contain magic hex values.

### 2.1 Semantic Color Roles
| Token Group | Role | Usage |
|---|---|---|
| `--chef-color-primary` | Terracotta / Warm Saffron | Primary CTAs, active navigation, regional progress highlights |
| `--chef-color-secondary` | Herb Olive / Basil Green | Mastery completion, verified culinary facts, recipe book accents |
| `--chef-color-accent` | Citrus Gold | XP gains, streaks, badges, stars |
| `--chef-color-surface-*` | Warm Cream / Parchment (Light) & Espresso Slate (Dark) | App backgrounds, recipe cards, elevated drawers |
| `--chef-color-ai-info` | Distinct Indigo/Teal Accent | **Exclusively** marks AI-generated suggestions so users never confuse them with verified recipe steps |
| `--chef-color-semantic-*` | Success, Warning (Allergen/Temp), Danger (Food Safety / Mistake) | Quiz feedback, allergen badges, food-safety callouts |

### 2.2 Spacing, Shape & Typography Scales
- **Spacing Scale (4px base):** `4, 8, 12, 16, 24, 32, 48` px (`--chef-space-1` to `--chef-space-7`).
- **Border Radius:** Tactile rounded cards (`12px`–`16px`), pill badges (`9999px`).
- **Typography:**
  - **Display / Headings:** Expressive, rounded, legible sans-serif or humanist display font (self-hosted open-license variable font for offline Capacitor support and zero Google Fonts tracking).
  - **Body & Quantities:** Clean sans-serif with **tabular numerals** (`font-variant-numeric: tabular-nums`) so ingredient quantities and countdown timers align cleanly.

---

## 3. Mobile-First Layout & Kitchen Ergonomics

1. **Primary Viewport (Android Portrait `360px`–`430px`):** Bottom tab navigation (`Map / Learn`, `Recipe Book`, `1v1 Arena`, `Leaderboards`, `Profile`), thumb-reachable primary actions, and Capacitor safe-area padding (`env(safe-area-inset-*)`).
2. **Responsive Web (`>= 768px` / `>= 1200px`):** Transitions from bottom tab bar to side navigation rail; Recipe Book splits ingredients/servings panel alongside ordered cooking steps; Interactive World/Italy Map expands with side detail drawer.
3. **Guided Cooking Mode:** Step-focused horizontal/vertical pager with large typography, prominent temperature/time chips, quick-access technique glossary, and optional contextual Cheferino/Cheferina help button.

---

## 4. Accessibility Standards (Mandatory)

- **Contrast:** Minimum WCAG 2.1 AA contrast (`4.5:1` normal text, `3:1` large text and interactive UI boundaries).
- **Non-Color Indicators:** Quiz correctness, allergen warnings, and Verified-vs-AI badges must pair color with explicit icons and localized text labels.
- **Touch & Keyboard:** Minimum `44x44` CSS px interactive target size; full keyboard focus visibility and logical tab order on Web; `prefers-reduced-motion` respected on celebratory animations.
