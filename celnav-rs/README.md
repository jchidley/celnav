# Rust/ANISE experiment

This crate verifies that ANISE can open the local JPL DE440s SPK, Earth-orientation BPC, and NAIF planetary constants. After downloading the assets with the [setup and verification guide](../docs/development-environment.md), run from the repository root:

```bash
cargo run --manifest-path celnav-rs/Cargo.toml
```

A successful run prints `Loaded ANISE kernels:` followed by the almanac summary. After installing the WebAssembly toolchain described in the same guide, build the browser capability probe with:

```bash
bash celnav-rs/build-wasm.sh
```

ANISE is deliberately configured without its default `metaload` feature, which pulls native HTTP/TLS dependencies. Browser code must load kernels itself from fetched bytes or user-provided files; the wrapper does not yet implement that or any navigation calculation.

For the current boundary and data ownership, see [`../docs/development-status.md`](../docs/development-status.md) and [`../docs/reference-data.md`](../docs/reference-data.md).
