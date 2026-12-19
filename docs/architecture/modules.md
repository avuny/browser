# Architecture — Modules and Ownership

## 1. Architecture overview

The application is a local-first Expo app. The UI talks to feature services and repositories through contracts. The browser engine is a native boundary. Drizzle is the only ORM for app-owned structured data.

The core data boundary is:

- **Native WebView stores:** website cookies, website storage, caches, service workers, and site permissions.
- **Drizzle + Expo SQLite:** profiles, tabs, bookmarks, history, preferences, and app-owned metadata.
- **External managed services:** RevenueCat for purchases/entitlements and AdMob/UMP for ads/consent.
- **No Avuny backend in Version 1.**

Do not merge these responsibilities.

## 2. Proposed repository layout

The exact scaffold may be adjusted in S01, but ownership boundaries must remain recognizable.

| Path | Module | Primary owner |
|---|---|---|
| app/ | Expo Router routes and thin screen composition | Integrator |
| src/components/ui/ | React Native Reusables components | Design-system agent |
| src/theme/ | Uniwind tokens, themes, global styles | Design-system agent |
| src/features/browser/ | Browser screen, address bar, toolbar, loading/error UI | Browser-UI agent |
| src/features/profiles/ | Profile selector, CRUD flows, profile presentation | Profile agent |
| src/features/tabs/ | Tab switcher and tab UI | Tabs agent |
| src/features/bookmarks/ | Bookmark UI and use cases | Organization-data agent |
| src/features/history/ | History UI and use cases | Organization-data agent |
| src/features/settings/ | Browser and profile settings screens | Settings agent |
| src/features/monetization/ | Paywall and subscription UX | Monetization agent |
| src/modules/browser-engine/ | Browser engine contracts and JS facade | Browser-engine lead |
| modules/browser-engine/android/ | Android native profile adapter | Android engine agent |
| modules/browser-engine/ios/ | iOS WKWebView/data-store adapter | iOS engine agent |
| src/db/schema/ | Drizzle schema definitions | Data agent |
| src/db/repositories/ | Typed Drizzle repositories | Data agent |
| src/db/ | SQLite client, migrations bootstrap, DB types | Data agent |
| drizzle/ | Generated migration SQL and snapshots | Data agent |
| src/modules/monetization/ | Subscription and ads contracts/adapters | Monetization agent |
| tests/ | Unit, integration, and end-to-end tests | QA agent / feature owner |
| .github/workflows/ | CI workflows | QA/integrator |
| app.config.ts, eas.json, package.json, pnpm-lock.yaml | Shared native/build/dependency configuration | Integrator only |

If the final Expo scaffold requires a different path, record the change here before parallel implementation begins.

## 3. Module responsibilities

### App shell

Owns app startup, routing, providers, global error boundaries, and composition of feature screens. It stays thin. It must not contain SQL queries, native WebView implementation, purchase SDK logic, or ad SDK calls.

### Design system

Uniwind supplies styling. React Native Reusables supplies accessible, reusable primitives. The design system owns tokens, buttons, inputs, sheets, dialogs, menus, cards, typography, and reusable browser chrome primitives.

Feature screens compose these components rather than duplicating controls.

### Browser feature

Owns address/search input, navigation controls, loading state, current page title/URL, browser errors, and the main browser screen. It consumes BrowserEngine and tab/profile services through contracts.

### Browser engine

Owns a typed cross-platform facade and platform-specific implementations. It creates a WebView in a selected profile context, reports navigation/loading events, checks isolation capability, and removes native profile stores.

The facade exposes capability status. It must not silently use the default shared data store for a named profile.

Suggested public concepts:

- BrowserEngineCapabilities
- BrowserProfileContext
- BrowserWebView
- createProfileStore(profileId)
- removeProfileStore(profileId)
- getCapabilities()
- BrowserNavigationState
- BrowserEngineError

The profile ID and native storage ID are immutable for a mounted WebView. Remount to change profile.

### Profiles

Owns profile domain rules, default profile creation, profile selection, profile count limits, create/rename/delete use cases, and profile-specific app settings. It does not implement native cookies or website data.

### Local data

Owns SQLite connection lifecycle, Drizzle schema, migrations, repositories, indexes, foreign keys, and transaction boundaries. Feature code must not import the Drizzle client directly.

All profile-owned repositories require profileId in their public methods.

### Tabs

Owns tabs and ordering. A tab belongs to exactly one profile. It stores last committed URL/title and restoration metadata. It does not own cookies or native session state.

### Bookmarks and history

Owns profile-scoped bookmark/history repositories and screens. It must never submit URLs or history records to external services.

### Privacy and permissions

Owns browser permission UI, URL scheme validation, clear-data workflows, and safe external app handoff. Native permission prompts must be deliberate and user initiated.

### Monetization

Owns SubscriptionService, EntitlementService, AdsService, paywall screens, purchase restoration, and app-owned ad placements. Other features consume a stable capability result, not RevenueCat or AdMob SDK types.

## 4. Cross-module contracts

Publish contracts in a dedicated shared contracts path or at the owning module's public entry point. Do not allow each agent to invent parallel APIs.

### Profile contract

- Profile identity is a stable UUID.
- Profile metadata is stored through ProfileRepository.
- ProfileService owns default profile and Free/Pro profile-count rules.
- BrowserEngine maps a profile UUID to one native persistent data store.
- UI consumes ProfileService and does not call SQLite or native modules directly.

### Browser engine contract

- getCapabilities() reports platform, isolated-profile support, and reason when unsupported.
- prepareProfile(profileId) creates or opens the persistent native data store.
- removeProfile(profileId) disposes/removes the data store after all WebViews using it are released.
- BrowserWebView props include profileId, tabId, initialUrl, and typed navigation callbacks.
- All tabs with the same profileId use the same website-data store.

The native storage identity is stable across app relaunches. Do not use a profile display name as the storage key.

### Local database contract

- Initialize the database and complete migrations before feature repositories are used.
- Repositories return domain-shaped data, not raw Drizzle query objects.
- A profile ID is mandatory for profile-owned operations.
- Schema changes are additive migrations.
- Deleting a profile follows an explicit lifecycle so native data and SQLite rows are not left inconsistent.

### Monetization contract

- Entitlement ID: pro.
- Features ask EntitlementService whether the current user has Pro.
- SubscriptionService handles purchase, restore, and current entitlement refresh.
- Offline or SDK error states do not crash or block the browser.
- Expiry never deletes existing user data.

### Ads contract

- AdsService exposes consent readiness and whether app ads may be requested.
- Ad components are mounted only in approved app-owned placements.
- No website content or browsing metadata is passed to the ads module.

## 5. Data ownership

| Data | Owner | Storage |
|---|---|---|
| Website cookies | Native engine | Per-profile WebView store |
| Website local/session storage | Native engine | Per-profile WebView store |
| Website cache and service workers | Native engine | Per-profile WebView store |
| Profile identity/name/icon/color | Profiles + Drizzle | Expo SQLite |
| Native profile storage UUID | Profiles + Drizzle | Expo SQLite |
| Tab records and last URL | Tabs + Drizzle | Expo SQLite |
| Bookmark records | Bookmarks + Drizzle | Expo SQLite |
| Browsing history | History + Drizzle | Expo SQLite |
| Profile preferences | Settings + Drizzle | Expo SQLite |
| Purchase state | RevenueCat SDK/entitlement | RevenueCat + cached SDK state |
| Consent state | UMP/ads SDK | SDK-managed platform storage |

## 6. Parallel work protocol

### Safe parallel lanes

After required contracts are merged, these paths can be developed independently:

- Android browser adapter: modules/browser-engine/android/
- iOS browser adapter: modules/browser-engine/ios/
- Design system: src/components/ui/ and src/theme/
- Drizzle data layer: src/db/ and drizzle/
- Browser UI: src/features/browser/
- Profile UI: src/features/profiles/
- Tabs UI/use cases: src/features/tabs/
- Monetization adapters: src/modules/monetization/ and src/features/monetization/

### Shared files that must not be edited concurrently

The integrator exclusively owns:

- package.json and pnpm-lock.yaml
- app.json/app.config.ts
- eas.json
- app/_layout.tsx and root route composition
- global provider registration
- release version files and release workflow configuration

Agents request changes to those files in their issue or PR notes. The integrator batches the changes into a dedicated integration PR.

### Dependency rule

Do not start implementation before its predecessor contract is merged or explicitly pinned to a reviewed base commit. Parallel issues may proceed only when contracts and file ownership do not overlap.

## 7. Integration model

Each PR must be independently reviewable and leave the browser functional. The integrator merges completed slices in dependency order, resolves root configuration changes, updates the app version, and runs the full smoke suite.

A failed slice blocks only its dependants. Unrelated slices in other ownership lanes continue when their contracts are stable.
