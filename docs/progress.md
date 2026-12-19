# Version 1 Progress

**Current status:** Planning / implementation not started  
**Current target:** 1.0.0  
**Integration branch:** main  
**Planning branch:** docs/version-1-plan

## Repository baseline

- [x] Confirm repository ownership and default branch.
- [x] Confirm repository starts from a minimal README-only baseline.
- [x] Define product specification and technical architecture.
- [x] Define module ownership and parallel-agent rules.
- [x] Define implementation phases, slices, versions, and acceptance gates.
- [x] Create the Version 1 epic and 15 slice issues with documentation links.
- [x] Open planning PR [#17](https://github.com/avuny/browser/pull/17).
- [ ] Merge the planning PR.
- [ ] Start S01 implementation.

## Release train

| Slice | Target version | Status | Issue | Evidence |
|---|---:|---|---|---|
| S01 App bootstrap and first working browser | 0.1.0 | Planned | [#2](https://github.com/avuny/browser/issues/2) | Not started |
| S02 Navigation reliability | 0.1.1 | Planned | [#3](https://github.com/avuny/browser/issues/3) | Not started |
| S03 Drizzle + Expo SQLite persistence | 0.2.0 | Planned | [#4](https://github.com/avuny/browser/issues/4) | Not started |
| S04 Browser-engine profile contract and capability gate | 0.3.0 | Planned | [#5](https://github.com/avuny/browser/issues/5) | Not started |
| S05 Android isolated profile adapter | 0.3.1 | Planned | [#6](https://github.com/avuny/browser/issues/6) | Not started |
| S06 iOS persistent profile adapter | 0.3.2 | Planned | [#7](https://github.com/avuny/browser/issues/7) | Not started |
| S07 Profile manager and switching | 0.4.0 | Planned | [#8](https://github.com/avuny/browser/issues/8) | Not started |
| S08 Multi-tab browser | 0.5.0 | Planned | [#9](https://github.com/avuny/browser/issues/9) | Not started |
| S09 Per-profile tab restoration | 0.5.1 | Planned | [#10](https://github.com/avuny/browser/issues/10) | Not started |
| S10 Bookmarks and history | 0.6.0 | Planned | [#11](https://github.com/avuny/browser/issues/11) | Not started |
| S11 Profile settings and data lifecycle | 0.7.0 | Planned | [#12](https://github.com/avuny/browser/issues/12) | Not started |
| S12 Site permissions and privacy controls | 0.7.1 | Planned | [#13](https://github.com/avuny/browser/issues/13) | Not started |
| S13 RevenueCat Pro subscription | 0.8.0 | Planned | [#14](https://github.com/avuny/browser/issues/14) | Not started |
| S14 AdMob and consent | 0.9.0 | Planned | [#15](https://github.com/avuny/browser/issues/15) | Not started |
| S15 Release hardening and 1.0.0 candidate | 1.0.0 | Planned | [#16](https://github.com/avuny/browser/issues/16) | Not started |

## Current risks and decisions

| Risk | Why it matters | Required action |
|---|---|---|
| Expo/WebView compatibility | Expo SDK 59 documents a WebView version older than the release adding Android profile support | Prove the exact dependency/native build combination in S01/S04 |
| Android WebView availability | MULTI_PROFILE depends on installed Android System WebView implementation | Runtime capability check; unsupported devices remain single-profile |
| iOS native integration | Standard react-native-webview does not expose per-instance persistent WKWebsiteDataStore selection | Implement and test a native iOS adapter on iOS 17+ |
| Parallel repository edits | Root Expo config, package manifests, and app composition are shared files | Integrator-only ownership for shared root files |
| Ads and consent | Native ad SDK and consent setup can affect build startup and privacy compliance | Add only after core browser and entitlement contracts are stable |

## Update protocol

After each accepted slice, update its row with GitHub issue number, final status, merge/commit reference, app version, platforms tested, and links to build/test evidence. A PR being open does not mean a slice is complete.

Keep completed evidence concise and reproducible. Do not mark an item Done without the working-browser smoke test and required platform evidence.
