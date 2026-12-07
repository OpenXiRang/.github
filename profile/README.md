<div align="center">

<h1>Tape-Out</h1>

<a href="https://github.com/Tape-Out/xirang"><img alt="xirang" src="https://img.shields.io/badge/xirang-v0.3-2E3440?style=flat-square"></a>
<a href="https://github.com/Tape-Out/xrspec"><img alt="xrspec" src="https://img.shields.io/badge/xrspec-v0.3.0-4C6A92?style=flat-square"></a>
<a href="https://tape-out.github.io"><img alt="site" src="https://img.shields.io/badge/catalog-tape--out.github.io-5E81AC?style=flat-square"></a>

<sub>Modular open-source hardware IP ecosystem in Bluespec and Verilog, assembled by XiRang.</sub>

</div>

<hr>

<h3>Overview</h3>

Every block in Tape-Out shares a uniform contract: `ip.yaml` declares parameters, bus interfaces, and area pricing; `regmap.yaml` defines registers; verification runs across the full configuration matrix via [`xirang`](https://github.com/Tape-Out/xirang) against [`xrspec`](https://github.com/Tape-Out/xrspec).

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Layer</small></th><th align="center" valign="middle"><small>Repositories</small></th></tr>
<tr><td align="center" valign="middle"><small>Tooling &amp; Spec</small></td><td align="center" valign="middle"><small><code>xirang</code> · <code>xrspec</code> · <code>xrskel</code> · <code>index</code> · <code>pdk</code> · <code>.github</code></small></td></tr>
<tr><td align="center" valign="middle"><small>Contracts &amp; Buses</small></td><td align="center" valign="middle"><small><code>hwcore</code> · <code>amba</code> · <code>tilelink</code> · <code>wishbone</code> · <code>bridge</code> · <code>noc</code></small></td></tr>
<tr><td align="center" valign="middle"><small>Cores &amp; Debug</small></td><td align="center" valign="middle"><small><code>rvcore</code> · <code>rvdbg</code> · <code>rvfi</code> · <code>aacore</code> · <code>lacore</code> · <code>xxcore</code> · <code>picorv32</code> · <code>serv</code> · <code>hazard3</code> · <code>ibex</code> · <code>cv32e40p</code> · <code>cva6</code> · <code>kianriscv</code> · <code>cores-veer-el2</code> · <code>open-la500</code> · <code>ao486</code> · <code>nop-plus</code> · <code>vortex</code> · <code>tiny-gpu</code></small></td></tr>
<tr><td align="center" valign="middle"><small>System &amp; Interrupts</small></td><td align="center" valign="middle"><small><code>aclint</code> · <code>aplic</code> · <code>imsic</code> · <code>rcu</code> · <code>pmu</code> · <code>pinmux</code> · <code>mbox</code> · <code>dma</code> · <code>archinfo</code></small></td></tr>
<tr><td align="center" valign="middle"><small>Peripherals &amp; High-Speed</small></td><td align="center" valign="middle"><small><code>uart</code> · <code>spi</code> · <code>spis</code> · <code>i2c</code> · <code>i3c</code> · <code>can</code> · <code>gpio</code> · <code>timer</code> · <code>wdt</code> · <code>rtc</code> · <code>pwm</code> · <code>usb2</code> · <code>usb3</code> · <code>typec</code> · <code>pcie</code> · <code>serdes</code></small></td></tr>
<tr><td align="center" valign="middle"><small>Memory &amp; Media</small></td><td align="center" valign="middle"><small><code>sram</code> · <code>rom</code> · <code>cache</code> · <code>qmem</code> · <code>sdram</code> · <code>sdhci</code> · <code>nand</code> · <code>ddrc</code> · <code>i2s</code> · <code>pdm</code> · <code>dvp</code> · <code>lcdc</code> · <code>emac</code> · <code>eswitch</code> · <code>erouter</code> · <code>crypto</code> · <code>gzip</code> · <code>npu</code> · <code>yolo</code></small></td></tr>
<tr><td align="center" valign="middle"><small>Reference SoCs &amp; Chips</small></td><td align="center" valign="middle"><small><code>soc-mcu</code> · <code>soc-mpu</code> · <code>soc-smp</code> · <code>soc-amp</code> · <code>soc-switch</code> · <code>to2610-kvc</code> · <code>to2610-amp</code> · <code>to2610-smp</code> · <code>to2610-smt</code> · <code>to2610-noc</code> · <code>to2610-router</code> · <code>to2610-switch</code> · <code>to2610-npu</code> · <code>to2610-gpu</code> · <code>to2610-soc</code></small></td></tr>
</table>
</div>

<hr>

<h3>Quick Start</h3>

```console
$ uv tool install --from 'git+https://github.com/Tape-Out/xirang#subdirectory=packages/xirang' xirang
$ ran test uart
$ ran build soc-amp
```

See [CONTRIBUTING.md](https://github.com/Tape-Out/.github/blob/main/CONTRIBUTING.md) to contribute.
