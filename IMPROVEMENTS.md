# Proposed Improvements

A tracked list of enhancements considered while reviewing this repo, deliberately **not implemented yet** because each involves a design decision, a behavior change, or added tooling that deserves discussion first. If you pick one up, open an issue referencing this file so the two stay in sync.

Already fixed as low-risk cleanup (not listed below): a resize-listener that was silently never removed on `destroy()`, a dead/no-op `renderer.gammaFactor` assignment (removed from three.js well before the version this project pins), and an explicit WebGL-availability check with a friendly error message instead of a raw exception.

## Architecture & maintainability
- **Split the `GLTFViewer` class into modules.** It's ~1450 lines covering scene setup, lighting, quality presets, the measurement system, and UI wiring in one file. Breaking it into ES modules (e.g. `viewer.js`, `lighting.js`, `measurement.js`, `ui.js`) imported from `index.html` would make each concern easier to review and test independently, at the cost of introducing multiple files where there's currently one.
- **Add a lightweight test.** Even one Playwright smoke test (load a fixture `.glb`, assert the canvas renders and the model-info panel populates) would catch regressions that manual testing might miss.

## Robustness & supply chain
- **Pin or self-host three.js more defensively.** The import map points at `unpkg.com` with an exact version, which is good, but there's no Subresource Integrity hash and no fallback if the CDN is unreachable. Consider vendoring the three.js build into the repo, or adding SRI once browser support for SRI on import maps is solid.
- **Parse large files off the main thread.** `FileReader` + `GLTFLoader.parse` currently run on the main thread; a large model can visibly freeze the UI while parsing. Moving parsing into a Web Worker would keep the UI responsive.

## Accessibility & internationalization
- **i18n**: all UI strings are hardcoded Portuguese. Extracting them into a strings table would make translation (or a language switcher) straightforward.
- **Accessibility pass**: sliders, checkboxes, and buttons lack ARIA labels/roles beyond their visible text; the measurement workflow is mouse-only (no keyboard equivalent); a contrast check against WCAG AA has not been done.

## Features
- **Support real LiDAR point-cloud formats.** The app currently only accepts `.gltf`/`.glb` (what apps like Scaniverse/Polycam export), not the more common raw LiDAR formats `.ply` or `.las`/`.laz`. Adding a loader for at least `.ply` would widen compatibility.
- **Measurement UX**: add an "undo last point" action (currently only "clear all" exists), and a units/scale-calibration control — distance labels are hardcoded to append "m" regardless of the model's actual real-world scale.
- **Export options**: measurements currently export as JSON only; CSV export would be a small addition for spreadsheet users.

## Tooling & CI/CD
- **GitHub Actions → GitHub Pages deploy**: a workflow that publishes `index.html` on every push to `main` would remove the need to manually toggle Pages settings after each change (today it's a one-time manual setup — see README's "Deploying your own copy").
