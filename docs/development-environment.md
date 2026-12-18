# Set up and verify the development environment

Start in the repository root on WSL/Debian (for this checkout, `~/git/celnav`). Keep the checkout on Linux storage under `~/git`, not `/mnt/c`. Run the commands below from the repository root.

## Prerequisites

- Bash, curl and Perl for downloading and preparing the local assets.
- `uv` for the Skyfield environment, which uses Python 3.14 or newer.
- Node.js with npm for the browser app (Node.js 24 works with the locked dependencies).
- Rust, Cargo and rustup for the ANISE smoke test and WASM build.
- Poppler (`pdfinfo` and `pdftotext`) for the HO 229 PDF checks, and ripgrep (`rg`) for the Xaxero check. On Debian:

  ```bash
  sudo apt install poppler-utils ripgrep
  ```

## Install project dependencies and test runtimes

```bash
uv --directory reference-python sync
npm --prefix celnav-browser ci
npm --prefix celnav-browser exec -- playwright install chromium

rustup component add rustfmt clippy
rustup target add wasm32-unknown-unknown
cargo install --locked wasm-bindgen-cli --version 0.2.126
```

Playwright uses local Linux Chromium even if you normally browse with a Windows browser. The `wasm-bindgen` CLI must match the `wasm-bindgen` version in [`celnav-rs/Cargo.lock`](../celnav-rs/Cargo.lock). The full verifier runs `npm run test:e2e`, which builds Rust/WASM before starting Chromium; the WASM toolchain is optional only if you skip that verification.

## Download and verify local assets

The downloads stay outside Git. The Xaxero snapshot is a local comparator, not code to copy into the project; see the [licence and data notes](reference-data.md#xaxero-local-reference-capture).

```bash
bash download-assets.sh
bash verify-assets.sh
```

The verifier checks the local assets, lints the Python code, and checks that Skyfield can read the IERS data, Hipparcos catalogue, and JPL ephemeris. It does not run the Skyfield reference CLI. It checks Rust formatting and lint, runs the native kernel smoke test, builds and lints the TypeScript scaffold, and smoke-tests the Astronomy Engine import. Two Chromium smoke tests initialize the generated WASM probe and start the local Xaxero capture without external requests.

A successful run ends with `Asset and backend checks passed for <checkout>`. This is not validation of navigation calculations; see [development status](development-status.md).
