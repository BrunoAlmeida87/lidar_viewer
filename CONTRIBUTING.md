# Contributing

Thanks for taking a look at this project. It's intentionally small: one dependency-free HTML file, no build step, no test suite.

## Project shape

- `index.html` — the entire app (markup, styles, and a single `GLTFViewer` class in a `<script type="module">`).
- `vendor/three/` — a vendored, unmodified copy of [three.js](https://threejs.org/) and the addons the app uses, wired up via an import map in `index.html`. Don't hand-edit these files; see `vendor/three/README.md` if you need to bump the version.
- No `package.json`, no bundler, no transpilation, no automated tests.

## Running it locally

You need a static file server (opening `index.html` directly as `file://` will fail because browsers block ES module imports from the local filesystem):

```bash
python3 -m http.server 8000
# or: npx serve
```

Then open `http://localhost:8000/index.html`.

## Making a change

1. Edit `index.html` directly.
2. Reload the page in your browser and check the developer console for errors.
3. Manually exercise the area you changed. At minimum, for any non-trivial change:
   - Load a sample `.glb`/`.gltf` file (drag-and-drop and the file picker).
   - Try the lighting sliders and the two quality presets.
   - Toggle measurement mode, place a couple of points, confirm the distance label and the measurements list update, try "↩️ Desfazer Ponto" (undo), then export.
   - Resize the browser window and confirm the canvas keeps the correct aspect ratio.
4. Keep the app dependency-free and build-free unless you've discussed adding tooling first (open an issue to propose it).
5. Keep the UI copy in Portuguese unless your change is specifically about internationalization (see [IMPROVEMENTS.md](IMPROVEMENTS.md)).

## Proposing bigger changes

If you're considering something structural (splitting the file into modules, adding a build step, adding a new file format), please open an issue first describing the motivation — check [IMPROVEMENTS.md](IMPROVEMENTS.md) to see if it's already tracked there.

## Submitting a pull request

- Keep PRs focused on one change.
- Describe what you tested manually (see step 3 above), since there's no CI/test suite to fall back on.
