---
applyTo: "frontend/**"
---

# Frontend Coding Instructions

Authoritative specification: [docs/FRONTEND.md](../../docs/FRONTEND.md), [docs/DESIGN_SYSTEM.md](../../docs/DESIGN_SYSTEM.md), and [docs/INTERNATIONALIZATION.md](../../docs/INTERNATIONALIZATION.md).

## Core Architecture & Stack
- Target **Angular 22**, compatible **TypeScript** (`>=6.0 <6.1` — never blindly install `typescript@latest`), **Ionic 9**, **Capacitor 9**, and **SCSS**.
- Do **not** introduce Nx or legacy `NgModule` architectures.
- Organize code **by feature** (`features/<domain>`, `core/`, `shared/`, `ui/`), using **lazy-loaded routes** for feature entry points.

## Component & State Rules
- Use **Standalone Components** exclusively.
- Use modern Angular built-in control flow (`@if`, `@for` with mandatory `track`, `@switch`); never use `*ngIf`, `*ngFor`, or `*ngSwitch` in new code.
- Prefer **Angular Signals** (`signal`, `computed`, `input`, `output`) for UI/component state and **RxJS** where asynchronous streams, HTTP orchestration, or cancellation semantics warrant it.
- Use **Reactive Forms** with typed form controls for structured user input.
- Separate **smart/container** orchestration from **reusable presentational** components; keep business logic, calculations, and quiz/score evaluation out of templates.

## Type Safety, Error Handling & Dependencies
- Enforce strict TypeScript (`strict: true`, `noImplicitOverride`, `strictTemplates`).
- Avoid `any` unless interacting with an untyped external boundary and explicitly justified in code.
- Route HTTP errors, offline states, and unexpected failures through centralized interceptors and user-friendly localized notifications.
- Do not add third-party packages when Angular, Ionic, Capacitor, or Web platform APIs suffice.

## UI, Localization & Accessibility
- **Zero hardcoded user-facing strings**: every label, message, and ARIA description must use translation keys defined for **Italian (`it`)** and **English (`en`)**.
- Build **mobile-first** layouts targeting Android viewports first while scaling cleanly to responsive Web breakpoints.
- Consume shared **SCSS/CSS design tokens** from the design system; never scatter ad-hoc hex colors or magic spacing values.
- Maintain WCAG AA contrast, keyboard navigation on Web, semantic roles, and touch targets >= 44x44 CSS px.
- Never embed API keys, AI provider credentials, or authoritative quiz answers/scoring rules in client bundles.
