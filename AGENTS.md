# Agent contribution rules

These rules apply to every human and automated contributor working in avuny/browser.

## Required reading

Before starting an issue, read:

1. docs/spec.md
2. docs/architecture/modules.md
3. docs/implementation/plan.md
4. docs/implementation/slices.md
5. docs/progress.md
6. This file

The GitHub issue is the execution ticket. The slice specification is the acceptance authority. If an issue and a document conflict, stop and ask the integrator to reconcile them before implementation.

## Delivery principle

**Every merged slice leaves the application as a working browser.**

A slice is not complete because its package compiles in isolation. Its PR must demonstrate that the integrated app installs, launches, loads an HTTPS website, and retains the previously working browser behavior. The slice's new acceptance criteria must also pass.

Do not merge scaffolding that breaks app startup, native builds, browser loading, profile isolation, or persisted data.

## Branch and PR rules

- Work from one GitHub issue and one slice ID at a time.
- Use a dedicated branch named feat/<issue-number>-<short-description>.
- Open a PR against the current integration branch (initially main).
- Reference the issue with Fixes #N or Closes #N only when the PR actually completes it.
- Include the slice ID, release version, scope, tests, platform build evidence, screenshots for UI changes, and remaining limitations in the PR body.
- Do not combine unrelated slices in one PR.
- Do not force-push shared branches.
- Rebase/update from the current base before final review.
- Do not merge your own PR unless explicitly authorized.

## Parallel ownership and conflict prevention

The ownership boundaries in docs/architecture/modules.md are real boundaries.

- Feature agents own only their assigned feature directory.
- Browser-engine agents own the engine facade/native platform adapter paths assigned to their issue.
- The data agent owns Drizzle schema, migrations, database bootstrap, and repository implementations.
- The design-system agent owns reusable UI primitives, tokens, and component documentation.
- QA owns tests and CI additions specifically assigned to it.
- The integrator owns shared app composition, package manifests, lockfiles, Expo configuration, EAS configuration, root providers, and cross-module wiring.

Do not edit files owned by another module because a local change would be convenient. If a change crosses an ownership boundary, document the required contract change in the issue or a focused PR and coordinate with the owner first.

Only the integrator may change package.json, pnpm-lock.yaml, app.json/app.config.ts, eas.json, the root Expo Router layout, shared provider registration, and release version metadata while multiple agents are active. Agents request dependencies/configuration changes in their issue/PR notes instead of racing on shared files.

Do not have two agents edit the same migration, schema file, public contract, or root composition file concurrently. New schema changes must be coordinated through the data owner and delivered as additive Drizzle migrations.

## Contract-first development

- Consume public interfaces from module contracts; do not reach into another module's private implementation.
- Keep UI components independent from native WebView implementation details.
- Keep browser-owned structured metadata behind Drizzle repositories.
- Keep website cookies, cache, web storage, service workers, and other website data in the native browser engine. Do not copy or simulate website storage in SQLite.
- Monetization checks go through the shared entitlement contract. Do not scatter RevenueCat calls or hard-coded Pro checks through feature screens.
- Ad rendering goes through the shared ads contract. Never inject ads into website content.
- Avoid circular dependencies.
- Use strict TypeScript. Do not introduce any, unsafe casts, or untyped bridge payloads without an issue-approved reason.

## Database rules

- Drizzle ORM is the required ORM for app-owned structured data.
- Use Expo SQLite with the Drizzle Expo SQLite driver.
- Define schema in TypeScript and generate versioned SQL migrations with drizzle-kit.
- Do not use a second ORM or parallel hand-maintained persistence layer.
- Use repositories for feature access; screens must not issue database queries directly.
- Add indexes and foreign keys for profile-scoped records.
- Every profile-scoped query must require a profile ID.
- Never store passwords, website cookies, session tokens, or raw website storage in the app database.
- Test migrations from an empty database and from the previous released schema.

## Browser isolation and safety

- Never use the default shared WebView data store for a named profile.
- Never claim profile isolation unless the platform capability check succeeds and isolation acceptance tests pass.
- An unsupported Android WebView must not silently fall back to the shared default profile. Keep normal browsing available, but clearly disable additional isolated profiles and explain the requirement.
- A WebView's profile/data store is fixed when the native WebView is created. Remount it when switching profile context; do not attempt to mutate a mounted WebView into another profile.
- All tabs in one profile share that profile's website data store. Different profiles never share it.
- Do not put URLs, page titles, search queries, or browsing history into analytics, logs, crash breadcrumbs, or ad targeting.

## Slice acceptance and release discipline

Every slice must:

1. Link to its issue and slice specification.
2. State exact changed modules and files.
3. Keep the app browser usable.
4. Pass formatting, lint, TypeScript, unit tests, and relevant integration tests.
5. Pass an Expo export/bundle check.
6. Pass Android and iOS development-build checks when shared/native code is touched; platform-specific slices must at least keep the other platform compiling.
7. Include device/emulator evidence for user-visible behavior.
8. Update docs/progress.md with evidence and known limitations.
9. Increment the application version according to docs/implementation/plan.md when accepted for integration.

Use semantic versioning. A feature milestone increments the minor version; a compatible bug fix increments the patch version. Breaking changes are not permitted within Version 1 without explicit approval. A version number is not a substitute for test evidence.

## Product scope discipline

Do not add a custom backend, user account system, cloud sync, browser extensions, or unplanned browser features to Version 1. Do not add features because a library exposes them. Raise a proposal issue first.

## Progress reporting

For each issue, report status and slice ID, what changed, how the working browser was verified, platforms tested, tests/builds run, unresolved risks, and the next dependency/handoff.

Keep docs/progress.md current after every integrated slice. Do not mark a slice complete based only on an open PR.
