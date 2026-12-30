---
title: "SCL Open-Source EDA Docker"
date: 2026-12-30
weight: 10
status: "Released"
groups: [software]
repoURL: "https://github.com/project-madhava/scl-open-eda-docker"
related:
  - /news/scl-open-eda-docker-2026
  - /projects/yukti
summary: "A lightweight, NDA-safe Docker environment for the SCL Mohali 0.8 µm and 1.2 µm open-source MPW shuttle toolchain."
---

SCL Open-Source EDA Docker packages the open-source RTL-to-GDS and analog design toolchain for the SCL Mohali 0.8 µm (`CP8D`) and 1.2 µm (`C1D`) MPW shuttle into a lightweight container built for student laptops, replacing heavyweight virtual machine images.

It runs with a browser-based GUI (avoiding X11 setup issues) and ships with double-click Windows launchers, beginner-friendly documentation, and a pre-built container image on GitHub Container Registry.

## Included tools

- Digital simulation and synthesis: Icarus Verilog, GTKWave, and Yosys
- Place-and-route and layout: OpenROAD, OpenLane, KLayout, and Magic
- Analog schematic, simulation, and verification: Xschem, Ngspice, and Netgen

## NDA-safe PDK workflow

Zero proprietary SCL PDK files are stored in the repository or container image. Users download their own authorized 0.8 µm and 1.2 µm PDK zip archives from [verify.echiphub.in](https://verify.echiphub.in/), place them directly into the local `pdks/` directory without unzipping, and the container handles extraction and environment setup automatically.
