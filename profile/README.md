<div align="center">

<h1>OpenXiRang</h1>

<a href="https://github.com/OpenXiRang/xirang"><img alt="xirang" src="https://img.shields.io/badge/xirang-v3-2E3440?style=flat-square"></a>
<a href="https://github.com/OpenXiRang/xrspec"><img alt="spec" src="https://img.shields.io/badge/spec-v2.0.0-4C6A92?style=flat-square"></a>
<a href="https://openxirang.github.io"><img alt="site" src="https://img.shields.io/badge/catalog-openxirang.github.io-5E81AC?style=flat-square"></a>
<sub>Pick · Wire · Chip — modular open-source hardware across 11 HDLs/HCLs.</sub>

</div>

<hr>

<h3>Architecture</h3>

OpenXiRang organizes **65** canonical repositories across four orthogonal axes (`Vertical-HW` `L0a`–`L6`, `X-Target`, `X-Ops`, `X-Verify`) governed by [`xrspec`](https://github.com/OpenXiRang/xrspec) v2.0 and built with [`xirang`](https://github.com/OpenXiRang/xirang) (`0.4.0`).

<div align="center">
<table>
<tr><th align="center" valign="middle"><small><small>Axis</small></small></th><th align="center" valign="middle"><small><small>Scope</small></small></th><th align="center" valign="middle"><small><small>Highlights</small></small></th></tr>
<tr><td align="center" valign="middle"><small><small><code>Vertical-HW</code></small></small></td><td align="center" valign="middle"><small><small><code>L0a</code>–<code>L6</code> (56 repos)</small></small></td><td align="center" valign="middle"><small><small><code>xrabi</code> · 4 <code>L2</code> primitives · 10 <code>L3</code> buses/NoC · 12 <code>L4</code> domains · 24 cores · <code>xrsubsys</code> · 23 <code>examples</code></small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>X-Target</code></small></small></td><td align="center" valign="middle"><small><small>5 target providers</small></small></td><td align="center" valign="middle"><small><small><code>pdkics55</code> (109/109 OpenSTA + <code>ecc</code> + <code>gpio</code>/<code>rvcore</code> DRC/LVS/13-corner STA GDSII) · <code>pdksky130</code> (109, 109 OpenSTA + 4 GDSII + KLayout DRC/LVS) · <code>pdkihp130</code> (109, 109 OpenSTA + 6 GDSII incl. <code>soc-mcu</code> &amp; <code>RM_IHPSG13_1P_256x64</code> SRAM macro) · <code>fpgatarget</code> (110 ECP5) · <code>simbehav</code> (126)</small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>X-Ops</code></small></small></td><td align="center" valign="middle"><small><small>3 ops repos</small></small></td><td align="center" valign="middle"><small><small><code>.github</code> (11 workflows) · <code>index</code> · <code>OpenXiRang.github.io</code></small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>X-Verify</code></small></small></td><td align="center" valign="middle"><small><small><code>verify</code></small></small></td><td align="center" valign="middle"><small><small>Linux 6.12.9, OpenSBI/RustSBI &amp; U-Boot 2025.10 RTL (<code>cva6</code>), SBI+Sv32 (<code>rvcore</code>), FreeRTOS RTL (<code>rvcore</code>/<code>ibex</code>/<code>cv32e40p</code>/<code>cva6</code>/<code>hazard3</code>/<code>kianv</code>), JTAG/OpenOCD/GDB (<code>rvdbg</code>/<code>hazard3</code>), <code>pyte</code> TUI, X11/Wayland/Tk/Qt6/WebKitGTK, Oniro OpenHarmony 7.0 &amp; Android 15 KVM, ReactOS/Win2025/Win11-ARM/macOS-26, 5-arch ISA, difftest, <code>ShouMu</code> 16-backend SDK (<code>--with-tests</code> + all 11 systems-language backends on <code>soc-mcu</code> Bluesim) &amp; 101 real-RTL BMC (97/97 L4 IPs) + 102 unbounded <code>sby mode prove</code> suites + <code>eda-mlvp-ci</code> (8/8 EDA/MLVP/TSV) (113 formal · 52 simulated · 1 planned)</small></small></td></tr>
</table>
</div>
