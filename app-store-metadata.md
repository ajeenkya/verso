# App Store Connect Metadata — MagicReader v1.0

Copy each field into App Store Connect when creating the listing. Character limits are noted; long fields have a primary draft plus a shorter fallback.

## Identifier and platform

- Primary language: English (U.S.)
- Bundle ID: `com.local.magicreader`
- SKU: `MAGICREADER_IOS_001`
- Platform: iOS (iPhone only — `TARGETED_DEVICE_FAMILY=1`)
- Minimum OS: iOS 17.0
- Category — primary: Productivity
- Category — secondary: Books

## App name (30 chars)

```
MagicReader: Read Aloud
```

Drops the brand-only listing and inserts the search verb users actually type (`read aloud`). 23 chars; well under Apple's 30-char ceiling. Brand is preserved as the lead token, so direct-brand searches still resolve.

Backup if name is taken:

```
Read Aloud: MagicReader
```

## Subtitle (30 chars)

```
Offline · Private · No cloud
```

28 chars. Names the differentiation lane (offline, private, no cloud) without re-spending "read aloud" — Apple does not double-count keywords across the name and subtitle, so this maximizes indexed surface area.

Alternatives:

```
Offline TTS for PDFs & articles
```

```
Listen to PDFs, articles & web
```

## Promotional text (170 chars, editable post-release without review)

```
Listen to any PDF, article, or page — read aloud on your iPhone. Two narrators. Fully offline. No account, no cloud, no tracking. The private way to read.
```

## Description (4000 chars)

```
Listen to any article, PDF, or page — read aloud on your iPhone, with zero cloud uploads.

Share a page from Safari, drop a PDF, paste an article, or scan printed text — then tap once to hear it read aloud in a natural voice. Everything happens on your iPhone, with no account required and no data sent to a server.

LOCAL-FIRST, BY DESIGN
• Your library lives on device. There is no cloud sync, no analytics, and no third-party tracking.
• Text extraction, narration, and listening insights all run locally.
• Apple Foundation Models power compact summaries on supported iPhones, with a heuristic fallback elsewhere.

TWO NARRATION ENGINES
• Apple offline voices — fast, low overhead, and even more lifelike when you download a Premium or Enhanced voice from iOS Accessibility settings.
• Kokoro neural narrator — a bundled on-device TTS prototype that runs through sherpa-onnx for richer, longer-form listening, with narration-aware chunking and stable pauses.

CAPTURE THE WAY YOU READ
• Share sheet — tap "Listen with MagicReader" from Safari, Mail, Messages, or any app to save the page, file, or text. The system share sheet is the only path that brings outside content in, so the app stays out of the unrestricted-web bucket.
• Live Text scan — point your camera at printed material and pull clean text into the library.
• Import files — bring in PDFs, plain text, and rich text from Files.
• Type or paste — drop your own text in directly.

LISTEN ON YOUR TERMS
• Mini player with background audio and lock-screen controls.
• Switch voices, engines, and speed on the fly.
• Resume from sentence boundaries so long-form narration sounds natural even after pauses.

NO ACCOUNTS, NO TRACKING
MagicReader does not require a sign-in. It does not collect personal data. It does not contact a server during playback. The only network request the app makes is the one-time fetch when you bring a page in through the share sheet — there is no in-app browser and no way to load arbitrary URLs from inside the app.

MAGICREADER+ (OPTIONAL SUBSCRIPTION)
The free plan keeps the offline reader, the share-sheet capture, and Apple voices forever. MagicReader+ unlocks the Kokoro neural narrator, an unlimited library, and on-device premium voices.

Why upgrade?
• Annual is the anchor — neural quality and unlimited library at less than a tenth of cloud-reader pricing.
• Founders Lifetime is a launch-only SKU. Pay once at v1.0 prices, listen for as long as you own iPhones.
• Monthly exists for trial weeks and trips.

Subscriptions auto-renew unless cancelled at least 24 hours before the renewal date. Manage or cancel in your Apple ID Settings.

REQUIREMENTS
iPhone running iOS 17 or later. The base install is under 80 MB. The Kokoro neural narrator is delivered as an On-Demand Resource that downloads on-device the first time you enable it (~250 MB, one-time, kept offline thereafter). Apple Foundation Models features require an Apple Intelligence-capable iPhone and a supported OS version.
```

## Keywords (100 chars, comma-separated, no spaces)

```
text,speech,pdf,epub,article,audio,book,scan,offline,private,voice,narrator,listen,tts,ocr,dyslexia
```

98 chars. Drops in-name tokens (`read`, `reader`, `aloud`, `magicreader`), drops zero-volume brand tokens (`kokoro`, `localfirst`), and removes the competitor brand `speechify` — Apple metadata sections 2.3 / 5.6 routinely reject competitor names in the keyword field. Adds high-intent format keywords (`pdf`, `epub`, `article`), the long-tail surface (`tts`, `ocr`), and `dyslexia` — a niche, high-conversion accessibility search where read-aloud apps over-index.

Backup if a specific keyword is contested:

```
text,speech,pdf,epub,article,audio,book,scan,offline,private,voice,narrator,listen,tts,study,focus
```

## Support URL

```
https://magicreader.app/support
```

If the domain is not registered yet, use a GitHub or Notion page until ready. Apple requires a working URL at submission.

## Marketing URL (optional)

```
https://magicreader.app
```

## Privacy policy URL (required)

```
https://magicreader.app/privacy
```

Draft text lives at `docs/privacy-policy.md`. Publish before submission.

## Copyright

```
© 2026 MagicReader
```

## Age rating

- Unrestricted Web Access: **No.** In v1.0 the only path that brings outside web content into the app is the iOS share sheet — a user-initiated, OS-mediated handoff. There is no in-app browser, no in-app URL paste field, and no way to load an arbitrary URL from inside the running app.
- All other categories: None.
- Expected rating: **4+.**

## What's New in This Version (4000 chars, first release)

```
First release.

• Read-aloud for PDFs, web articles, scans, and pasted text — fully on-device.
• Two narration engines: Apple offline voices and the optional Kokoro neural narrator.
• "Listen with MagicReader" share extension — one tap from Safari, Mail, Messages, or Files.
• On-device Live Text scanner and on-device summaries on Apple Intelligence iPhones.
• No account, no tracking, no cloud calls during playback. The neural narrator is delivered as an On-Demand Resource so the base install stays slim.
```

## App Review Information

- Demo account: not required (no login).
- Notes for reviewer:

```
MagicReader is local-first. There is no sign-in, no backend, and no analytics. To exercise the full app:

1. Open the app — the onboarding offers a sample document. Tap it to enter the reader, then press Play.
2. Try the share extension — open any web page in Safari, tap the share sheet, choose "Listen with MagicReader," then choose Listen now or Save for later.
3. Try the camera scan — Library tab → + → Scan.
4. Try the Kokoro engine — Voices tab → switch engine to Kokoro → pick a speaker. The neural model is delivered as an On-Demand Resource. On first use, the app will download ~250 MB and pre-warm the model; subsequent playbacks are instant and offline.

Web-access posture: there is no in-app browser, no in-app URL paste field, and no way to load arbitrary URLs from inside the app. The only path that brings outside web content in is the iOS share sheet, which is user-initiated and OS-mediated. This is why MagicReader does not declare unrestricted web access and is rated 4+.

When a user shares a URL via the share sheet, the app performs one URLSession fetch to extract readable text, then stores it locally. No further network calls happen during playback. MagicReader does not use UIWebView or WKWebView.
```

## Encryption export compliance

`ITSAppUsesNonExemptEncryption = NO` is set in Info.plist. App uses only iOS-provided HTTPS for the one-time link fetch. No additional cryptographic code is shipped. No CCATS filing required.

## Pricing and availability

- Tier: Free with In-App Purchase (subscriptions).
- IAP products to create in App Store Connect:
  - `com.local.magicreader.plus.monthly` — auto-renewable subscription.
  - `com.local.magicreader.plus.annual` — auto-renewable subscription.
  - `com.local.magicreader.lifetime.founders` — non-consumable.
- Availability: All territories. Re-evaluate per regional voice availability before adding mandatory localization.

## Required screenshots (caption-first, 2026 spec)

Apple now accepts a single 6.9" iPhone screenshot set if the app is iPhone-only. Submit at 1320 × 2868 (iPhone 16 Pro Max / 17 Pro Max simulator capture). 6.5" iPhone (1284 × 2778) is optional but recommended for older hardware.

**Frame template — apply to every screenshot:**

- Top 28% of the canvas: solid colored band (alternate Aurora Mist / Pewter Ink from the existing palette) carrying a 28pt SF Pro Rounded Bold headline (white, top-aligned) and a 16pt subhead. Headline must be legible at 120pt gallery thumbnail size — that is the only size that matters before the user has decided to tap.
- Middle 60%: device frame holding the actual capture, scaled to ~88% of canvas width, soft drop shadow.
- Bottom 12%: short attribute strip (icon + 12pt label) reinforcing the value prop in the band.
- Never let device chrome and headline compete. The headline wins, the device illustrates.

**Six-frame story (gallery order matters — first three are what the search row shows):**

1. **Headline:** `Two narrators. One private app.`  · **Sub:** `Apple voices and a bundled neural reader, fully on-device.` · **Shot:** Voices tab, both engines visible, Kokoro selected. *This is the unfair-advantage frame and ships first.*
2. **Headline:** `Listen to any PDF or article.` · **Sub:** `Share once. Hear it read aloud anywhere.` · **Shot:** Reader view mid-paragraph, mini player active, current sentence highlighted.
3. **Headline:** `Share. Tap. Listen.` · **Sub:** `From Safari, Mail, or Files in under 3 seconds.` · **Shot:** Safari share sheet showing "Listen with MagicReader."
4. **Headline:** `Your library lives on your iPhone.` · **Sub:** `No account. No cloud. No tracking.` · **Shot:** Library with three to five saved items.
5. **Headline:** `Scan it. Read it. Listen to it.` · **Sub:** `Point the camera at any printed page.` · **Shot:** Live Text scanner mid-capture with a snippet of recognized text overlaying.
6. **Headline:** `Go further with MagicReader+.` · **Sub:** `Unlimited library, premium voices, Founders Lifetime plan.` · **Shot:** Paywall card with the three tiers visible.

**Production checklist:**

- Capture from the iPhone 17 Pro Max simulator with Light Mode for frames 1, 2, 4, 5 and Dark Mode for frames 3 and 6 (contrast variety lifts gallery dwell time).
- Use the canned `SampleData.brewfordEssay` content for the Reader and Library captures so no third-party publisher mark is visible. Apple rejects screenshots with non-licensed third-party brand marks.
- Headlines must not include emojis. Apple's screenshot rules disallow them in 2026.
- Render at 3× then downsample to the target — sharper text at thumbnail size.

## App Preview video (20s, REQUIRED for 95+ listing)

Apple lets you ship up to three App Previews per locale. Ship one to start — the gallery shows it as the first cell and `~70%` of indie listings skip it, so this is the highest-ROI single asset before reviews accrue.

**Spec:** 20 seconds · 1080 × 1920 portrait · MP4 (H.264) · 30 fps · stereo AAC · `MagicReader_Preview_v1.mp4`. No third-party trademarks. No system UI captures of Maps, Safari logo lockups, or other Apple-protected marks beyond the share sheet handoff (which Apple permits).

**Storyboard (frame · duration · on-screen text · narration cue):**

| t | Shot | On-screen caption | Audio |
|---|---|---|---|
| 0.0–2.0s | Cold open: Safari article on iPhone, finger taps Share. | `Found something worth reading.` | Light keyboard tick, soft ambient pad in. |
| 2.0–4.5s | Share sheet appears, "Listen with MagicReader" icon highlighted, taps. | `Tap once.` | Crisp UI tick. |
| 4.5–6.5s | MagicReader opens; document fades into Reader view; play button pulses. | `Listen anywhere.` | Sample voice begins narrating in clean, natural cadence. |
| 6.5–10.0s | Hand backgrounds the app; lock-screen audio control becomes visible; airplane-mode glyph slides in. | `Even on a plane.` | Narration continues uninterrupted under cabin ambience. |
| 10.0–13.0s | Cut to Voices tab; finger toggles from Apple → Kokoro; voice change is audible mid-sentence. | `Two narrators. One private app.` | A/B audio cue: same line, two voices. |
| 13.0–16.0s | Library view scrolls past saved PDFs, articles, scans. | `Your library, on your iPhone.` | Pad swells. |
| 16.0–19.0s | Settings panel surfaces "No account · No cloud · No tracking" badges. | `No account. No cloud. No tracking.` | Pad resolves on a major chord. |
| 19.0–20.0s | End card: app icon, name `MagicReader`, subtitle `Read Aloud · Offline · Private`. | (only the end card) | Soft logo sting. |

**Production checklist:**

- Capture with iOS Screen Recording on the iPhone 17 Pro Max simulator at 60 fps, then conform to 30 fps in post.
- Disable simulator status-bar overrides; use `xcrun simctl status_bar override` to lock 9:41 / full battery / Wi-Fi on for visual consistency.
- Bed music: licensed track only (Artlist, Musicbed, or Epidemic Sound) — Apple rejects user-uploaded songs or copyrighted music in App Previews. Keep it under -14 LUFS so the narration sample reads cleanly.
- The final 1-second end card is mandatory: it is the still poster frame Apple uses if the user has autoplay off.
- Export with `ffmpeg -pix_fmt yuv420p -profile:v high -level 4.0` to match Apple's H.264 ingest constraints.

Optional second preview (post-launch): a 15-second "Listen anywhere offline" cut focused exclusively on the airplane-mode beat — strong retargeting hook.

## Localization

`SWIFT_EMIT_LOC_STRINGS=YES` is enabled, so additional locales can be added without code changes. v1.0 ships metadata in three locales — English (en-US), Spanish (es-ES), and Hindi (hi). All three share the same binary; only the App Store Connect metadata is localized. These two extra locales triple the indexed keyword surface and unlock the largest non-English iPhone markets (LATAM + Spain, and India / South Asia) with zero engineering cost.

### Spanish — es-ES

- **App name (30):** `MagicReader: Leer en voz alta`
- **Subtitle (30):** `Sin nube · Privado · Sin cuenta`
- **Keywords (100):** `lector,pdf,epub,artículo,voz,audio,libro,escanear,offline,privado,narrador,escuchar,tts,dislexia,ocr`
- **Promotional text (170):** `Escucha cualquier PDF, artículo o página leído en voz alta en tu iPhone. Dos narradores. Totalmente sin conexión. Sin cuentas, sin nube, sin rastreo.`
- **Description (first line):** `Escucha cualquier artículo, PDF o página leído en voz alta en tu iPhone, sin subidas a la nube.`

### Hindi — hi

- **App name (30):** `MagicReader: ज़ोर से पढ़ें`
- **Subtitle (30):** `ऑफ़लाइन · प्राइवेट · नो क्लाउड`
- **Keywords (100):** `पीडीएफ,ईपब,लेख,किताब,पढ़ें,सुनें,आवाज़,नैरेटर,ऑफ़लाइन,स्कैन,निजी,tts,ocr,डिस्लेक्सिया`
- **Promotional text (170):** `अपने iPhone पर कोई भी PDF, लेख, या वेबपेज ज़ोर से सुनें। दो नैरेटर, पूरी तरह ऑफ़लाइन। कोई अकाउंट, कोई क्लाउड, कोई ट्रैकिंग नहीं।`
- **Description (first line):** `कोई भी लेख, PDF, या पेज अपने iPhone पर ज़ोर से सुनें — बिना किसी क्लाउड अपलोड के।`

Native-speaker review pass is mandatory before submission for both locales. Hindi keyword spellings and Spanish accents are particularly sensitive to App Store Connect's keyword tokenizer; budget 1 hour with a native reviewer per locale.

## Editorial pitch (submit via App Store Connect → Featuring nominations)

Apple's Featuring team prioritizes apps with a clear, simple, App-Store-friendly pitch. The brief below is what to paste into the nomination form when the binary uploads.

**Title:** MagicReader — Local-first read-aloud for iPhone.

**One-sentence pitch:** A private, fully on-device read-aloud app for iPhone that turns any article, PDF, or scanned page into clean audio using two narrators — Apple's offline voices and a bundled neural narrator — with no account, no cloud, no tracking.

**Why now:** 2026 is the year on-device AI became table-stakes. Speechify and ElevenReader still depend on cloud uploads to do their job. MagicReader is the first read-aloud app that fully respects the post-iOS-18 privacy boundary: nothing leaves the device during playback.

**Who it's for:** Lawyers, clinicians, investors, and grad students reading sensitive material on the go; commuters who want to listen on the subway; accessibility-driven readers (low vision, dyslexia, focus support).

**Why Apple should feature:** Showcases iPhone-only iOS-17 craft (Live Text, Foundation Models, share extension, On-Demand Resources). Tier-S privacy posture matches Apple's 2026 brand direction. Caption-first screenshot set + App Preview video meet the 2026 Editorial team's quality bar for the Today tab.

**Categories of interest:** Today story, App of the Day, "Apps We Love", Productivity, "Made for iPhone" accessibility editorial, Privacy collection.

**Best contact moment:** 7 days before public launch (App Store editorial reviews on a weekly cadence). Re-pitch on day 0 if no response.
