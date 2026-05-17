# Text Sanitization Research

## What we shipped now

This pass keeps the dependency footprint at zero and fixes the immediate product issues locally:

- Strip common Markdown markers before storage and before speech.
- Merge hard-wrapped lines into readable paragraphs.
- Drop obvious web boilerplate from link imports before saving.
- Route both Apple TTS and Kokoro through the narration-aware speech path.
- Add heuristic punctuation to long punctuation-free spans so TTS has breathing room.

## OSS options worth adopting next

### 1. Mozilla Readability

Source: [mozilla/readability](https://github.com/mozilla/readability)

Why it matters:

- It is the canonical open-source "Reader View" style article extractor.
- It is stronger than our heuristic regex pass for isolating the main article body from nav, footer, share bars, and recommendation rails.
- Best fit if we are willing to run Readability JavaScript in a `WKWebView` or bridge it through JavaScriptCore.

### 2. swift-readability

Source: [Ryu0118/swift-readability](https://github.com/Ryu0118/swift-readability)

Why it matters:

- It is a Swift package that wraps the Reader View style extraction flow for Apple platforms.
- It is the lowest-friction path if we want article extraction without maintaining our own scoring heuristics.

### 3. SwiftSoup

Source: [scinfu/SwiftSoup](https://github.com/scinfu/SwiftSoup)

Why it matters:

- Pure Swift HTML parsing and sanitization.
- Strong option if we want deterministic DOM cleanup on-device without shipping a JS pipeline.
- Good fit for stripping scripts, nav/footer/aside blocks, and class or id based noise before running readability scoring.

### 4. swift-markdown

Source: [swiftlang/swift-markdown](https://github.com/swiftlang/swift-markdown)

Why it matters:

- Useful when imported content is actually Markdown, not HTML.
- Lets us parse Markdown structurally instead of stripping markers with heuristics.
- Good future path if we want richer rendering while still deriving speech-safe plain text.

### 5. sherpa-onnx punctuation

Source: [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)

Why it matters:

- We already ship `sherpa-onnx` for Kokoro.
- The project includes offline punctuation restoration support, which is directly relevant for monotone narration caused by punctuation-free text.
- Best next model path if we want better sentence restoration than heuristics, still fully on-device.

## Research papers worth tracking

### Fast and Accurate Capitalization and Punctuation for Automatic Speech Recognition Using Transformer and Chunk Merging

Source: [arXiv:2001.00563](https://arxiv.org/abs/2001.00563)

Why it matters:

- Strong baseline for punctuation and casing restoration.
- Useful reference for chunked inference, which maps well to our paragraph and speech chunk pipeline.

### A Light-Weight and Efficient Punctuation and Word Casing Prediction Model for On-Device Streaming ASR

Source: [arXiv:2407.13142](https://arxiv.org/abs/2407.13142)

Why it matters:

- Explicitly focused on on-device constraints.
- Relevant if we want to upgrade from heuristics to a small punctuation model without regressing startup or battery.

## Recommendation

If we want the biggest quality jump per unit of work:

1. Keep the current local sanitizer for basic cleanup and TTS safety.
2. Add `SwiftSoup` or `swift-readability` for proper article extraction.
3. Add `sherpa-onnx` punctuation restoration later for punctuation-free imports that still sound flat after cleanup.
