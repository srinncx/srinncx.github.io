---
permalink: /projects/
title: "Projects"
toc: true
toc_sticky: true
---

## Totally Self-Checking Comparator for BIST
*M.Tech thesis · Jun 2026 – present*

An online Totally Self-Checking (TSC) comparator for built-in self-test, evaluated on ISCAS benchmark circuits and a RISC-V core using Synopsys TetraMAX and PrimeTime.

## PicoRV32 RISC-V: RTL-to-GDS and Emulation
*Jun 2026 – present*

Early RTL analysis of the PicoRV32 core in Synopsys RTL-Architect and an RTL-to-GDS flow in Fusion Compiler. In parallel, a machine-learning letter classifier running on the soft-core, validated with Synopsys ZeBu emulation.

## FPGA Letter Detection Neural Network
*Feb 2026 – Apr 2026*

A small neural network (784→64→32→1) that detects whether a hand-drawn character is the letter "D". It is trained in PyTorch on EMNIST, implemented in fixed point with HLS, and driven from a Python drawing canvas over UART on an Arty Z7-20.

[Code on GitHub](https://github.com/srinncx/mnist_fpga){: .btn .btn--primary}

## Real-Time FPGA Color Classification
*Feb 2026 – Mar 2026*

A pipelined Verilog neural network (3→16→8→8) that classifies an RGB value into one of eight colors. Weights are quantized to Q8.8, and a Python tool sends pixel values to the FPGA over UART.

[Code on GitHub](https://github.com/srinncx/object_detection_fpga){: .btn .btn--primary}

## SystemVerilog Verification of a 2×2 Systolic Multiplier
*Mar 2026 – Apr 2026*

A layered testbench with constrained-random stimulus, assertions, functional coverage and a self-checking scoreboard, run in Synopsys VCS. All 100 transactions passed.

## Reconfigurable 128-Bit LFSR with AXI4-Lite
*Jan 2026 – Feb 2026*

A Verilog linear-feedback shift register with programmable feedback polynomials, configured by a processor over AXI4-Lite in Vivado.

## 3D Nanowire GaN PIN Diode
*Aug 2025 – Oct 2025*

A cylindrical GaN nanowire PIN diode modelled in Silvaco ATLAS, with forward and reverse bias sweeps to study turn-on and breakdown behaviour.

[Code on GitHub](https://github.com/srinncx/analog_modelling_project){: .btn .btn--primary}

## PWM-Based Traction Control
*Aug 2025 – Oct 2025*

A Verilog design that compares front and rear wheel pulse counts and lowers the motor PWM duty cycle when the difference indicates slip.

[Code on GitHub](https://github.com/srinncx/digital_project_pwm){: .btn .btn--primary}
