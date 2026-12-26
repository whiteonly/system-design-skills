# Releasing and operating mobile apps

Store policies, fees and limits change often. Treat every number here as "check current docs".

## What makes mobile different

- **You cannot roll back.** A binary on a phone stays until the user updates. The fix is a new version, through review.
- **Old versions live for months or years.** The backend serves all of them at once.
- **A gatekeeper decides** when you ship.
- Devices, OS versions, networks and battery are outside your control.

So the design goal is: put risk behind server-side switches, and keep the API compatible.

## Release process

1. **Accounts**: Apple Developer Program (annual fee) and Google Play Console (one-time fee). Register as an organisation, with several admins and role-based access; a personal account tied to one employee is a common trap. New personal Play accounts must run a closed test before production.
2. **Build**: Swift/Objective-C or Kotlin/Java, or cross-platform (Flutter, React Native, Kotlin Multiplatform). CI produces signed release candidates: `.ipa` through Xcode, `.aab` for Play. Automate with fastlane.
3. **Test**: unit, UI on a device farm, upgrade-from-previous-version test (migrations of local data), poor network, low memory, accessibility.
4. **Dogfood and beta**: internal staff, then TestFlight (external group up to 10,000; builds expire after 90 days) and Play internal/closed/open tracks.
5. **Approvals**: product, legal, security, privacy. Privacy labels and the Play Data Safety form must match what your SDKs really collect.
6. **Store listing (ASO)**: title, subtitle, keywords, screenshots, localised text, release notes. Test variants with the stores' own experiments.
7. **Submit**: include demo credentials and notes for reviewers. Most reviews take about a day, sometimes much longer; never plan a launch on same-day approval. Submit early and hold for **manual release** to line up both platforms.
8. **Staged rollout**: Play lets you pick a percentage and halt. iOS phased release runs 7 days (1, 2, 5, 10, 20, 50, 100%) and can be paused, though anyone can still update manually.
9. **Watch, then widen.** Hold at 1-5% for at least a day of peak use.

**Common rejections**: crashes, incomplete features, missing in-app account deletion, permission text that does not explain why, digital goods sold outside the permitted payment options (rules now differ by region), login with no demo account, private APIs.

## Architecture for safe releases

**Feature flags**: ship dark, enable by version, country and percentage. Keep a default in the binary for offline start. A **kill switch** for each risky feature is the nearest thing to rollback.

**Version gate**, built into version 1, because you cannot add it to apps already out:

```json
GET /mobile/config?platform=ios&version=5.12.0
{ "min_supported": "5.3.0", "recommended": "5.12.0",
  "flags": {"new_checkout": false}, "ttl_s": 900 }
```

Below minimum: blocking update screen. Below recommended: dismissible prompt. Fail open if the endpoint is down, or its outage becomes yours.

**API compatibility**: add fields, never repurpose; clients ignore unknown fields and map unknown enum values to a safe default. Log version on every request, and retire an endpoint by measured traffic. Example: with 5M daily users, 0.4% on an old version is still 20,000 people a day.

**Over-the-air updates**: React Native and similar may replace JavaScript within store rules, provided it does not change the app's primary purpose. Native changes still need review. Version the bundle against the native binary, or it crashes at start.

**Offline and sync**: write locally first, queue with idempotency keys, retry with backoff, define conflict rules. Test with a week-old client.

**Secrets**: anything in the binary is public. Keep keys on the server; use Keychain/Keystore for tokens and App Attest / Play Integrity as a signal, not proof.

## Release train

Fixed cadence (weekly or fortnightly): cut a branch Monday, stabilise with cherry-picks of fixes only, submit Wednesday, stage from Thursday. Missing the train means waiting for the next, which is cheap when it is frequent; that removes last-minute merges. Rotate a release captain. Hotfixes branch from the released tag, and Apple offers expedited review for genuine emergencies.

Version name (`5.12.0`) is for people; build number / `versionCode` must always rise.

**Signing**: enrol in Play App Signing so that losing your upload key is recoverable. Store iOS certificates centrally (`fastlane match` or cloud signing). Put expiry dates on a calendar: expired push certificates silently stop notifications; token-based APNs auth avoids that.

## Failure modes

| Symptom | Cause | Response |
|---|---|---|
| Crash at launch in the new version | Bad local migration, SDK init, or remote config | Halt rollout, kill switch, hotfix. Start-up code must survive bad config |
| Crash on every start, no update possible | Crash precedes the config fetch | "Safe mode" after 2-3 failed starts: clear caches, defaults only |
| Backend overwhelmed after release | New polling, retry loop, or sync at a fixed hour | Server-controlled intervals, jitter, rate limits by version |
| Push sent, then outage | Millions open together | Spread delivery over minutes, warm caches |
| Works in test, fails in the store build | Shrinking (R8) or signing differences | Test the release build; keep rules |
| Reviews drop, crash rate fine | Freezes (ANR), slowness, removed feature | Watch ANR, cold start, reviews |

## Monitor

Crash-free sessions (99.9% is a reasonable aim, 99.5% is worrying), crash-free users, ANR rate (Play lowers visibility above its thresholds), cold-start p90, frozen frames, network error rate, app size, battery, version adoption curve, rating. Every chart splits by app version and OS version. Upload symbol files (dSYM, R8 mapping) in CI or stack traces are unreadable.

Size matters: larger downloads lose installs, notably on slow networks. App bundles, on-demand resources and removing unused SDKs are the main levers.

## Level 5

Apple App Store Review Guidelines and Google Play policy pages (primary, changing); fastlane source; platform vitals docs. Hard problems: build times with hundreds of modules, statistically sound rollouts with slow uptake and early-adopter bias, server-driven UI (fast change against hidden complexity).
