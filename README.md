# POLYWORK // Modular Browser DAW & DSP Synthesizer

A zero-dependency, single-file modular synthesizer and digital signal processing (DSP) playground built with vanilla JavaScript, Web Audio API, and an inlined `AudioWorklet`. POLYWORK implements band-limited oscillators, Karplus-Strong physical string modeling, a 2x oversampled Moog 4-pole ladder filter, and stereo algorithmic reverb from scratch—paired with a draggable node-graph patch bay, live oscilloscope/FFT analyzer, 16-step sequencer, and offline 16-bit WAV export.

![Web Audio](https://img.shields.io/badge/Audio-Blob--URL%20AudioWorklet-22d3ee?style=flat-square)
![DSP](https://img.shields.io/badge/DSP-Custom%20Float32%20Engine-f472b6?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Single%20File%20HTML-34d399?style=flat-square)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero-0f172a?style=flat-square)

> **Live Demo:** `https://<your-username>.github.io/<your-repo-name>/` *(Rename `synth.html` to `index.html` for a root GitHub Pages URL, or append `/synth.html`)*

<!--
Start the audio engine, enable the 16-step sequencer, capture a screenshot of the patch bay
and live FFT spectrum as `preview.png`, and uncomment the line below:
![POLYWORK Modular Synth](preview.png)
-->

---

## Key Capabilities

* **Inlined Blob-URL `AudioWorklet`:** Dynamically bundles the `<script id="dsp-core">` engine into a `Blob` URL at runtime to run real-time, sample-accurate DSP on the dedicated audio rendering thread without external worker files.
* **Custom DSP Engine (`window.DSP_CORE`):**
  * **Karplus-Strong String (`KarplusStrongString`):** Physical plucked-string synthesis using a seeded LCG noise burst with zero-DC offset removal, fractional delay-line interpolation, and exact 1-pole loop filter phase-delay compensation (`d / (1 - d)`).
  * **PolyBLEP Oscillator (`PolyBlepOsc`):** Band-limited, anti-aliased Sawtooth, Square, Triangle, and Sine waveforms (also powering the LFO modulator).
  * **Moog 4-Pole Ladder Filter (`MoogLadderFilter`):** 2x oversampled Huovilainen-style nonlinear `tanh` 4-pole low-pass filter with resonance up to self-oscillation.
  * **Algorithmic Stereo Reverb (`AlgorithmicReverb`):** Freeverb-inspired stereo network featuring 8 parallel low-pass comb filters and 4 series all-pass diffusers per channel with a 23-sample stereo spread.
  * **Numerical Safety:** Every stage enforces denormal flushing (`|x| < 1e-18 -> 0`), NaN sanitization, and a soft `Math.tanh` master bus limiter.
* **Interactive Node-Graph Patch Bay:** Drag modules freely across the canvas and click output/input ports to dynamically connect or disconnect audio (cyan) and CV modulation (amber) SVG Bezier cables.
* **Real-Time Telemetry:** Dual-canvas live waveform oscilloscope and 64-bar FFT frequency spectrum (`AnalyserNode`, `fftSize = 1024`) with live peak metering and a real-time `DSP: FINITE OK` NaN watchdog.
* **Offline 16-Bit PCM WAV Export:** Renders a 3-second stereo 48 kHz sequence offline using the exact same `DspGraphEngine` and downloads `polywork_dsp_export.wav`.

---

## Signal Flow & Architecture

```text
Main Thread (UI, Sequencer, Patch Bay)
  ├── Draggable Nodes & SVG Cable Matrix
  ├── 16-Step Sequencer (120 BPM) + C4–C5 Keyboard
  └── postMessage({ params, routes, note })
          │
          ▼
AudioWorklet Thread ('modular-dsp' via Blob URL)
  ┌─────────────────────┐   ┌───────────────────┐
  │ KarplusStrongString │   │   PolyBlepOsc     │
  └──────────┬──────────┘   └─────────┬─────────┘
             └───────────┬────────────┘
                         ▼
               ┌───────────────────┐      ┌───────────────┐
               │ MoogLadderFilter  │◄─────┤ LFO Modulator │ (Cutoff CV)
               └─────────┬─────────┘      └───────────────┘
                         ▼
               ┌───────────────────┐
               │ AlgorithmicReverb │ (8 Comb + 4 Allpass Stereo)
               └─────────┬─────────┘
                         ▼
               ┌───────────────────┐
               │ Master Bus (tanh) │ ──► AnalyserNode (Scope + FFT) ──► Speakers
               └───────────────────┘
```

### Built-In Presets

| Preset | Character | Default Routing |
| :--- | :--- | :--- |
| **Karplus Cathedral** | Warm plucked harp/string with long cavernous reverb tail | `KS + Osc -> Moog -> Reverb -> Out` (`LFO -> Cutoff`) |
| **Moog Acid Ladder** | High-resonance (`3.35`) squelchy sawtooth bass with deep LFO sweep | `Osc -> Moog -> Reverb -> Out` (`LFO -> Cutoff`) |
| **Hybrid String + Osc** | Blended triangle oscillator and long-decay string drone | `KS + Osc -> Moog -> Reverb -> Out` (`LFO -> Cutoff`) |

---

## Controls & Patching Guide

| Control | Action |
| :--- | :--- |
| **Start Audio Engine** | Initializes the `AudioContext`, loads the Blob `AudioWorklet`, and toggles audio playback |
| **Drag Node Headers** | Reposition any DSP module inside the patch bay |
| **Click Output Port -> Input Port** | Connect a new patch cable, or click an existing pair again to disconnect it |
| **Seq: OFF / ON** | Toggles the 16-step 120 BPM sequencer; click individual steps to toggle notes on/off |
| **Pluck String / C4–C5 Keys** | Manually trigger the Karplus-Strong string excitation and oscillator envelope |
| **Export 16-bit WAV** | Renders 3 seconds of your current patch and sequencer pattern to `polywork_dsp_export.wav` |

---

## Quick Start

> **Important:** Browsers require a secure context (`http://localhost` or `https://`) to register an `AudioWorklet`. Opening `synth.html` directly via `file://` may display `WORKLET NEEDS HTTP(S)`.

### Run Locally
Serve the file with any lightweight local HTTP server:

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
python3 -m http.server 8000
```

Then open `http://localhost:8000/synth.html` in Chrome, Edge, Firefox, or Safari.

### Deploy on GitHub Pages
1. Rename `synth.html` to `index.html` (optional, for a clean root URL).
2. Open repository **Settings > Pages**.
3. Set **Source** to **Deploy from a branch** (`main`, `/root`) and click **Save**.

---

## Roadmap for Next Iterations

* **Automated Headless DSP Test Suite:** Extract `<script id="dsp-core">` in Node.js to run buffer stress tests across extreme cutoff/resonance sweeps and verify zero NaNs, zero clipping, and accurate Karplus-Strong pitch tracking.
* **Web MIDI API Support:** Bind hardware MIDI keyboards and CC knobs directly to `triggerFreq()` and module parameters.
* **QWERTY Keyboard Mapping:** Wire physical `A`–`K` keydown events to the C4–C5 keyboard for playable desktop performance.
* **Polyphonic Voice Allocator:** Expand `DspGraphEngine` from monophonic to an 8-voice polyphonic voice pool with per-voice ADSR envelopes.
