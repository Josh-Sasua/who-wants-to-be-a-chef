# Infrastructure & Operational Cost Management

**Implementation Status:** Cost governance strategy established in `CHEF-002` (`ADR-006`). Zero paid services or external accounts are active.

---

## 1. Core Financial Constraint (Confirmed)

- **Target Budget:** **Zero recurring infrastructure and third-party API costs** wherever realistically possible during development, testing, and initial MVP launch. This is an initial target, not a permanent guarantee: usage growth, provider pricing changes, or optional AI may introduce recurring costs.
- **No Premature Billing Complexity:** No payment processor or subscription paywall in the initial MVP.

---

## 2. Cost-Limiting Architectural Decisions

| Area | Cost Risk Avoided | Low-Cost Design Choice |
|---|---|---|
| **Compute & Architecture** | Multiple microservice containers & message brokers | Single **Spring Boot modular monolith** + static/CDN-friendly Angular Web bundle (`ADR-002`). |
| **Mobile Distribution** | Separate native Android/Web teams & duplicate backends | Shared **Angular + Ionic + Capacitor** codebase; local/CI Gradle builds (`ADR-003`). |
| **Database & Migrations** | Proprietary cloud-only NoSQL lock-in | Standard **PostgreSQL 18 + Flyway** runnable locally in Docker and portable across any free-tier or low-cost VPS/managed Postgres (`ADR-005`). |
| **AI Chef Assistant** | Unbounded per-token LLM API bills | **Disabled by default (`AI_ASSISTANT_ENABLED=false`)** with rich PostgreSQL-backed static culinary tips; strict per-user daily caps when enabled (`ADR-006`). |
| **Multiplayer** | Dedicated stateful WebSocket/game servers running 24/7 | **Asynchronous turn-based REST model** persisted in PostgreSQL—zero idle compute burn. |
| **Fonts, Icons & Maps** | Metered map tile APIs (Google Maps/Mapbox) | Self-hosted open-license fonts/icons and custom **static SVG interactive regional maps** bundled with the app. |
| **CI/CD** | Paid build runners | Standard **GitHub Actions** workflows scoped with path filters so doc-only edits do not trigger heavy container/Android builds. |

---

## 3. AI & API Quota Safeguards (`CHEF-018`)

If an external LLM provider is ever connected in a future environment:
1. Enforce per-user quotas and global daily and monthly spending limits on the backend ([AI_ASSISTANT.md](./AI_ASSISTANT.md#6-quotas-and-budgets)).
2. Cap prompt input characters and `max_tokens` output per response.
3. Cache canonical FAQ/substitution answers per `(recipe_id, step_id, locale)` where safe.
4. Automatically fall back to static Cheferino/Cheferina curated tips if the quota or timeout threshold is reached—never failing the user's cooking session.

---

## 4. Known Inevitable One-Time / External Costs (Transparent Tracking)

- **Google Play Console Developer Registration (`CHEF-023`):** Google charges a standard one-time registration fee (`$25 USD` historically) to publish on Google Play. Not required until `CHEF-023`.
- **Custom Domain (Optional, `CHEF-022`):** Optional annual domain cost if a custom Web domain is desired instead of a platform subdomain during early MVP testing.
- **Future iOS Expansion (Post-MVP):** Apple Developer Program requires an annual fee (`$99 USD/year`) and macOS build access; therefore iOS is intentionally deferred until Android/Web validation justifies it.

---

## 5. Cost Drivers to Watch

| Driver | Why | Response |
|---|---|---|
| Images | About 2.4 GB in storage, and traffic for each user ([estimate](./product/MEDIA_MANAGEMENT.md#6-cost)) | Small renditions, long caching |
| Always-on backend | Turn expiration and notifications suffer if free hosting sleeps | Check deadlines on access; decide hosting in `CHEF-022` |
| Email | Recovery and verification | Use a free tier first, with limits |
| Generative AI | Cost per request | Disabled by default, with budgets |
| Human work | Review and translation of content | Measure the time per recipe in the alpha |

**Premium assumptions, not approved prices:** 2.99 EUR a month or 24.99 EUR a year, before store fees and taxes. At 50 AI requests a day, one Premium user could cost more than they pay. Check real provider prices before offering that quota.
