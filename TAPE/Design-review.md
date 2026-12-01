# TAPE design review

The schematic preserves the signal wiring of the original Z2 print. The Z3 BOM identifies orderable parts. The regulator circuitry is an engineering redesign. The KiCad project contains 24 sheets including the index. [Original schematic](https://github.com/RHSResearchLLC/NiteFury-and-LiteFury/blob/master/Hardware/uEVB.pdf) · [Manufacturer BOM](https://github.com/RHSResearchLLC/NiteFury-and-LiteFury/blob/master/Hardware/uEVB-BOM-Z3.xlsx)

## Memory and PCI Express

The DDR3 signal sheet puts U6 between FPGA banks 16 and 15. Each row identifies both package balls. All 96 U6 balls were checked against the ISSI x16 ball table and the Z2 connections. All 48 memory signals specified in the sample MIG configuration agree with the KiCad netlist. The additional A15 trace runs from FPGA J22 to memory M7 as drawn in Z2. The fitted 4 Gb memory reserves M7 for higher densities. Z2 also wires the unused J1 ball to VDDQ. Both connections are preserved. [96-ball audit](DDR3-pin-check.csv) · [ISSI data sheet, section 1.2](https://www.issi.com/WW/pdf/43-46TR16256A-85120AL.pdf)

U6 uses ISSI IS43TR16256BL-125KBLI (LCSC C1350468). Its 96 ball functions match the original Z3 BOM device. The industrial case-temperature range is −40 to +95 °C. At DDR3-1600 and 1.5 V, the burst-write current rating rises from 220 to 270 mA. [Replacement datasheet](https://datasheet.lcsc.com/datasheet/pdf/efc40c2c2fb7c779b050c17a9de482a4.pdf?productCode=C1350468)

All 49 DDR3 FPGA assignments in the active NiteFury-II MIG project match TAPE, including the reserved A15 ball. The 400 MHz clock, CL6/CWL5 and 1.5 V settings agree with the replacement. The upstream NiteFury-II design targets 16 row bits and a 1 GiB memory window. Both TAPE memory revisions implement 15 row bits and 512 MiB. A TAPE build based on that example needs a 512 MiB MIG geometry and AXI address range. Hardware calibration and full-range testing are pending. [Controller configuration](https://github.com/RHSResearchLLC/NiteFury-and-LiteFury/blob/6d1b8512f74c2faecec00a25a1cbf362eee2bf72/Sample-Projects/Project-0/FPGA/Nitefury-II/project/project.srcs/sources_1/bd/Top/ip/Top_mig_7series_0_0_1/mig_a.prj) · [AXI address map](https://github.com/RHSResearchLLC/NiteFury-and-LiteFury/blob/6d1b8512f74c2faecec00a25a1cbf362eee2bf72/Sample-Projects/Project-0/FPGA/Nitefury-II/project/project.srcs/sources_1/bd/Top/Top.bd)

Copper read back the 49 M.2 contacts present in Z2. A second check traced all 28 high-speed wire paths in the PDF vector geometry, including both sides of every coupling capacitor. The FPGA ball permutation and polarity swaps are intentional. U9 uses the 2280 M-key edge footprint. Bank 13 follows the drawn 1.8 V connection on Z2 page 4 despite the 3.3 V entry in that page’s table.

## Power

| Rail | Device | Design detail |
| --- | --- | --- |
| 1.0 V core | [TPSM8287A15BBHRDWR](https://www.digikey.com/en/products/detail/texas-instruments/TPSM8287A15BBHRDWR/24709737) | 15 A module for the original 12 A design load. VSET3 has 47 kΩ to VIN. VSET1 and VSET2 are grounded. |
| 1.8 V auxiliary, 1.5 V DDR and 2.5 V LVDS | [TPS62827DMQR](https://www.digikey.com/en/products/detail/texas-instruments/TPS62827DMQR/10435158) | Three independent 4 A stages. Core power-good enables auxiliary, which in turn enables DDR and LVDS. |
| 1.0 V MGTAVCC and 1.2 V MGTAVTT | [TPS7A8300ARGWR](https://www.digikey.com/en/products/detail/texas-instruments/TPS7A8300ARGWR/8259710) | Low-noise LDOs from the auxiliary rail with 3.3 V bias. AVCC power-good enables AVTT. |
| DDR VTT and VTTREF | [TPS51206DSQR](https://www.digikey.com/en/products/detail/texas-instruments/TPS51206DSQR/2665506) | Retains the tracking DDR terminator. |
| Core-area temperature | [TMP235A2DBZR](https://www.digikey.com/en/products/detail/texas-instruments/TMP235A2DBZR/9649793) | Original FPGA H2 connection and divide-by-two retained. The new sensor measures board temperature near U13. Firmware conversion is T in °C = (2 × VADC in volts − 0.500) / 0.010. |

The core compensation starting values are 2.00 kΩ, 4.3 nF and 10 pF. With estimated effective load capacitance of 530 µF, TI’s nominal model gives an inner-loop bandwidth of about 25 kHz and an estimated overall bandwidth near 200 kHz. Actual effective capacitance, polymer ESR, routing, and the load transient affect this result. Measure loop margin, rail sequencing, output ripple, transient response, and thermals on a prototype. The 12 W core load alone needs more than 3.64 A from the host at 3.3 V after conversion losses. The slot budget and permitted card height must be checked for the intended host. [Core design equations](https://www.ti.com/lit/ds/symlink/tpsm8287a15.pdf)

## DDR3 termination arrays

RN1–RN5 use Yageo YC124-FR-0749R9L, LCSC C136850. Each 2.0 × 1.0 mm package contains four isolated 49.9 Ω ±1% resistors. The five packages terminate the original R10 signals and absorb the CAS and WE resistors formerly at R11 and R12. All 20 signal ends have one path to VTT. The part-specific symbol and footprint follow Yageo figure 11, pairing pads 1–5, 2–6, 3–7 and 4–8. Each pair lies directly across the package. [Yageo datasheet](https://datasheet.lcsc.com/datasheet/pdf/63385612cd4755da2330a030269c8f6e.pdf) · [LCSC](https://www.lcsc.com/product-detail/C136850.html)

The five KiCad courtyards total 25 mm². The original BGA courtyard alone occupied 34.56 mm². Both figures exclude routing and via access. RN5 and RN3 sit along the north edge of U6. RN4, RN1 and RN2 run down its east edge. The signal pads face the memory and the VTT pads face out. Across the 20 terminations, the plan-view distance from memory ball center to signal pad center averages 5.53 mm and peaks at 8.36 mm. Actual trace length depends on fan-out and routing. Give each VTT return a short connection to the decoupled rail. Check the routed address and command signals for reflections and timing margin.

## CAD and verification

Before the termination-array substitution, the schematic redraw preserved all 1,271 exported component-pin net entries. ERC reported zero errors and 34 bidirectional-to-power warnings for FPGA pins tied to fixed rails. Constrain strapped I/O appropriately in the bitstream. The published schematic is a print and an original machine-readable DipTrace netlist was unavailable for an independent whole-board comparison.

Project-local footprints cover the Hirose 20-pin header, Molex six-pin headers, Yageo YC124 resistor array and the new TI converter packages. Project-local STEP models include the Hirose header, DMQ package and YC124 array. The RDW land pattern was checked against TI’s drawing. The available LCSC model represents the shorter RDV package and was omitted. The source gives no exact ACES fan connector ordering code or mounting-hole dimensions. P4 now uses a candidate ACES 50207 three-position land pattern. MH1–MH3 use off-board pin carriers until mechanical dimensions are available. See the PCB setup below. Other package models and mechanical fit require review before board layout.


## TAPE PCB setup

The board has an 80 mm custom M-key perimeter and retention notch. Both ends are 22 mm wide. The centered 26 mm FPGA section is 28 mm wide. Each shoulder shifts outward or inward by 3 mm over 6 mm using two tangent 3.75 mm radius arcs. Check host clearance through the insertion angle for this wider section. U9 locks all 67 physical contacts to the mating edge. The 49 schematic contacts keep their original nets. The end profiles and contact shapes come from the KiCad 2280-M footprint. The local footprint opens the mask across each finger bank on both faces and moves the silk marks behind the shoulder. Two rule areas keep copper out of the leading 0.45 mm. U7 is centered in the widened section at (100, 90) mm. U6 sits toward the retention end at (97.1, 71.4) mm. Both use 90° top-side rotation, giving a 2.6 mm package-to-package gap. Five top-side termination arrays are placed around U6. The other 239 footprints remain staged outside the outline. The board contains zero tracks, vias or copper pours.

### Stackup and routing rules

Select JLC08081H-1080, nominal 0.8 mm, ENIG, green solder mask, 1 oz outer and 0.5 oz inner copper. The KiCad physical stackup records the JLC template values. Outer and inner copper thicknesses in this template are 0.035 and 0.0152 mm. The calculator separately models the plated trace cross section. [JLCPCB calculator](https://jlcpcb.com/pcb-impedance-calculator) · [JLCPCB laminate notes](https://jlcpcb.com/help/article/multi-layer-pcb-standard-laminated-structures)

| Copper layer | Intended use | Dielectric below | Thickness, mm | Dk |
|---|---|---|---:|---:|
| L1 | Components and controlled signals | 1080 prepreg | 0.0764 | 3.91 |
| L2 | Continuous digital ground | NP-155F core | 0.0750 | 3.99 |
| L3 | General signals and 85 Ω PCIe data | 2116 prepreg | 0.1088 | 4.16 |
| L4 | Ground | NP-155F core | 0.0750 | 3.99 |
| L5 | Power distribution | 2116 prepreg | 0.1088 | 4.16 |
| L6 | General signals and DDR3 CK | NP-155F core | 0.0750 | 3.99 |
| L7 | Continuous digital ground | 1080 prepreg | 0.0764 | 3.91 |
| L8 | Components and controlled signals | | | |

JLCPCB’s coated microstrip and edge-coupled coated microstrip models returned the following values for L1 over L2 and the mirrored L8 over L7. The model uses 1.6 mil trace copper, 0.5 mil etch taper and mask Dk 3.8. Mask thickness is 1 mil above the substrate and between traces, and 0.6 mil above traces. These are calculated impedances. Request ±10% controlled impedance and coupon verification when specifying the build. [JLCPCB calculator guide](https://jlcpcb.com/help/article/user-guide-to-the-jlcpcb-impedance-calculator)

| KiCad net class | Target | Width, mm | Edge-to-edge pair gap, mm | Solver |
|---|---:|---:|---:|---:|
| DDR3 single ended | 50 Ω | 0.119 | — | 49.94 Ω |
| PCIe data, both sides of coupling capacitors | 85 Ω | 0.127 | 0.140 | 85.16 Ω |
| PCIe reference clock, differential I/O, DDR3 CK and DQS | 100 Ω | 0.105 | 0.240 | 99.45 Ω |

L3 also supports 85 Ω PCIe data between the L2 and L4 ground planes. Use 0.100 mm traces with a 0.240 mm edge gap. JLCPCB’s asymmetric stripline model gives approximately 85 Ω. At the same 0.100 mm minimum width, the L3 single-ended model gives about 43 Ω. Use L1 or L8 for 50 Ω DDR signals, DQS and the other 100 Ω pairs. The DDR3 clock has its own L6 geometry. Provide continuous reference planes under the routed paths and nearby ground vias at high-speed layer changes.

On L6, route only `CK_P` and `CK_N` with 0.090 mm width and 0.350 mm edge gap. L7 ground is 0.075 mm away. The L5 keepout clears power pours and tracks so the upper reference is L4 ground, about 0.199 mm away. The L6 rule area also keeps same-layer pours out of the corridor. JLCPCB’s asymmetric stripline model gives 99.0 Ω differential and 6.695 ps/mm with effective dielectric constants of 3.99 on the L7 side and 4.08 on the L4 side. These values represent a straight coupled section. Specify a 100 Ω differential coupon on L6 with the same L5 copper void when ordering. [JLCPCB impedance calculator](https://jlcpcb.com/pcb-impedance-calculator/)

The clock has a dedicated KiCad time-domain profile. The two U7 pads store their mean FPGA package delays, 56.045 ps at K17 and 54.7605 ps at J17. The profile uses 5.751 ps/mm on F.Cu and an estimated 3.534 ps for each F.Cu-to-L6 transition. The four-lobe tuning pattern targets 344 ps in KiCad, with a 341–347 ps DRC range. A short correction at the FPGA end of `CK_P` compensates for the longer `CK_N` breakout. For the full die-to-U6-ball estimate, count the two F.Cu-to-L6 barrel sections and the route to the centre of each memory ball. The B.Cu termination at R16 shares the memory-end vias.

KiCad’s 50, 85 and 100 Ω tuning profiles select the width and gap by layer. Select netclass dimensions and use Route Differential Pairs for the P/N nets. Custom rules allow ±0.010 mm around the nominal pair gap on parallel runs. The paired via preset uses 0.45 mm lands, 0.20 mm drills and a 0.25 mm edge gap, giving 0.70 mm center spacing. The profiles configure geometry. Delay matching still needs the interface timing budget and FPGA package delays.

Ordinary signals, feedback and VTTREF use 0.20 mm width and 0.15 mm clearance. Local ground branches default to 0.30 mm, secondary rail and VTT branches to 0.50 mm, and the three buck switch nodes to 0.60 mm. The M.2 input and FPGA core default to 1.00 mm for short branches. Use broad copper areas and multiple vias for the main high-current paths, and check voltage drop and temperature rise for each load. Keep the switching copper compact.

The project reserves 0.25 mm between a controlled trace and unrelated tracks. Keep same-layer copper pours away from these traces or recalculate as coplanar lines. Ten FPGA-side PCIe net labels now end in _P or _N so KiCad recognizes the differential partners. The FPGA and connector pin assignments are identical. Final DDR byte-lane delay and PCIe lane skew checks require placement, routing and package-delay data.

The project sets a 0.10 mm track and clearance floor, 0.15 mm ordinary clearance, 0.30 mm copper-to-edge clearance, 0.45/0.20 mm through vias and a 0.60/0.30 mm alternative. The via annular ring minimum is 0.125 mm. Via hole spacing is 0.20 mm, pad-hole spacing 0.45 mm, hole-to-copper clearance 0.20 mm and PTH-to-copper clearance 0.30 mm. Through vias are tented. [JLCPCB rigid PCB capabilities](https://jlcpcb.com/capabilities/pcb-capabilities)

### Mechanical decisions before fabrication

- The footprint calls for a 20° bevel with a 0.3 mm tip. JLCPCB publishes 30° and 45° bevels and a minimum 50 × 50 mm board or panel for beveled gold fingers. Its standard 0.8 mm thickness tolerance is ±0.10 mm. A published 2280 module drawing specifies ±0.08 mm. Obtain acceptance of the mating-edge drawing, finished thickness, plating and panel approach before ordering. ENIG is the selected prototype surface finish. [JLCPCB gold fingers](https://jlcpcb.com/help/article/jlcpcb-gold-fingers) · [2280 mechanical drawing](https://www.fortasa.com/media/Fortasa_PCIe_M.2_2280_3D_Flash_Module_rev_1.1_Final_OGXS43t.pdf)
- P4 uses the ACES 50207 three-position drawing. Contact 1 is +3V3, contact 2 is open and contact 3 and both fitting nails are ground. Verify the mating fan cable and connector orientation before placement. [ACES drawing, rev P](https://www.acesconn.com/upload/product_file/50207-xxxxx-xxx-aces%20rev-P.pdf)
- MH1, MH2 and MH3 are off-board pin carriers with no drill or exposed land. Replace them with dimensioned mounting features once the heatsink and retention hardware are known.

KiCad verified one closed outline, 247 footprints, zero schematic parity issues and zero geometric DRC violations. The unrouted board reports 499 open connections. A separate pin-by-pin comparison matched all 1,280 exported schematic entries to PCB pads, including the 96 memory balls.
