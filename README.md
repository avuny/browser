# Avuny Browser

A lightweight Expo mobile browser built around genuinely separate browser profiles and persistent website sessions.

## Product documentation

- [Product specification](docs/spec.md)
- [Progress tracker](docs/progress.md)
- [Architecture and module ownership](docs/architecture/modules.md)
- [Implementation plan](docs/implementation/plan.md)
- [Slice specifications](docs/implementation/slices.md)
- [Agent contribution rules](AGENTS.md)

## Product direction

Version 1 is a local-first multi-profile browser for Android and iOS. Each profile owns an isolated native website-data store, and its tabs, bookmarks, history, and preferences are scoped to that profile.

## Technology direction

- Expo + React Native + TypeScript
- Uniwind + React Native Reusables
- Native WebView engines
- Drizzle ORM + Expo SQLite
- EAS development and production builds
- RevenueCat subscriptions and AdMob advertising in later slices

The repository currently contains the product plan only. Implementation starts with S01 after the plan is accepted and compatibility checks are completed.

Read AGENTS.md before making changes. Every implementation PR must reference its GitHub issue and slice ID, preserve a buildable browser, and stay within the assigned module ownership.
