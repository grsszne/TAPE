# TAPE

**Ternary Accelerator for Probability Estimation** is a personal FPGA accelerator project for deterministic, low-latency, single-pass inference on a Linux host. Its intended workloads include ternary encoders, routers, classifiers, and structured scoring.

The proposed datapath packs five weights from {-1, 0, +1} into each byte and uses FPGA logic to select −a, 0, or +a for each activation. DSP slices are reserved for operations such as attention scores, normalization, quantization, and softmax.

## Hardware

The board centers on an AMD Artix-7 XC7A200T FPGA, with 512 MiB of DDR3L, 16 MiB of QSPI configuration flash, and an M.2 edge connector. PCIe Gen2 ×4 is the target host interface. The board uses an eight-layer stackup and a custom 80 mm M-key card outline.

The design is a work in progress: many components remain staged outside the board outline, routing and power design are incomplete, and performance estimates await hardware measurements.

## Project files

- [KiCad project](TAPE/TAPE.kicad_pro) and [board](TAPE/TAPE.kicad_pcb) — the active design, intended for KiCad 10.
- [Design review](TAPE/Design-review.md) — component choices, power, and mechanical details.
- [DDR3 pin map](TAPE/DDR3-pin-check.csv) and [routing study](TAPE%20DDR3%20routing%20study/DDR3-routing-review.md) — pin assignments and timing methodology.
- [Project guide](AGENTS.md) — architecture, board constraints, and working notes.

The remaining directories and images contain earlier routing trials, reference material, and backups. When notes differ from the active PCB, the saved board is the source of truth for its current layout and connectivity.
