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
   - Migrating guest progress into a newly registered user (`POST /api/v1/auth/migrate-guest`) validates ownership of the guest token, executes atomically inside a single database transaction, and invalidates the guest token upon completion so it cannot be replayed into multiple accounts.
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
