---
title: "Open-source Docker toolchain for SCL 0.8 µm and 1.2 µm MPW flows"
date: 2026-12-30
newskind: "Software"
summary: "Released an NDA-safe Docker container with browser GUI for the SCL Mohali open-source MPW shuttle EDA tools."
repoURL: "https://github.com/project-madhava/scl-open-eda-docker"
related:
  - /projects/scl-open-eda-docker
---

On 30 December 2026, Project Madhava released `scl-open-eda-docker`, a lightweight, NDA-safe Docker setup for the SCL Mohali 0.8 µm (`CP8D`) and 1.2 µm (`C1D`) open-source MPW shuttle toolchain.

Designed with first-time Windows users and modest-RAM student laptops in mind, the container bundles Icarus Verilog, GTKWave, Yosys, OpenROAD, OpenLane, KLayout, Xschem, Ngspice, Magic, and Netgen with a browser-based GUI (no X11 setup required). No proprietary PDK files live in the repo or image: users drop their authorized PDK zip files from [verify.echiphub.in](https://verify.echiphub.in/) into `pdks/` without unzipping and the container configures the rest.

Read the release announcements on [LinkedIn](https://www.linkedin.com/posts/manuawasthi_github-project-madhavascl-open-eda-docker-activity-7543996094008168450-u3iN) and [X](https://x.com/mnwsth/status/2138226688752587082).
