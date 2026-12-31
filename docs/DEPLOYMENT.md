# Deployment, CI/CD & Release Architecture

**Implementation Status:** CI/CD and release strategy documented in `CHEF-002`. Local Docker Compose lands in `CHEF-008`, Android packaging in `CHEF-021`, hosting automation in `CHEF-022`, and Google Play release preparation in `CHEF-023`.

---

## 1. Environment Promotion Model

| Environment | Purpose | Database | AI Assistant Default |
|---|---|---|---|
| **Local (`local`)** | Developer workstation (`localhost`) | Docker Compose PostgreSQL 18 (`5433:5432`) | Disabled (`AI_ASSISTANT_ENABLED=false`, static mode) |
| **CI (`test`)** | Automated pull-request & push validation in GitHub Actions | Ephemeral Testcontainers PostgreSQL 18 | Disabled + mocked adapter tests |
| **Staging / Preview (Planned)** | Pre-release verification for Web & Android test builds | Managed/containerized PostgreSQL free/low-cost tier | Disabled or strict low-quota sandbox |
| **Production (Planned)** | Public Web app + Backend API serving Android & Web clients | Managed/self-hosted PostgreSQL with automated backups | Optional, strictly quota-capped |

> **Portability & Honesty Note:** No cloud accounts, domains, or production URLs exist yet. Concrete hosting providers will be selected before `CHEF-022` based on the initial zero-recurring-cost target ([COST_MANAGEMENT.md](./COST_MANAGEMENT.md)).

---

## 2. Planned GitHub Actions CI Pipeline (`.github/workflows/`)

To be implemented incrementally starting in `CHEF-006`/`CHEF-007`:
1. **Secret & Hygiene Check:** Verify no `.env` files, private keys, or hardcoded tokens are committed; validate JSON/Markdown formatting.
2. **Backend Job (`ubuntu-latest`, Java 21):** Execute `./mvnw -B verify` (compilation, unit tests, Flyway + Testcontainers PostgreSQL 18 integration tests).
3. **Frontend Job (`ubuntu-latest`, Node 24 LTS):** Execute `npm ci`, lint, i18n key-parity check, unit tests, and production Web bundle build (`ng build chef-app` and `ng build chef-backoffice`, released separately), and a check that the player bundle contains no administrative code.
4. **Android Build Check (`CHEF-021`+):** Sync Capacitor web assets (`npx cap sync android`) and assemble debug APK/AAB via Android Gradle Wrapper (`./gradlew assembleDebug`).

---

## 3. Android Packaging & Google Play Preparation (`CHEF-021`, `CHEF-023`)

- **Packaging Format:** Signed **Android App Bundle (`.aab`)** targeting current Google Play API level requirements (minimum SDK API 26+ per Capacitor 9).
- **Signing Key Security:** Release `.jks`/keystore files and passwords are **never** stored in the repository; they remain offline with the project owner or injected via encrypted CI secrets when automated release builds are configured.
- **Asset Bundling:** Core UI shell, fonts, icons, and mascot illustrations ship inside the Capacitor bundle to minimize cold-start latency and bandwidth costs, while recipes/quizzes/progress require backend connectivity over `/api/v1`. Offline recipe access is a future enhancement.
