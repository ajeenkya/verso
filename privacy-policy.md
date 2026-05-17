# MagicReader Privacy Policy

Effective date: 2026-05-15

MagicReader is built around a simple principle: your reading should belong to you. This policy describes, in plain language, exactly what data MagicReader handles and how.

## Summary

- MagicReader has no servers and no accounts.
- MagicReader does not collect, transmit, or store personal data on any backend operated by us.
- All text extraction, narration, and on-device insights run locally on your iPhone.
- The app makes a network request only when you explicitly ask it to import a web link — and only to fetch that specific page.

## Data we do not collect

We do not collect any of the following:

- Account or sign-in data — there is no account system.
- Analytics events, crash reports, or usage telemetry.
- Advertising identifiers (IDFA) or any device tracking identifiers.
- Contacts, calendar entries, location, health data, or motion data.
- Audio recordings — MagicReader generates audio, it does not capture audio.
- The text you save, the documents you scan, the audio MagicReader generates, or any metadata about your library.

MagicReader does not use third-party analytics, attribution SDKs, advertising SDKs, crash reporters, or social SDKs.

## What stays on your device

The following information is created and stored only on your iPhone, inside the app sandbox and the shared App Group used by the share extension:

- Documents you add to the library (typed, scanned, imported, or shared).
- Reading progress, bookmarks, playback position, and voice preferences.
- Insight summaries generated locally by Apple Foundation Models (where supported) or by the on-device heuristic fallback.
- Counters that help the share extension know which actions you have used recently. These never leave your device.

Deleting MagicReader removes all of this data. Apple's iCloud Backup may include the app sandbox if you have iCloud Backup enabled in your Apple ID settings — that backup is controlled by Apple and we are not involved in it.

## Permissions we request

- Camera — used only when you tap "Scan" to capture printed text via Apple's Live Text. Images are processed on device and discarded after text is extracted.
- Notifications — not requested. MagicReader does not send push notifications.
- Photo library — not requested. MagicReader does not read your photo library.
- Microphone — not requested. MagicReader does not record audio.

## The one time MagicReader uses the network

When you share a link to MagicReader from another app (for example, Safari, Mail, or Messages), MagicReader uses iOS's standard `URLSession` to fetch that single page over HTTPS. The page's HTML is downloaded once, the readable article is extracted on device, and the resulting text is stored locally. No tracking parameters are added, no analytics call is fired, no third party is contacted.

Beyond that one-shot fetch, MagicReader does not call out to any network during playback, narration, library management, or insight generation.

## Children

MagicReader is rated 4+ on the App Store. We do not knowingly collect any personal information from anyone, including users under 13.

## In-app purchases

MagicReader+ subscriptions and the Founders Lifetime purchase are processed entirely by Apple through StoreKit. We never see your payment information. Apple's privacy policy governs the purchase transaction itself. Once a purchase is verified by StoreKit, MagicReader records the entitlement locally on device.

## Your rights

Because we do not hold any of your data on a server, there is nothing to export, correct, or delete on our side. To remove all MagicReader data from your iPhone, delete the app. To request a refund for an in-app purchase, contact Apple support — the transaction is handled by Apple.

## Changes to this policy

If MagicReader ever changes how data is handled, this policy will be updated and the effective date above will change. We will not retroactively reduce your privacy without a notice in the app.

## Contact

Questions about this policy can be sent to: support@magicreader.app

This policy is also published at https://ajeenkya.github.io/magicreader/privacy.
