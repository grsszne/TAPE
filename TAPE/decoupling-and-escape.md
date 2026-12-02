# FPGA and DDR3 bypass placement and pin escapes

**18 placed BGA balls still need routing space.** Both ends of ODT0, the DDR3 reference ball U6.H1 and the ZQ calibration ball U6.L8 are the first signal escapes to resolve. The PCIe lanes have room to leave the FPGA together. The locations and trial traces for every assigned pad on an unfinished net are in the [pin-by-pin audit](pin-escape-audit.csv).

![Top view of unresolved balls on the memory and FPGA](bga-escape-map.svg)

## What changed on the board

All 82 local bypass and reference capacitors moved on B.Cu. The FPGA has 66 and the memory has 16. Fifteen previously staged 4.7 µF parts are now on the board. Each capacitor has a distinct same-net supply or reference ball as a placement target, with a separate path from its ground land. U7.U8, U7.U11 and U7.U22 are configuration straps on +3V3 and were excluded from the supply-ball assignment. The 4.7 µF parts supplement the smaller bypass capacitors already assigned in the schematic.

The table measures from each ball centre to the nearest matching **capacitor supply-land centre** in the same device's bypass group, projected onto the board. The 2 mm column shows where coverage is concentrated. The electrical loop also includes the ball escape, vias, planes and return path. The simultaneous trial connects all 164 capacitor lands to same-net vias. Some vias still require a rail plane or feeder. AMD describes how mounting inductance and the path through both vias affect decoupling. [AMD UG483, PCB decoupling](https://docs.amd.com/api/khub/documents/6L8DUUei7ZCE78qwQafC3A/content#page=35)

| Device | Net | Balls | Local caps before → after | Farthest ball, mm before → after | Balls over 2 mm before → after |
| --- | --- | ---: | ---: | ---: | ---: |
| U7 | `+1V0_FPGA_CORE` | 17 | 17 → 17 | 3.27 → 1.41 | 3 → 0 |
| U7 | `+1V8_FPGA_AUX` | 11 | 8 → 11 | 2.84 → 2.75 | 3 → 1 |
| U7 | `+3V3` | 14 | 8 → 12 | 16.72 → 3.64 | 9 → 5 |
| U7 | `+2V5_FPGA_IO` | 6 | 4 → 6 | 5.55 → 3.33 | 3 → 2 |
| U7 | `+1V5_VDDQ` | 12 | 8 → 12 | 6.06 → 5.30 | 5 → 6 |
| U7 | `+1V0_FPGA_MGTAVCC` | 5 | 2 → 3 | 2.59 → 2.24 | 2 → 1 |
| U7 | `+1V2_FPGA_MGTAVTT` | 6 | 2 → 3 | 9.01 → 2.00 | 6 → 0 |
| U7 | `VTTREF` | 2 | 2 → 2 | 3.23 → 0.35 | 1 → 0 |
| U6 | `+1V5_VDDQ` | 19 | 14 → 14 | 6.62 → 4.99 | 11 → 10 |
| U6 | `VTTREF` | 2 | 2 → 2 | 3.77 → 5.06 | 1 → 1 |

All 17 core balls are within 1.41 mm of a matching 0.47 µF land. The weakest FPGA coverage is still on the memory side. U7.K20 is 5.30 mm from C108. U6.H1 is 5.06 mm from C46, up from 3.77 mm in the rough placement. The closer positions tested around H1 left at least one capacitor terminal without a usable local via connection. The reference-ball escape and the C46 location should be revisited together.

Two edits to existing DDR copper opened up three memory balls:

| Copper | Room gained | Timing from the saved geometry |
| --- | --- | --- |
| DQ1 on B.Cu near (92.33, 73.8) | A 0.35/0.15 mm via fits at U6.B2 (+1V5_VDDQ) and at U6.B3 (ground). | U7-to-U6 arrival changed from 202.65 to 200.56 ps including package delay. Relative to the lower strobe mean of 156.88 ps, skew improved from +45.77 to +43.68 ps. |
| A2 termination branch on L3_SIG near (103.1, 73.70) | U6.T2 (RESET) can reach a via and leave the package. | A2 receiver arrival is 226.21 ps before and after. The separate U6.P3-to-RN1.4 branch changed from 5.739 to 6.019 mm and from 39.66 to 41.54 ps. |

The A2 branch belongs to the project's L3 termination-tail group. Other existing DDR single-ended copper on L3 still conflicts with the layer rules. All 47 previously connected U7–U6 signal paths remain continuous. RESET and ODT0 still need end-to-end routes. The open discrete termination branches are A3–R15.1, BA0–R13.1, BA2–R14.1 and ODT0–R1.1. Their VTT network still needs routing, including the 24 VTT lands on RN1–RN5 and the four discrete terminations. R21.2 is the separate RESET pull-down. [Working rules](TAPE.kicad_dru)

## Pin access

KiCad connectivity identified **904 numbered pads on split nets**. There are 783 on placed footprints and 121 on 62 footprints still outside the outline. Of the placed pads, 44 already have routed connectivity, 721 have a connected local escape in the simultaneous trial, and 18 remain unresolved. The 721 include 11 pads with some existing copper where the trial also checked continuation. All 710 successful escapes for previously isolated placed pads were checked against the other trial copper. Single-pad nets and schematic no-connects have no outstanding pad-to-pad route.

| Device | Unresolved balls | Nets |
| --- | --- | --- |
| U6 | B1, L2, M1 | GND_DIGITAL |
| U6 | C1, D2, F1, K2, K8, N1 | +1V5_VDDQ |
| U6 | H1, K1, L8 | VTTREF, ODT0, DDR_ZQ respectively |
| U7 | H21, L22 | GND_DIGITAL |
| U7 | G19, K20, N21 | +1V5_VDDQ |
| U7 | K19 | ODT0 |

These 18 also lacked a demonstrated escape in a search with the movable capacitors removed from the original routing. Each unresolved CSV row includes an example site and the existing nets and layers in its way on the revised board. For example, U6.L8 sits above RAS on B.Cu. U6.H1 has DQ6 on F.Cu and the lower data strobe below it. Both ends of ODT0 need attention before planning the longer route. A local search cannot establish that the ball is impossible to escape.

All four PCIe transmit pairs and four receive pairs reach beyond U7's courtyard together on L3_SIG. The PCIe reference clock and both AIO pairs escape together on B.Cu. The reference-clock and coupling-capacitor lands and M.2 fingers also have trial entries. The L3 PCIe trial used 0.100 mm tracks at a 0.240 mm coupled gap. The B.Cu differential trial used 0.105 mm at 0.240 mm. Along these 11 FPGA escapes, 0.018 mm sampling at the centre and both copper edges found ground in each designated reference layer outside the first 0.38 mm around the launch via. The nearest ground via to each launch in the trial was 0.60–1.60 mm away. End-to-end PCIe routing, return-via selection, length and channel loss remain open.

The trial also took 24 single-ended signal or reference escapes beyond the package courtyard, including JTAG, SMBus, both RESET ends and the FPGA temperature-monitor input. A surface-mount entry described as “past courtyard” marks local access only. The actual feeder or board-wide route remains to be designed.

## Reading the audit

Look up the footprint and pad in the [CSV](pin-escape-audit.csv). `saved_connection` describes copper in the board. The trial columns give candidate through-via coordinates and ordered centreline vertices in KiCad millimetres. A blank approach with a via means the land or its connected island touches the via directly. A shared escape can join another same-net trace before reaching its listed via. The exit columns give the continuation outside the BGA. Assignment and nearest-capacitor columns distinguish the intended placement target from the physically nearest matching capacitor. Candidate vias in component lands assume filled, capped fabrication.

KiCad 10.0.8 DRC with zone refill and all-track reporting returned the same 324 errors, 14 warnings and 499 unconnected items before and after. Comparing rule and object IDs found no new violations on the saved board. The independent scratch board with the trial fan-outs had the same 324 errors. Its additional warnings identified open-ended trial traces and vias. KiCad connectivity confirmed that every positive trial row touches its stated pad. The reference-plane check on the saved routing found no new DDR ground-coverage gaps. The placement and the two small DDR edits are in the main board. Trial copper is recorded in the CSV for future routing.

Board SHA-256 `b1493aa2226f059b77dda87ea72c45e994e825605fd5e4ee93fe61c7d2598038`. Tests used the working project rules with SHA-256 `ab97ef6a8abae970011f3507013d5c24d96432279b9049b50fb9319bb0416bc1`.
