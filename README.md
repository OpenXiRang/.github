<div align="center">

<h1>.github</h1>

<p>
  <a href="https://github.com/OpenXiRang/xrspec"><img alt="spec" src="https://img.shields.io/badge/xrspec-v2.0.0-4C6A92?style=flat-square"></a>
  <a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
  <a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
  <a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>
</p>

<p><sub>Organization-wide reusable CI workflows, templates, and community health files.</sub></p>

</div>

---

### Workflows

| Workflow | Purpose |
| :--: | :--: |
| `pkg-ci.yml` | Lint, audit, synthesis, and matrix gate for IP and domain repos |
| `pkg-deliver.yml` | Packaging for RTL-to-GDS and standalone IP deliveries |
| `asic-flow.yml` · `asic-resume.yml` | Full ASIC RTL-to-GDS flow and checkpoint resume |
| `asic-mcmm-signoff.yml` | Semimonthly multi-PDK MCMM, DRC, and static IR-drop gate |
| `eda-sim.yml` · `formal-bmc.yml` | Multi-EDA simulation and SymbiYosys BMC/proof workflows |
| `mlvp-verify.yml` · `os-matrix.yml` | MLVP/Toffee/UCAgent verification and QEMU OS/RTOS matrices |
| `ai-e2e.yml` | Reusable Playwright + Midscene.js black-box user E2E runner |
| `lock-sync.yml` · `sub-sync.yml` | Scheduled lockfile and submodule refresh workflows |
| `org-dag-audit.yml` · `org-stats.yml` | Cross-repo DAG audit and organization metrics |

### Other Files

| Path | Purpose |
| :--: | :--: |
| `profile/README.md` | Organization landing page |
| `CONTRIBUTING.md` · `SECURITY.md` | Contributor guide and security policy |
| `.github/ISSUE_TEMPLATE/` | Bug, spec mismatch, and feature templates |

### License

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
