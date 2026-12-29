---
title: "Yukti"
date: 2026-11-20
weight: 20
status: "Physical design"
groups: [chip-design]
summary: "A compact PicoRV32 microcontroller for control, sensing, and small embedded devices."
diagram: "/images/yukti-block.png"
diagramAlt: "Yukti block diagram: PicoRV32 CPU, on-chip memory, Wishbone bus, and peripherals"
layoutImage: "/images/yukti-gds.png"
layoutAlt: "GDS2 view of the Yukti microcontroller layout"
poster: "/posters/yukti-mcu.pdf"
---

Yukti is a compact, multipurpose 32-bit RISC-V microcontroller. A PicoRV32 core runs at up to 75 MHz and talks to memory and peripherals over a Wishbone bus. The design is targeted at SCL 180 nm.

## Technical specs

- Processor: 32-bit RISC-V PicoRV32 core, RV32IMC, up to 75 MHz
- Memory: 32 KB firmware SRAM, 32 KB RAM, 4 KB boot ROM, and SPI flash for firmware storage
- Interconnect: Wishbone bus, with the CPU as master and the peripherals as slaves

## Peripherals

- Dual UART for programming and general use, plus SPI, I2C, and SPI flash
- Two 32-bit timers, a watchdog timer, and an interrupt controller
- 16 GPIOs and 4-channel PWM

## Applications

Yukti is meant for small control and sensing jobs: building automation and access control, agricultural and environmental data logging, appliance and pump control, educational toys and kits, battery-system supervision, and industrial equipment monitoring.
