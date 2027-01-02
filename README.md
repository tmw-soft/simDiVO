<p align="center">
  <img src="docs/simdivo-logo.png" alt="simDiVO logo" width="128">
</p>

# simDiVO

**How does a computer really work? Look inside and find out!**

Start with a single logic gate and work your way up to a pipelined RISC-V processor. Draw a circuit, press start and watch every signal change, step by step, right down to the last flip-flop.

simDiVO (SIMulation of DIgital circuits, VHDL & Optimization) brings it all together in one program: draw circuits, design state machines, optimize logic, write VHDL, and watch multi-cycle and pipelined CPUs modeled on ARM and RISC-V at work. Inspired by Logisim, but it goes much further.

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

## Download

| Platform | Where |
|---|---|
| **Linux** (x86_64) | [GitHub Releases](https://github.com/tmw-soft/simDiVO/releases/latest) |
| **Windows** | [Microsoft Store](https://apps.microsoft.com/detail/9P3HQ9DJGPRG) or the setup on [www.simdivo.at](https://www.simdivo.at) |

## Installing on Linux

simDiVO for Linux is a self-contained folder: the Qt libraries are included,
nothing is installed system-wide. Download the `.tar.gz` (and its `.sha256`)
from [the latest release](https://github.com/tmw-soft/simDiVO/releases/latest)
and replace `X.Y.Z` below with its version number:

```sh
tar -xzf simDiVO-X.Y.Z-linux-x86_64.tar.gz
cd simDiVO-X.Y.Z
./simdivo
```

Optionally check the download first:

```sh
sha256sum -c simDiVO-X.Y.Z-linux-x86_64.tar.gz.sha256
```

**Requirements:** a 64-bit x86 Linux with a graphical desktop (X11 or
XWayland) and glibc 2.38 or newer, for example Ubuntu 24.04 or later,
Debian 13 or Fedora 39 or later. simDiVO is built and tested on Ubuntu 24.04.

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

## License

simDiVO is free for non-commercial use under the terms of its
[End-User License Agreement](https://www.simdivo.at) (`licenses/EULA.pdf`
in the download). The source code of simDiVO is not published.

simDiVO ships third-party components under their own licenses: Qt 6
(LGPLv3), GNU Binutils (GPLv3), Espresso, zlib, zstd and QDarkStyleSheet.
See `licenses/THIRD-PARTY-NOTICES.txt` in the download.
