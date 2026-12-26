<div align="center">

# HARMONIX PRO

**Vision-Controlled Free-Reed Physical Modeling Harmonica Workstation**

Play a physically modeled 10-hole harmonica in your browser using dual-hand webcam tracking, mouse/touch, or keyboard — with real-time Wah-Wah formants, continuous reed bending, Persian *Tahrir* (تحریر) ornamentation, and an interactive tablature coach.

**[▶ Live Demo](https://artorki.github.io/harmonica/)**

![Zero Build](https://img.shields.io/badge/build-zero--build%20single%20file-06b6d4?style=flat-square)
![Web Audio API](https://img.shields.io/badge/audio-Web%20Audio%20API-f59e0b?style=flat-square)
![MediaPipe Hands](https://img.shields.io/badge/vision-MediaPipe%20Hands-10b981?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/UI-Tailwind%20CSS-38bdf8?style=flat-square)

</div>

---

## Overview

**HARMONIX PRO** is a zero-build, single-file web application (`index.html`) that combines **MediaPipe Hands** computer vision, **1-Euro adaptive signal filtering**, and a **custom Web Audio API free-reed synthesizer** to turn everyday hand gestures—or a mouse and keyboard—into an expressive harmonica workstation.

No backend, bundler, or installation is required. All video tracking and audio synthesis execute locally in the browser.

## Table of Contents

- [Features](#features)
- [Signal Flow](#signal-flow)
- [Getting Started](#getting-started)
- [How to Play](#how-to-play)
  - [Dual-Hand Webcam Mode](#dual-hand-webcam-mode)
  - [Virtual Hands Mode (No Webcam)](#virtual-hands-mode-no-webcam)
  - [Keyboard & Override Controls](#keyboard--override-controls)
- [Acoustic Models & Tunings](#acoustic-models--tunings)
- [Built-in Tablature Repertoire](#built-in-tablature-repertoire)
- [Calibration & Live Tuning Parameters](#calibration--live-tuning-parameters)
- [Project Structure](#project-structure)
- [Technical Notes & Requirements](#technical-notes--requirements)

---

## Features

### Dual-Hand Vision Tracking (MediaPipe Hands)
- **Scale- and pose-invariant pinch measurement**: Computes pure 2D thumb-to-index distance (`landmarks 4 ↔ 8`) normalized by a composite palm reference scale (`max` of wrist→middle MCP, wrist→index MCP, knuckle width × 1.45, and index phalanges × 2.15), minus an anatomical finger-pad contact offset (`0.14 × palmLen`) so closed pinches register accurately as `0.00`.
- **1-Euro adaptive filtering**: Smooths pinch ratios, palm height, wrist roll angle, and all 21 rendered landmarks per hand (X & Y) to eliminate jitter during sustained notes while staying responsive during rapid articulations.
- **Magnetic Schmitt-Trigger hole lock**: Prevents accidental hole skipping from micro-tremors using configurable hysteresis, a non-linear pitch-gravity plateau curve, and a `100 ms` vertical cross-talk freeze when switching between Blow and Draw.
- **Playable finger-span modes**: Focus your finger pinch range onto fewer holes for wider, easier-to-hit zones:
  - **Melodic Core** (Holes `3–7`, 2× wider zones — default)
  - **Extended Melody** (Holes `2–8`, 1.43× wider zones)
  - **Full 10-Hole** (Holes `1–10`)
- **Flexible hand assignment**: Includes a one-click **Swap L/R** toggle, continuity-based swap protection when hands cross, and automatic single-hand breath assist before a dual-hand session is established.

### Free-Reed Physical Modeling Audio Engine
- **Custom 40-harmonic brass reed `PeriodicWave`**: Models a suppressed fundamental with strong 2nd–7th harmonics for an authentic free-reed timbre (no synthetic sub-oscillators).
- **Three coupled reed oscillators**: Primary reed, twin/sympathetic secondary reed (detuned per model), and subtle adjacent-hole major-3rd comb bleed (`1.2599×`).
- **Dynamic harmonic brightness & asymmetric saturation**: Lowpass brightness tracks airflow pressure, feeding a `4×` oversampled asymmetric `tanh` waveshaper that mimics the brass reed clipping against the reedplate.
- **Slot-modulated breath turbulence & attack chiff**: Pink/white noise is amplitude-modulated at the reed frequency to simulate air puffing through the vibrating slot, paired with a brief chamber air-puff transient on each attack.
- **Acoustic body resonator bank**: Fixed peaking resonators modeling the comb cavity (`590 Hz`), nasal reedplate honk (`1180–1420 Hz`), stamped steel coverplate sheen (`2850 Hz`), and natural high-cut roll-off (`4600–5600 Hz`).
- **Expressive physics cues**: Attack inertia pitch sag (`-15 ct` decaying over `~28–35 ms`), breath-pressure pitch flattening (up to `-8.5 ct`), and subtle organic micro-vibrato (`5.4 Hz`).
- **Studio master chain**: Optical `DynamicsCompressor` (`-20 dB`, `4.5:1`), procedural stereo room `ConvolverNode` reverb (`1.4 s` impulse response), and an `AnalyserNode` (`fftSize = 1024`) driving a live time-domain waveform and 48-bar FFT spectrum.

### Expressive Articulation & Ornamentation
- **Hand-Cupping Wah-Wah Chamber**: Left-hand pinch + velocity dynamically sweep dual Biquad formant filters (`460–1480 Hz` / `1120–2600 Hz`) and a coverplate lowpass (`1150–5750 Hz`).
- **Velocity-Driven Vibrato**: Left-hand pinch micro-oscillations (`dP/dt`) add `6.2 Hz` vibrato (up to `28 ct` depth).
- **Auto-Tahrir (تحریر) Ornamentation**: Fast left-hand pinch flicks (`|dP/dt| > 2.35`) trigger a rapid `~11.5 Hz` trill alternating `+2` semitones (toggleable on/off).
- **Continuous Reed Bending**: Supports authentic draw bends (Holes `1–6` in Richter) and high-register blow bends (Holes `8–10` in Richter), with per-hole maximum bend depth in semitones.

### Interactive Tablature Coach & Visualizer
- **Scrolling tablature player**: Built-in piano-roll-style harmonica tab ribbon with **Wait For My Note** coach mode (pauses until you match the target hole, direction, and bend within `±0.3 st`), tempo slider (`50%–160%`), score & streak tracking, and automatic span expansion to `full10` when a piece needs outer holes.
- **Interactive 10-hole comb visualizer**: Live hardware-style comb showing exact blow/draw note names, bend limits, reed glow bar, and Blow/Draw/Bend/Locked states. Directly playable with mouse or touch.
- **60 FPS AR HUD**: Mirrored webcam overlay with hand skeletons, palm reference vector, Blow/Draw/Bend horizon guide lines, graduated hole notches along the right-hand pinch vector, live FPS & 1-Euro telemetry, active note readout, and oscilloscope/spectrum strip.

---

## Signal Flow

```mermaid
flowchart LR
    subgraph Vision["Vision / Input"]
        CAM["Webcam + MediaPipe Hands\n(21 landmarks × 2 hands)"]
        VIRT["Virtual Hands\n(Mouse / Touch / Keyboard)"]
    end

    subgraph CV["Signal Conditioning"]
        PINCH["Scale-Invariant Pinch\nD(4,8) / Composite Palm - 0.14"]
        EURO["1-Euro Filters\n(fc_min, β)"]
        SCHMITT["Schmitt-Trigger + Pitch Gravity\n& Cross-Talk Freeze"]
    end

    subgraph DSP["Free-Reed Audio DSP (Web Audio API)"]
        REED["3× Brass Reed PeriodicWave\n(Primary + Twin + Comb Bleed)"]
        AIR["AM Slot-Modulated Noise\n& Attack Chiff"]
        BODY["Dynamic Lowpass + 4× Tanh Shaper\n+ Body Resonators"]
        WAH["Hand-Cupping Wah Formants\n(F1/F2 + Lowpass)"]
        FX["Compressor + Stereo Room Reverb\n+ Analyser / Oscilloscope"]
    end

    CAM --> PINCH --> EURO
    VIRT --> EURO
    EURO -->|"Right Hand"| SCHMITT --> REED
    EURO -->|"Left Hand (Pressure, dP/dt)"| REED
    EURO -->|"Left Hand"| AIR
    EURO -->|"Left Hand Wah"| WAH
    REED --> BODY
    AIR --> BODY
    BODY --> WAH --> FX
```

---

## Getting Started

Try it directly via the **[live demo on GitHub Pages](https://artorki.github.io/harmonica/)**, or run it locally:

Because modern browsers require a **secure context** (`http://localhost` or `https://`) for webcam access via `navigator.mediaDevices.getUserMedia`, serve the folder locally rather than opening `index.html` over `file://`.

```bash
# Option 1: Python 3
python -m http.server 8000

# Option 2: Node.js
npx serve .
```

Then open `http://localhost:8000` in a Chromium-based browser (or any modern browser with Web Audio API and webcam support).

> **Tip:** No webcam? Click **Use Virtual Mouse/Key Hands (No Cam)** or toggle **Virtual Hands** in the header to start playing right away.

---

## How to Play

### Dual-Hand Webcam Mode

1. Click **Start Camera & DSP** and grant webcam permission.
2. Raise both hands in front of the camera:
   - **Right Hand (Pitch & Articulation)**
     - **Pinch distance** (`Thumb ↔ Index`): Selects Harmonica Hole (`1–10`, or active span range).
     - **Direction / Bending** (switchable in the **BLOW/DRAW** selector):
       - *Palm Height Y + Auto-Freeze Lock* (default): Raise palm above horizon to **Blow (دمیدن)**, lower below to **Draw (مکیدن)**, lower further into the red zone to **Bend**.
       - *Wrist Roll Angle (Tilt)*: Tilt wrist to transition between Blow, Draw, and Draw Bend.
       - *Keyboard Space=Draw*: Locks right-hand pitch gesture strictly to hole selection while holding `Space` triggers Draw.
   - **Left Hand (Breath, Wah & Ornamentation)**
     - **Pinch distance**: Controls breath pressure and opens/closes the hand-cupping **Wah-Wah** formant chamber.
     - **Subtle oscillating pinch**: Adds natural vibrato.
     - **Fast flick**: Triggers rapid **Tahrir (تحریر)** trill ornamentation (when enabled).

> Use **Calibrate** in the top bar for a quick 3-step setup tailored to your hand geometry and comfortable sitting height.

### Virtual Hands Mode (No Webcam)

- **Move pointer on HUD canvas**: X axis selects the hole; Y axis sets Blow / Draw / Bend.
- **Click & hold** on the HUD canvas or directly on the **10-Hole Comb Visualizer** to engage airflow.
- Drag vertically within a comb hole cell: top = **Blow**, middle = **Draw**, bottom strip = **Bend**.
- **Mouse wheel** on the HUD canvas adjusts virtual breath pressure (`0%–100%`).

### Keyboard & Override Controls

| Control | Action |
| :--- | :--- |
| `1` – `9`, `0` | Select Holes `1–9` and Hole `10` (`0`) directly & play (in Virtual mode when camera is off; auto-expands span if needed) |
| `Space` (hold) | Force **Draw** articulation |
| `Shift` (hold) | Force full **Bend** (draw bend, or blow bend on Richter Holes `8–10`) |
| `Z` (hold) | Trigger **Tahrir (تحریر)** trill (`~11.5 Hz`) |
| Right-hand panel `↑ BLOW` / `↓ DRAW` / `تحریر TRILL` | Pointer-hold instant articulation override buttons |

---

## Acoustic Models & Tunings

### Acoustic Models

| Model | Character | Secondary Reed Detune | Reedplate Honk | Roll-off |
| :--- | :--- | :---: | :---: | :---: |
| **Tremolo Acoustic** *(default)* | Warm dual-reed beating | `+14.5 ct` | `1280 Hz` (`+8.5 dB`) | `4900 Hz` |
| **Hohner Blues Brass** | Gritty nasal blues harp | `+3.8 ct` | `1420 Hz` (`+11.5 dB`) | `4600 Hz` |
| **Concert Solo Chromatic** | Focused, clean chamber tone | `+1.8 ct` | `1180 Hz` (`+7.0 dB`) | `5600 Hz` |

### Tuning Systems

| Tuning | Description |
| :--- | :--- |
| **Richter Diatonic** *(default)* | Standard 10-hole Richter layout with draw bends (Holes 1–6) and blow bends (Holes 8–10) |
| **Melody Maker (Pro Lead)** | Country/lead layout for effortless major and minor melodic playing |
| **Persian Hijaz (تحریر و مقامی)** | Phrygian dominant / Hijaz tuning tailored for Eastern phrasing and *Tahrir* |
| **Blues Scale Lock** | Quantized blues scale layout across all 10 holes |

**Selectable Keys (UI):** `C` *(default)*, `G`, `A`, `D`, `F`, `Bb`, `Eb`, `E`, `Ab` *(semitone offsets for all 12 chromatic keys are defined in code).*

---

## Built-in Tablature Repertoire

All pieces include lyric/phrasing cues and run in the **Key of C (Richter)** by default:

1. **Ode to Joy** — Beethoven (`108 BPM`, classic melodic)
2. **Bella Ciao** — Italian Folk Anthem (`118 BPM`, expressive & *Tahrir*)
3. **Amazing Grace** — Traditional Gospel (`84 BPM`, sustained Wah)
4. **Chicago Crossroads Blues** — 2nd Position Bends (`96 BPM`)
5. **House of the Rising Sun** — Traditional Ballad (`98 BPM`)

---

## Calibration & Live Tuning Parameters

### 3-Step Pinch Calibration Wizard
Captures the median of up to 7 recent normalized ratio samples per hand:
1. **Closed Pinch (`0.0`)** — Touch thumb and index tips together on both hands.
2. **Open Pinch (`1.0`)** — Spread thumb and index comfortably wide.
3. **Neutral Horizon** — Set the comfortable right-hand height (`rhHorizonY`, clamped `0.25–0.65`) dividing Blow and Draw.

### Settings Panel Parameters

| Parameter | Default | Range | Effect |
| :--- | :---: | :---: | :--- |
| **1-Euro Min Cutoff (`fc_min`)** | `2.20 Hz` | `0.3–8.0 Hz` | Lower values increase jitter suppression on slow/sustained notes |
| **1-Euro Speed Coefficient (`β`)** | `0.800` | `0.0–2.0` | Higher values sharpen response during fast movements |
| **Schmitt Hysteresis Deadzone** | `2.2%` | `0.0–5.5%` | Prevents hole flicker near slot boundaries |
| **Pinch Sensitivity Curve (`γ`)** | `1.00` | `0.6–1.8` | Non-linear response curve on normalized pinch ratios |
| **Brass Reed Saturation** | `72%` | `10–150%` | Asymmetric `tanh` drive shaping harmonic grit |
| **Slot-Modulated Air Turbulence** | `42%` | `0–100%` | Breath noise level modulated by the vibrating reed |
| **Adjacent-Hole Comb Sympathy** | `35%` | `0–100%` | Major-3rd comb bleed & attack puff intensity |
| **Stereo Room Reverb Mix** | `32%` | `0–80%` | Wet mix of the procedural room impulse response |

---

## Project Structure

```text
Harmonica/
├── index.html   # Complete self-contained application (HTML, CSS, 1-Euro CV, Web Audio DSP, UI)
└── README.md    # Project documentation
```

---

## Technical Notes & Requirements

- **Internet access on first load**: Although there is no build step or backend, `index.html` loads **Tailwind CSS**, **Google Fonts** (`Inter`, `JetBrains Mono`, `Space Grotesk`), and **MediaPipe Hands** (`@mediapipe/hands@0.4.1675469240`) from public CDNs.
- **Privacy**: Webcam frames are processed entirely client-side inside the browser and are never recorded or transmitted.
- **Session state**: Calibration values and DSP slider adjustments live in memory for the current browser session and reset on page reload.
- **Safety & power handling**: Switching browser tabs (`visibilitychange`) automatically stops the camera and silences audio; window blur releases all held inputs to avoid stuck notes.
- **Audio latency**: Requests an interactive Web Audio context (`latencyHint: 'interactive'`); wired headphones or low-latency audio output are recommended for responsive live performance.
