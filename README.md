<div align="center">

<h1>.github</h1>

<a href="https://github.com/OpenXiRang/xrspec"><img alt="spec" src="https://img.shields.io/badge/spec-v2.0.0-4C6A92?style=flat-square"></a>
<a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
<a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
<a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>

<sub>Organization-wide CI workflows, templates, and community health files for OpenXiRang.</sub>

</div>

<hr>

<h3>Contents</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Path</small></th><th align="center" valign="middle"><small>Purpose</small></th></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/pkg-ci.yml</code></small></td><td align="center" valign="middle"><small>Reusable verification, lint, audit, and synthesis gate for IP and domain-workspace repos</small></td></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/pkg-deliver.yml</code></small></td><td align="center" valign="middle"><small>Delivery packager supporting both <code>rtl2gds</code> ASIC artifacts and zero-toolchain <code>standalone-ip</code> bundles</small></td></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/lock-sync.yml</code></small></td><td align="center" valign="middle"><small>Scheduled lockfile and dependency sweep workflow</small></td></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/sub-sync.yml</code></small></td><td align="center" valign="middle"><small>Scheduled submodule upstream bump and verification workflow</small></td></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/org-stats.yml</code></small></td><td align="center" valign="middle"><small>Organization-wide code metrics collector</small></td></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/asic-flow.yml</code></small></td><td align="center" valign="middle"><small>ASIC flow runner for OpenXiRang chip assemblies</small></td></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/asic-resume.yml</code></small></td><td align="center" valign="middle"><small>Checkpoint resume workflow for long ASIC runs</small></td></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/eda-sim.yml</code></small></td><td align="center" valign="middle"><small>Multi-simulator EDA verification workflow (Verilator, Icarus, GHDL, NVC, Cocotb, Yosys)</small></td></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/mlvp-verify.yml</code></small></td><td align="center" valign="middle"><small>MLVP / Toffee / UCAgent functional verification workflow</small></td></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/os-matrix.yml</code></small></td><td align="center" valign="middle"><small>QEMU 10 OS, RTOS, driver, and difftest verification matrix</small></td></tr>
<tr><td align="center" valign="middle"><small><code>.github/workflows/{ip,asic,resume,deliver,bump,subs,stats}.yml</code></small></td><td align="center" valign="middle"><small>Compatibility shims forwarding legacy entrypoints to canonical workflows</small></td></tr>
<tr><td align="center" valign="middle"><small><code>profile/README.md</code></small></td><td align="center" valign="middle"><small>Organization landing page</small></td></tr>
<tr><td align="center" valign="middle"><small><code>CONTRIBUTING.md</code></small></td><td align="center" valign="middle"><small>Contributor setup and PR checklist</small></td></tr>
</table>
</div>

<hr>

<h3>License</h3>

Dual/triple-licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
