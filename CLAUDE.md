# CLAUDE.md

Guidance for AI coding assistants (Claude Code and others) working in this repository.

## What this repo is

A single-file, client-side 3D viewer (`index.html`) for GLTF/GLB models exported from iPhone LiDAR scanning apps. See `README.md` for the full feature list and user-facing usage guide — read it first for context on *what* the app does before changing *how* it does it.

## Repo shape — read this before assuming tooling exists

- **The app itself is one file: `index.html`.** HTML, CSS, and all JavaScript (a single `GLTFViewer` class) live inline in that file, inside a `<script type="module">` block.
- **There is no `package.json`, no bundler, no transpiler, no linter config, and no test suite.** Do not add build tooling, npm dependencies, or a test framework unless the user explicitly asks for it — that would be a significant, discussed-first architectural change (tracked as an option in `IMPROVEMENTS.md`).
- Dependencies (three.js core + `GLTFLoader` + `OrbitControls` + `BufferGeometryUtils`) are **vendored locally** under `vendor/three/` (see `vendor/three/README.md` for provenance and how to update the version) and resolved via a `<script type="importmap">` pointing at those local files — not a CDN. There is nothing to `npm install` to run the app; `npm`/Node is only needed if you're re-vendoring a new three.js version.
- A GitHub Actions workflow (`.github/workflows/pages.yml`) deploys `index.html` (and `vendor/`) to GitHub Pages on every push to `main`. It's the only CI in the repo — there's no test/lint workflow.
- UI copy is in Portuguese (pt-BR) — the app's original target audience. Don't translate it as a side effect of an unrelated change.

## How to verify a change

Since there's no test suite, verification is manual, in a real browser:

1. Serve the directory over HTTP — **do not** open `index.html` via a bare `file://` URL; ES module imports are blocked from the local filesystem by browsers.
   ```bash
   python3 -m http.server 8000
   ```
2. Open `http://localhost:8000/index.html` and check the DevTools console for errors on load.
3. Exercise the feature you touched, and at minimum re-check:
   - Loading a `.gltf`/`.glb` file (drag-and-drop and the file picker both call `loadModel()`).
   - The lighting sliders and the "Max Quality"/"Balanced" preset buttons.
   - Measurement mode: toggle it on, click two points on the loaded model, confirm a distance label and a list entry appear, try "Desfazer Ponto" (undo), then export.
   - Resizing the browser window (exercises `onWindowResize`).
4. If you don't have a way to drive a real browser in this environment, say so explicitly rather than claiming the change was verified end-to-end — this mirrors the general project convention of not claiming UI success without observing it.

## Where things live inside `GLTFViewer` (in `index.html`)

Roughly top-to-bottom in the class body: constructor/state → `init()` (scene/camera/renderer/controls) → `setupLights()` → quality presets (`setMaxQuality`/`setBalancedQuality`) → memory-monitoring/dispose helpers → the measurement system (raycasting clicks, labels, list, export) → `setupHelpers()`/`setupEventListeners()` (wires up every control in the DOM) → `loadModel()`/`logModelInfo()`/`setupLidarMaterials()` → view helpers (`centerModel`, `resetView`, `onWindowResize`) → `animate()` render loop → `destroy()` cleanup.

## Known intentional constraints (don't "fix" these without asking)

- Only `.gltf`/`.glb` are accepted (max 100 MB) — not point-cloud formats like `.ply`/`.las`.
- `performance.memory` (used for the memory readout) is a non-standard, Chromium-only API; the code already has a fallback for browsers without it — that's expected, not a bug.
- Measurement distances are always labeled in meters regardless of the model's actual scale.

## Proposed future work

See `IMPROVEMENTS.md` for a maintained list of larger, not-yet-implemented improvements (modularizing the class, i18n, accessibility, additional formats, CI/CD, tests, etc.) — check there before proposing something that may already be tracked.
