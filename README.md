<h1 align="center">Prodad Mercalli V6 - Video Stabilization and Rolling Shutter Correction for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-44cc11?style=flat" alt="Version 2026"></p>

<p align="center"><i>Prodad Mercalli V6 - video stabilization, rolling shutter correction, shaky footage repair, Windows video editor</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Prodad Mercalli V6 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://chetanm51.github.io/prodad-mercalli-v6/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a rolling shutter preset for 4K 60p footage shot on CMOS sensors, selectable from the Analysis panel.
* Fixed an edge-warp artifact that appeared on clips stabilized above 80 percent correction strength with optical flow enabled.
* Improved analysis speed on long clips by roughly 25 percent through multi-threaded frame sampling in the CMF and MP4 importers.
* Removed the legacy 32-bit plug-in binaries from the installer, so only 64-bit hosts are registered during setup.
* Updated the bundled ffmpeg decoding libraries to 7.1 for broader HEVC and AV1 container support.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 6.1.2 | 2025-11-18 | Rolling shutter 4K preset, edge-warp fix, faster analysis |
| 6.1.1 | 2025-09-30 | AV1 decode support, CMF export fix, UI scaling |
| 6.1.0 | 2025-07-22 | Multi-clip batch analysis, new correction presets, 64-bit only |
| 6.0.4 | 2025-05-14 | Stabilizer crash fix, GPU memory handling, installer cleanup |
| 6.0.3 | 2025-03-06 | Rolling shutter horizon lock, preview cache, license refresh |

## Core features

* Stabilizes handheld footage using optical flow analysis with adjustable correction strength and smoothness.
* Corrects rolling shutter skew and wobble through per-frame geometric warping after stabilization.
* Analyzes clips in batch across multiple files and applies saved presets per camera or lens.
* Provides a before and after split preview inside the host editor timeline for scrubbing comparisons.
* Exports stabilization metadata to CMF sidecar files for reuse without re-analyzing the source clip.
* Supports common source formats including MP4, MOV, MTS, MXF and AVI up to 4K resolution.
* Runs as a plug-in inside supported 64-bit Windows video editors and as a standalone analysis utility.
* Includes horizon lock and crop boundary controls to keep the frame level during panning shots.

## Migration from previous versions

Version 6 drops 32-bit host support and no longer writes stabilization data into the old V5 project sidecar format. Existing projects saved with Mercalli V5 sidecars will open, but their stabilization settings are read only and must be re-analyzed before export. Custom presets stored in the V5 preset folder are not migrated automatically.

Before upgrading, copy your V5 preset folder from the Documents directory to a backup location. After installing V6, use the Import Presets command in the Settings menu to load that backup, then re-run analysis on any clips that reference V5 sidecar files. Keep the V5 installer available until your active projects are re-exported.
​
## FAQ

### Does Mercalli V6 still work inside 32-bit editors?
No. Version 6 registers only 64-bit plug-in binaries, so 32-bit hosts will not see the Mercalli effect after installation.

### Can I reuse stabilization data from a clip analyzed in V5?
V5 sidecar data opens read only in V6. You need to re-run analysis to apply corrections, though the original source media is untouched.

### Which editors register the Mercalli V6 plug-in during setup?
Setup registers the plug-in with supported 64-bit hosts found on the machine, including common NLE installations, and the standalone utility is always installed.

### Does rolling shutter correction require re-analysis after stabilization?
Rolling shutter correction runs as a second pass on the stabilized result, so changing correction strength does not require a fresh optical flow analysis.

## Notes

Prodad Mercalli is a trademark of proDAD GmbH. Windows is a trademark of Microsoft Corporation. Version numbers, dates and feature details listed here reflect the releases published for the Windows edition and may differ from other platforms.

<!-- m:cbace1a6e9 -->
