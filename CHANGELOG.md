# Changelog

## [0.2.1] - 2026-05-29
- Summary: Refresh staged pysub-compiler to the post-quantum build
- Description: Rebuild `bin/pysub-compiler` from `smart-contract-workshop/compiler` after the ML-DSA-44 (FIPS 204) migration. The prior binary (2026-03-09) signed metadata with Ed25519 and predated the canonical 9-argument `main` entry contract, so it emitted signatures the node now rejects. The refreshed binary signs metadata with ML-DSA-44 (1,312-byte key / 2,420-byte signature derived from a 32-byte seed) and enforces the canonical entry signature.
- Tests: smoke-tested — compiled a canonical-entry contract with `--signing-key` and verified the metadata signature reports `algorithm: ml-dsa-44` with correct key/signature sizes.

## [0.2.0] - 2026-03-14
- Summary: Bootstrap omne-foundry versioning
- Description: Add Cargo.toml and generate initial changelog/summary entries for release tracking.
- Tests: not run

