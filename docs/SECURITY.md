# Security Architecture & Standards

**Implementation Status:** Security controls and policies defined in `CHEF-002`. Runtime enforcement starts in `CHEF-006` (baseline security headers/CORS) and `CHEF-009` (Authentication).

---

## 1. Authentication & Session Security (`CHEF-009`)

1. **Password Hashing:** Hash registered user passwords exclusively with **Argon2id** or **BCrypt** (cost >= 12) via Spring Security `PasswordEncoder`. Never log raw passwords or reset tokens.
2. **Token Strategy (Proposed for `CHEF-009`):**
   - Short-lived stateless **JWT Access Tokens** (~15 minutes) paired with rotating, revocable **Refresh Tokens** hashed in PostgreSQL.
   - On Web: `HttpOnly`, `Secure`, `SameSite=Lax/Strict` cookie option or memory-scoped token strategy evaluated during `CHEF-009`.
   - On Android (Capacitor): Store refresh credentials in OS-backed encrypted storage (Android Keystore via secure Capacitor storage plugin), never in plaintext `localStorage` if avoidable.
3. **Guest Session Isolation & Safe Migration:**
   - Guest accounts receive a cryptographically random, server-issued opaque/JWT guest credential.
   - Registration upgrades the guest account in place (`ADR-016`): it validates the guest token, runs in one transaction, and revokes guest sessions so the progress cannot be reused in another account. See [USER_PROFILES.md](./product/USER_PROFILES.md).
4. **Password Recovery:** Time-bound, single-use, cryptographically random reset tokens stored hashed in the database; responses never reveal whether an email address is registered (enumeration prevention).

---

## 2. Game & Competitive Anti-Cheat Controls

1. **Zero Client Trust:** Correct quiz answers and explanations are **never** included in the question delivery payload (`POST /api/v1/quiz-sessions` returns prompts and options only). Explanations are returned only *after* the server records the user's answer.
2. **Server-Side Scoring & Timers:** XP calculations, streak eligibility, recipe unlocking, and 1v1 rating updates run exclusively on the backend using server UTC timestamps.
3. **Replay & Duplicate Submission Protection:** Idempotency keys (`Idempotency-Key` + `(user_id, session_id, question_id)` unique constraints) guarantee that retrying or scripting duplicate HTTP requests cannot award duplicate XP or submit multiple answers to the same turn.

---

## 3. API, Transport & AI Provider Protection

1. **Secrets Hygiene:** Zero secrets, signing keys, database passwords, or AI keys in Git. `.gitignore` excludes `.env` and `.env.*` (except `.env.example`). CI workflows must include secret-scanning checks.
2. **AI Key & Prompt-Injection Defense:**
   - AI provider keys exist only in backend environment variables (`AI_API_KEY`).
   - User questions to Cheferino/Cheferina are length-capped, rate-limited per user/IP, wrapped in strict system-role boundaries, and never granted tool/database write privileges ([AI_ASSISTANT.md](./AI_ASSISTANT.md)).
3. **CORS & Security Headers:** Explicit origin allowlist configured via `CORS_ALLOWED_ORIGINS` (never wildcard `*` with credentials), strict Content-Security-Policy (CSP), `X-Content-Type-Options: nosniff`, and HTTPS/TLS enforcement in non-local environments.
4. **Rate Limiting:** Apply bucketed rate limits on `/auth/*` (login, registration, password recovery), matchmaking, and `/assistant/ask` endpoints to mitigate brute-force and resource exhaustion.

---

## 4. Authorization

- The backend checks every request: authentication, permission, then resource rules. The matrix is in [ROLE_PERMISSION_MATRIX.md](./admin/ROLE_PERMISSION_MATRIX.md).
- Access to another user's resource returns `404`, so its existence is not revealed.
- Guests are isolated: they reach only their own data and the public catalog.
- Locked recipes use a separate response without restricted fields ([RECIPE_BOOK.md](./product/RECIPE_BOOK.md#3-locked-recipes)).
- Administrative requirements and first administrator setup are in [BACKOFFICE.md](./admin/BACKOFFICE.md#4-security-requirements). Upload rules are in [MEDIA_MANAGEMENT.md](./product/MEDIA_MANAGEMENT.md#3-upload) and [BULK_IMPORT.md](./admin/BULK_IMPORT.md#6-security).

## 5. Consistency

Idempotency, lock order, and atomic rewards are in [DATA_FLOWS.md](./architecture/DATA_FLOWS.md). Concurrency tests are required for rewards, purchases, matches, and account upgrades.

## 6. Data Classes and Retention (Proposed)

| Class | Examples | Handling | Retention |
|---|---|---|---|
| Public | Username, title, division | Visible according to privacy settings | Until deletion |
| Private | Email, progress, notes, shopping list | Only the user; staff only when necessary, and audited | Until deletion |
| Sensitive | Declared allergies, some dietary preferences | Optional, separate consent, never in logs or analytics | Until removed by the user |
| Security | Password hashes, tokens, reset requests | Never displayed or exported | Until expiry |
| AI conversations | Questions and answers | Private, user can delete | 30 days |
| Audit | Staff actions | Append-only, redacted | 2 years, to be verified |
| Guests | All guest data | Isolated | 90 days of inactivity |

After deletion, matches and audit entries keep an anonymous reference. Backups expire on their normal schedule.

## 7. Topics for Specialist Review

**This project does not claim legal compliance.** Before the public beta, a specialist must review:

- Privacy law: legal bases, notices, data export and deletion, retention periods.
- Health-related data, because allergies can fall into a special category.
- Minimum age and protection of minors.
- Food information: allergens, nutrition, and disclaimers.
- AI transparency and provider contracts.
- Trademarks, image rights, and licenses.
- Store rules, and consumer rules if Premium is introduced.
- Accessibility obligations.
