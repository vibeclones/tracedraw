# tracedraw (Vibeclones mirror)

Hosted copies of the browser version of [TraceDraw](https://github.com/tracedraw/tracedraw), an open-source, clean-room vector editor in pure Rust that opens CorelDRAW `.cdr` files, from the [TraceDraw project](https://github.com/tracedraw) (earlier at github.com/igtoth/tracedraw). The code is theirs; this repo only hosts it. The project's own web app is at https://tracedraw.github.io/tracedraw/ (the newest version only), and it also ships desktop apps.

- Latest: `/tracedraw/latest/`
- A specific version: `/tracedraw/v<version>/`, for example `/tracedraw/v0.57.1/`
- Version list: `/tracedraw/versions.json`

The project publishes its browser build only on its own page, not with its releases. So a scheduled workflow builds each release tag from source with the same steps as the project's own web job (the Rust toolchain, wasm-bindgen and wasm-opt versions that tag's own workflow pins, then the page, its language and offline-app files, font catalog and help), and keeps the result under `v<version>/`. The page uses only relative paths, so it is kept exactly as built. One omission: the project's page also has a large folder of free fonts, which the page works without (the app bundles its core fonts, and a font catalog pointing at google/fonts is kept). Leaving it out lets more versions fit under the Pages size limit. When the site outgrows that limit, the oldest versions are dropped first; every release that isn't hosted is recorded in `skipped.json`.

**License:** TraceDraw is MIT OR Apache-2.0. Every version folder includes both license files and a `SOURCE.txt` naming the release it was built from. The full source for each version is at https://github.com/tracedraw/tracedraw (tag `v<version>`).
