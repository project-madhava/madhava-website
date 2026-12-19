---
title: "Yantra"
date: 2026-09-25
weight: 10
status: "In design"
summary: "A 32-bit RISC-V microcontroller SoC being prepared for tapeout, with LiteX peripherals and a VexRISC-V core."
---

Yantra is a RISC-V microcontroller SoC intended for ASIC tapeout. The design uses the LiteX framework and a VexRISC-V core, with the usual microcontroller pieces around them: boot memory, SRAM, UART, SPI, I2C, GPIO, and timers.

The public description of the work is a teaching and engineering baseline: a microcontroller whose RTL can be read, simulated, and later carried through a physical-design flow. Board bring-up and software sit beside the chip work, so the same design can be used in a classroom and in a small product prototype.
