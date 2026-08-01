# ✏️ Camera Drawing App

Draw in mid-air using your index finger as a brush. A zero-dependency, single-file augmented reality drawing app that runs entirely in the browser — no backend, no install, no build step.

![demo](https://github.com/user-attachments/assets/placeholder)
> *Point to paint · Curl to lift*

## Try it

Open `index.html` in any modern browser — or serve it with any static file server:

```bash
npx serve .
# or
python3 -m http.server
```

> **Camera permission required.** Video is processed locally; nothing is sent to a server.

---

## How to draw

| Gesture | Action |
|---|---|
| ☝️ Point index finger | Pen down — draws where your fingertip is |
| ✊ Curl your finger | Pen up — lifts the brush, ends the stroke |
| Move while pointing | Paints a continuous line |

The toolbar controls everything else.

---

## Features

- **Real-time hand tracking** — MediaPipe Hands runs a TFLite model in the browser via WebAssembly, detecting 21 hand landmarks at ~30 fps
- **Smooth lines** — exponential moving average smooths raw landmark positions; `quadraticCurveTo` renders gap-free curves
- **Undo / Redo** — up to 20 strokes stored as point arrays; full canvas redraw on undo for pixel-perfect fidelity
- **Color picker** — native `<input type="color">` plus 6 preset swatches (White, Pink-Red, Sky Blue, Neon Green, Yellow, Black)
- **Draw / Idle mode** — toggle via toolbar button or `✏️ / ⏸` shortcut; status badge always shows current mode
- **Audio feedback** — Web Audio API generates a soft sine-wave click on mode toggle (no audio files)
- **Gesture hysteresis** — pen state requires 2 stable frames to change, preventing flicker at the detection threshold
- **Three-layer canvas** — video feed / drawing canvas / hand overlay are separate layers so the skeleton redraws at 30 fps without touching accumulated strokes

---

## How it works

```
getUserMedia → <video> (CSS-mirrored)
     ↓
MediaPipe Hands  →  21 landmarks (normalized 0–1)
     ↓
Flip X: screenX = (1 − lm.x) × width   ← matches mirrored video
     ↓
Smooth position → quadraticCurveTo → <canvas> stroke
```

**Coordinate transform:** The video is CSS-mirrored (`scaleX(-1)`) for selfie mode. MediaPipe processes the raw frame, so landmark `x = 0.1` (raw-left) appears on the right side of the screen. Flipping X manually keeps the skeleton and drawing aligned with the visible hand.

**Gesture detection:** Index finger is "extended" when the fingertip (landmark 8) is above the PIP joint (landmark 6) in normalized Y — `lm[8].y < lm[6].y − 0.015`. A 2-frame hysteresis counter prevents flickering at the boundary.

**Frame loop:** Each `requestAnimationFrame` calls `hands.send({ image: video })` only if the previous send has resolved (guarded by a `processing` flag), preventing backpressure buildup when inference is slower than display refresh.

---

## Tech stack

| Layer | Technology |
|---|---|
| Hand tracking | [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) (WASM, via CDN) |
| Drawing | Canvas 2D API — `quadraticCurveTo`, incremental rendering |
| Camera | `navigator.mediaDevices.getUserMedia` |
| Audio | Web Audio API — programmatic oscillator, no files |
| Dependencies | **None** — single HTML file |

---

## Browser support

Requires WebAssembly + Camera API support. Works in all modern browsers.

| Browser | Support |
|---|---|
| Chrome / Edge 88+ | ✅ |
| Firefox 90+ | ✅ |
| Safari 15.4+ | ✅ |
| Mobile Chrome / Safari | ✅ |

---

## Project structure

```
camera-drawing-app/
└── index.html    # entire app — HTML, CSS, JS in one file
```

---

## License

MIT
