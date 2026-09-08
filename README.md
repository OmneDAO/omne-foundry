> **Archived 2026-09-07.** This repository describes an earlier design of Omne
> and is kept for the record, not for use. Omne was restarted from its intent
> statement on 2026-08-16; nothing here should be read as current. The current
> description is the research statement at <https://omne.foundation/statement>,
> and the reason it exists is at <https://omne.foundation/why>.

---

# Omne Foundry

The canonical contract toolchain for Omne. Houses the `pysub-compiler` **source**
(in [`compiler/`](compiler/)) and builds it from source per-environment.

This is deliberate: dev, test, and production all build the compiler from the
same crate here. There is no separate "platform binary" that drifts from what
contracts are authored against — the toolchain is byte-identical across
environments, differing only in uptime/SLA guarantees, never in code.

## Layout
- `compiler/` — the `pysub-compiler` crate (moved here from
  `smart-contract-workshop`; depends on `axiom-runtime` via path).
- `bin/` — build wrappers (`build-bxt`, `build-blox-pay`). They build the
  compiler from `compiler/` and stage the binary at `bin/pysub-compiler`
  (git-ignored — always built, never committed).

## Build the compiler
```
cargo build -p pysub-compiler --release
```
Produces `target/release/pysub-compiler`.

## Usage
- Add the staged binary to PATH for this shell (after a wrapper run, or copy it
  yourself): `export PATH="$(pwd)/bin:$PATH"` (run from repo root)
- Or point a build script at the freshly built binary:
  - `PYSUBC=$(pwd)/target/release/pysub-compiler scripts/build_bxt_contract.sh --profile release`

## Build BXT Wasm
- `bin/build-bxt --blox-root /path/to/Blox --profile release`
- Optional metadata signing:
  - `bin/build-bxt --blox-root /path/to/Blox --signing-key /path/to/key`

The wrapper builds `pysub-compiler` from `compiler/`, stages it into
`bin/pysub-compiler`, then invokes the Blox build script with `PYSUBC` pointed
at it.

## Build Blox Pay Wasm
- `bin/build-blox-pay --blox-root /path/to/Blox --profile release`
- Optional metadata signing:
  - `bin/build-blox-pay --blox-root /path/to/Blox --signing-key /path/to/key`
