# PhonoHelix

**Turn any sound into a playable instrument.**

PhonoHelix is an additive resynthesis synthesizer for Windows. Import any WAV/AIFF file and it is analysed into a detailed spectral model — harmonic partials, inharmonic peaks, noise bands and a percussive transient layer — that you can edit, morph over time, and play like any other instrument. Bells, percussion, keys, voices, field recordings: if you can record it, you can play it.

This repository distributes the **free demo version**. The full version is available on [Gumroad](https://analemmaaudio.gumroad.com/l/phonohelix).

## Download

**[Download the latest demo release](https://github.com/analemmaaudio/phonohelix-demo/releases/latest)**

1. Download `PhonoHelixDemo-win64-v1.0.zip` and extract it.
2. **VST3**: copy the whole `PhonoHelixDemo.vst3` folder into `C:\Program Files\Common Files\VST3\`, then restart your DAW and rescan plugins.
3. **Standalone**: run `Standalone\PhonoHelixDemo.exe` — keep `onnxruntime.dll` and the `Models` folder next to it (they power the ML pitch analysis).
4. Windows may show a SmartScreen warning because the binaries are not code-signed — click **More info → Run anyway**. The files are exactly what is published here (verifiable via the SHA-256 checksums in the release notes).

**Requirements**: Windows 10/11 64-bit, a VST3 host (for the plugin) or nothing at all (for the standalone).

The demo installs as `PhonoHelixDemo` and coexists peacefully with the full version — you can keep both side by side.

## What PhonoHelix does

- **Additive resynthesis**: up to 128 harmonic partials, 64 free-frequency inharmonic peaks and 32 noise bands, analysed from your own audio (up to 30 seconds per import)
- **64-band transient synthesiser**: reproduces the attack click/smack of percussion that pure sinusoidal models miss
- **ML pitch analysis**: CREPE-based pitch tracking for accurate analysis of tricky sources
- **256 time frames**: the sound evolves over time; every layer is editable per frame
- **Frame morphing**: 6 interpolation modes and per-partial morph speeds, from frozen timbres to constantly evolving motion
- **4 playback modes**: Manual (scrub the morph position yourself, with optional position LFO), Percussive, Decaying and Sustained (with a ping-pong body loop)
- **Deep editing**: per-partial amplitude/phase/pan/ITD, detune, drawable noise bands, 3 LFOs with drawable custom waveforms, velocity curves, portamento, up to 8-voice polyphony
- **70+ factory presets** derived from real instrument recordings

## Demo limitations

The demo lets you evaluate the core workflow end to end — **import your own audio, analyse it, play it, and edit harmonic amplitudes** — with these limits:

- Maximum **2 voices** and **4 frames** per preset
- A **reduced factory-preset** selection
- Output is muted for the last **3 seconds of every 120-second** cycle
- Deep editing is locked: the **Frame, Interpolation and LFO editors** are unavailable, the **Inharmonic, Noise and Transient editors are view-only**, and harmonic phase/pan/ITD editing is disabled (amplitude editing works)
- **Presets cannot be saved**
- The demo **cannot be activated** with a license key — the full version is a separate download that you receive when purchasing

## Full version

**[PhonoHelix on Gumroad — $59](https://analemmaaudio.gumroad.com/l/phonohelix)**

- One-time purchase, no subscription
- Offline licensing — no phone-home, no dongle
- Free updates within v1.x
- Windows 10/11 64-bit, VST3 + standalone

## Support

- Read the included **manual.pdf** first — it ships inside the demo zip
- Contact via [Gumroad messages](https://analemmaaudio.gumroad.com/l/phonohelix) (use the "Ask a question" / contact link on the product page)

---

© Analemma. PhonoHelix is commercial software; this demo is free to download and evaluate, but redistribution of the full version is not permitted.
