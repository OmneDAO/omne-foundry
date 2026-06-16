# Changelog

## [0.3.0] - 2026-06-16
- Summary: Move the pysub-compiler SOURCE into omne-foundry; build from source per-environment
- Description: Relocated the `pysub-compiler` crate from `smart-contract-workshop/compiler` into `compiler/` here, and converted omne-foundry into a Cargo workspace (`[workspace] members = ["compiler"]`). The build wrappers (`build-bxt`, `build-blox-pay`) now build the compiler from this repo's own source rather than reaching into the workshop. The committed macOS `bin/pysub-compiler` binary was removed and git-ignored — it is built+staged per-environment so dev/test/prod use a byte-identical toolchain (differing only in SLA/uptime, never in code). `axiom-runtime/tests/runtime_golden` repointed its `pysub-compiler` path dependency to `../../../omne-foundry/compiler`; `smart-contract-workshop` dropped `compiler` from its workspace members (keeps `runtime`).
- Tests: `cargo build -p pysub-compiler --release` green from omne-foundry; axiom-runtime `runtime_golden` builds + golden tests pass against the relocated path; foundry-built binary compiled a current golden fixture to valid WASM (magic `0061 736d`).

## [0.2.1] - 2026-05-29
- Summary: Refresh staged pysub-compiler to the post-quantum build
- Description: Rebuild `bin/pysub-compiler` from `smart-contract-workshop/compiler` after the ML-DSA-44 (FIPS 204) migration. The prior binary (2026-03-09) signed metadata with Ed25519 and predated the canonical 9-argument `main` entry contract, so it emitted signatures the node now rejects. The refreshed binary signs metadata with ML-DSA-44 (1,312-byte key / 2,420-byte signature derived from a 32-byte seed) and enforces the canonical entry signature.
- Tests: smoke-tested — compiled a canonical-entry contract with `--signing-key` and verified the metadata signature reports `algorithm: ml-dsa-44` with correct key/signature sizes.

## [0.2.0] - 2026-03-14
- Summary: Bootstrap omne-foundry versioning
- Description: Add Cargo.toml and generate initial changelog/summary entries for release tracking.
- Tests: not run

