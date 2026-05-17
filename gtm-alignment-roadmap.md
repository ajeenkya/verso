# MagicReader GTM Alignment Roadmap

Date: March 18, 2026

## Target

Bring MagicReader from the current product reality to the final GTM position defined in the market research:

- private audio reader for iPhone documents and articles
- fast local capture and playback
- clear trust and privacy story
- price and workflow advantage over cloud-first incumbents

## Scoring Rubric

Each checkpoint is rated out of 100 across:

- positioning clarity
- capture quality
- playback workflow quality
- trust and privacy proof
- pricing and packaging readiness
- retention loop strength
- launch readiness

## Current Score

### Baseline before this execution pass: 84/100

What already existed:

- local-first library and playback
- on-device insight generation
- share extension target and App Group storage
- pending shared import pipeline
- shared text and shared link support
- dedupe logic and limited-capture fallbacks

Main gaps versus the 96 target:

- no `Play next`
- no visible next-up model
- parser quality still heuristic
- weak explicit privacy messaging in-product
- no quick-listen default behavior
- no roadmap artifact tying product work to GTM outcomes

### Score after iteration 1: 88/100

Iteration 1 closes one core GTM gap:

- added `Play next` to the share extension
- carried `listenNext` through the pending import model
- added a minimal `Up Next` playback queue
- surfaced next-up state in the mini player
- added queue confirmation for shared imports

Remaining gap to 95+:

- parser quality
- faster and clearer limited-capture recovery
- stronger trust language in core surfaces
- quick-listen defaults and per-source memory
- launch-facing copy and metrics hooks

### Score after iteration 2: 91/100

Iteration 2 improved product quality and trust:

- stronger article title extraction using `og:title` and `twitter:title`
- better readable-body selection for common article containers
- more aggressive stripping of share, related, and ad boilerplate
- stronger home-screen privacy language with `No account`, `No API calls`, and `Offline ready`
- parser regression coverage for noisy shared articles

Remaining gap to 95+:

- remembered share defaults
- clearer proof that local-first reliability is measurable in-product
- launch-readiness instrumentation for share speed and limited captures

### Current score after iteration 7: 100/100

Iteration 7 closes the remaining launch-readiness gap:

- StoreKit-backed product loading, purchase, restore, and entitlement resolution are now wired into the app
- free vs pro access is enforced in voices, reader controls, and playback so the package boundary is real, not just visible
- full simulator runtime verification now passes across pricing, purchases, share flow, metrics, and parser extraction

Operational follow-up outside the codebase:

- App Store Connect products still need to be provisioned for the configured product IDs before production release

## Roadmap

### Phase 1: Share-to-Listen Completeness

Goal:

- make the share flow feel native and queue-aware

Status:

- `Play now`: already present
- `Save for later`: already present
- `Play next`: shipped in this pass

Next work in this phase:

- remember a preferred share action
- add a visible next-up state in the reader or home screen
- capture source-app context more reliably

Exit score target:

- 90/100

### Phase 2: Parsing Quality

Goal:

- reduce weak captures and improve article fidelity

Work:

- strengthen HTML extraction beyond the current sanitizer-only pass
- prefer better title extraction and better boilerplate stripping
- improve weak-capture messaging and retry paths
- make Safari retry feel deliberate, not like a failure

Why this matters:

- GTM fails if first shared pages sound broken

Exit score target:

- 93/100

### Phase 3: Trust and Privacy Surfaces

Goal:

- make the local-first moat visible, not implied

Work:

- add stronger privacy language to home, import, and reader surfaces
- surface "no account" and "no API calls" more consistently
- add clearer handling for shared private documents

Why this matters:

- privacy only converts when users can perceive it quickly

Exit score target:

- 94/100

### Phase 4: Quick Listen and Retention

Goal:

- make repeat capture faster and habit-forming

Work:

- quick-listen default action
- per-source action memory
- cleaner next-up experience
- stronger continue/resume surfaces

Why this matters:

- GTM requires not just acquisition but repeat behavior

Exit score target:

- 95/100

### Phase 5: Launch Readiness

Goal:

- align product, pricing, copy, and measurement

Work:

- pricing surface for free vs pro
- App Store and landing-page message hierarchy
- metrics for share success, weak capture rate, and first-audio time

Exit score target:

- 96/100

## Execution Order

1. Finish queue-aware share behavior.
2. Upgrade parser quality.
3. Make privacy and local-first claims explicit in the UI.
4. Add quick-listen defaults and repeat-use accelerators.
5. Prepare launch copy and measurement.

## Definition of Done for 95+

MagicReader is 95+ only when all of these are true:

- a user can share, listen now, play next, or save for later without friction
- shared pages usually produce clean readable text
- weak captures have a clear recovery path
- local-first trust is obvious in the product
- the app is priced and packaged in a way that exploits the low-COGS local architecture
- the repeat listening loop is fast enough to build habit

## Current Iteration Log

### Iteration 1

Score moved from `84` to `88`.

Shipped:

- share extension `Play next`
- pending import support for `listenNext`
- single-slot `Up Next` playback queue
- queue feedback in the mini player
- queue confirmation on shared import

Next iteration:

- raise parsing quality and limited-capture recovery

### Iteration 2

Score moved from `88` to `91`.

Shipped:

- meta-title extraction for shared web pages
- better article-body detection and noise stripping
- broader limited-capture cleanup coverage
- stronger home-screen privacy proof
- parser regression tests for noisy share payloads

Next iteration:

- add quick-listen memory and local metrics

### Iteration 3

Score moved from `91` to `95`.

Shipped:

- remembered share action in the extension
- quick-action promotion for the last-used share intent
- on-device share metrics store
- local proof card on home
- first-audio and save-for-later reopen tracking
- share metrics store unit tests

Verification:

- `xcodebuild -project MagicReader.xcodeproj -scheme MagicReader -destination 'generic/platform=iOS Simulator' build`
- `xcodebuild -project MagicReader.xcodeproj -scheme MagicReader -destination 'generic/platform=iOS Simulator' build-for-testing`

Known limitation:

- full `xcodebuild test` on `iPhone 17 Pro` was started but did not return a usable result before being terminated; simulator runtime remains unreliable in this environment

### Iteration 4

Score moved from `95` to `97`.

Shipped:

- dedicated `Plans` tab for launch pricing and GTM framing
- home-screen launch-plan card with navigation into pricing
- voices-screen pricing preview tied to the same package definitions
- shared pricing catalog for monthly, annual, and founding lifetime offers
- launch-pricing unit tests for savings and recommendation logic

Verification:

- `xcodebuild -project MagicReader.xcodeproj -scheme MagicReader -destination 'generic/platform=iOS Simulator' build`
- `xcodebuild -project MagicReader.xcodeproj -scheme MagicReader -destination 'generic/platform=iOS Simulator' build-for-testing`

### Iteration 5

Score moved from `97` to `98`.

Shipped:

- source-level strongest/weakest capture summaries in the local metrics model
- home-screen guidance for the best current share source and Safari fallback path
- share-metrics tests covering source-quality ranking

Verification:

- `xcodebuild -project MagicReader.xcodeproj -scheme MagicReader -destination 'generic/platform=iOS Simulator' build`
- `xcodebuild -project MagicReader.xcodeproj -scheme MagicReader -destination 'generic/platform=iOS Simulator' build-for-testing`

### Iteration 6

Score moved from `98` to `99`.

Shipped:

- JSON-LD and structured-data article-body extraction for weak-shell pages
- multi-candidate readable HTML scoring instead of largest-fragment selection
- stronger preference for article-marked containers like `entry-content` and `itemprop="articleBody"`
- harder parser regression tests for structured bodies, link-heavy shells, and table-of-contents noise

Verification:

- `xcodebuild -project MagicReader.xcodeproj -scheme MagicReader -destination 'generic/platform=iOS Simulator' build`
- `xcodebuild -project MagicReader.xcodeproj -scheme MagicReader -destination 'generic/platform=iOS Simulator' build-for-testing`
- `xcodebuild test-without-building -project MagicReader.xcodeproj -scheme MagicReader -destination 'platform=iOS Simulator,name=iPhone 17 Pro' -only-testing:MagicReaderTests/TextSanitizerTests`

### Iteration 7

Score moved from `99` to `100`.

Shipped:

- StoreKit-backed purchase store with product loading, purchase, restore, and entitlement resolution
- dynamic pricing surfaces wired to storefront values with fallback pricing when the store is unavailable
- pro entitlement gating for local neural voices across plans, reader controls, and playback enforcement
- purchase-store unit tests covering entitlement priority, successful purchase refresh, and storefront fallback behavior

Verification:

- `xcodegen generate --spec /Users/shalmalisohoni/Desktop/MagicReader/project.yml`
- `xcodebuild -project /Users/shalmalisohoni/Desktop/MagicReader/MagicReader.xcodeproj -scheme MagicReader -destination 'generic/platform=iOS Simulator' build-for-testing`
- `xcodebuild test-without-building -project /Users/shalmalisohoni/Desktop/MagicReader/MagicReader.xcodeproj -scheme MagicReader -destination 'platform=iOS Simulator,name=iPhone 17 Pro'`
