# Contributing to OpenXiRang

OpenXiRang is a polyglot open hardware ecosystem supporting Bluespec (BSV/BH), SystemVerilog, Verilog, Chisel, SpinalHDL, Amaranth, Veryl, Clash, VHDL, and CIRCT. Each IP or domain workspace describes itself in `ip.yaml` / `workspace.yaml` and `regmap.yaml` against [`xrspec`](https://github.com/OpenXiRang/xrspec) v2.0, and is verified, solved, and priced by [`xirang`](https://github.com/OpenXiRang/xirang).

## Setting up

    git clone --recurse-submodules https://github.com/OpenXiRang/xirang
    cd xirang && uv sync --all-packages && uv run ran --help

You also need [bsc](https://github.com/B-Lang-org/bsc) on `PATH`. Clone the IP repositories you work on side by side in one directory and run `ran` from there; `ran -p <dir>` adds another place to look for packages.

## Before you open a pull request

    ran lint <package> --target pdkics55
    ran solve <package> --target pdkics55
    ran test <package>

`ran solve` checks combinational loop cuts (`XR-SCHED-003`), NoC virtual-channel stratification (`XR-NOC-001`), TechABI / SocketABI matching (`XR-TECH-001` / `XR-SOC-001`), and Diplomacy purity (`XR-DIP-001`). `ran test` goes over every point of the package's configuration matrix. The default configuration passing says nothing about the others.

Target-dependent data lives in `price/<target>.yaml` (`PriceABI`); bus wrappers live in `dev_deps` rather than neutral leaf IP `deps`. Measuring PDK-specific area needs a target PDK package (e.g., `pdkics55`); if you modified hardware without re-measuring, note it in the PR.

## How IP is written here

- **Multi-HDL with native BSV/BH where it fits.** Rules, state and scheduling express cleanly in BSV; combinational tables, folds, type-level work and pattern matching in BH; upstream and polyglot blocks across SV, Verilog, Chisel, SpinalHDL, Amaranth, Veryl, Clash, VHDL, and CIRCT share uniform `PolyglotABI` / `ShouMu` boundaries.
- **Write the check first and watch it fail where you expect.** A check that passes on its first run proves nothing until a mutation of the design makes it fail.
- **Every rejection needs a check that only it can catch.** Two conditions that reject the same case hide each other: removing one changes nothing.
- **Unknown keys are errors.** Nothing in a manifest is silently ignored.
- **A conformance fix quotes the standard**: the section, the page and the sentence.

## Commits

Sign off and sign every commit (`git commit -s -S`). Titles follow `type(scope): summary.`, for example `fix(eswitch): forward a learned unicast only to an enabled port.`

## Licences

Dual/triple-licensed under MIT, Apache-2.0, or MulanPSL-2.0 unless noted otherwise in a specific repository. Code under GPL or AGPL cannot be brought into IP sources; read it for ideas only.
