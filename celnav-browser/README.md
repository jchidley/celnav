# Browser app scaffold

This Vite/React/TypeScript scaffold does not implement sight reduction. After installing the browser dependencies as described in the [setup and verification guide](../docs/development-environment.md), run from the repository root:

```bash
npm --prefix celnav-browser run dev
```

Open the local URL Vite prints to see the starter page. For local checks, run:

```bash
npm --prefix celnav-browser run build
npm --prefix celnav-browser test
```

The unit smoke test checks that Astronomy Engine loads. The setup guide covers the separate Chromium tests and their local asset and Rust/WASM prerequisites.

For scope and known limits, see [`../docs/development-status.md`](../docs/development-status.md).
