# Pulsefall

A browser-based, four-lane rhythm game that generates playable levels directly from your own audio files—no backend, accounts, or external APIs required.

Built as a personal web development project to explore real-time audio analysis, HTML5 `<canvas>` rendering, and responsive keyboard/touch controls.

---

## Features

- **Play Any Track Locally:** Import MP3, WAV, OGG, or M4A files directly in the browser, or try the built-in synthesized demo track. Audio stays completely on your device.
- **Client-Side Level Generation:** Decodes raw audio with the Web Audio API, runs an in-place radix-2 FFT across frequency bands, and detects spectral flux onsets to place notes and chords based on song intensity.
- **Cross-Device Controls:** Supports desktop keyboard play (`D`, `F`, `J`, `K`, plus `Esc` to pause) and direct touch/pointer input on mobile screens.
- **Browser Song Library:** Saves imported tracks locally via `IndexedDB` so they can be replayed or removed anytime.
- **Built-in Design Document:** Includes an in-app tab detailing the scoring math, timing windows, and signal-processing trade-offs.

---

## How to Run

1. Clone or download this repository.
<<<<<<< HEAD
2. Open `index.html` in any modern desktop or mobile browser.
=======
2. Open `index.html` (or `delacruz-delacruz.html`) in any modern desktop or mobile browser.
>>>>>>> 8af03d45ae648944bb54d1dd3bbfe241efa17fb5
   - *Optional:* Serve locally with `npx serve .` or VS Code Live Server if preferred.
3. Click **Play demo track** or **Import your song** to start.

---

## Gameplay & Scoring

- **Timing Windows:**
  - **Perfect:** within `±45 ms` (`300 × multiplier`, `100%` accuracy credit)
  - **Good:** within `±100 ms` (`100 × multiplier`, `60%` accuracy credit)
  - **Miss:** beyond `120 ms` or pressing an empty lane (`0 pts`, resets combo)
- **Combo Multiplier:** Scales as `1 + (combo / 25)` up to `5×`.
- **Grades:** `S` (95%+), `A` (85%+), `B` (70%+), `C` (50%+), `D` (<50%).

---

## Tech Stack

- **HTML5 & CSS3:** Responsive layout, CSS custom properties (light/dark theme support), and safe-area handling.
- **Vanilla JavaScript:** Game loop (`requestAnimationFrame`), state management, and input handling.
- **Web Audio API & Canvas 2D:** Audio decoding, custom FFT/onset detection pipeline, and real-time lane/intensity rendering.
- **IndexedDB:** Client-side storage for imported audio files.

---

## Known Limitations & Future Improvements

<<<<<<< HEAD
Because levels are generated via spectral flux onset detection rather than a full tempo/beat tracker, songs with clear percussion map best, while ambient or heavily distorted tracks can produce sparser or denser note patterns. Planned improvements include hold notes, difficulty presets, local high scores, and an audio latency calibration screen.
=======
Because levels are generated via spectral flux onset detection rather than a full tempo/beat tracker, songs with clear percussion map best, while ambient or heavily distorted tracks can produce sparser or denser note patterns. Planned improvements include hold notes, difficulty presets, local high scores, and an audio latency calibration screen.
>>>>>>> 8af03d45ae648944bb54d1dd3bbfe241efa17fb5
