# Vendored three.js

This directory contains a vendored (checked-in) copy of [three.js](https://threejs.org/) **v0.158.0**, used by `../../index.html` via its `<script type="importmap">`. It replaces a previous CDN dependency (`unpkg.com`) so the app has no runtime dependency on a third-party CDN.

Files:
- `three.module.js` — the three.js core ES module build (`build/three.module.js` in the upstream package)
- `addons/loaders/GLTFLoader.js` — GLTF/GLB loader
- `addons/controls/OrbitControls.js` — mouse/touch camera orbit controls
- `addons/utils/BufferGeometryUtils.js` — a dependency of `GLTFLoader.js`
- `LICENSE` — three.js's own MIT license

These are unmodified files copied from the official `three` npm package. Do not hand-edit them.

## Updating the version

```bash
npm pack three@<new-version>          # or: npm install three@<new-version> --prefix /tmp/three-tmp
# then copy, from the extracted/installed package:
#   build/three.module.js                    -> vendor/three/three.module.js
#   examples/jsm/loaders/GLTFLoader.js        -> vendor/three/addons/loaders/GLTFLoader.js
#   examples/jsm/controls/OrbitControls.js    -> vendor/three/addons/controls/OrbitControls.js
#   examples/jsm/utils/BufferGeometryUtils.js -> vendor/three/addons/utils/BufferGeometryUtils.js
#   LICENSE                                   -> vendor/three/LICENSE
```

After updating, update the version number in this file and re-test loading a model (see `CONTRIBUTING.md`).
