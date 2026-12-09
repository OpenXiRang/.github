<div align="center">

<h1>OpenXiRang</h1>

<a href="https://github.com/OpenXiRang/xirang"><img alt="xirang" src="https://img.shields.io/badge/xirang-v3-2E3440?style=flat-square"></a>
<a href="https://github.com/OpenXiRang/xrspec"><img alt="xrspec" src="https://img.shields.io/badge/xrspec-v2.0.0-4C6A92?style=flat-square"></a>
<a href="https://openxirang.github.io"><img alt="site" src="https://img.shields.io/badge/catalog-openxirang.github.io-5E81AC?style=flat-square"></a>

<sub>Modular open-source hardware IP ecosystem across 11 HDL/HCL languages, assembled by XiRang.</sub>

</div>

<hr>

<h3>Overview</h3>

Every block and domain workspace in OpenXiRang follows a ten-boundary contract (`B1`–`B10`) via [`xirang`](https://github.com/OpenXiRang/xirang) against [`xrspec`](https://github.com/OpenXiRang/xrspec) v2.0: `ip.yaml` declares parameters, bus/socket contracts, and `TechABI` capabilities; `regmap.yaml` defines registers; `price/*.yaml` isolates target-specific `PriceABI` curves; verification and solvers run across all 11 supported HDLs/HCLs.

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Layer</small></th><th align="center" valign="middle"><small>Repositories</small></th></tr>
<tr><td align="center" valign="middle"><small>Tooling, Spec &amp; Portal</small></td><td align="center" valign="middle"><small><code>xirang</code> · <code>xrspec</code> · <code>xrskel</code> · <code>index</code> · <code>openxirang.github.io</code> · <code>.github</code></small></td></tr>
<tr><td align="center" valign="middle"><small>Target Providers (L1)</small></td><td align="center" valign="middle"><small><code>pdkics55</code> · <code>pdksky130</code> · <code>pdkihp130</code> · <code>fpgatarget</code> · <code>simbehav</code></small></td></tr>
<tr><td align="center" valign="middle"><small>ABI &amp; Foundation (L2a/b)</small></td><td align="center" valign="middle"><small><code>xrabi</code> · <code>xrmath</code> · <code>xrchan</code> · <code>xrtrust</code> · <code>xrphy</code></small></td></tr>
<tr><td align="center" valign="middle"><small>Interconnect &amp; Buses (L3)</small></td><td align="center" valign="middle"><small><code>xbar</code> · <code>bridge</code> · <code>noc</code> · <code>busprobe</code> · <code>amba</code> · <code>tilelink</code> · <code>wishbone</code> · <code>obi</code> · <code>avalon</code> · <code>ucie</code></small></td></tr>
<tr><td align="center" valign="middle"><small>Cores &amp; Debug</small></td><td align="center" valign="middle"><small><code>rvcore</code> · <code>rvdbg</code> · <code>rvfi</code> · <code>aacore</code> · <code>lacore</code> · <code>xxcore</code> · <code>picorv32</code> · <code>serv</code> · <code>hazard3</code> · <code>ibex</code> · <code>cv32e40p</code> · <code>cva6</code> · <code>kianriscv</code> · <code>cores-veer-el2</code> · <code>open-la500</code> · <code>ao486</code> · <code>nop-plus</code> · <code>vortex</code> · <code>tiny-gpu</code></small></td></tr>
<tr><td align="center" valign="middle"><small>System &amp; Peripherals</small></td><td align="center" valign="middle"><small><code>aclint</code> · <code>aplic</code> · <code>imsic</code> · <code>rcu</code> · <code>pmu</code> · <code>pinmux</code> · <code>mbox</code> · <code>dma</code> · <code>uart</code> · <code>spi</code> · <code>spis</code> · <code>i2c</code> · <code>i3c</code> · <code>can</code> · <code>gpio</code> · <code>timer</code> · <code>wdt</code> · <code>rtc</code> · <code>pwm</code> · <code>usb2</code> · <code>usb3</code> · <code>typec</code> · <code>pcie</code> · <code>serdes</code></small></td></tr>
<tr><td align="center" valign="middle"><small>Memory &amp; Accelerators</small></td><td align="center" valign="middle"><small><code>sram</code> · <code>rom</code> · <code>cache</code> · <code>qmem</code> · <code>sdram</code> · <code>sdhci</code> · <code>nand</code> · <code>ddrc</code> · <code>i2s</code> · <code>pdm</code> · <code>dvp</code> · <code>lcdc</code> · <code>emac</code> · <code>eswitch</code> · <code>erouter</code> · <code>crypto</code> · <code>gzip</code> · <code>npu</code> · <code>yolo</code></small></td></tr>
<tr><td align="center" valign="middle"><small>Subsystems, Examples &amp; Verify</small></td><td align="center" valign="middle"><small><code>xrsubsys</code> · <code>examples</code> · <code>verify</code></small></td></tr>
</table>
</div>

<hr>

<h3>Quick Start</h3>

```console
$ uv tool install --from 'git+https://github.com/OpenXiRang/xirang#subdirectory=packages/xirang' xirang
$ ran test uart
$ ran solve soc-amp --target pdkics55
$ ran build soc-amp --target pdkics55
```

See [CONTRIBUTING.md](https://github.com/OpenXiRang/.github/blob/main/CONTRIBUTING.md) to contribute.
