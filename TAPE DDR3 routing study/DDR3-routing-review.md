# TAPE DDR3 routing study

This duplicate connects the XC7A200T-3FBG484E to the IS43TR16256BL-125KBLI. KiCad found 49 of 49 FPGA-to-DRAM paths continuous. The schematic includes 24 address and synchronous-control termination connections, both ends of the differential clock resistor and the RESET pull-down. KiCad checked those 27 resistor endpoints independently. All 580 FPGA and memory pad assignments were compared with the starting board and 0 differ. ZQ connects U6.L8 to R5, whose other terminal reaches ground.

## Receiver timing

All times are in picoseconds. Positive skew means the signal arrives after the corresponding pair average. DQ and DM use the strobe for their own byte. Address, bank and synchronous control use CK. RESET is asynchronous. The CSV retains the P and N results individually.

| Group | Reference arrival | Largest absolute skew, with sign | Across all nets and FPGA package endpoints | Tight target |
|---|---:|---:|---:|---|
| Lower byte | 156.88 | DQ7 +69.78 | -0.67 to +70.47 | 2/9 within ±5 ps |
| Upper byte | 183.72 | DQ9 +41.47 | -1.12 to +42.33 | 7/9 within ±5 ps |
| Address and synchronous control | 302.64 | BA2 -135.87 | -136.47 to +103.76 | 8/24 within ±25 ps |

| Pair | P arrival | N arrival | P minus N |
|---|---:|---:|---:|
| DQS lower | 156.89 | 156.87 | +0.02 |
| DQS upper | 184.28 | 183.16 | +1.11 |
| CK | 302.62 | 302.66 | -0.04 |

CK follows the lower and upper strobes by 145.76 and 118.92 ps. AMD allows 0–1,600 ps and recommends 150–1,600 ps for discrete components. The source MIG configuration uses a 2,500 ps memory period, or 400 MHz CK and 800 MT/s. For a DDR3-1600 component at 800 MT/s, UG586 lists ±150 ps for address/control and ±130 to ±150 ps for DQ/DM depending on FPGA interface rating. Using ±130 ps for both bytes and ±150 ps for address/control leaves 14.13 ps of worst nominal skew margin. These relaxed skew limits alone cannot establish operating margin. [AMD DDR3 routing limits](https://docs.amd.com/r/en-US/ug586_7Series_MIS/Trace-Lengths?contentId=JnmwtaJTOPYcGaK2NfkeWw) · [Reference MIG configuration](https://github.com/RHSResearchLLC/NiteFury-and-LiteFury/blob/master/Sample-Projects/Project-0/FPGA/Nitefury-II/project/project.srcs/sources_1/bd/Top/ip/Top_mig_7series_0_0/mig_a.prj)

The 49 DDR signals and both SYSCLK polarities have their FPGA pad-to-die delays stored on the U7 footprint in this study. KiCad can display these values when inspecting or tuning a pin pair. A whole-net length readout on a branched net also counts copper beyond the DRAM. The delay calculation in the CSV follows the actual copper path between pad centers. It includes arcs, pad landings and the traversed portion of each via barrel. The XC7A200T FBG484 speed-grade −3 package data comes from the minimum and maximum delay for each ball in AMD RapidWright. The nominal estimate uses the midpoint. The range in the CSV varies the FPGA package delays for the signal and its reference across their published endpoints while holding PCB parameters fixed. An original-board arrival is included wherever the starting layout had a measurable receiver path. [RapidWright PackagePin API](https://www.rapidwright.io/javadoc/com/xilinx/rapidwright/device/PackagePin.html) · [AMD package-delay guidance](https://docs.amd.com/r/2021.1-English/ug899-vivado-io-clock-planning/Package-Trace-Length)

| Routing layer | Single-ended ps/mm | Differential ps/mm used for DDR clocks or strobes |
|---|---:|---:|
| F.Cu / B.Cu | 5.9209 | 5.7513 |
| L3 | 6.7322 | — |
| L6 | 6.6946 | 6.6951 |

Via delay from F.Cu is 1.279 ps to L3, 3.534 ps to L6 and 5.330 ps to B.Cu. A through via between internal layers contributes the difference between those depths. Absolute arrival extends from the FPGA die to the DRAM ball. DRAM internal package delays, stackup and etch tolerances, reference-plane transitions, crosstalk, via stubs and coupling between adjacent meander legs need field-solver or IBIS characterization. No Vivado timing signoff, impedance coupon or hardware calibration result is available.

## Terminations and power

The 49.9 Ω address/control networks and the 100 Ω differential clock termination suit the source design’s 800 MT/s operating point. AMD calls for tighter impedance targets at 1,333 MT/s and above. [AMD DDR3 termination guidance](https://docs.amd.com/r/en-US/ug586_7Series_MIS/Termination?contentId=Iyt4xbETbV6YAptNwNM~jQ)

The following are the longest paths from the DRAM ball to a resistor pad. The CSV lists all branches, including both R16 clock legs. These paths are separate from source-to-receiver timing. The one-way delay of the longest branch is 136.9 ps, enough for reflections to merit simulation with the actual driver edge rate, VTT impedance and ODT settings.

| Signal | DRAM ball | Resistor pad | Copper mm | One-way ps |
|---|---|---|---:|---:|
| A0 | U6.N3 | RN1.1 | 20.41 | 136.94 |
| A9 | U6.R3 | RN3.1 | 15.00 | 106.84 |
| ODT0 | U6.K1 | R1.1 | 9.95 | 71.35 |
| A6 | U6.R8 | RN2.2 | 9.83 | 68.44 |
| A13 | U6.T3 | RN4.1 | 9.22 | 64.44 |

Native filled-copper connectivity for the selected memory circuit covers +1V5_VDDQ (68 pads across 1 connected group), VTT (35 pads across 1 connected group), VTTREF (11 pads across 1 connected group), GND_DIGITAL (177 pads across 1 connected group). U3 pin 5 reaches the L202 switch terminal. The regulator feedback chain uses R212 at 150 kΩ and R213 at 100 kΩ for the 1.5 V memory rail selected in the source MIG configuration. The local VTT generator is included. The +3V3 group supplying U3 and U5 includes 9 M.2 fingers. Bottom/top/aligned via lands and the L4 VDDQ links should be reviewed for current capacity and for their effect on return paths around L3. The L6 keepouts clear L5 power copper around the DDR signal group. L3 signal width is 0.0762 mm. Obtain explicit stackup, impedance and 3 mil inner-layer acceptance before manufacturing. [JLCPCB capabilities](https://jlcpcb.com/capabilities/Capabilities)

The independent X1 200 MHz reference and its R9 receiver termination show SYSCLK_P connected, SYSCLK_N connected. The modeled arrivals from the oscillator lands to the FPGA die are 91.60 ps on P and 101.77 ps on N, with 10.17 ps of skew. Their paths use different layers and are substantially uncoupled. Their receiver-to-R9 paths measure 42.91 and 43.53 ps. Confirm differential impedance and common-mode conversion with a coupled interconnect model.

Of 127 DDR receiver-path signal transitions, 100 have a full-depth ground via within 1.27 mm center to center. The farthest is 2.07 mm from A1 at (105.05, 70.30) mm. This proximity check is a layout screen. It cannot establish the impedance of a return path.

FPGA ground H21 uses one filled and capped L1–L2 laser microvia with a 0.10 mm hole and 0.35 mm lands. This requires an HDI quote for this duplicate. The nominal 0.0764 mm top dielectric gives a depth-to-hole ratio of 0.76. Reconfirm the laminate, stackup, cost and modeled delays against the fabricator’s HDI build. [JLCPCB HDI process](https://jlcpcb.com/pcb-fabrication/hdi-pcb) Native connectivity shows U3.1 AUX_PG has 0 other connected pads and X1.6 +2V5_FPGA_IO has 1 other connected pads. Converter enable sequencing and the 2.5 V oscillator source must be present for a system test.

## KiCad verification

The full-board DRC report contains 0 layout errors and 1 layout warning, plus 499 reported unconnected items and 0 schematic-parity entries. The warning is the U5 pin-one silkscreen marker at the card edge. A complete-card DRC includes unrelated circuits still staged outside the outline. For the memory circuit, the pad-level connectivity and per-net timing above provide an independent check.

| Severity | DRC finding | Count |
|---|---|---:|
| warning | silk_edge_clearance | 1 |

This is a routing study. Physical findings, tight skew targets, the 20.41 mm A0 termination path, return paths and the system power dependencies need review before fabrication.

Starting PCB SHA-256 `84af6ceb4d35067664fac516593cd823b0255c165e097c91fa38c4342622f1bc`  
Study PCB SHA-256 `5a9400b172fcd6c15e6975009ad1c6e72196cf0892cd416e243ef42117d230f2`
