---
title: "Sadhana"
date: 2026-11-17
weight: 10
status: "Case study"
groups: [hardware-design-with-ai]
related:
  - /education/computer-architecture
summary: "A classroom RISC-V board designed with AI, from the course need through fabrication and bring-up."
figure: "/images/sadhana.png"
figureAlt: "Render of the Sadhana classroom board"
figureCaption: "Sadhana"
aliases:
  - /hardware-design-with-ai/sadhana/
---

The Hands-on Computer Organization and Architecture course begins where Introduction to Digital Electronics stops. In the earlier course, a student is still the control unit: flipping switches and pressing a clock. The architecture course replaces that with stored instructions and a RISC-V datapath. A loose breadboard, a separate programmer, and a pile of jumper wires would spend the lab on wiring. Sadhana was designed so a student team can plug in one board and work on the machine.

Sadhana is a 100 mm by 80 mm classroom board. It carries a Lattice iCE40UP5K FPGA, an RP2040 that programs the FPGA over USB-C and acts as a logic analyzer, an 8-digit hex display, LEDs, buttons, and 16 switches grouped as hexadecimal digits. Students can enter instructions, step a design, and watch signals without building the console themselves.

## How AI was used

Sadhana was designed with Antigravity. The work ran from the course requirements through the KiCad design, the fabrication and assembly files, the checks made before the boards were ordered, and the bring-up of the first assembled boards.

After the first boards worked, the same conversation was used to write the method down. The aim stated there is to design later boards of increasing complexity that work after fabrication the way the first one did. The lessons from architecture, layout, ordering, verification, and bench bring-up were kept as a reusable reference for the next boards.

## What this case study is for

This is the first public example under Hardware Design with AI. Sadhana is teaching hardware for the architecture course. The method around it is the part that can carry forward: use AI as a design partner, check the design before fabrication, and keep the lessons so the next chip, board, or teaching tool does not start from a blank page.
