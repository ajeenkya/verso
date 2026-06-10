# Verso

Marketing site and public assets for **Verso**, a local-first iOS reading and listening app. Your reading stays on your device.

**Status:** live at [ajeenkya.github.io/verso](https://ajeenkya.github.io/verso/). App source is private; this repo hosts the GitHub Pages site, privacy policy, support page, and store assets.

## What Verso does

- Import articles by sharing a link, scanning printed text, or typing.
- Read aloud with offline Apple voices or a bundled Kokoro neural TTS engine.
- Generate compact listening insights on device with Apple Foundation Models.
- Never sends your library, text, or audio to any server.

## Screenshots

App Store screenshots live under [`screenshots/raw/`](screenshots/raw/):

- `frame_01_two_narrators_.png`: voice picker (offline Apple + Kokoro)
- `frame_02_reader_listening_.png`: read-along mode with sentence highlighting
- `frame_03_share_sheet_.png`: import via share sheet
- `frame_04_library_.png`: library view
- `frame_05_scan_.png`: scan printed text
- `frame_06_paywall_.png`: paywall

## Repo contents

| Path | Purpose |
|---|---|
| `index.html` | Landing page, served via GitHub Pages |
| `privacy/`, `privacy-policy.md` | Privacy policy (referenced by App Store listing) |
| `support/` | Support page |
| `screenshots/` | App Store screenshot assets |
| `app-store-metadata.md` | App Store Connect metadata source |
| `app-store-submission-checklist.md` | Submission checklist |
| `*-research.md`, `market-research-*.md`, `share-and-listen-prd.md` | Working docs |

## Tech

Static site (HTML + CSS), served by GitHub Pages. The iOS app itself is SwiftUI, bundled Kokoro TTS for on-device neural voices, Apple Foundation Models for on-device summarization.

## Links

- Live site: [ajeenkya.github.io/verso](https://ajeenkya.github.io/verso/)
- Privacy: [ajeenkya.github.io/verso/privacy/](https://ajeenkya.github.io/verso/privacy/)
- Support: [ajeenkya.github.io/verso/support/](https://ajeenkya.github.io/verso/support/)

## License

Site content (c) 2026 Verso. App source is private.

---

Built by [Ajeenkya Bhatalkar](https://ajeenkya.github.io).
