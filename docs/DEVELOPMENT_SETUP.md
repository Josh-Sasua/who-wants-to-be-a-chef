# Portable Development Environment Setup

**Implementation Status:** Verified baseline documented from `CHEF-001` assessment and owner-confirmed environment constraints (`ADR-004`, `ADR-005`). No dependencies or containers have been installed/started yet.

---

## 1. Core Portability & Non-Intrusion Principles (Confirmed)

This repository is designed to be cloned and worked on across **any Windows, macOS, or Linux machine** without polluting global system state or breaking other projects on the same workstation:

1. **Never modify the globally active Node.js version** on shared/multi-project workstations.
2. **Never modify global `JAVA_HOME` or global `PATH`.**
3. **Never modify system/user PowerShell Execution Policy.**
4. **Never rely on globally installed Angular CLI, Ionic CLI, Capacitor CLI, TypeScript, or Maven.**
5. **Configure Git identity (`user.name`, `user.email`) locally per repository** during `CHEF-003`, never mutating global `~/.gitconfig`.
6. **Keep machine-specific IDE/path overrides untracked** (`.vscode/settings.json` and `.env` are gitignored; only portable templates [`.vscode/extensions.json`](../.vscode/extensions.json) and [`.env.example`](../.env.example) are tracked).

---

## 2. Required Toolchain Per Phase

| Tool | Target Version | Needed Starting In | Project-Scoped Resolution Strategy |
|---|---|---|---|
| **Git** | `>= 2.40` | `CHEF-003` | Standard Git CLI + Git Credential Manager; repo-local `git config --local`. |
| **JDK** | **Java 21 LTS** (`javac` included) | `CHEF-006` | Set `JAVA_HOME` per-terminal session or in untracked `.vscode/settings.json` (`java.jdt.ls.java.home` / terminal env) pointing to a local JDK 21 directory; build via `./mvnw` / `mvnw.cmd`. |
| **Maven** | Managed via **Maven Wrapper** (`3.9+`) | `CHEF-006` | Committed `backend/mvnw` & `backend/mvnw.cmd` — no global Maven needed. |
| **Node.js & npm** | **Node 24 LTS (`>= 24.15.0`)** | `CHEF-007` | Pin target in `.nvmrc` / `package.json#engines`. On machines whose global Node must remain on an older version, prepend a portable/unpacked Node 24 LTS directory to the **project terminal session `PATH`** (or untracked `.vscode/settings.json` `terminal.integrated.env.*`) without running global `nvm use`. |
| **Docker & Compose** | Docker Desktop / Engine + Compose v2+ | `CHEF-008` (and `CHEF-006` Testcontainers) | Run `docker compose` against `infra/compose.yaml` using `.env`. |
| **Android Studio & SDK** | Android Studio (`2026.1+`), SDK API `26+` | `CHEF-021` (**Deferred**) | Not required during Web/Backend/Gameplay development (`CHEF-002`–`CHEF-020`). |

---

## 3. Windows Shell & Script Execution Guidance

On Windows machines where PowerShell Execution Policy is `Restricted` (blocking `.ps1` shims such as `npm.ps1` or `npx.ps1`):
- **Option A (Recommended):** Run commands from **Git Bash** (`./mvnw`, `npm`, `npx`). *Note: if `bash` in `PATH` points to WSL rather than Git Bash, launch Git Bash explicitly via VS Code's integrated `"Git Bash"` terminal profile.*
- **Option B (PowerShell-safe):** Invoke `.cmd` entrypoints explicitly: `npm.cmd`, `npx.cmd`, and `.\backend\mvnw.cmd`.

---

## 4. Local Database Port Convention (`5433`)

Many developer machines already run a host PostgreSQL service on port `5432`.
- By default ([`.env.example`](../.env.example)), the project's Docker Compose PostgreSQL 18 container binds **host port `5433` -> container port `5432`**.
- Any developer can override `POSTGRES_PORT` in their local untracked `.env` file without altering tracked repository files.

---

## 5. Multi-Machine Onboarding Sequence (Once Bootstrapped)

1. Clone the repository into a short path without spaces (e.g., `C:\dev\who-wants-to-be-a-chef` on Windows or `~/dev/who-wants-to-be-a-chef` on macOS/Linux) to avoid Windows `MAX_PATH` issues.
2. Set and verify the local Git identity (`git config --local user.name` / `user.email`). If several GitHub accounts are stored on the machine, select one for this repository only: `git config --local credential.https://github.com.username <github-username>`.
3. Copy `.env.example` to `.env` and adjust local-only values if needed.
4. Install recommended VS Code extensions prompted from [`.vscode/extensions.json`](../.vscode/extensions.json).
5. Configure untracked `.vscode/settings.json` (if needed on that machine) to point integrated terminals/Java tooling at local JDK 21 and Node 24 LTS binaries without touching OS-wide settings.

---

## 6. Git Workflow

| Branch | Purpose |
|---|---|
| `main` | Stable releases |
| `develop` | Integration branch |
| `features/CHEF-XXX` | Feature development |
| `fixes/CHEF-XXX` | Bug fixes |
| `releases/X.Y.Z` | Release preparation |

- Use [Conventional Commits](https://www.conventionalcommits.org/) in English, for example `feat(quiz): add answer evaluation` or `docs: update roadmap`.
- Do not force-push or rewrite the history of `main` or `develop`.
