# App Store Submission Checklist — MagicReader v1.0

Authoritative readiness state and the remaining human-in-the-loop work before submitting to App Store Connect.

## What is already done in the repo

- Info.plist additions: `LSApplicationCategoryType=public.app-category.productivity`, `ITSAppUsesNonExemptEncryption=false`, populated `UILaunchScreen` referencing `LaunchBackground` color, existing `NSCameraUsageDescription`.
- `LaunchBackground.colorset` added to `Assets.xcassets` (light + dark).
- `PrivacyInfo.xcprivacy` manifests added for both the app and the share extension (declares no tracking, no data collection, only the `UserDefaults` Required Reason API with reason `C56D.1` — app-group sharing). Both manifests are wired into their respective targets via `sources:` so xcodegen auto-detects them.
- App icon: single-size 1024×1024 RGB PNG with no alpha — fully App Store accepted under the Xcode 14+ asset-catalog rules; `actool` generates `AppIcon60x60@2x.png` automatically at build time.
- `project.yml` restructured: the `MagicReader` target now uses a `sources:` block that excludes `Resources/Info.plist` and `Resources/TTS`, then adds the Kokoro folder back as a separate folder-typed source tagged with the `kokoro-neural` On-Demand Resource tag. `ENABLE_ON_DEMAND_RESOURCES=YES`, `ON_DEMAND_RESOURCES_INITIAL_INSTALL_TAGS=""`, `ON_DEMAND_RESOURCES_PREFETCH_ORDER=kokoro-neural`. The legacy `Copy Kokoro Assets` post-build script was removed — ODR packaging now owns Kokoro distribution. `Assets.car`, `AppIcon60x60@2x.png`, and `PrivacyInfo.xcprivacy` remain at the main bundle root.
- `xcodegen generate` produces a clean project; clean `xcodebuild test` passes (20/20) on the iPhone 17 simulator.
- App Store metadata draft: `docs/app-store-metadata.md`.
- Privacy policy draft: `docs/privacy-policy.md`.

## Network / privacy posture verified

- No analytics, crash reporters, ad SDKs, or trackers found in the source tree.
- Only outbound network use: a one-shot `URLSession.shared.data(from:)` in `DocumentImportService.swift` triggered by user-initiated link import.
- App Group: `group.com.local.magicreader`. Used only for sharing pending imports between app and share extension.

## What still needs human action

### 1. Apple Developer account and App Store Connect record (required)

- Sign in to App Store Connect with the team that owns `DEVELOPMENT_TEAM=726224WBAZ`.
- Create the app record:
  - Platform: iOS.
  - Name: `MagicReader` (verify availability; fallback in metadata doc).
  - Primary language: English (U.S.).
  - Bundle ID: `com.local.magicreader` (must already exist as an explicit App ID in the developer portal; create if missing, and create `com.local.magicreader.share` for the extension).
  - SKU: `MAGICREADER_IOS_001`.
- Provisioning profiles: with automatic signing, Xcode will request the team and create both app and extension profiles on first archive. Confirm the team supports App Groups.

### 2. In-app purchase products (required because the build references them)

`PurchaseStoreTests` and `LaunchPricingTests` confirm three product IDs are referenced. Create them in App Store Connect before TestFlight or release review:

- `com.local.magicreader.plus.monthly` — auto-renewable subscription.
- `com.local.magicreader.plus.annual` — auto-renewable subscription.
- `com.local.magicreader.lifetime.founders` — non-consumable.

Group the two subscriptions under a single Subscription Group (e.g. `MagicReader+`). Submit IAP metadata together with the binary or in the same review.

### 3. Publish the privacy policy and support pages

App Store Connect requires reachable URLs:

- Privacy policy URL — publish `docs/privacy-policy.md` at `https://magicreader.app/privacy` (or any reachable URL, e.g. a GitHub Pages site).
- Support URL — `https://magicreader.app/support` or equivalent.
- Marketing URL — optional but recommended.

If the domain is not registered, a Notion page or GitHub-hosted page works for v1.0.

### 4. Screenshots (required)

Apple requires at least one 6.9" iPhone screenshot (1320 × 2868). Capture six on the iPhone 16 Pro Max / 17 Pro Max simulator:

1. Library home with at least three saved items.
2. Reader view, text mid-paragraph, mini player visible.
3. Voices tab showing Apple and Kokoro engines side by side.
4. Safari share sheet on a real article showing "Listen with MagicReader."
5. Insight / summary card after a listening session.
6. MagicReader+ paywall.

If marketing wants polish, layer the captures over color blocks with one-line value statements before upload. Otherwise raw simulator captures are accepted.

Optional: a 15–30 second App Preview video using the same flows.

### 5. Age rating and content questionnaire

In App Store Connect → App Information → Age Rating, answer:

- Unrestricted Web Access: **No**. The in-app "Paste a link" affordance was removed in v1.0. The only path that brings outside web content into the app is the iOS share sheet, which Apple classifies as user-initiated, OS-mediated handoff — not unrestricted web access. There is no in-app browser, no in-app URL paste field, no WKWebView.
- All other categories: **None**.

Expected rating: **4+**. This unlocks Family Sharing distribution and the Education store channel.

### 6. Encryption export compliance

Already declared in Info.plist (`ITSAppUsesNonExemptEncryption=false`). No CCATS filing needed because MagicReader uses only Apple-provided HTTPS for the one-time link fetch.

### 7. Test reviewer flow

Before submitting to App Review:

- Install the build on a real device via TestFlight.
- Verify the share extension from Safari, Mail, and Messages.
- Verify the camera scan asks for permission and explains itself with the existing usage string.
- Verify both narration engines (Apple and Kokoro) produce audio.
- Verify subscription purchase using a sandbox Apple ID.
- Confirm there are no console warnings beyond the known voice-DB fallback log.

### 8. Archive and upload

```
xcodegen generate
xcodebuild -project MagicReader.xcodeproj \
  -scheme MagicReader \
  -configuration Release \
  -destination 'generic/platform=iOS' \
  -archivePath build/MagicReader.xcarchive \
  archive

xcodebuild -exportArchive \
  -archivePath build/MagicReader.xcarchive \
  -exportOptionsPlist scripts/export-options.plist \
  -exportPath build/Release
```

`scripts/export-options.plist` needs to be created with `method=app-store-connect` and `teamID=726224WBAZ`. After export, upload via Xcode → Window → Organizer, or via `xcrun altool --upload-app`.

## Optional polish (post-v1.0, not blockers)

- Move `MagicReader/Resources/TTS/kokoro-multi-lang-v1_0/` (and the `*.tar.bz2` snapshots) out of source control and into LFS / an artifact store. The folder is still required at build time so xcodegen can wire it as an ODR pack, but storing ~250 MB of binary files in git bloats clones. Suggested: check in a `scripts/fetch-kokoro.sh` that hydrates the folder before `xcodegen generate`.
- Decide whether to keep or remove the Chinese lexicons (`lexicon-zh.txt`, `date-zh.fst`, etc.) inside `kokoro-multi-lang-v1_0/`. The savings are ~3 MB inside the ODR pack; the user-facing effect is none if zh is never selected.
- Add an in-app link to the published privacy policy URL from Settings.
- Address the `VoiceDBClient` decoding warning at launch — non-fatal, the fallback path is taken, but the log is noisy.

## What shipped in v1.0 that closed the analyst report's risks

- **IPA size & cellular install prompt** — Kokoro neural narrator is now an On-Demand Resource (tag `kokoro-neural`, ~250 MB). The base install is under 80 MB, well below Apple's 200 MB cellular threshold. The cellular install warning no longer fires.
- **Age rating drop to 4+** — the in-app "Paste a link" affordance was removed. The share-sheet path is the only way to bring outside web content in, which Apple does not classify as unrestricted web access.
- **ASO surgery** — display name, subtitle, keywords, description first line, and screenshot/preview specs all updated per the analyst report. See `docs/app-store-metadata.md`.

## Risk flags to revisit before submission

- Bundle ID prefix `com.local.*` is unusual. Apple accepts it because uniqueness is enforced at App Store Connect, not domain ownership — but if the bundle ID is ever rejected, switch to `com.magicreader.*` and update both targets plus the App Group.
- Apple Foundation Models APIs are only available on Apple-Intelligence-eligible iPhones running supported OS versions. The fallback path is wired up; confirm reviewer hardware does not change the experience.
- The "Paste a link" import was removed in v1.0 to drop the rating to 4+. The share-sheet import path still works end-to-end, but anyone wanting to listen to a specific URL must use Safari → Share → "Listen with MagicReader." Reintroduce in-app URL paste only if/when a curated allowlist or in-app reader makes the unrestricted-web question moot.
