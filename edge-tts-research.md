# Edge TTS Research

## Goal

Pick the best offline speech path for an iPhone reading app that must not rely on any remote API.

## Shortlist

### Apple offline system voices

- Best practical shipping choice for this app today.
- Already available on iPhone with low latency, low integration cost, proper background audio behavior, and App Store-safe distribution.
- Premium and Enhanced voices sound materially better than the default voices when installed.

### Kokoro-82M

- Best open small-footprint quality candidate for a future bundled neural engine.
- The model card positions it as an `82M` parameter TTS model with an `Apache-2.0` license.
- Strength: strong quality-to-size tradeoff for edge deployment.
- Risk: shipping requires an embedded runtime, model conversion, iOS memory and thermal tuning, and voice asset packaging.

Source: [hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M)

### Piper

- Best mature local inference runtime for lightweight offline TTS deployment.
- The official repository describes Piper as a fast, local neural text-to-speech engine.
- Strength: practical runtime for edge devices and straightforward local execution.
- Risk: voice quality depends heavily on the selected voice model, and iOS integration still requires packaging and performance work.

Source: [OHF-Voice/piper1-gpl](https://github.com/OHF-Voice/piper1-gpl)

### MMS TTS

- Best multilingual research baseline in breadth, not the best shipping choice for this app.
- The English MMS TTS model card identifies it as a VITS-based model in the broader Massively Multilingual Speech project.
- Strength: language coverage.
- Risk: the `facebook/mms-tts-eng` model card is marked `CC-BY-NC 4.0`, which is not a good default for a commercial app path.

Source: [facebook/mms-tts-eng](https://huggingface.co/facebook/mms-tts-eng)

## Recommendation

For the app that exists in this repository, the best edge strategy is:

1. Ship with Apple offline Premium and Enhanced voices as the default speech path.
2. Use on-device Foundation Models for local text insight when available.
3. Add a bundled neural option with Kokoro first, using a local runtime that is practical on iPhone.

MagicReader now includes a first Kokoro prototype using `sherpa-onnx` for local inference, while keeping Apple offline voices as the low-latency fallback path.
