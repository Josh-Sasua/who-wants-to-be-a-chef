# Frontend Architecture & Development Standards

**Implementation Status:** Standards established in `CHEF-002`. Workspace bootstrap is scheduled for `CHEF-007` (`frontend/` currently contains only `.gitkeep`).

---

## 1. Preliminary Technology Targets

- **Framework:** Angular 22 (Standalone API, Signals, modern control flow)
- **Language:** TypeScript (`>=6.0.0 <6.1.0`, matching Angular 22's exact peer range — never install `typescript@latest` blindly)
- **UI & Mobile Adaptation:** Ionic 9 (`@ionic/angular/standalone`) + SCSS
- **Native Runtime Bridge:** Capacitor 9 (Android target deferred to `CHEF-021`; iOS future)
- **Forms & Async:** Angular Typed Reactive Forms; Signals for synchronous/derived state and RxJS (`HttpClient`, `switchMap`, cancellation, debounced search) where reactive streams excel
- **Workspace Tooling:** Standard Angular CLI (`@angular/cli` installed **project-locally**); **no Nx** (`ADR-001`)

> **Pre-Bootstrap Verification (`CHEF-007`):** Confirm project-scoped Node.js `>=24.15.0` availability and verify exact peer-dependency compatibility between `@angular/core@22`, `@ionic/angular@9`, and `@capacitor/core@9` before running `npm.cmd install`. See [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md).

---

## 2. Planned Directory Layout (`frontend/src/app/`)

```text
frontend/src/app/
├── core/                  # Auth state, HTTP interceptors, error handler, locale service, platform service
├── shared/                # Stateless pipes, directives, shared TypeScript domain DTO types
├── ui/                    # Reusable presentational components consuming design tokens
└── features/              # Lazy-loaded feature slices
    ├── auth/
    ├── world-map/
    ├── learning/
    ├── quiz/
    ├── recipes/
    ├── multiplayer/
    ├── leaderboards/
    ├── profile/
    └── chef-assistant/
```

---

## 3. Mandatory Coding Standards (Confirmed)

1. **Standalone Components Only:** Every component, directive, and pipe uses `standalone: true` (default in modern Angular). Do not introduce `NgModule` declarations.
2. **Modern Control Flow Only:** Use `@if`, `@else`, `@for (...; track item.id)`, and `@switch` exclusively. Legacy `*ngIf`, `*ngFor`, and `*ngSwitch` are prohibited in new code.
3. **Strict TypeScript:** Enable `strict: true`, `noImplicitOverride: true`, `noPropertyAccessFromIndexSignature: true`, and `strictTemplates: true`. Avoid `any` unless wrapping an untyped external boundary with an explicit inline justification and runtime type guard.
4. **Explicit Inputs, Outputs & Change Detection:** Prefer signal-based `input()`, `input.required()`, `output()`, and `ChangeDetectionStrategy.OnPush` on all components.
5. **Smart vs. Presentational Separation:**
   - **Feature/Container components** coordinate route state, facade/store signals, and API triggers.
   - **Presentational (`ui/`) components** receive data exclusively via `input()` and emit user intent via `output()`.
6. **Zero Business Logic in Templates:** Templates bind to pre-computed Signals or formatted properties; never place complex conditionals, portion-scaling math, or sorting expressions inline in HTML.
7. **Lazy-Loaded Routing:** Every top-level feature slice is loaded lazily via `loadChildren` or `loadComponent` to keep initial Web and Android WebView startup fast.
8. **Centralized Error Handling:** Functional HTTP interceptors normalize RFC 9457 `ProblemDetail` payloads ([API.md](./API.md)), handle token refresh/guest recovery, and surface localized non-blocking feedback without scattered `console.error` handling.
9. **Mandatory Localization:** Zero hardcoded user-facing strings in templates or TypeScript. Every string resolves through the i18n layer in both **Italian (`it`)** and **English (`en`)** ([INTERNATIONALIZATION.md](./INTERNATIONALIZATION.md)).
10. **Mobile-First, Token-Driven & Accessible UI:** Author styles mobile-first using SCSS variables/CSS custom properties from [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md), honoring safe-area insets on Android and full keyboard/screen-reader accessibility on Web.
11. **Dependency Discipline:** Do not introduce third-party UI kits, state libraries, or utility packages when Angular Signals, Ionic standalone components, or native Web APIs solve the problem cleanly.
