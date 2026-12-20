# workflows

`pkg-ci.yml` is the organization-wide pipeline called by IP and domain-workspace repositories. A repository's own CI is six lines:

```yaml
name: ci
on: [push, pull_request]
jobs:
  ip:
    uses: OpenXiRang/.github/.github/workflows/pkg-ci.yml@main
```

Canonical reusable workflows:

- `pkg-ci.yml`: supports both single-IP repos (`ip.yaml`) and domain workspaces (`workspace.yaml` + `packages/*`), running `ran lint`, `ran audit`, type checking, and matrix tests.
- `pkg-deliver.yml`: packages ASIC backend outputs (`mode: rtl2gds`) or zero-toolchain Verilog/SV + C + SVD + RDL bundles (`mode: standalone-ip`).
- `lock-sync.yml` / `sub-sync.yml` / `org-stats.yml`: scheduled lockfile sweeps, submodule bumps, and org metrics.
- `asic-flow.yml` / `asic-resume.yml`: full RTL-to-GDS execution and checkpoint resumption.
- `eda-sim.yml` / `mlvp-verify.yml` / `os-matrix.yml`: multi-EDA simulation, Python MLVP verification, and QEMU OS/RTOS difftest matrices.
- `ai-e2e.yml`: reusable Playwright + Midscene.js black-box user-perspective E2E runner using `DEEPSEEK_API_KEY` (read-only cache replay on fork PRs).


Gates run cheapest first: manifest and lock, then generation, then the bsc type check,
then the schedule check. Only a change under `hwsrc/`, `ip.yaml` or `regmap.yaml` triggers
synthesis, because the price list is a fixed term plus a slope and only moves when the
logic does.

The schedule gate is the one worth knowing about. It fails on G0004, G0021, G0006 and
G0035, which are the scheduling conflicts and lifted implicit conditions that otherwise
only show up as a simulation that hangs.

Areas are written by the bot to an `area` branch, unsigned. Every commit on a main
branch in this organisation is signed by a person; the bot never touches one. A human
reviews what landed on `area` and moves the numbers across.

`asic-flow.yml` runs the backend of an ASIC design from RTL to layout with the same `ran asic`
used on a workstation, and keeps the outputs as an artifact. It takes hours, so a repository
calls it from a workflow that is only started by hand:

```yaml
name: asic
on: workflow_dispatch
jobs:
  asic:
    uses: OpenXiRang/.github/.github/workflows/asic.yml@main
```

ECC, the synthesis tools and the ICS55 PDK come from the installer ECOS publishes; the `ecc`
input selects its version.

A hosted runner gives a job six hours. `asic-resume.yml` picks up a backend run that hit that
limit: it takes the run's artifact and continues from the step that was not finished, or
from the step named in `from`.

A test that does not fit one job runs as a relay in `pkg-ci.yml`: `keep` leaves a directory of
the repository as an artifact, `restore` brings it back in a later job of the same run,
`stage` and `from` name the legs, and `tasks` runs the listed tasks instead of the matrix.
`to2610-soc` boots Linux on its netlist this way.

`dep-refs`, in both `pkg-ci.yml` and `asic-flow.yml`, takes dependencies from a branch instead of
their default one, as `repo=branch` pairs. It is for a run started by hand: a chip is
tested against a change in a dependency before that change is merged. Every job prints
the commit it took of each dependency.

```yaml
on:
  workflow_dispatch:
    inputs:
      dep_refs:
        default: ''
jobs:
  ip:
    uses: OpenXiRang/.github/.github/workflows/ip.yml@main
    with:
      dep-refs: ${{ inputs.dep_refs }}
```
`eda-sim.yml`, `formal-bmc.yml`, and `mlvp-verify.yml` cover the multi-HDL open-source EDA matrix:

- `eda-sim.yml`: Verilator, Icarus, Verible (`v0.0-4318-g18044dc8`), `pyslang`, Yosys, `OSCPU/yosys-sta`, EBMC (`6.3`), cocotb (`2.1.0`), GHDL, NVC (`r1.23.1`), VSG (`3.36.0`), VUnit (`4.7.1`), Bluespec `bsc` (`2026.07.1`), Chisel/SpinalHDL (`sbt` + JDK 21), and TSV/tabular gates (`datalint`, `precis-cli`).
- `formal-bmc.yml`: cached `YosysHQ/oss-cad-suite-build` (`yosys`, `sby`, `z3`, `boolector`, `btormc`, `ghdl-yosys-plugin`), plus optional `ebmc` and `pyslang`.
- `mlvp-verify.yml`: Python 3.12 + `XS-MLVP/picker` (`v3.1.1`) + `uc-toffee[runner]` (`2.5.0`) + optional `UCAgent` (`2.4.5`) with functional coverage and JUnit XML artifacts.
- Commercial EDA (`VCS`, `InFormal`) is opt-in only on self-hosted runners with customer licenses and is never simulated in public GitHub-hosted jobs.

`ai-e2e.yml` runs Midscene.js + Playwright black-box user E2E tests against interactive CLIs, exported HTML workbenches, or live HTTP services using the org-level `DEEPSEEK_API_KEY` secret:

```yaml
jobs:
  e2e:
    uses: OpenXiRang/.github/.github/workflows/ai-e2e.yml@main
    secrets: inherit
    with:
      working-directory: e2e
```
