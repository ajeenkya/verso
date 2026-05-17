# Share and Listen PRD

## Status

Proposed on March 17, 2026.

Target platform: iOS.

## Product decision

MagicReader will ship a native iOS share extension named `Listen with MagicReader`.

The MVP supports single-item shares of:

- text
- URLs
- supported files

The MVP exposes two actions:

- `Listen now`
- `Save for later`

`Listen now` always hands off to the full app because playback, durable storage, and post-import processing already live there. `Save for later` writes a pending import into App Group storage so the share completes without forcing an app switch.

`Play next`, `Quick Listen`, backend-backed email forwarding, browser extensions, and account-level source integrations are later phases.

## Why this matters

MagicReader already imports typed text, files, scans, and links. The missing piece is the actual moment of capture.

Today the user has to:

1. copy a link or text
2. switch to MagicReader
3. choose an import path
4. paste or attach content
5. wait for parsing
6. start playback

That is too much work for a behavior that should feel native and immediate.

## Goal

Let a user go from content they found in another app to audio in one decisive action after opening the system share sheet.

## Research takeaways

The strongest patterns from current apps are consistent:

- Matter treats saving and parser quality as core product behavior, not plumbing.
- Readwise Reader turns the share action into a real decision point and explicitly documents Safari as the more reliable path for some logged-in or paywalled pages.
- GoodLinks reduces friction with one-tap save behavior.
- Instapaper still shows the value of broad, simple save surfaces.
- Speechify optimizes for immediate listening, not just deferred reading.

Implications for MagicReader:

- share is not enough without fast follow-through
- parsing quality is part of the feature
- Safari should be the preferred capture path for difficult web content
- the first action must stay simple

## Goals

- Make MagicReader appear as a natural share target from Safari, Mail, X, and other iOS apps.
- Support the most common payloads without asking the user to re-enter data.
- Start audio quickly when the user chooses `Listen now`.
- Save reliably when the user chooses `Save for later`.
- Keep the design compatible with MagicReader's local-first architecture.

## Non-goals for MVP

- server-backed email forwarding addresses
- Gmail or IMAP sync
- X bookmark sync or account-level import
- desktop browser extensions
- multi-item share batches
- full queue management
- perfect paywall bypass

## Current product baseline

### What already exists

- `DocumentImportService` imports typed text, files, scans, and links.
- `LibraryStore` persists documents and queues local insight generation.
- `PlaybackCoordinator` handles immediate playback of a saved document.
- link import already fetches and sanitizes readable text locally

### What is missing

- no share extension target
- no App Group storage shared between app and extension
- no pending import model
- no source metadata on documents
- no limited-capture state or Safari fallback UX

## MVP decisions

### Entry points

The MVP should work from:

- Safari
- Mail
- X when it shares text or a URL
- Chrome and other iOS browsers
- any app that shares one supported item

### Share label

Use `Listen with MagicReader` as the share-sheet label so the action is explicit.

### Supported payloads

| Payload | MVP behavior |
| --- | --- |
| selected text or plain text | import directly and allow immediate playback |
| URL only | stage the URL, fetch in app, parse, save, then play if requested |
| URL plus title or excerpt | use shared metadata immediately, refine after fetch |
| PDF, TXT, MD, RTF | route through existing file import logic |
| multiple items | reject politely and ask the user to share one item at a time |

### Primary actions

The extension should expose only two primary actions in MVP:

- `Listen now`
- `Save for later`

Reason:

- `Listen now` covers the main value proposition.
- `Save for later` covers non-interruptive capture.
- `Play next` is useful, but it requires queue semantics the current app does not have.

### Behavior when audio is already playing

If the user chooses `Listen now` while MagicReader is already speaking, the main app should present a lightweight confirmation:

- `Replace current audio`
- `Save instead`

Do not build general queueing into MVP.

### App launch behavior

- `Listen now` launches the full app after staging the intake item.
- `Save for later` should not force an app launch.

### Storage behavior

The extension writes a `PendingImport` record into an App Group container.

For `Save for later`:

- direct text and file payloads should be fully materialized into the shared library if feasible
- URL-only payloads may be stored as pending placeholders and completed on next app launch

This keeps the share action fast without overloading the extension with network and parsing work.

## User stories

- As a user reading a blog post in Safari, I want to tap Share, choose MagicReader, and hear the article quickly.
- As a user sharing selected text, I want MagicReader to respect the exact text I shared instead of refetching the whole page.
- As a user who finds something interesting in Mail or X, I want to save it without manual copy-paste.
- As a user who is already listening to something else, I want MagicReader to avoid unexpectedly interrupting audio.
- As a user who shares a difficult page, I want a clear limited-capture message and a better fallback path.

## UX flow

### Extension screen

The extension UI should be compact and action-oriented.

Show:

- source app name if available
- title if available
- one-line excerpt if available
- payload type badge such as `Text`, `Link`, or `PDF`

Primary buttons:

- `Listen now`
- `Save for later`

Secondary affordance:

- collapsed `Add note`

Do not ask for tags, folders, or voice settings here.

### Scenario A: Safari URL to immediate listening

1. User taps Share in Safari.
2. User chooses `Listen with MagicReader`.
3. Extension previews the URL metadata.
4. User taps `Listen now`.
5. Extension writes `PendingImport` to App Group storage.
6. Extension opens MagicReader.
7. MagicReader shows a loading state immediately.
8. App fetches the page, extracts readable text, saves the document, and starts playback.

### Scenario B: selected text to immediate listening

1. User selects text in Safari or another app.
2. User shares to MagicReader.
3. User taps `Listen now`.
4. Extension stages the shared text.
5. MagicReader opens, imports the text directly, and starts playback without refetching.

### Scenario C: share for later without app switch

1. User shares a URL, text snippet, or file.
2. User taps `Save for later`.
3. Extension persists a pending item or fully materialized shared document.
4. Extension dismisses back to the source app.
5. On next app launch, MagicReader finalizes any pending imports and shows them in the library.

### Scenario D: weak or limited capture

1. User shares a page from a source that only exposes a bare URL or weak content.
2. Import completes with low confidence.
3. MagicReader saves the item with a limited-capture state.
4. The UI offers `Open in Safari for full capture`.

## Content handling rules

### Text-first rule

If the payload contains enough user-visible text:

- prefer the shared text over a network refetch
- guess the title from the first meaningful line if needed
- store the original URL too if one is available

This is the fastest and most reliable path for selected text.

### URL-first rule

If the payload is mostly a URL:

- store the original URL immediately
- defer network fetch and readable extraction to the main app when possible
- save canonical URL after resolution

### Hybrid rule

If the extension receives both URL and excerpt:

- save the excerpt as provisional content
- replace it with richer parsed content if fetch succeeds later
- keep the provisional content if fetch fails

### File rule

If the shared item is a supported file:

- reuse the existing file import logic
- preserve source-app metadata when available

## Capture quality model

Each shared import should end in one of these states:

- `pending`
- `processing`
- `ready`
- `limited`
- `failed`

Rules:

- `ready` means the document is good enough for normal reading and playback.
- `limited` means MagicReader saved what it could, but the content is probably incomplete or weak.
- `failed` should be rare and should preserve enough metadata for retry where possible.

### Weak capture signals

Mark an import as `limited` when one or more of these are true:

- extracted body is below a minimum body threshold
- body is dominated by boilerplate or navigation
- page fetch fails but a provisional excerpt exists
- source is known to provide only weak URL handoff and the fetched page is blocked

### User-facing copy

Use simple language:

- `Saved to MagicReader`
- `Preparing to listen`
- `Saved with limited content`
- `Open in Safari for fuller capture`

## Deduplication rules

MagicReader should avoid duplicate library items created from the same content across Safari, Mail, and X.

Use these keys in order:

1. canonical URL
2. normalized original URL
3. content hash for shared text
4. weak fallback of normalized title plus close timestamp

When a duplicate is found:

- keep the existing document ID
- update metadata if the new import is better
- update playback intent only if the new action was explicitly `Listen now`

## Acceptance criteria

| Scenario | Acceptance criteria |
| --- | --- |
| selected text -> Listen now | app opens, document is created, and speech starts without a network fetch |
| Safari URL -> Listen now | app opens immediately, loading state appears, document is saved, and playback starts after extraction |
| file -> Save for later | user returns to source app, and the item appears in MagicReader on next launch without manual re-import |
| duplicate URL share | no duplicate library item is created |
| weak capture | item is saved as `limited` and offers Safari fallback |
| audio already playing -> Listen now | user is asked to replace current audio or save instead |

### Performance targets

- direct text share to visible app handoff: under 2 seconds on a modern device
- direct text share to speech start: under 3 seconds
- URL share to visible loading state: under 2 seconds after action tap
- URL share to speech start: under 6 seconds median on a strong connection for an extractable page

## Metrics

Track:

- share-to-saved success rate
- share-to-first-audio time
- percent of share actions by type
- duplicate rate
- limited-capture rate by source app
- percent of `Save for later` shares that are later opened

Launch-quality targets:

- at least 95 percent share-to-saved success for supported payloads
- duplicate rate below 3 percent
- limited-capture rate low enough to justify keeping the current extractor, otherwise prioritize parser upgrade next

## Technical design

### Shared models

Add new shared models, for example:

- `PendingImport`
- `PendingImportPayload`
- `PendingImportAction`
- `ImportCaptureState`

Suggested fields:

- `id`
- `createdAt`
- `sourceApp`
- `payloadType`
- `sharedText`
- `sharedURL`
- `sharedTitle`
- `sharedExcerpt`
- `note`
- `requestedAction`
- `captureState`

### Storage

Move share-related persistence to an App Group container.

Recommended approach:

- keep a shared `pending-imports.json`
- move or mirror library storage so the main app and extension can coordinate safely
- use file coordination or a serialized access layer to avoid races

### Main-app handoff

`Listen now` path:

1. extension writes `PendingImport`
2. extension opens MagicReader
3. app consumes the pending item
4. app imports and saves the document
5. app starts playback

`Save for later` path:

1. extension writes `PendingImport` or a fully materialized shared document
2. extension dismisses
3. main app consumes pending items on next launch and upgrades placeholders as needed

### ReaderDocument changes

Extend `ReaderDocument` with metadata needed for shared imports:

- `originalURL`
- `canonicalURL`
- `sourceApp`
- `shareNote`
- `captureState`
- `captureUpdatedAt`

Consider adding two source kinds:

- `sharedText`
- `sharedLink`

### Service changes

#### `DocumentImportService`

Add import entry points for:

- pending shared text
- pending shared URL
- pending shared file

Keep extraction and sanitization logic centralized here.

#### `LibraryStore`

Add:

- pending import consumption
- duplicate detection and merge rules
- support for `captureState`

#### `PlaybackCoordinator`

Add:

- handoff entry point for `Listen now`
- replace-confirmation flow when audio is already active

### Implementation surface

Likely file and module changes:

- `project.yml`
- `MagicReader/App/MagicReaderApp.swift`
- `MagicReader/Models/ReaderDocument.swift`
- `MagicReader/Services/DocumentImportService.swift`
- `MagicReader/Services/LibraryStore.swift`
- `MagicReader/Services/PlaybackCoordinator.swift`
- new share-extension target files
- new shared storage models and helpers

## Risks and mitigations

### Extension time and memory limits

Risk:

- heavy parsing inside the extension will be fragile

Mitigation:

- keep the extension lightweight and stage work into the main app

### Save-for-later consistency

Risk:

- if only the main app can finish imports, a silent save can feel unreliable

Mitigation:

- persist a real pending record in shared storage and surface it as a placeholder on next app launch

### Source variability

Risk:

- different apps provide different payload quality

Mitigation:

- prioritize text when present
- use Safari fallback for fuller capture
- track limited-capture rate by source

### Parser quality

Risk:

- current extraction may be too weak for production share behavior

Mitigation:

- instrument limited captures
- upgrade extraction next using the options already documented in [docs/text-sanitization-research.md](/Users/shalmalisohoni/Desktop/MagicReader/docs/text-sanitization-research.md) if needed

## Rollout plan

### Phase 1: Share MVP

- share extension target
- App Group pending-import storage
- `Listen now`
- `Save for later`
- text, URL, and supported file payloads
- duplicate detection
- limited-capture state

### Phase 1.5: Friction reduction

- `Quick Listen`
- remembered last action
- better placeholders for pending URL imports

### Phase 2: Queue and source expansion

- `Play next`
- queue-aware playback
- newsletter ingestion
- desktop browser extensions
- account-level source integrations

## Recommendation

Ship the native share flow now, but keep the MVP narrow. The highest-value version is not a full inbox platform. It is a reliable `Listen now` and `Save for later` share path that feels native, respects local-first constraints, and gives MagicReader a fast route from discovery to audio.

## Sources

- [Matter: Universal Save-It-Later](https://hq.getmatter.com/updates/universal-save-it-later)
- [Matter: Better article parsing](https://hq.getmatter.com/updates/better-article-parsing)
- [Matter: Notes](https://hq.getmatter.com/updates/notes)
- [Readwise Reader: Saving content](https://docs.readwise.io/reader/docs/saving-content)
- [Readwise Reader: Email newsletters](https://docs.readwise.io/reader/docs/faqs/email-newsletters)
- [Readwise: Import from Twitter/X](https://docs.readwise.io/readwise/docs/importing-highlights/twitter)
- [GoodLinks: How to save links](https://goodlinks.app/help/how-to-save/)
- [Instapaper: How to save](https://www.instapaper.com/save)
- [Instapaper: Save by email](https://www.instapaper.com/save/email)
- [Speechify: Introducing Speechify 4 for iOS](https://speechify.com/news/introducing-speechify-4-for-iOS/)
- [Speechify: Import a webpage from a URL](https://speechify.com/blog/import-a-webpage-from-a-url/)
