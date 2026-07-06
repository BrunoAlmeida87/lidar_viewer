# LiDAR GLTF/GLB Viewer

A single-file, zero-install, browser-based 3D viewer built for inspecting and measuring **GLTF/GLB models exported from iPhone LiDAR scans** (Scaniverse, 3D Scanner App, Polycam, and similar apps). Everything runs client-side — files you load never leave your browser.

**[Open the live viewer](https://brunoalmeida87.github.io/lidar_viewer/)** *(once GitHub Pages is enabled for this repo — see [Deploying](#deploying-your-own-copy) below)*

## Features

- **Load models** by file picker or drag-and-drop (`.gltf` / `.glb`, up to 100 MB)
- **Adaptive lighting rig**: key/fill/rim/hemisphere/point lights with sliders for intensity, angle, height, HDR exposure, and soft/hard shadows
- **Quality presets**: one-click "Max Quality" or "Balanced" (pixel ratio, shadow map size, tone mapping)
- **Measurement tool**: click points directly on the model to measure real-world distances, see live labels, keep a running list of measurements, and export them as JSON
- **View controls**: wireframe, reference grid, XYZ axes, model scale, recenter, reset view
- **Model info panel**: mesh / vertex / material / texture counts for the loaded file
- **Live performance readout**: FPS and JS heap memory usage
- **Collapsible panels** so the controls/instructions don't crowd the viewport
- Full GPU resource cleanup (geometries, materials, textures, shadow maps) when swapping models or closing the tab

## Requirements

- A modern browser with **WebGL2** support (recent Chrome, Firefox, Safari, or Edge)
- The page **must be served over `http(s)://`**, not opened directly as a `file://` URL — the app uses native ES modules and an [import map](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap) to load [three.js](https://threejs.org/) from a CDN, and browsers block module imports from the local filesystem

## Quick start

### Option 1 — GitHub Pages (no setup)
Open the [live viewer](https://brunoalmeida87.github.io/lidar_viewer/) once Pages is enabled for this repo.

### Option 2 — Run locally
```bash
git clone https://github.com/brunoalmeida87/lidar_viewer.git
cd lidar_viewer
python3 -m http.server 8000
# then open http://localhost:8000/index.html
```
Any static file server works (`npx serve`, `php -S localhost:8000`, VS Code's "Live Server" extension, etc.) — the app has no build step and no dependencies to install.

## Usage guide

1. **Load a model**: click "Selecionar GLTF/GLB" or drag a `.gltf`/`.glb` file onto the window.
2. **Navigate**: left-drag to orbit, scroll to zoom, right-drag (or two-finger drag) to pan.
3. **Adjust lighting/quality**: use the sliders and checkboxes under "Iluminação Avançada" and "Qualidade & Performance", or click a quality preset button.
4. **Measure distances**:
   - Check "Modo Medição" — the cursor becomes a crosshair and camera orbiting is disabled.
   - Click points directly on the model's surface; each pair of consecutive clicks draws a line and a distance label.
   - Uncheck "Modo Medição" to finish the current measurement and restore camera controls.
   - Use "🗑️ Limpar Medições" to clear all, or "📋 Exportar Medições" to download a JSON file with every measurement's points and total distance.
5. **Reset**: "Resetar Visualização" restores the default camera/lighting; "Centralizar Modelo" re-centers the current model in view.

The UI text is in Portuguese (the app's original target audience); see [IMPROVEMENTS.md](IMPROVEMENTS.md) for a note on internationalization.

## How it works (for contributors and AI assistants)

- The entire application — HTML, CSS, and JavaScript — lives in **`index.html`**. There is no build step, no bundler, no `package.json`, and no test suite.
- [three.js](https://threejs.org/) (pinned to a specific version) plus its `GLTFLoader` and `OrbitControls` addons are loaded straight from a CDN via an `<script type="importmap">` — no local install needed.
- All logic is inside a single `GLTFViewer` class defined in an inline `<script type="module">` at the bottom of the file. Its responsibilities, roughly top-to-bottom in the source: scene/camera/renderer/controls setup, the multi-light setup, quality presets, memory-usage monitoring, the measurement system (raycasting, labels, list, export), model loading/disposal, view helpers (center/reset/resize), and the render loop.
- There is no backend and no network calls beyond the initial CDN script fetch — loaded models are read locally via `FileReader` and never uploaded anywhere.

See [CLAUDE.md](CLAUDE.md) for more detail aimed specifically at AI coding assistants working in this repo.

## Deploying your own copy

To host this on GitHub Pages: repo **Settings → Pages → Build and deployment → Deploy from a branch**, pick the `main` branch and `/ (root)` folder, save. Because the app's entry point is `index.html`, no further configuration is required.

## Known limitations

- Only `.gltf`/`.glb` are accepted — other common LiDAR/point-cloud formats (`.ply`, `.las`/`.laz`) are not supported yet.
- Measurement distance labels are hardcoded to display in meters regardless of the model's actual scale/units.
- Memory usage readout relies on the non-standard `performance.memory` API (Chromium-based browsers only); it degrades gracefully elsewhere.
- No automated tests.

See [IMPROVEMENTS.md](IMPROVEMENTS.md) for a longer list of proposed enhancements.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE).

## Credits

Built with [three.js](https://threejs.org/).
