# Version 1 Slice Specifications

This file defines execution scope for GitHub issues S01–S15. Each issue must link to its matching section and must not broaden its scope without approval.

## Common acceptance rule for every slice

The application remains a working browser after the change. Unless the slice is the initial bootstrap, prove that the app installs/launches, loads an HTTPS site, and still supports address entry and basic navigation. Platform-native slices must build on their target platform and must not break the other platform. Include exact test/build evidence in the PR and update docs/progress.md after integration.

---

## S01 — Expo bootstrap and first working browser

**Target version:** 0.1.0  
**Dependencies:** None  
**Primary owner:** Integrator + Browser UI + Design System  
**Owned paths:** App scaffold, initial browser feature, initial reusable UI primitives; integrator controls root configuration and manifests.

### Scope

- Create the Expo + React Native + TypeScript app using pnpm.
- Use current stable Expo at bootstrap (SDK 59 is current at plan authorship); pin exact dependencies.
- Set up Expo Router and EAS development build profiles.
- Set up Uniwind and React Native Reusables.
- Create first design tokens and reusable address-bar/button/loading primitives.
- Integrate react-native-webview.
- Build first browser screen with address/search bar, web content, back, forward, and reload.
- Use one default browser context in this slice.
- Prove an Expo development build can run on Android and iOS.

### Compatibility gate

The Android profile prop required later is available in react-native-webview v17.1.0. Expo SDK 59 documentation recommends an older WebView package version. Record the exact Expo/React Native/WebView combination and verify native prebuild and EAS builds before declaring the stack ready. Do not silently pin an older WebView that cannot support S05.

### Acceptance

- Fresh checkout can install dependencies and start the Expo project.
- Android and iOS development builds compile and launch.
- User can enter an HTTPS URL, load a page, navigate back/forward, and reload.
- A failed request has a visible error state rather than an endless spinner.
- No app login or backend is required.
- Setup instructions and first green CI baseline are included.
- Version is 0.1.0.

## S02 — Navigation reliability

**Target version:** 0.1.1  
**Dependencies:** S01  
**Primary owner:** Browser UI  
**Owned paths:** src/features/browser/ and browser URL resolver tests.

### Scope

- URL-versus-search-query resolver.
- Normalize bare domains to HTTPS.
- Default search provider and a small typed provider registry.
- Address bar editing, submit, cancel, and keyboard behavior.
- Loading progress, stop, reload, back, and forward state.
- Navigation and HTTP error handling with retry.
- Validate URL schemes; permit only HTTP/HTTPS inside WebView.
- Handle approved external schemes through OS handoff with user confirmation.
- Handle redirects and address-bar updates.

### Acceptance

- Normal URL, bare-domain, and plain-text query cases have unit tests.
- Unsafe schemes are rejected and never loaded in WebView.
- Navigation controls always reflect the active page.
- Loading state clears on success, failure, or cancellation.
- Existing browser smoke test passes on Android and iOS.
- Version is 0.1.1.

## S03 — Drizzle and Expo SQLite persistence foundation

**Target version:** 0.2.0  
**Dependencies:** S01  
**Primary owner:** Data  
**Owned paths:** src/db/ and drizzle/.

### Scope

- Set up expo-sqlite and the Drizzle Expo SQLite driver.
- Set up drizzle-kit configuration for SQLite with the Expo driver.
- Define initial profiles and browser app-settings tables.
- Create default profile on a fresh install.
- Add typed repositories; screens must not query Drizzle directly.
- Add migration bootstrap and recoverable migration error UI.
- Persist browser's last committed URL and app-owned settings.
- Add database test utilities and clean-install/upgrade migration tests.

### Acceptance

- Schema is defined in Drizzle TypeScript and migrations are generated/committed.
- Migration succeeds from an empty database and from the previous schema fixture.
- Profile and browser settings are read/written through repositories.
- Restarting the app restores the last committed URL.
- Browser remains available after normal persistence operations.
- No cookies or website storage are stored in SQLite.
- Version is 0.2.0.

## S04 — Browser-engine profile contract and capability gate

**Target version:** 0.3.0  
**Dependencies:** S01, S03  
**Primary owner:** Browser-engine lead  
**Owned paths:** src/modules/browser-engine/contracts and shared facade; capability tests.

### Scope

- Define the cross-platform BrowserEngine public contract.
- Define stable profileId/native storage identity mapping.
- Define capability result and unsupported-platform behavior.
- Define prepareProfile and removeProfile lifecycle.
- Define BrowserWebView props and typed navigation events.
- Document immutable profile assignment at WebView creation.
- Create a test harness for two named profile contexts.
- Record approved native implementation strategy for Android and iOS.

### Acceptance

- Contract is platform-neutral and does not expose platform SDK types to features.
- Capability state can be reported without crashing or changing current browser behavior.
- Named profile context cannot silently resolve to the default shared store.
- Test harness and API docs are ready for separate platform adapter work.
- Existing single-profile browser works unchanged on both platforms.
- Version is 0.3.0.

## S05 — Android persistent isolated profiles

**Target version:** 0.3.1  
**Dependencies:** S04  
**Primary owner:** Android engine  
**Owned paths:** modules/browser-engine/android/ and Android adapter implementation only.

### Scope

- Integrate a react-native-webview release exposing the profile prop (v17.1.0 or compatible later release).
- Check AndroidX WebKit MULTI_PROFILE support at runtime.
- Use a stable non-default native profile name derived from profile UUID.
- Ensure each named profile maps to one persistent native profile.
- Implement safe native profile deletion after mounted WebViews are disposed.
- Report unsupported WebView versions/capability without silent fallback.

### Acceptance

- Two Android profile contexts load the same test website with independent accounts.
- Cookies and supported web storage do not leak between profiles.
- Both sessions survive force-close and relaunch.
- All tabs using the same profile ID share session state.
- Unsupported Android WebView continues single-profile browsing but refuses to claim multi-profile isolation.
- Android native build and isolation tests pass.
- iOS browser build remains green and single-profile browsing works.
- Version is 0.3.1.

## S06 — iOS persistent profile data stores

**Target version:** 0.3.2  
**Dependencies:** S04  
**Primary owner:** iOS engine  
**Owned paths:** modules/browser-engine/ios/ and iOS adapter implementation only.

### Scope

- Implement a native iOS WebView adapter that accepts a stable profile UUID.
- Resolve the profile UUID to WKWebsiteDataStore(forIdentifier:).
- Assign the data store to WKWebViewConfiguration before WKWebView creation.
- Keep all tabs belonging to one profile on the same data store.
- Implement native profile store removal and retryable error handling.
- Set/verify the iOS minimum deployment target required by the API (iOS 17+).
- Do not rely on separate React component instances as proof of storage isolation.

### Acceptance

- Two iOS profiles can log into the same test website using different accounts.
- Cookies and website storage remain independent.
- Sessions survive force-close and relaunch.
- Profile store deletion removes the intended profile only.
- Native data-store assignment occurs before WKWebView creation.
- iOS native build and isolation tests pass.
- Android implementation remains green.
- Version is 0.3.2.

## S07 — Profile manager and real profile switching

**Target version:** 0.4.0  
**Dependencies:** S03, S04, S05, S06  
**Primary owner:** Profile feature  
**Owned paths:** src/features/profiles/ and profile use cases; integrator owns route/provider wiring.

### Scope

- Create profile selector UI.
- Create, rename, and select profiles.
- Add simple icon and accent-color selection.
- Enforce Free limit of three profiles through configurable access policy.
- Show clear disabled/unsupported state if Android profile capability is missing.
- Remount browser WebView when switching to a different profile.
- Preserve previous profile's active URL.
- Create default profile on first launch.

### Acceptance

- User can create at least three profiles on supported devices.
- Switching profiles changes browser session and profile-owned app context.
- Two different accounts stay logged in on the same website across profiles.
- Profile names/colors persist after restart.
- No profile selection path bypasses engine capability checks.
- Main browser remains usable throughout.
- Version is 0.4.0.

## S08 — Multi-tab browsing

**Target version:** 0.5.0  
**Dependencies:** S07  
**Primary owner:** Tabs feature  
**Owned paths:** src/features/tabs/ and tab domain/repository use cases; coordinate additive schema migrations with Data owner.

### Scope

- Add tab model and Drizzle migration.
- Open, close, select, and reorder tabs.
- Add a tab switcher with compact previews.
- Keep each tab permanently associated with one profile.
- Mount each tab using its profile's native data store.
- Add new-tab action and empty/new-tab UI.
- Use lazy mounting/eviction where needed to control memory.

### Acceptance

- Multiple tabs can be opened and switched.
- Every tab has a profile ID and uses the correct engine context.
- Tabs in one profile share cookies; tabs in different profiles do not.
- Closing a tab does not delete the profile or its website data.
- Browser navigation controls operate on the selected tab.
- Version is 0.5.0.

## S09 — Per-profile tab restoration

**Target version:** 0.5.1  
**Dependencies:** S08  
**Primary owner:** Tabs feature  
**Owned paths:** src/features/tabs/ and tab restoration tests.

### Scope

- Persist tab order, last committed URL, last known title, and active tab.
- Restore tabs for the selected profile after app relaunch.
- Restore selected profile and selected tab.
- Restore tabs lazily to avoid mounting every WebView at startup.
- Gracefully handle invalid/stale URLs and deleted tabs.
- Do not promise full native back/forward history restoration.

### Acceptance

- Force-close/reopen restores each profile's tab list.
- Switching profiles shows only that profile's tabs.
- Restored tabs reopen their last committed URL in the correct native store.
- Existing sessions remain logged in after restoration.
- Version is 0.5.1.

## S10 — Bookmarks and browsing history

**Target version:** 0.6.0  
**Dependencies:** S03, S07  
**Primary owner:** Organization-data feature  
**Owned paths:** src/features/bookmarks/, src/features/history/, additive Drizzle migrations assigned to Data owner.

### Scope

- Add Drizzle bookmark and history schemas/repositories.
- Add and remove bookmarks.
- Show bookmarks for the active profile.
- Record successful main-frame navigations in profile-scoped history.
- Show recent history with clear-history action.
- Prevent duplicate bookmark entries per profile.
- Provide empty/loading/error UI.

### Acceptance

- Bookmark/history records are associated with a profile ID.
- Switching profiles never displays another profile's bookmarks or history.
- History records only intended navigation events.
- Clearing history for one profile leaves other profiles unchanged.
- URLs/history are never uploaded to Avuny or sent to ad targeting.
- Browser remains usable if history recording fails.
- Version is 0.6.0.

## S11 — Profile preferences and safe data lifecycle

**Target version:** 0.7.0  
**Dependencies:** S07, S10  
**Primary owner:** Profile/settings feature + Browser engine + Data  
**Owned paths:** src/features/settings/, profile lifecycle use cases, engine deletion contract; schema changes coordinated with Data owner.

### Scope

- Add profile-scoped search engine and homepage/new-tab preferences.
- Add profile rename/icon/color editing if not fully delivered in S07.
- Add clear history and clear website data for one profile.
- Implement profile deletion lifecycle: confirm, prevent new tabs, close/unmount its WebViews, remove native store, then delete Drizzle-owned records.
- Handle native cleanup failures with retry/recovery.
- Protect the final remaining profile.

### Acceptance

- Settings remain profile-specific after switching and relaunch.
- Clear website data for one profile leaves other profiles signed in.
- Deleting a profile removes its native and app-owned data.
- If native removal fails, user receives a recoverable error and the app does not report false success.
- Final remaining profile cannot be deleted.
- Version is 0.7.0.

## S12 — Site permissions and privacy controls

**Target version:** 0.7.1  
**Dependencies:** S01, S07  
**Primary owner:** Privacy feature + Browser engine  
**Owned paths:** src/features/privacy/ and platform permission policy adapters.

### Scope

- Handle geolocation, camera, microphone, and other supported website permissions deliberately.
- Ask the user before granting sensitive permission.
- Provide a simple allow/deny decision and clear explanation.
- Validate navigation schemes and external app handoffs.
- Add privacy controls for clearing selected profile history/site data.
- Ensure no sensitive URL/page metadata is emitted to logs or telemetry.
- Add a basic download flow only if it does not destabilize browser isolation; otherwise create a post-1.0 proposal.

### Acceptance

- Sensitive site permissions are never silently auto-granted.
- Denied permissions remain denied for the appropriate scope.
- Unsafe URL schemes are blocked.
- Approved external schemes are opened intentionally through the OS.
- Logs contain no full visited URLs, search queries, cookies, or page content.
- Version is 0.7.1.

## S13 — RevenueCat Pro subscription

**Target version:** 0.8.0  
**Dependencies:** S07  
**Primary owner:** Monetization  
**Owned paths:** src/modules/monetization/subscription/, src/features/monetization/, test fakes.

### Scope

- Integrate RevenueCat with Expo development builds.
- Define the pro entitlement and monthly/annual store products.
- Add SubscriptionService and EntitlementService.
- Add Pro paywall, purchase, restore, pending/cancelled/error states.
- Apply three-profile Free limit and unlimited Pro limit.
- Apply Pro ad-free entitlement for S14.
- Preserve all existing profiles if entitlement expires.

### Acceptance

- RevenueCat test-store or sandbox purchase unlocks Pro.
- Restore purchases rehydrates Pro access.
- Expired/cancelled entitlement returns to Free without deleting or hiding existing profiles/data.
- A Free user can browse and use existing profiles normally.
- Creating a fourth profile is blocked for Free and allowed for Pro.
- SDK/network failures do not block browsing.
- No custom Avuny purchase backend is introduced.
- Version is 0.8.0.

## S14 — AdMob and consent-aware app advertisements

**Target version:** 0.9.0  
**Dependencies:** S13 and agreed AdsService contract  
**Primary owner:** Monetization / Ads  
**Owned paths:** src/modules/monetization/ads/, app-owned ad placement component, consent tests.

### Scope

- Integrate react-native-google-mobile-ads with Expo native configuration.
- Integrate Google UMP consent flow where required.
- Use test IDs in development and QA.
- Add a restrained banner/native ad placement only to an app-owned new-tab/home surface.
- Suppress all ads for Pro subscribers.
- Do not pass current URL, page title, search query, or browser history to ads.
- Make missing ad configuration fail-safe for development and explicit in production release checks.

### Acceptance

- Consent is collected/refreshed before ad requests where required.
- No ad overlays or alters website content.
- No browsing data is used to personalize or target ads.
- Pro users see no Avuny advertisements.
- Free users see ads only in the approved app-owned placement.
- Ads unavailable/offline does not affect browser navigation.
- Version is 0.9.0.

## S15 — Version 1 release hardening

**Target version:** 1.0.0  
**Dependencies:** S01–S14  
**Primary owner:** QA/release + Integrator

### Scope

- Full Android/iOS regression test pass.
- Profile-isolation matrix and data-deletion tests.
- Database clean-install/upgrade tests.
- Purchase/restore/expiry and ad-consent test matrix.
- Accessibility pass for browser controls and dialogs.
- Performance and memory review for multiple tabs.
- Crash/error handling and offline behavior.
- EAS production build configuration and version/build-number audit.
- Store listing/privacy declarations/checklists and release notes.
- Document supported device/OS/WebView requirements.

### Acceptance

- All Version 1 acceptance criteria in docs/spec.md pass.
- Production builds install and launch on supported Android and iOS devices.
- Profile isolation evidence is attached to the release issue.
- No open P0/P1 bug blocks release.
- Changelog, app version, and release tag are all 1.0.0.
- Production service identifiers are configured securely outside source control.
- Release is approved before store submission.
