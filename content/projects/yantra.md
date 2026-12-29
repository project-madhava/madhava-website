---
title: "Yantra"
date: 2026-09-25
weight: 10
status: "In design"
groups: [chip-design]
summary: "A 32-bit RISC-V microcontroller with a VexRiscv core, caches, and USB."
diagram: "/images/yantra-block.png"
diagramAlt: "Yantra block diagram: VexRiscv CPU, memory, system bus, and peripherals"
poster: "/posters/yantra-mcu.pdf"
---

Yantra is a 32-bit RISC-V microcontroller. A VexRiscv RV32IM core runs at 100 MHz, with 4 KB instruction and data caches, 32 KB application SRAM, and an 8 KB boot ROM. Firmware is stored in Quad-SPI flash and can execute in place. The software is compatible with the Arduino ecosystem.

## Specifications

- Peripherals: UART, SPI, I2C, Quad-SPI with execute-in-place, USB 1.1, two timers, six-channel PWM, and eight GPIOs
- Debug: JTAG with GDB
- Uses: USB devices, robotics and motion control, sensor acquisition, and Arduino-based prototypes
