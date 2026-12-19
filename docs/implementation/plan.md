# Version 1 Implementation Plan

## 1. Delivery model

Version 1 is delivered as small, mergeable vertical slices. Every accepted slice must leave the integrated app installable and usable as a browser.

The release version advances when the slice is integrated, not when an agent starts work. A slice cannot be merged as an isolated library-only change if it leaves the app unable to launch and browse.

## 2. Phases

| Phase | Slices | Outcome |
|---|---|---|
| Phase 1 — Working browser | S01–S02 | First usable browser and reliable navigation |
| Phase 2 — Local data and engine contract | S03–S04 | Drizzle persistence and explicit profile-isolation contract |
| Phase 3 — Native isolation | S05–S06 | Separate native website-data stores on Android and iOS |
| Phase 4 — Profiles | S07 | Profile creation, selection, switching, and deletion |
| Phase 5 — Browser organization | S08–S10 | Tabs, tab restoration, bookmarks, and history |
| Phase 6 — Privacy and lifecycle | S11–S12 | Profile data cleanup and site permission controls |
| Phase 7 — Monetization | S13–S14 | Pro subscription and consent-aware app advertising |
| Phase 8 — Release | S15 | Hardened 1.0.0 release candidate |

## 3. Slice dependency graph

- S01 is the baseline.
- S02 depends on S01.
- S03 depends on S01 and may run in parallel with S02 after data contracts are agreed.
- S04 depends on S01 and S03.
- S05 and S06 both depend on S04 and own separate native platform paths; they can proceed in parallel.
- S07 depends on S03, S04, S05, and S06.
- S08 depends on S07.
- S09 depends on S08.
- S10 depends on S03 and S07; it can proceed alongside S08/S09 if repository paths remain separate.
- S11 depends on S07 and S10.
- S12 depends on S01 and S07; it can proceed alongside S10/S11 when native ownership is coordinated.
- S13 depends on S07 and the monetization contracts.
- S14 depends on S13's entitlement contract and the AdsService contract; ad implementation can run in parallel with purchase UI after the contracts are pinned.
- S15 depends on all required Version 1 slices.

See docs/implementation/slices.md for issue-ready acceptance criteria.

## 4. Parallel-agent operating model

### Roles

| Role | Responsibility |
|---|---|
| Integrator | Root config, dependency integration, app composition, versioning, merge order |
| Browser UI | Browser screen and navigation presentation |
| Design system | Uniwind tokens and React Native Reusables components |
| Data | Drizzle schema, migrations, SQLite bootstrap, repositories |
| Browser engine | Shared contract and engine facade |
| Android engine | Android WebView profile integration |
| iOS engine | WKWebsiteDataStore integration |
| Profile feature | Profile use cases and UI |
| Tabs feature | Tab use cases and UI |
| Organization feature | Bookmarks and history |
| Privacy feature | Site permissions and data cleanup |
| Monetization | RevenueCat, AdMob, paywall, consent |
| QA/release | Tests, native build matrix, release evidence |

One agent may cover more than one role only when file ownership and issue scope do not overlap.

### Conflict prevention

1. Every issue lists its slice ID, dependencies, module, owned paths, forbidden shared paths, public contracts, and acceptance tests.
2. Each agent uses a dedicated branch based on the latest approved integration branch.
3. Root manifests, Expo config, EAS config, route root, and provider registration are integrator-owned.
4. Platform adapters are split into Android and iOS directories.
5. Drizzle schema/migrations have one data owner; do not create concurrent migrations from two branches.
6. Cross-module API changes are made in a contract-first PR before dependent work continues.
7. Agents must not edit unrelated files to make tests pass; request the integration change.
8. A failing PR does not freeze unrelated work in other ownership lanes.
9. The integrator merges dependants only after predecessor contracts and tests are available.

## 5. Versioning

Use semantic versioning.

- Patch: compatible fixes and small reliability improvements.
- Minor: additive user-facing capability or completed vertical milestone.
- Major: reserved for a breaking public product/API change; Version 1 does not anticipate one.

Target slice sequence:

0.1.0 → 0.1.1 → 0.2.0 → 0.3.0 → 0.3.1 → 0.3.2 → 0.4.0 → 0.5.0 → 0.5.1 → 0.6.0 → 0.7.0 → 0.7.1 → 0.8.0 → 0.9.0 → 1.0.0.

A release tag is created only after the slice is integrated and its app/device evidence is green. Internal EAS builds may use build numbers without creating public tags.

## 6. Required checks for every slice

- Formatting and lint.
- TypeScript strict typecheck.
- Unit tests for new domain logic.
- Relevant repository/native integration tests.
- Expo export/bundle check.
- App launch smoke test.
- Open an HTTPS page and exercise back/reload where applicable.
- Android and iOS build check for shared changes.
- Platform-specific native build/test for native changes.
- No leakage of profile-specific data.
- Update docs/progress.md with issue, commit/PR, version, platform evidence, and limitations.

## 7. Release gate policy

The integration branch should remain green. A slice with a real defect blocks its own merge and only dependent slices. Other agents continue in independent ownership lanes.

For profile isolation, a UI screenshot is not evidence. Required evidence is an automated or repeatable device test that logs into the same test website in two profiles with different accounts, verifies independent cookies/storage, force-closes the app, reopens it, and verifies both sessions remain distinct.

For ads and subscriptions, test store products and test ad units are used before production credentials are configured. A missing monetization service must never prevent core browsing.

## 8. Deliberately deferred

A custom API/backend, account system, cloud sync, cloud backup, browser extensions, and private browsing are not required for 1.0.0. Any addition needs a separate proposal and owner approval.
