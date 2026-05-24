# Architecture

Smoke Tracker is organized as a private multi-repository product system.

## System Shape

```text
Private workspace
├── mobile app shell           # Product composition and native app integration
├── localization package       # Locale data, validation, and packaging
├── gamification core          # Shared game/reward contracts and UI foundations
├── embedded game package      # Mini-game implementation
├── embedded game package      # Mini-game implementation
└── embedded game package      # Mini-game implementation
```

## Main App Responsibilities

- App startup, routing, layout, onboarding, settings, and modals.
- Smoke item management, logging, targets, analytics, and health milestones.
- Local state persistence and data migrations.
- Backup and restore flows.
- Native Android widget and notification bridges.
- Release and screenshot workflows.

## Package Boundaries

- Localization is packaged separately so strings can be validated, packed, and consumed consistently.
- Gamification foundations are isolated from product logging logic.
- Games are developed as independent packages and mounted inside the app experience.

Implementation details remain private.

## Frontend Organization

- `app`: application wiring, layout, routing, initialization, and modal rendering.
- `features`: user-facing product surfaces such as home, logs, targets, analytics, items, onboarding, and games.
- `domain`: state stores, business rules, migrations, backup types, goals, medals, settings, and smoke-tracking logic.
- `infra`: native plugins, external services, task handlers, update flows, notifications, analytics, and backup providers.
- `shared`: reusable UI, hooks, date/time utilities, layout helpers, and cross-feature components.

## Native Layer

The Android layer supports home screen widgets, persistent notifications, app update flows, edge-to-edge layout handling, and widget preview tooling.

Production configuration and native source are intentionally excluded from this public repository.
