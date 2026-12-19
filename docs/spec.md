# Avuny Browser — Version 1 Product Specification

**Status:** Proposed product authority  
**Target:** Version 1.0.0  
**Platforms:** Android and iOS  
**Product type:** Local-first multi-profile mobile web browser

## 1. Product summary

Avuny Browser is a lightweight mobile browser built around one primary job: let a person keep multiple independent website identities on one device and switch between them without signing out and back in.

A profile is a separate browser context, not simply a visual folder or a different set of bookmarks. Each profile must have its own native website-data store. Signing into the same website in Profile A and Profile B must allow two different accounts to remain signed in independently.

Version 1 should do this job reliably without trying to reproduce every feature of Chrome, Safari, or Firefox.

## 2. Product principles

1. **True isolation over cosmetic profiles.** A profile is not released as isolated until native storage separation is proven.
2. **Local-first.** Profiles, tabs, bookmarks, history, and browser preferences live on the device.
3. **Fast and focused.** Keep the feature set small, the interface predictable, and the browser available without registration.
4. **Working increments.** Every accepted slice leaves a usable browser and increments the integrated app version.
5. **Privacy by design.** Do not upload browsing history, website contents, cookies, or search queries to an Avuny server.
6. **Independent modules.** UI, browser engine, local data, profile management, and monetization communicate through stable contracts.

## 3. Version 1 goals

- Browse normal HTTP and HTTPS websites.
- Enter a URL or search query from one address bar.
- Navigate back, forward, reload, and stop loading.
- Show loading progress and useful error/retry states.
- Create, rename, select, and delete browser profiles.
- Keep profile website sessions separate on Android and iOS.
- Keep tabs, bookmarks, history, and preferences scoped to a profile.
- Restore open tabs and the last active browsing state after app restarts.
- Provide a Free plan and one Pro subscription.
- Show restrained native app advertisements to eligible Free users.
- Ship a stable, accessible, store-ready Android and iOS application.

## 4. Explicit non-goals for Version 1

- Custom application backend or browser account registration.
- Cloud profile synchronization or cloud backup.
- Browser extensions or add-on store.
- Built-in password manager or cross-app credential vault.
- Desktop browser or desktop synchronization.
- AI assistant, AI search, or page summarization.
- Advanced developer tools.
- Reproducing all Chrome/Safari settings and edge cases.
- Advertising injected into websites or modification of website content.

New requirements must be proposed separately and must not silently expand a slice.

## 5. Platforms and browser isolation requirements

### Android

Use AndroidX WebKit's multi-profile WebView capability through a compatible react-native-webview version. The react-native-webview profile prop was added in v17.1.0 and creates an isolated Android profile for cookies, web storage, geolocation permissions, and service workers. The Android Profile API requires AndroidX WebKit 1.9+ and a System WebView implementation that supports MULTI_PROFILE.

The app must check support at runtime. If unsupported:

- normal single-profile browsing must continue to work;
- do not create or expose additional profiles as isolated;
- do not silently fall back to the shared default WebView profile;
- show a clear compatibility explanation and user action to update Android System WebView/Chrome where appropriate.

The profile identifier is assigned when the WebView is created. To switch profiles, dispose/remount the WebView using the target profile identifier. Never try to change a mounted WebView's profile in place.

### iOS

Use a persistent WKWebsiteDataStore identified by a stable UUID for each profile. The UUID is stored in the app's Drizzle database and reused to restore the same data store after relaunch.

Apple introduced multiple persistent WebKit data stores for profiles in iOS 17. The implementation must assign the selected store to WKWebViewConfiguration before creating the WKWebView. The normal react-native-webview component does not expose a general per-instance WKWebsiteDataStore identifier contract; provide a maintained native iOS adapter/patch or custom Expo native view rather than pretending that separate React components are separate sessions.

The proposed minimum iOS deployment target is iOS 17.0 because the persistent profile data-store API is an iOS 17 capability. Confirm exact build availability and implementation behavior during S06.

### Shared browser-engine rules

- Generate a stable UUID for each profile.
- Map profile UUIDs to valid, stable native store identifiers.
- All tabs in one profile use the same website-data store.
- Different profiles use different website-data stores.
- Website cookies, cache/storage, service workers, and website permissions are managed by the native browser engine, not Drizzle.
- The app database stores only Avuny-owned metadata and the native profile identifier.
- Deleting a profile must remove its native website-data store as well as its app-owned records.
- A native cleanup failure must be surfaced and safely retryable.

## 6. Technology stack

| Area | Required choice |
|---|---|
| App runtime | Expo + React Native |
| Language | TypeScript, strict mode |
| Navigation | Expo Router |
| Styling | Uniwind |
| Reusable UI | React Native Reusables |
| Web rendering | react-native-webview plus platform-native profile adapters |
| Structured local data | Drizzle ORM |
| Local database | Expo SQLite |
| Migrations | drizzle-kit generated SQLite migrations |
| Native builds | Expo development builds and EAS Build |
| Purchases | RevenueCat React Native SDK |
| Ads | react-native-google-mobile-ads (AdMob) + Google UMP consent flow |
| Package manager | pnpm |
| Custom server | None in Version 1 |

### Expo compatibility policy

At the time this plan is authored, Expo SDK 59 is the current stable SDK. Use the current stable Expo SDK at implementation bootstrap and pin exact compatible dependency versions in the lockfile.

The critical compatibility exception is react-native-webview: Expo SDK 59's documented bundled/recommended version is older than the v17.1.0 release that introduces Android's profile prop. S01/S04 must prove a compatible Expo + React Native + react-native-webview + AndroidX WebKit combination. Do not downgrade away the profile isolation requirement to make installation easier. If the combination is incompatible, record and approve the alternatives (compatible SDK pin, maintained patch/fork, or custom native view) before product profile UI is enabled.

Use Expo development builds from the beginning. Expo Go is not the delivery environment for native profile adapters, RevenueCat purchases, or AdMob integration.

### UI system

- Use Uniwind as the styling system.
- Use React Native Reusables for accessible, reusable primitives and patterns.
- Add and customize components inside the repository; do not make feature screens depend on remote registry code at runtime.
- Keep design tokens centralized (color, spacing, radius, typography, elevation).
- Support light and dark appearance.
- Browser chrome must remain compact and must not obstruct website content.

## 7. Local data architecture and Drizzle requirements

Drizzle ORM is mandatory for application-owned structured persistence.

Use Expo SQLite as the native SQLite database, drizzle-orm's Expo SQLite driver, drizzle-kit to generate migrations and snapshots, one database bootstrap module, and typed repositories for all feature data access.

All schema changes must be delivered as additive, versioned migrations. Test migration from a clean database and from the previous released schema.

### Initial data model

The precise Drizzle schema belongs to the data slice, but Version 1 needs these logical tables:

**profiles**
- stable UUID primary key
- name
- icon key and color key
- native engine storage identifier
- created/updated/last-used timestamps
- default/active state or equivalent normalized active-profile metadata
- lifecycle state for safe deletion where needed

**tabs**
- stable UUID primary key
- profile_id foreign key
- URL and last known title
- tab order
- active state
- created/updated/last-accessed timestamps

**bookmarks**
- id
- profile_id foreign key
- URL
- title
- created timestamp
- unique constraint preventing duplicate URL entries per profile where appropriate

**history_entries**
- id
- profile_id foreign key
- URL
- title
- visited timestamp
- index for profile and descending visit time

**profile_settings**
- profile_id foreign key
- search engine selection
- homepage/new-tab preference
- browser preferences supported by Version 1

Add other tables only when required by an accepted issue. Prefer explicit columns and normalized tables to untyped JSON blobs.

### Data boundaries

The local database is not a WebView cookie jar. Do not read a website's cookies into SQLite or persist a copied website storage area. Native stores remain the source of truth for website authentication and site data.

Every profile-owned record must be queried and mutated with an explicit profile ID. A profile switch must not expose another profile's history, bookmarks, tabs, or preferences.

## 8. Browser behavior and screens

### Main browser screen

- Address/search bar with URL and query recognition.
- Web content area.
- Back and forward controls.
- Reload/stop control.
- New-tab action.
- Tab switcher entry point.
- Profile switcher entry point.
- Loading progress indicator.
- Browser-owned error state with retry.
- Empty/new-tab state.

### Address and search behavior

- Accept HTTP and HTTPS URLs.
- Normalize bare domains to HTTPS by default.
- Treat ordinary text as a search query.
- Use a configured default search provider; include a small selectable list in browser settings.
- Reject unsafe or unsupported schemes from direct WebView loading.
- Route supported external intents such as mailto/tel through a deliberate OS handoff and user confirmation where appropriate.
- Never execute user-entered javascript:, file:, content:, or arbitrary custom schemes inside the browser.

### Navigation behavior

- Back/forward reflect the active WebView's history.
- Reload and stop loading operate on the active tab.
- The address bar updates after navigation and redirects.
- Loading progress must not remain stuck after an error.
- Open links inside the browser by default unless they require an external app or the product's security policy says otherwise.
- Preserve the active tab URL and browser-owned state across app lifecycle changes.

### Tabs

- Tabs belong to one profile only.
- Switching profiles changes the visible tab collection to the selected profile.
- A tab always uses the native data store belonging to its parent profile.
- Restoring a tab means reopening its last committed URL. The app is not required to serialize the native WebView's entire internal back/forward stack in Version 1.
- Tabs may be restored lazily to control memory usage.

### Profiles

- A fresh install creates one default profile.
- Free supports up to three profiles.
- Pro supports unlimited profiles.
- Profile names, icon, and accent color are app-owned metadata.
- All tabs in a profile share the same native data store.
- Profile switching must wait for the target engine context to be ready before loading.
- Deleting a profile requires confirmation and removes its app data and native website data.
- The final remaining profile cannot be deleted; a replacement/default must exist first.

### Bookmarks and history

- Bookmarks and history are profile-scoped.
- History is local to the device.
- Do not send browsing history or URL data to Avuny, RevenueCat, AdMob, analytics, or a custom service.
- Provide clear-history controls per profile.
- Private browsing is not a Version 1 requirement.

### Permissions and downloads

- Geolocation, camera, microphone, and other native website permissions require an explicit user decision.
- Never auto-grant sensitive permissions.
- External scheme navigation is validated and handed off intentionally.
- Add basic download handling only if it can be implemented and tested without destabilizing the core browser; otherwise defer it as a post-1.0 enhancement.

## 9. Monetization

### Free

- Up to three browser profiles.
- Normal browsing and isolated sessions.
- Tabs, bookmarks, and history.
- Basic profile customization.
- Native app ads in approved app-owned placements.

### Pro

- Unlimited profiles.
- No Avuny app advertisements.
- Restore purchases.
- One monthly and one annual subscription product, with actual price and store product IDs configured in the store dashboards.
- Do not lock or delete user data when a subscription expires.

If a Pro subscriber has more than three profiles and later becomes Free, retain all existing profiles and their data. Allow the user to switch, browse, rename, and delete existing profiles. Prevent creating profiles above the Free limit until entitlement is restored. Never delete profile data automatically because of billing status.

### RevenueCat

Use RevenueCat for StoreKit and Google Play Billing integration and entitlement status. The entitlement identifier is pro. Keep SDK calls behind SubscriptionService/EntitlementService.

The app does not need a custom purchase-validation server for Version 1. RevenueCat supplies the purchase backend. Configure products and entitlements in RevenueCat and the respective app stores. The app must support purchase, restore, loading, cancellation, pending purchase, expired entitlement, and unavailable-network states.

### AdMob and consent

- Use AdMob through a maintained Expo-compatible native integration.
- Use Google UMP where required to collect and refresh consent.
- Do not initialize or request ads until consent status permits it.
- Use test ad units in development and QA.
- Production app IDs and ad unit IDs are configuration, not source-code literals.
- Put ads only in an app-owned new-tab/home surface or another explicitly approved browser UI placement.
- Never overlay advertisements on website content, inject ads into pages, or make ad requests using browsing history, page title, URL, or search terms.
- Pro entitlement suppresses all Avuny app ad placements.
- Missing production ad configuration must fail the release check or safely disable ads; it must not crash normal browsing.

## 10. Backend and account decision

There is no Avuny custom backend in Version 1.

The local app database holds profile metadata and browser organization data. The native engines hold website data. RevenueCat handles subscription infrastructure. AdMob serves ads. No login or account is required to use the browser.

Cloud backup, cross-device sync, account registration, remote config, and server-side support tooling are post-Version-1 proposals and require a new architecture decision.

## 11. Privacy, security, and reliability

- HTTPS is the default for normalized domains.
- Do not downgrade an HTTPS page to HTTP automatically.
- Do not log full URLs, queries, website titles, cookies, or request/response bodies.
- Do not inject application JavaScript into websites except for narrowly documented browser functionality with explicit security review.
- Validate external URL schemes before handing them to the OS.
- Avoid storing secrets or website credentials in the app database.
- Profile deletion removes the native data store and app-owned rows, with recoverable error handling.
- Native engine capability must be tested at runtime and in CI/device tests.
- App should remain usable when RevenueCat or AdMob is unavailable.
- Monetization failures must not block browsing.
- A migration failure must present a recoverable error and must not silently reset user data.

## 12. Version 1 acceptance criteria

Version 1 is releasable only when all are true:

1. Android and iOS production builds install and launch.
2. A user can open, navigate, reload, and search for websites.
3. Multiple profiles are available on supported devices.
4. The same website can hold two different logged-in accounts in two profiles.
5. Profile sessions survive force-close and relaunch.
6. Tabs, bookmarks, history, and preferences do not leak across profiles.
7. Deleting one profile does not erase another profile's data.
8. Android devices lacking native multi-profile support do not silently share sessions.
9. Drizzle migrations work from a clean install and an upgrade.
10. Free profile limit and Pro entitlement behavior pass purchase/expiry/restore tests.
11. Consent is handled before ad requests where required, and Pro users see no Avuny ads.
12. Ads never appear over website content and no browsing history is used for targeting.
13. Core browsing works when monetization services are offline.
14. Accessibility, performance, crash-free smoke tests, and store policy checklists pass.
15. Changelog and version metadata agree on 1.0.0.

## 13. External technical references

- Expo SDK 59: https://expo.dev/sdk/59
- Expo SQLite: https://docs.expo.dev/versions/v59.0.0/sdk/sqlite/
- Drizzle Expo SQLite: https://orm.drizzle.team/docs/sqlite/connect-expo-sqlite
- React Native WebView releases: https://github.com/react-native-webview/react-native-webview/releases
- React Native WebView reference: https://github.com/react-native-webview/react-native-webview/blob/master/docs/Reference.md
- WebKit profiles: https://webkit.org/blog/14423/building-profiles-with-new-webkit-api/
- React Native Reusables: https://reactnativereusables.com/docs/changelog
- Uniwind: https://uniwind.dev/
- RevenueCat Expo setup: https://www.revenuecat.com/docs/getting-started/installation/expo
- React Native Google Mobile Ads: https://docs.page/invertase/react-native-google-mobile-ads
