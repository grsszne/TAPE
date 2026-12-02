# TAPE project guide

TAPE stands for **Ternary Accelerator for Probability Estimation**. The active KiCad project is [TAPE/TAPE.kicad_pro](TAPE/TAPE.kicad_pro). Use [TAPE/TAPE.kicad_pcb](TAPE/TAPE.kicad_pcb) for “my board” or “the actual board.” The practice board, routing trials, screenshots and spreadsheet in this directory capture earlier work. When project notes conflict with the main PCB, use the saved PCB for part values, footprints, pad assignments, placement and copper. Recompute timing from that geometry. A proposed component, layout or performance figure becomes a board fact only when the corresponding design change or measurement exists.

Commit each completed, verified change as you go. Keep each commit focused on one change and preserve unrelated work in progress.

## Accelerator architecture

TAPE targets deterministic, low-latency, single-pass inference on a Linux host. Its workloads are ternary encoders, routers, classifiers and structured scoring. Reuse each weight tile across input tokens and execute complete layers on the FPGA. Size buffers for the encoder pass. Autoregressive prose decoding, a growing KV cache and HBM lie outside the design scope.

Pack five base-3 weights from `{-1, 0, +1}` per byte. The 243 valid combinations give 1.6 bits per weight, or one tenth of the FP16 weight payload before metadata and padding. The proposed datapath unpacks each byte with combinational lookup logic. LUT6 logic selects `−a`, `0` or `+a` for each activation and weight. Reserve DSP48E1 slices for arithmetic in attention scores (QKᵀ), LayerNorm or RMSNorm, activation quantization and softmax.

## Hardware and power

- **Compute and host link.** U7 is an Artix-7 in a 23 × 23 mm FBG484 package with 1 mm ball pitch. The device has 134,600 six-input LUTs, 740 DSP48E1 slices and 13,140 Kb of block RAM (13.14 Mb). The M.2 edge footprint U9 assigns four PCIe TX pairs and four RX pairs. Gen2 ×4 through the FPGA’s hardened PCIe block and GTPs is the interface target. XDMA and custom DMA are implementation options. [AMD logic resources](https://docs.amd.com/r/en-US/ug474_7Series_CLB/7-Series-FPGA-CLB-Resources) · [AMD Artix-7 family](https://www.amd.com/en/products/adaptive-socs-and-fpgas/fpga/artix-7.html)
- **Memory and bandwidth.** U6 is a 256M × 16 DDR3L part with its supply pads assigned to `+1V5_VDDQ`. At the source MIG configuration’s 800 MT/s across 16 bits, theoretical peak bandwidth is 1.6 GB/s. The 1.1–1.3 GB/s sustained figure is an engineering estimate awaiting a hardware benchmark. The specified 512 MiB device uses 15 row bits. The upstream MIG example uses 16 row bits and a 1 GiB address window, so set the TAPE controller geometry and host-visible range for 512 MiB. [Design review](TAPE/Design-review.md)
- **Flash and clocks.** U8 is S25FL128SAGBHI210, a 128 Mbit (16 MiB) QSPI flash. Its PCB footprint assigns SPI_CLK, SPI_CS and SPI_D0–D3. Use this density when laying out flash images. X1 is the 200 MHz ASDMPLV oscillator on `SYSCLK_P/N`, U10 is the 90 MHz DSC1001 on `CLK90` and U9 carries the PCIe host’s nominal 100 MHz reference on `PCIE_REFCLK_P/N`. [BOM](TAPE/TAPE.csv) · [Boot schematic](TAPE/Boot_flash_and_JTAG.kicad_sch)
- **Input power.** U9 and P3 share `+3V3` and `GND_DIGITAL`. P3 pin 1 is ground and pin 2 is +3.3 V. The PCB gives their connectivity. Establish the intended host or adapter’s current allowance and measure the card’s load before assigning a power budget. Isolate the slot supply before injecting bench power at P3.
- **Regulators.** U13 (TPSM8287A15BBHRDWR) is the 15 A core module. U2/U3/U11 (TPS62827DMQR) are 4 A buck converters for the 1.8 V auxiliary, 1.5 V DDR and 2.5 V I/O rails, using 0.47 µH inductors L201–L203. U1/U12 (TPS7A8300ARGWR) are 2 A low-noise LDOs assigned to `+1V0_FPGA_MGTAVCC` and `+1V2_FPGA_MGTAVTT`, respectively. U5 (TPS51206DSQR) supplies DDR VTT and VTTREF. U14 (TMP235A2DBZR) senses board temperature. [BOM](TAPE/TAPE.csv) · [Rail design and sequencing](TAPE/Design-review.md)
- **Service and expansion.** P1 is six-pin Molex Pico-EZmate JTAG. P2 uses the same six-pin connector for AIO1 and AIO2 differential pairs, 3.3 V and ground. J1 is the 20-pin Hirose DF52-20S-0.8H(21), and P4 is the fan connector. MH1/MH2 denote planned heatsink mounts. Their current footprints and MH3 are undrilled placeholders. D1 indicates “Not ready,” D2 indicates power, D5–D8 are green user LEDs, and TP1–TP18 are test points. [BOM](TAPE/TAPE.csv)

The saved board has 177 footprint origins inside the outline, 56 on the front and 121 on the back. U8 and the power regulators are on the board. X1 and U10 are on the back, with both clocks routed to U7. R9 terminates SYSCLK at the FPGA escape. C24 connects to X1 locally and its 2.5 V feed awaits power routing. U14 and P1–P4 are still staged outside the outline. [Main PCB](TAPE/TAPE.kicad_pcb)

## Pinout and mechanical constraints

- Preserve the FPGA, DDR3 and M.2 pin assignments from the original schematic. U7 is the XC7A200T-3FBG484E. U6 is the 512 MiB x16 IS43TR16256BL-125KBLI, LCSC C1350468. The 96-ball audit includes net names and FPGA balls. For example, `U6.L3` is the WE ball and connects to `U7.L16`. Write `L3_SIG` when referring to the routing layer. [DDR3 ball map](TAPE/DDR3-pin-check.csv)
- RN1–RN5 are compact four-element isolated 49.9 Ω termination arrays. Use the element pairing in the project symbol and footprint. An element reassignment needs consistent schematic and PCB connectivity. Keep DDR3 receiver paths and their VTT termination branches identifiable. [Termination schematic](TAPE/DDR3_termination.kicad_sch)
- The power supply is a redesign. The M-key card retains its custom 80 mm outline, 22 mm ends, 26.5 mm FPGA section and locked U9 fingers. It targets open slots or adapters with room for the wider section during insertion. The target edge chamfer is 20° with a 0.3 mm tip. Confirm manufacturability and finished thickness with the board house. The design review records original sources, component choices and mechanical details. Its initial placement and DRC counts are historical. [Design review](TAPE/Design-review.md)

## Routing and return paths

The project uses an eight-layer, nominal 0.8 mm JLC08081H-1080 stack. The saved PCB records 0.8074 mm thickness. Read the physical stackup in the PCB, presets in the project and layer-specific constraints in the [custom rules](TAPE/TAPE.kicad_dru).

| Signal layer | DDR3 reference and geometry |
| --- | --- |
| F.Cu / B.Cu | Reference L2_GND / L7_GND respectively. Single-ended width is 0.119 mm. Outer differential clock and strobes use 0.105 mm width and 0.240 mm nominal gap. |
| L3_SIG (`In2.Cu`) | Check both L2_GND and L4_GND. Existing DDR3 routes use this layer while the current rules disallow DDR3 address/command and single-ended data tracks here. Report this conflict when reviewing an L3 route. |
| L6_SIG (`In5.Cu`) | CK and address/command use 0.090 mm width over L7_GND with L5_PWR cleared above. CK has a 0.350 mm nominal pair gap and 0.350 mm minimum copper clearance to unrelated vias. Preserve the L5 power-copper keepouts and the separate L6 clock pour keepout. |

The BGA through-via preset is 0.35 mm diameter / 0.15 mm drill. Check filling and capping on individual via-in-pad objects. After changing a transition, check the nearby ground stitch, zone refill and ground under the full trace width along its approach. The 0.125 mm L2/L4/L7 rule applies specifically to ground-zone clearance from foreign vias.

Leave at least three trace widths of clear space between adjacent parallel meander legs to limit self-coupling. Provide a nearby ground return via at signal layer changes. The 82 FPGA and DDR3 bypass and reference capacitors have B.Cu placements with trial access from both lands. Use the [pin-by-pin escape audit](TAPE/pin-escape-audit.csv) when routing power or leaving the BGAs. The [placement review](TAPE/decoupling-and-escape.md) identifies 18 unresolved balls, including both ODT0 ends, DDR VREF and ZQ. Check the completed loop to the assigned supply and ground balls when routing each capacitor. Check capacitor height against the bottom-side M.2 clearance envelope of the intended host.

## DDR3 timing

- Trace the connected path between the FPGA and DRAM balls. Sum each layer’s flight time, the traversed via depth and the FPGA ball’s package delay. Measure the DRAM-to-resistor branch separately. Whole-net copper length can include the branch.
- Compare DQ0–7 and DM0 with the mean of DQSL_P/N, and DQ8–15 and DM1 with the mean of DQSU_P/N. Check P-to-N skew separately. For address and synchronous commands, state the working arrival target and its offset from CK. Positive skew means a later arrival.
- The working single-ended estimates are 5.921 ps/mm on either outer layer, 6.732 on L3 and 6.695 on L6. The differential estimates are 5.751 ps/mm on the outer layers and 6.695 on L6. These are stackup-model estimates. The study documents the package data and via model. Recompute arrivals on the current board when recommending a tune. [Timing methodology](<TAPE DDR3 routing study/DDR3-routing-review.md>)

## Working with the saved board

Development is Mac-first, with roughly 90% of the work planned on macOS. Use KiCad 10 for the board, PyTorch for quantization and model evaluation, SystemVerilog for RTL, and native Verilator with cocotb for simulation. Linux is the target host for the accelerator.

Use Copper MCP to open the main project and check the editor state. For a review, inspect the saved board. For a requested edit, start from the latest save, preserve intervening user changes and keep a recoverable copy. Resolve any open-editor conflict before writing the board externally.

After a routing edit, refill zones, verify pad-to-pad connectivity, compare KiCad DRC against a baseline using the same settings, and remeasure affected signals and their references. Report new findings by net and rule, with outstanding termination connections identified separately. For a hand tune, give the remaining delay in ps, the equivalent added or removed length on the chosen layer, and a location the user can find in KiCad.
