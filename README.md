# LUMINA — AI Personal Photography Coach

An ultra-clean, privacy-first React single-page application that delivers real-time photography direction powered by the Gemini Interactions API (`gemini-4-hydrogen`, replacing deprecated `gemini-2.5-*` models).

## Architecture

```text
├── index.html                  # Vite SPA entry point
├── package.json                # React 19, Vite, and Node native test runner scripts
├── vercel.json                 # Permissions-Policy (camera=(self), microphone=()) & security headers
├── src/
│   ├── main.jsx                # React root mount
│   ├── App.jsx                 # Volatile RAM state coordinator, view transitions & cleanup
│   ├── styles.css              # White & Royal Purple studio design system
│   ├── components/
│   │   ├── Navbar.jsx          # Brand mark, RAM-ONLY • MIC OFF pill, session-RAM API key input
│   │   ├── HeroView.jsx        # View 1: Hero landing page & Rule-of-Thirds portrait preview
│   │   ├── Viewfinder.jsx      # View 2 Left: Live Camera / Upload / Sample Scenes + optical overlays
│   │   └── CoachingHud.jsx     # View 2 Right: Animated 0–100 gauge, 4 coaching cards, Before/After strip
│   ├── services/
│   │   └── geminiService.js    # Stateless Gemini Interactions client (store: false) & JSON parser
│   └── utils/
│       ├── cameraUtils.js      # Video-only getUserMedia ({ audio: false }) & track teardown
│       ├── imageUtils.js       # Luminance shield, 768px/0.75 JPEG downscaler & score delta math
│       └── samples.js          # Procedural Canvas sample scenes (zero external CORS dependencies)
└── tests/
    └── lumina.test.js          # Automated unit test suite using node:test & node:assert
```

## Privacy & Security Guarantees

- **Strict RAM-Only Lifecycle:** The Gemini API key, uploaded photos, and Before/After comparison thumbnails live strictly in volatile React memory (`useState`). Nothing is written to `localStorage`, `sessionStorage`, cookies, or server storage (`store: false` in Gemini requests).
- **Microphone Always Off:** `requestCameraStream()` explicitly passes `{ video: ..., audio: false }`, and [vercel.json](vercel.json) reinforces `Permissions-Policy: camera=(self), microphone=()`.
- **Blank & Pitch-Black Frame Shield:** `analyzeLuminanceFromRgba()` rejects pitch-black (`mean < 8`) and uniform/blank (`stdDev < 3.5`) frames before any network call is sent.
- **Prompt-Injection Defense:** User context is wrapped in `<user_context>` and governed by the `SYSTEM_INSTRUCTION` guardrails in `src/services/geminiService.js`.
- **Instant Hardware & RAM Wipe:** Clicking **Stop & Wipe** (or closing/unmounting) stops every `MediaStreamTrack` and clears all frame buffers from memory.

## Efficiency Optimizations

- Captured frames are downscaled to a maximum width of **768px** and compressed to **JPEG quality 0.75** via `downscaleCanvasToJpeg()` before base64 encoding to minimize API latency and memory usage.
- Event callbacks are memoized with `useCallback`, sub-components are wrapped with `React.memo`, and all `setTimeout`, `requestAnimationFrame`, and `MediaStream` handles are cleaned up on unmount.

## Getting Started & Testing

### Install Dependencies
```bash
npm install
```

### Run Automated Unit Tests
Runs the `tests/lumina.test.js` suite via Node's built-in test runner (`node --test`):
```bash
npm test
```

### Run Development Server
```bash
npm run dev
```

### Production Build
```bash
npm run build
```
