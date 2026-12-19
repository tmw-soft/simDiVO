<p align="center">
  <img src="docs/simdivo-logo.png" alt="simDiVO logo" width="128">
</p>

# simDiVO

**From logic gates to RISC-V.**

simDiVO (*SIMulation of DIgital circuits, VHDL & Optimization*) is an
educational tool for understanding digital hardware, from simple
combinational circuits to multi-cycle ARM and RISC-V CPUs.

Inspired by Logisim, simDiVO adds a built-in VHDL subset, an FSM editor
and circuit optimization, so students can move from gates to
register-transfer level in one tool.

*Pronounced sim-DEE-voh (German speakers say sim-DI-wo). Formerly known as Similar.*

<!-- Screenshots: put PNG files into docs/screenshots and uncomment
<p align="center">
  <img src="docs/screenshots/schematic.png" alt="Schematic editor and simulation" width="800">
</p>
-->

## Features

- Simulate and optimize digital circuits
- Built-in VHDL subset at RTL and behavioral level
- Export of schematics as structural VHDL
- FSM editor for state machines
- CPU simulation up to multi-cycle ARM and RISC-V
- Waveform window, truth tables and logic minimization
- Interactive tutorials, English and German user interface
- Designed for teaching, not production

## Download

| Platform | Where |
|---|---|
| **Linux** (x86_64) | [GitHub Releases](https://github.com/tmw-soft/simDiVO/releases/latest) |
| **Windows** | [Microsoft Store](https://apps.microsoft.com/detail/9P3HQ9DJGPRG) or the setup on [www.simdivo.at](https://www.simdivo.at) |

## Installing on Linux

simDiVO for Linux is a self-contained folder: the Qt libraries are included,
nothing is installed system-wide.

```sh
tar -xzf simDiVO-5.1.0-linux-x86_64.tar.gz
cd simDiVO-5.1.0
./simdivo
```

Optionally check the download first:

```sh
sha256sum -c simDiVO-5.1.0-linux-x86_64.tar.gz.sha256
```

**Requirements:** a 64-bit x86 Linux with a graphical desktop (X11 or
XWayland) and glibc 2.39 or newer, for example Ubuntu 24.04 or later,
Debian 13 or Fedora 40 or later. simDiVO is built and tested on Ubuntu 24.04.

If simDiVO does not start and reports a missing library or the Qt platform
plugin "xcb", install these packages (Ubuntu/Debian):

```sh
sudo apt install libgl1 libegl1 libxkbcommon-x11-0 libxcb-cursor0 \
     libxcb-icccm4 libxcb-keysyms1 libxcb-shape0 libfontconfig1
```

## Documentation

- Help for each component: select it and press F1, or right-click › *Help*
- Tutorials: in the menu *Help*
- VHDL subset: folder `HDLDocumentation` in the download
- What's new: `ReleaseNotes.txt` in the download and the
  [release notes on GitHub](https://github.com/tmw-soft/simDiVO/releases)

## Feedback

Questions and bug reports: [support@simdivo.at](mailto:support@simdivo.at)
or open an [issue](https://github.com/tmw-soft/simDiVO/issues).

## License

simDiVO is free for educational, non-commercial use under the terms of its
[End-User License Agreement](https://www.simdivo.at) (`licenses/EULA.pdf`
in the download). The source code of simDiVO is not published.

simDiVO ships third-party components under their own licenses: Qt 6
(LGPLv3), GNU Binutils (GPLv3), Espresso, zlib, zstd and QDarkStyleSheet.
See `licenses/THIRD-PARTY-NOTICES.txt` in the download.
