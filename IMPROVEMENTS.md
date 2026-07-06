# Proposed Improvements

A tracked list of enhancements considered while reviewing this repo, deliberately **not implemented yet** because each involves a design decision, a behavior change, or added tooling that deserves discussion first. If you pick one up, open an issue referencing this file so the two stay in sync.

## Already done
- ~~Resize listener silently never removed on `destroy()`~~ — fixed.
- ~~Dead/no-op `renderer.gammaFactor` assignment~~ — removed.
- ~~No WebGL-availability check~~ — added, with a friendly error message instead of a raw exception.
- ~~Self-host three.js~~ — vendored under `vendor/three/` (see its `README.md`); the CDN (unpkg) dependency and its supply-chain/availability risk are gone. (SRI is now moot since the files are same-origin, checked-in source.)
- ~~GitHub Actions → GitHub Pages deploy~~ — added (`.github/workflows/pages.yml`), deploys `main` on every push.
- ~~Measurement UX: undo last point~~ — added an "↩️ Desfazer Ponto" button.
- ~~Accessibility: ARIA labels on sliders~~ — added `aria-label` to every `<input type="range">` (they previously relied on a sibling `<span>` with no programmatic association).

## Architecture & maintainability
- **Split the `GLTFViewer` class into modules.** It's ~1450 lines covering scene setup, lighting, quality presets, the measurement system, and UI wiring in one file. Breaking it into ES modules (e.g. `viewer.js`, `lighting.js`, `measurement.js`, `ui.js`) imported from `index.html` would make each concern easier to review and test independently, at the cost of introducing multiple files where there's currently one.
- **Add a lightweight test.** Even one Playwright smoke test (load a fixture `.glb`, assert the canvas renders and the model-info panel populates) would catch regressions that manual testing might miss. This would need a `package.json` + a test-only dependency, which is a step up in tooling worth agreeing on first.

## Robustness
- **Parse large files off the main thread.** `FileReader` + `GLTFLoader.parse` currently run on the main thread; a large model can visibly freeze the UI while parsing. Moving parsing into a Web Worker would keep the UI responsive.

## Accessibility & internationalization
- **i18n**: all UI strings are hardcoded Portuguese. Extracting them into a strings table would make translation (or a language switcher) straightforward.
- **Further accessibility work**: the measurement workflow is still mouse/pointer-only (no keyboard equivalent for placing points); a contrast check against WCAG AA has not been done; buttons/checkboxes could use more explicit ARIA roles/state where the visible text isn't enough context (e.g. the "ATIVO" measurement status).

## Features
- **Support real LiDAR point-cloud formats.** The app currently only accepts `.gltf`/`.glb` (what apps like Scaniverse/Polycam export), not the more common raw LiDAR formats `.ply` or `.las`/`.laz`. Adding a loader for at least `.ply` would widen compatibility.
- **Units/scale calibration**: distance labels are hardcoded to append "m" regardless of the model's actual real-world scale; a calibration control (pick two points of known distance to derive a scale factor) would make this correct for arbitrary models.
- **Export options**: measurements currently export as JSON only; CSV export would be a small addition for spreadsheet users.
