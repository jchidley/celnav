# Development status

This page states the current implementation boundary. It is deliberately conservative: downloaded data and a compiling scaffold do not constitute a validated celestial-navigation application.

## Skyfield reference: usable for test generation

`reference-python/skyfield_reference.py` loads DE440s and uses IERS data without falling back to Skyfield's built-in historical table. It produces apparent body positions, geometric topocentric altitude, azimuth, GHA, and declination. The [asset downloader](reference-data.md) refreshes the IERS file after 30 days.

Still needed before calling it a nautical-almanac oracle:

- an agreed output convention for GHA/declination and rounding;
- explicit observer elevation, refraction, dip, index error, limb, semi-diameter, and parallax policies;
- reference-star selection through Hipparcos rather than only solar-system body names;
- a versioned shared test corpus and tests against independently published values.

## TypeScript browser app: scaffold only

`celnav-browser/` builds the Vite starter app. A unit smoke test imports Astronomy Engine and checks that `MakeTime` is available; the app itself does not use the library yet. A separate Playwright/Chromium test starts the saved local Xaxero app and checks that it makes no external requests. The Vite app has no sight-reduction, form, correction, or comparison logic yet.

Astronomy Engine is appropriate for a compact training/browser calculator. Its stated angular target is about one arcminute, so it must be compared against Skyfield—not treated as a high-precision JPL/SPK implementation.

## Rust/ANISE: native kernel smoke test and browser WASM probe

The native executable loads the downloaded JPL SPK, Earth BPC, and converted planetary constants. Separately, a Playwright test initializes the generated WASM module in Chromium and checks its capability message; it does not load kernels. See the [Rust README](../celnav-rs/README.md) for why the native kernel path does not carry over to the browser.

Still needed: a documented time-scale, apparent-place, topocentric, and refraction pipeline, and a browser API that accepts fetched bytes or user-provided kernel files. Rust is not a Skyfield replacement.

## Xaxero: comparator, not a dependency

The saved Xaxero app is readable and can be served locally. It is useful to inspect its workflow and compare outputs, but its unresolved licence conflict prevents reuse in the project.

## Highest-priority work

1. Define the calculation contract and corrections policy.
2. Generate a versioned Skyfield test corpus covering Sun, Moon, planets, and navigational stars at varied dates and positions.
3. Implement pure sight-reduction logic in TypeScript and test it against that corpus.
4. Add end-to-end tests for the project browser calculator as its UI and calculations are implemented.
