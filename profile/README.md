<div align="center">

<h1>OpenXiRang</h1>

<p>
  <a href="https://pypi.org/project/xirang/"><img alt="xirang" src="https://img.shields.io/badge/xirang-0.6.0-2E3440?style=flat-square"></a>
  <a href="https://github.com/OpenXiRang/xrspec"><img alt="spec" src="https://img.shields.io/badge/xrspec-v2.0.0-4C6A92?style=flat-square"></a>
  <a href="https://openxirang.github.io"><img alt="catalog" src="https://img.shields.io/badge/catalog-openxirang.github.io-5E81AC?style=flat-square"></a>
</p>

<p><sub>Pick · Wire · Chip — contract-driven open hardware across 11 HDLs &amp; HCLs.</sub></p>

</div>

---

### Architecture

**66** public repositories (**189** active packages, **0** `planned` stubs) organized across four orthogonal axes, governed by [`xrspec`](https://github.com/OpenXiRang/xrspec) v2.0 and built with [`xirang`](https://github.com/OpenXiRang/xirang) (`ran`) and [`shoumu`](https://github.com/OpenXiRang/shoumu) (`smu`).

| Axis | Scope | Highlights |
| :--: | :--: | :--: |
| `Vertical-HW` | `L0a–L6` (57 repos) | `xrabi` (`B1–B11`) · 4 `L2` primitives · 10 `L3` buses/NoC · 12 `L4` domains · 24 cores · `xrsubsys` · `examples` |
| `X-Target` | 5 providers | `pdkics55` · `pdksky130` · `pdkihp130` (`122/122` OpenSTA + 6-view AMS / 7-view 2.4 GHz SiGe RF + DRC/LVS) · `fpgatarget` (`122` ECP5) · `simbehav` (`138`) |
| `X-Ops` | 3 repos | [`.github`](https://github.com/OpenXiRang/.github) (14 workflows) · [`index`](https://github.com/OpenXiRang/index) (189 active packages) · [`openxirang.github.io`](https://openxirang.github.io) |
| `X-Verify` | [`verify`](https://github.com/OpenXiRang/verify) | OS/RTOS/GUI matrices · 5-ISA Spike/QEMU 10.2.1 difftest & coherent SMP · `soc_flagship` · `ShouMu` 16-backend SDK · `109/109` L4 formal (`100%` unbounded `mode prove`, `0` BMC) & `102` v3 proofs + Verilator/`ngspice` AMS & 2.4 GHz SiGe RF E2E · AI black-box E2E |

### Quick Start

```console
$ uv tool install xirang                  # install ran, smu, and xirang-lsp
$ ran new mytimer -t ip/regmap            # scaffold a contract-compliant IP
$ ran solve soc-mcu                       # check CDC, sched cuts, and target fit
$ ran tui soc-mcu --html budget.html      # export 4-target area/power workbench
$ smu export soc-mcu --all --with-tests   # emit 16-backend SDK and test stubs
```

---

<p align="center">
  <a href="https://github.com/OpenXiRang/index">Index</a> ·
  <a href="https://github.com/OpenXiRang/xrspec">Spec</a> ·
  <a href="https://github.com/OpenXiRang/xirang">XiRang</a> ·
  <a href="https://github.com/OpenXiRang/shoumu">ShouMu</a> ·
  <a href="https://github.com/OpenXiRang/examples">Examples</a> ·
  <a href="https://github.com/OpenXiRang/verify">Verify</a> ·
  <sub>MIT OR Apache-2.0 OR MulanPSL-2.0</sub>
</p>
