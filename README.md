# PuzzleCam

Gesture-controlled photo-booth puzzle. Runs entirely in the browser — no
backend, no build step. Frame a shot with both hands, watch it turn into a
3×3 puzzle, and reassemble it with a pinch.

This is a restructured rewrite of the original single-file prototype: same
behavior, split into focused ES modules instead of one 1200-line `app.js`,
plus a new UI.

## Running it

Needs to be served over HTTP (camera + ES modules won't work from `file://`).

```bash
cd puzzle-cam
python3 -m http.server 8080
# open http://localhost:8080
```

Any static server works — Live Server, `npx serve`, etc.

## Controls

| Gesture | Action |
|---|---|
| Both hands pinching | Freeze the framed area and start the capture countdown |
| One hand pinching over a piece | Drag that piece |
| Hold a fist | Save a completed puzzle to the strip / cancel and reset |

Snapshots save to a strip of up to 3; download the strip as one PNG once
you're happy with it.

## Structure

```
puzzle-cam/
├── index.html            entry point / DOM shell
├── css/styles.css         UI styling
└── src/
    ├── main.js             boots the App
    ├── app.js              orchestrator: state machine + render loop, wires every module together
    ├── constants.js        tunable numbers (thresholds, timings, colors)
    ├── states.js           AppState enum (tracking/countdown/puzzle/shattering)
    ├── dom.js              all DOM lookups + simple UI mutations (status, loader, progress badge)
    ├── geometry.js          landmark math: pinch/fist detection, mirroring, frame box
    ├── effects.js           photobooth grayscale/contrast/noise filter
    ├── renderer.js           pure canvas-drawing functions (video, overlays, board, skeleton)
    ├── mediaPipeService.js   webcam + HandLandmarker init (with GPU→CPU fallback)
    ├── trackingFrame.js      two-hand pinch framing + hold-to-arm logic
    ├── countdown.js          capture countdown timer
    ├── capture.js            grabs + crops + filters the frame into a canvas
    ├── puzzleBoard.js        piece slicing, shuffling, snapping, displacement
    ├── dragController.js     pinch-drag state machine for moving pieces
    ├── shatterEffect.js       fragment-and-fly-apart save animation
    └── gallery.js             saved snapshots strip + PNG export
```

Each module owns one concern and doesn't reach into DOM globals directly
(except `dom.js`, whose whole job is that). `app.js` is the only file that
knows about all the pieces.

## Stack

- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe) `0.10.14` — hand landmark detection, loaded from CDN
- Canvas 2D API — all rendering, no dependencies
- Vanilla JS (ES modules), no framework, no build step
