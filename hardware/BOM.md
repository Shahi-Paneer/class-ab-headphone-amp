# Bill of Materials (BOM)

**Class AB Headphone Amplifier — Rev 2.0**  
**Last updated:** 2026-12-12  
**Status:** Single-channel integrated simulation; physical protection prototype pending.

This document records the components ordered for the original Rev 1 prototype, the parts required by the current Revision 2 amplifier and protection design, and the remaining procurement and verification work. It is a living engineering record, not a final PCB production BOM.

## 1. Scope and source records

- `simulation/amplifier-rev2.asc` — standalone single-channel amplifier.
- `simulation/headphone-protection-rev2.asc` — updated standalone protection circuit (the supplied newer `(1)` copy, with 56 kΩ timer resistor, BAT43 and revised negative-rail divider).
- `simulation/headphone-amplifier-integrated-rev2.asc` — latest supplied integrated schematic (`(1)` upload, dated to the December 12 development session). This is the reference for current designators and values.
- DigiKey Canada order acknowledgement, 2026-11-17, pages 1–8 — original Rev 1 procurement record.
- Project README and development log — historical physical implementation and simulation decisions.

The earlier behavioural supervisor schematic is superseded by the TL7700 design. Reference designators differ between standalone and integrated schematics. Quantities below are for **one amplifier channel and one shared protection subsystem**, unless otherwise stated. The second audio channel and its independent DC detection are not yet finalized.

### Procurement status conventions

- **Ordered (Oxx):** Exact value or candidate component appears on the original order; Oxx is its order line number. Receipt, remaining stock and installed identity are not implied.
- **Received (Oxx):** Physical receipt confirmed by the project owner; remaining stock and installed identity are not implied.
- **Unrecorded:** No exact matching part appears on the supplied original order; it may already exist in local stock or have been sourced elsewhere.
- **Candidate / TBD:** Part type or value is defined but final manufacturer, package or suitability is not established.
- **Simulation only:** Test stimulus, load or model element; not a permanent circuit component.

No private addresses, customer identifiers, payment details or order identifiers are reproduced here. Historical costs are in CAD and are not current supplier quotations.

## 2. Current Rev 2 — Amplifier BOM

### Active devices

| Integrated ref. | Standalone ref. | Part / value | Qty | Procurement reference | Function |
|---|---|---|---:|---|---|
| U101 | U1 | NE5532P, PDIP-8 | 1 package | O01 | Voltage gain; one of two internal op-amps used |
| Q1 | Q1 | BD139 | 1 | O02 | NPN output transistor |
| Q2 | Q2 | BD140 | 1 | O03 | PNP output transistor; schematic model name `BD140M` |
| Q3 | Q3 | 2N3904 | 1 | O04 | Adjustable VBE multiplier |

### Resistors and bias adjustment

| Integrated ref. | Standalone ref. | Schematic value | Qty | Procurement reference / implementation | Function |
|---|---|---|---:|---|---|---|
| R101, R102 | R1, R2 | 5 Ω | 2 positions | O07: two 10 Ω in parallel per position (4 parts total) | Emitter degeneration |
| R104, R105 | R4, R5 | 10 kΩ | 2 | O16 | Global feedback / gain setting |
| R106 | R6 | 5 kΩ | 1 | Unrecorded; exact value or measured equivalent TBD | Input series resistance |
| R107–R109 | R7–R9 | 2 kΩ | 3 | O14 | Bias feeds and multiplier resistor |
| R110 | R10 | 1.22 kΩ + Rtrim | 1 position | O13 + O11 + O27: 1 kΩ + 220 Ω + 1 kΩ trimmer (3 parts) | Adjustable VBE multiplier; model Rtrim = 200 Ω |
| R111, R112 | R11, R12 | 47 Ω | 2 | O09 | Base stoppers |
| R113 | R13 | 10 Ω | 1 | O07 | Output isolation, outside feedback loop and before relay |

The 5 Ω implementation and fixed 1.22 kΩ bias network are documented prototype/design configurations, not a verified inventory of installed resistances. The physical bias adjustment range was extended during debugging; measure the as-built network and emitter resistors before duplicating it. A 5 kΩ input resistor is not on the order; do not silently substitute 4.7 kΩ or 5.1 kΩ. Unused op-amp sections require an appropriate stable termination in single-channel hardware.

### Capacitors

| Integrated ref. | Standalone ref. | Value | Qty | Procurement reference | Function |
|---|---|---|---:|---|---|
| C102, C104 | C2, C4 | 10 µF | 2 | Unrecorded; radial electrolytic candidate | Local rail decoupling |
| C103, C105 | C3, C5 | 100 nF | 2 | O23 (received) or O24 (film candidate) | High-frequency rail decoupling |

Use suitable voltage ratings and polarity; the negative-rail electrolytic has its positive terminal at ground. The schematic does not specify capacitor manufacturer, ESR, tolerances or voltage ratings for these positions. A 25 V or higher rating for the 12 V rail electrolytics is a provisional selection guideline, not a verified installed part.

## 3. Current Rev 2 — Protection BOM

### Active devices and switching

| Integrated ref. | Value / part | Qty | Procurement reference | Function / note |
|---|---|---:|---|---|
| U1, U2, U3, U4 | LM393 dual comparator, through-hole candidate | 2 packages (4 sections) | Unrecorded; exact MPN TBD | DC window, RC timer and negative-rail detection; `LMx93` model |
| U5 | TL7700CP | 1 | Unrecorded; selected candidate | Dual-rail supervision and nominal 100 ms recovery hold |
| M1, M2, M3, M4 | 2N7000 | 4 | Unrecorded | Timer discharge, inhibit, fault inversion and relay drive |
| D1, D2 | 1N4007 | 2 | O46 | Relay flyback and passive timer discharge |
| D3 | BAT43 | 1 | Unrecorded; qualification pending | Negative-sense clamp; anode GND, cathode NEG_SENSE |
| R23, L1, S1 | 12 V signal relay, normally-open contacts; DPDT intended | 1 | TBD | Physical relay replaces all three simulation elements; nominal 576 Ω, 500 mH coil model and assumed contact thresholds are not procurement specifications |

U1–U4 are comparator sections, not four separate dual ICs. The TL7700 symbol represents functional pins only; use the selected physical package pinout and manufacturer guidance. Relay selection must consider actual coil current, low-level contact ratings, pickup/dropout voltage, release with flyback suppression, pinout and mechanical timing. The original DPDT toggle switch is not a relay.

### Resistors

| Integrated ref. | Value | Qty | Procurement reference | Function |
|---|---|---:|---|---|
| R1, R3, R11 | 30 kΩ | 3 | Unrecorded | DC level shift/filter and timer reference |
| R2 | 15 kΩ | 1 | Unrecorded | DC filter return |
| R4 | 35.8 kΩ | 1 | Unrecorded | Upper DC window divider |
| R5 | 400 Ω | 1 | Unrecorded | DC window width |
| R6 | 11.8 kΩ | 1 | Unrecorded | Lower DC window divider |
| R7, R12, R13, R20 | 10 kΩ | 4 | O16 | Pull-ups and reference divider |
| R8 | 56 kΩ | 1 | Unrecorded | Main timing resistor (replaces 39 kΩ) |
| R9, R10, R19, R22 | 1 MΩ | 4 | Unrecorded | Timer divider and MOSFET pull-downs |
| R14, R16, R17, R18, R21 | 100 Ω | 5 | O10 | Timer discharge resistor and gate series resistors |
| R15, R27 | 100 kΩ | 2 | O19 | Discharge gate pull-down and supervisor divider |
| R26 | 47 Ω | 1 | O09 | Passive timer discharge path |
| R28 | 4.75 kΩ | 1 | Unrecorded | Supervisor divider; 4.7 kΩ in O15 is not an exact match |
| R29 | 5.6 kΩ | 1 | Unrecorded | NEG_SENSE to VEE |
| R30 | 3.6 kΩ | 1 | Unrecorded | VCC to NEG_SENSE |

Use 1% resistors as a provisional baseline; the threshold networks may require tighter matching after tolerance analysis. R14 and R26 require verification of pulse dissipation. R29/R30 designators follow the actual integrated schematic, not earlier conceptual diagrams. R23 is a relay-coil model and is deliberately not included in the physical resistor count. R24 is the standalone protection schematic's 10 Ω isolation resistor; R113 already provides it in the integrated schematic.

### Capacitors

| Integrated ref. | Value | Qty | Procurement reference | Function |
|---|---|---:|---|---|
| C1 | 100 µF | 1 | O39 | DC detection low-pass filter; schematic text `100µC` denotes the nominal 100 µF model value |
| C2 | 100 µF | 1 | O39 | Main startup/restart timer; ±20% simulated |
| C3 | 100 nF | 1 | O23 (received) or O24 (film candidate) | Supervisor supply bypass |
| C4 | 1 µF | 1 | Unrecorded; low-leakage candidate TBD | TL7700 recovery timing |

Comparator package supply decoupling is to be evaluated during physical implementation; extra bypass capacitors are not counted in the schematic BOM. The filter/timing capacitor leakage and actual timing tolerance require qualification.

## 4. Test fixtures and simulation-only elements

| Integrated ref. | Model / value | Physical interpretation | Procurement reference |
|---|---|---|---|
| R25 | 300 Ω | External resistive dummy load; not a permanent output shunt | O35, 0.5 W / 5% |
| C101 | `{Cload}` = 1 nF | External parallel test capacitance | Unrecorded |
| R23 / L1 / S1 | 576 Ω / 500 mH / RELAY_SW | Model of one physical relay; 0.1 Ω closed contact, 1 GΩ open, assumed 15 mA pickup and 5 mA dropout | See relay in section 3 |
| B2 | `V=I(L1)*1000` | Behavioural relay contact control | Simulation only |
| VCC, V1 | +12 V, −12 V | External dual-rail bench supply | Existing bench equipment; not an order line |
| VIN_SRC | Test input source | External waveform generator or audio source | Existing bench equipment |

The earlier standalone protection circuit also contains B1 (ideal audio source), which is replaced by the actual amplifier in the integrated circuit. The older behavioural power-good block is obsolete; its simulated switches, sources and auxiliary MOSFET are not current hardware requirements. The model files (`NE5532.sub`, `bd139-old.lib`, `bd140-old.lib`, `st_bjts.lib`, `lmx93_spice.txt`, `2N7000.lib`, `TL7700_functional.lib` and the BAT43 diode definition) are simulation dependencies, not purchasable line items.

## 5. Original procurement history — 2026-11-17

Supplier: DigiKey Canada. Original Rev 1 order acknowledgement, 46 line items. The quantities shown are **original ordered quantities**, not current available stock. All 46 lines show available quantity equal to ordered quantity and zero backordered at acknowledgement, but lines O20–O23 also explicitly state “Unable to schedule due to Max Order Qty part restrictions.” The project owner confirmed on December 12, 2026 that all four capacitor lines arrived without issue despite these warnings. Other lines have no such warning in the supplied acknowledgement; receipt and consumption are not reconciled.

### Semiconductors

| Line | Component / specification | Manufacturer / MPN | DigiKey part number | Ordered | Unit CAD | Line CAD | Use / note |
|---|---|---|---|---:|---:|---:|---|
| O01 | NE5532 dual op-amp, PDIP-8 | TI / `NE5532P` | `296-1410-5-ND` | 5 | 1.280 | 6.40 | Rev 1/2 amplifier; dual op-amp |
| O02 | BD139 NPN, 80 V / 1.5 A, SOT-32 | STMicroelectronics / `BD139` | `497-6656-5-ND` | 4 | 2.710 | 10.84 | Output stage |
| O03 | BD140 PNP, 80 V / 1.5 A, SOT-32 | STMicroelectronics / `BD140` | `497-6657-5-ND` | 4 | 2.870 | 11.48 | Output stage |
| O04 | 2N3904 NPN, 40 V / 200 mA, TO-92 | Diotec / `2N3904` | `4878-2N3904CT-ND` | 10 | 0.139 | 1.39 | Rev 2 bias multiplier |
| O05 | 2N3906 PNP, 40 V / 200 mA, TO-92 | Diotec / `2N3906` | `4878-2N3906CT-ND` | 10 | 0.139 | 1.39 | No current schematic assignment |
| O06 | 1N4148 switching diode, 100 V / 200 mA, DO-35 | onsemi / `1N4148` | `1N4148FS-ND` | 20 | 0.089 | 1.78 | Rev 1 diode bias; superseded |

### Signal resistors

| Line | Component / specification | Manufacturer / MPN | DigiKey part number | Ordered | Unit CAD | Line CAD | Use / note |
|---|---|---|---|---:|---:|---:|---|
| O07 | 10 Ω, 1%, 0.25 W axial resistor | Yageo / `MFR-25FBF52-10R` | `10.0XBK-ND` | 10 | 0.062 | 0.62 | Output isolation; emitter resistor pairs |
| O08 | 22 Ω, 1%, 0.25 W axial resistor | Yageo / `MFR-25FBF52-22R` | `MFR-25FBF52-22R-ND` | 10 | 0.065 | 0.65 | Alternate output isolation evaluated in simulation |
| O09 | 47 Ω, 1%, 0.25 W axial resistor | Yageo / `MFR-25FBF52-47R` | `MFR-25FBF52-47R-ND` | 10 | 0.062 | 0.62 | Base stoppers; protection discharge path |
| O10 | 100 Ω, 1%, 0.25 W axial resistor | Yageo / `MFR-25FBF52-100R` | `100XBK-ND` | 10 | 0.062 | 0.62 | Protection resistors; temporary series listening test |
| O11 | 220 Ω, 1%, 0.25 W axial resistor | Yageo / `MFR-25FBF52-220R` | `MFR-25FBF52-220R-ND` | 10 | 0.062 | 0.62 | Rev 2 fixed bias resistor |
| O12 | 470 Ω, 1%, 0.25 W axial resistor | Yageo / `MFR-25FBF52-470R` | `MFR-25FBF52-470R-ND` | 10 | 0.065 | 0.65 | No current schematic assignment |
| O13 | 1 kΩ, 1%, 0.25 W axial resistor | Yageo / `MFR-25FBF52-1K` | `1.00KXBK-ND` | 20 | 0.062 | 1.24 | Fixed bias resistor; temporary listening resistor |
| O14 | 2 kΩ, 1%, 0.25 W axial resistor | Yageo / `MFR-25FBF52-2K` | `2.00KXBK-ND` | 10 | 0.062 | 0.62 | Rev 2 bias feed and multiplier |
| O15 | 4.7 kΩ, 1%, 0.25 W axial resistor | Yageo / `MFR-25FTF52-4K7` | `13-MFR-25FTF52-4K7CT-ND` | 10 | 0.065 | 0.65 | 4.7 Ω isolation experiment is NOT this 4.7 kΩ part; no exact current assignment |
| O16 | 10 kΩ, 1%, 0.25 W axial resistor | Yageo / `MFR-25FBF52-10K` | `10.0KXBK-ND` | 20 | 0.062 | 1.24 | Gain network and protection |
| O17 | 22 kΩ, 1%, 0.25 W axial resistor | Yageo / `MFR-25FBF52-22K` | `MFR-25FBF52-22K-ND` | 10 | 0.062 | 0.62 | No current schematic assignment |
| O18 | 47 kΩ, 1%, 0.25 W axial resistor | Yageo / `MFR-25FTF52-47K` | `13-MFR-25FTF52-47KCT-ND` | 10 | 0.062 | 0.62 | No current schematic assignment |
| O19 | 100 kΩ, 1%, 0.25 W axial resistor | Stackpole / `RNF14FTD100K` | `RNF14FTD100KCT-ND` | 10 | 0.065 | 0.65 | Protection pull-down and supervisor divider |

### Capacitors

| Line | Component / specification | Manufacturer / MPN | DigiKey part number | Ordered | Unit CAD | Line CAD | Use / note |
|---|---|---|---|---:|---:|---:|---|
| O20 | 22 pF, 50 V, NP0 radial ceramic | KEMET / `C315C220J5G5TA` | `399-9721-ND` | 5 | 0.990 | 4.95 | Compensation stock; receipt confirmed |
| O21 | 47 pF, 50 V, NP0 radial ceramic | KEMET / `C315C470J5G5TA` | `399-9737-ND` | 5 | 0.990 | 4.95 | Compensation stock; receipt confirmed |
| O22 | 100 pF, 5%, 50 V, C0G radial ceramic | KEMET / `C315C101J5G5TA` | `399-13988-ND` | 5 | 0.990 | 4.95 | Receipt confirmed; 100 pF used in bench testing, exact installed part unverified |
| O23 | 100 nF, 50 V, X7R radial ceramic | KEMET / `C315C104K5R5TA` | `399-C315C104K5R5TA-ND` | 10 | 0.725 | 7.25 | Decoupling candidate; receipt confirmed |
| O24 | 100 nF, 5%, 63 V, radial film | TDK / `B32529C0104J289` | `495-B32529C0104J289CT-ND` | 5 | 0.490 | 2.45 | Alternate 100 nF decoupling candidate |
| O25 | 2.2 µF, 10%, 100 V, radial film | TDK / `B32522Q1225K000` | `495-B32522Q1225K000-ND` | 4 | 2.930 | 11.72 | No current schematic assignment |
| O26 | 470 µF, 20%, 25 V, radial electrolytic | Panasonic / `EEU-FR1E471` | `P14419-ND` | 6 | 1.490 | 8.94 | Bulk supply capacitor candidate; not in current schematic |

### Adjustment, connectors and thermal hardware

| Line | Component / specification | Manufacturer / MPN | DigiKey part number | Ordered | Unit CAD | Line CAD | Use / note |
|---|---|---|---|---:|---:|---:|---|
| O27 | 1 kΩ, 0.5 W, top-adjust trimmer | Bourns / `3296W-1-102LF` | `3296W-102LF-ND` | 2 | 3.860 | 7.72 | Rev 2 bias adjustment |
| O28 | 10 kΩ, 0.06 W, logarithmic potentiometer | Bourns / `PDB182-E420K-103A` | `PDB182-E420K-103A-ND` | 1 | 4.560 | 4.56 | Volume control candidate; not in current schematic |
| O29 | DPDT toggle switch, 5 A / 120 V | E-Switch / `100DP1T1B1M2QE` | `100DP1T1B1M2QE-ND` | 1 | 6.400 | 6.40 | Manual switch; not the protection relay |
| O30 | 6.35 mm stereo open-frame jack | Neutrik / `NYS230` | `6473-NYS230-ND` | 1 | 3.100 | 3.10 | Headphone jack used in bench testing |
| O31 | RCA mono right-angle jack | Same Sky / `RCJ-012` | `CP-1401-ND` | 2 | 1.750 | 3.50 | Input connector candidate |
| O32 | TO-126 slip-on heatsink | Boyd / `577500B00000G` | `HS216-ND` | 4 | 3.740 | 14.96 | Output transistor heatsinks used; exact installed MPN unverified |

### Loads, prototype board and additional passives

| Line | Component / specification | Manufacturer / MPN | DigiKey part number | Ordered | Unit CAD | Line CAD | Use / note |
|---|---|---|---|---:|---:|---:|---|
| O33 | 33 Ω, 5%, 2 W axial resistor | Yageo / `RSF200JB-73-33R` | `13-RSF200JB-73-33R-ND` | 4 | 0.450 | 1.80 | Dummy-load stock; no current assignment |
| O34 | 51 Ω, 5%, 2 W axial resistor | Yageo / `RSF200JB-73-51R` | `13-RSF200JB-73-51R-ND` | 4 | 0.420 | 1.68 | Rev 1 nominal dummy-load value |
| O35 | 300 Ω, 5%, 0.5 W axial resistor | TE Connectivity / `ROX05SJ300R` | `A142691CT-ND` | 4 | 0.280 | 1.12 | Rev 2 dummy load |
| O36 | 830-point breadboard | BusBoard / `BB830` | `4526-BB830-ND` | 1 | 31.240 | 31.24 | Prototype construction |
| O37 | 0.47 Ω, 5%, 1 W axial resistor | Yageo / `FMP100JR-52-0R47` | `0.47WCT-ND` | 10 | 0.368 | 3.68 | Rev 1 emitter degeneration |
| O38 | 1 Ω, 1%, 0.5 W axial resistor | Yageo / `MFR50SFTE52-1R` | `13-MFR50SFTE52-1RCT-ND` | 10 | 0.126 | 1.26 | Alternate emitter resistor stock |
| O39 | 100 µF, 20%, 25 V, radial electrolytic | Panasonic / `EEU-FC1E101SB` | `P19637CT-ND` | 10 | 0.466 | 4.66 | Protection filter and timer candidate |

### Sockets, test accessories and additional semiconductors

| Line | Component / specification | Manufacturer / MPN | DigiKey part number | Ordered | Unit CAD | Line CAD | Use / note |
|---|---|---|---|---:|---:|---:|---|
| O40 | 8-pin DIP socket | Mill-Max / `110-44-308-41-001000` | `ED90048-ND` | 5 | 1.470 | 7.35 | IC socket stock |
| O41 | 22 AWG jumper kit, 70 pieces | Global Specialties / `WK-3` | `BKWK-3-ND` | 1 | 8.320 | 8.32 | Prototype wiring |
| O42 | 18-inch alligator test lead set, 10 pieces | Mueller Electric / `BU-00285` | `314-1131-ND` | 1 | 17.570 | 17.57 | Bench connections |
| O43 | 3.5 mm stereo plug to wires cable | Cinch / `BC-A3ML006F` | `116-BC-A3ML006F-ND` | 1 | 9.620 | 9.62 | Audio test cable stock |
| O44 | 6.35 mm stereo plug | Neutrik / `NYS228` | `6473-NYS228-ND` | 1 | 5.020 | 5.02 | Connector stock |
| O45 | Yellow diffused through-hole LED | Kingbright / `WP710A10YD` | `754-1602-ND` | 5 | 0.410 | 2.05 | Indicator candidate; not in current schematic |
| O46 | 1N4007 rectifier, 1000 V / 1 A | Diotec / `1N4007` | `4878-1N4007CT-ND` | 10 | 0.129 | 1.29 | Protection flyback and timer discharge |

### Historical order cost

| Description | CAD |
|---|---:|
| Merchandise / sales amount | 224.81 |
| GST | 11.24 |
| PST | 15.74 |
| Acknowledged total | **251.79** |

The sum of all 46 listed line amounts matches the acknowledged merchandise total. The four capacitor lines with historical scheduling warnings (receipt subsequently confirmed) account for CAD 22.10 within that amount; actual invoiced/paid cost and any later adjustments are not established by the acknowledgement. The order includes reusable bench equipment, spare parts and obsolete design components, so this is not the cost of building one amplifier.

## 6. Documented physical use and revision differences

The development log records the following physical work. Exact part identity and consumption have not been independently checked against the original order.

| Item | Documented use | Inventory implication |
|---|---|---|
| NE5532, BD139, BD140, 2N3904 | Rev 2 single-channel breadboard | Ordered types correspond; count working and spare parts |
| 10 Ω resistors | Paired for nominal 5 Ω emitter resistors | Verify installed value and remaining stock |
| 1 kΩ trimmer and fixed bias resistors | Adjustable VBE multiplier; hardware range extended | Record as-built resistance before stereo duplication |
| TO-126 heatsinks | Installed on both output transistors | Confirm actual part and remaining stock |
| 300 Ω resistor | Physical AC and transient characterization | Retain for protected dummy-load testing |
| 100 pF capacitor | Parallel dummy-load stability test | Exact installed manufacturer/source unconfirmed; O22 received |
| 1 kΩ and 100 Ω resistors | Temporary single-earcup series protection | Historical test accessories, not permanent design parts |
| Two 350 Ω series resistances | Temporary dual-mono listening configuration | Exact resistor construction/source unrecorded |
| NYS230 stereo jack | Listening test and jack troubleshooting | O30 corresponds to documented jack |
| PC analog audio source, bench PSU, DMM, oscilloscope | Hardware characterization | Equipment, not permanent amplifier components |

Rev 1 used a nominal 51 Ω load, diode bias and low-value emitter resistors; Rev 2 targets 300 Ω, introduces the adjustable 2N3904 multiplier and nominal 5 Ω emitter resistors. The original 1N4148, 0.47 Ω and 51 Ω order lines are retained for traceability but are not required in the present amplifier topology. BAT46 was evaluated in simulation and replaced by BAT43; neither appears in the historical order. The original order does not prove that all parts were used or that any exact quantities remain.

## 7. Next procurement baseline (not yet an order)

Exact distributor MPNs, order quantities, current stock and prices for the next prototyping round will be selected separately. The following is a gap analysis against the November acknowledgement, not a claim that these parts are absent from the workbench.

| Part / value | Minimum for one integrated prototype | Order record / action |
|---|---:|---|
| LM393 dual comparator, through-hole | 2 packages | Unrecorded; select exact variant |
| TL7700CP | 1 | Unrecorded; verify package/pinout |
| 2N7000 | 4 | Unrecorded; select through-hole part |
| BAT43 | 1 | Unrecorded; qualify actual clamp and leakage, consider alternatives |
| 12 V signal relay | 1 | Unselected; qualify contacts and timing |
| 30 kΩ | 3 | Unrecorded |
| 15 kΩ | 1 | Unrecorded |
| 35.8 kΩ | 1 | Unrecorded |
| 400 Ω | 1 | Unrecorded |
| 11.8 kΩ | 1 | Unrecorded |
| 56 kΩ | 1 | Unrecorded |
| 1 MΩ | 4 | Unrecorded |
| 4.75 kΩ | 1 | Unrecorded |
| 5.6 kΩ | 1 | Unrecorded |
| 3.6 kΩ | 1 | Unrecorded |
| 5 kΩ | 1 | Unrecorded; amplifier only |
| 10 µF rail capacitors | 2 | Unrecorded; amplifier only |
| 1 µF supervisor timing capacitor | 1 | Unrecorded; select low-leakage part |
| 1 nF capacitor | 1 | Unrecorded; external test fixture only |
| 100 nF capacitors | 3 | O23 received; O24 candidate; count remaining stock |
| 100 µF capacitors | 2 | O39; verify stock and leakage |
| 10 Ω, 47 Ω, 100 Ω, 220 Ω, 1 kΩ, 2 kΩ, 10 kΩ, 100 kΩ | See sections 2–3 | Previously ordered; count stock before reorder |
| 1N4007 | 2 | O46; count stock |
| Additional breadboard, sockets and wiring | TBD | Existing procurement O36, O40, O41; evaluate space and stock |

For a protection-only prototype using the already-built amplifier, amplifier-only items do not need to be repurchased if the existing build is suitable. A stereo build will require a second output stage, bias network, independent DC sensing and relay/contact allocation review; do not simply double the protection BOM. Extra decoupling, input/volume controls, power connectors, mechanical mounting and enclosure components are still to be specified.

## 8. Hardware qualification and inventory tracking

Before the first protected listening test:

- [ ] Physically count remaining stock, including the four received capacitor lines.
- [ ] Record actual installed emitter resistors, bias network and trimmer settings.
- [ ] Select the final relay and verify pickup/dropout and contact release under the actual suppression circuit.
- [ ] Qualify BAT43 forward voltage at approximately 2 mA and reverse leakage over temperature; simulated margin is not a guaranteed hardware limit.
- [ ] Verify supervisor thresholds and recovery timing against the actual IC and capacitor.
- [ ] Verify comparator input limits, unused op-amp termination, supply decoupling, fault thresholds and timing across tolerances.
- [ ] Validate startup, shutdown, DC faults, independent rail failure and nuisance-muting behaviour into dummy loads before connecting headphones.
- [ ] Update the BOM with final MPNs and measured as-built values before PCB fabrication.

### Future purchase records

Append new order lines rather than replacing historical entries. Use `O47` onwards for subsequent purchases; split separate manufacturer variants into separate lines. Keep quantities purchased, installed, damaged and on hand distinct. Do not publish raw invoices or personal shipping information.

| Date | Order-line ID | Part / MPN | Supplier SKU | Qty purchased | Unit CAD | Qty received | Qty used / damaged | Qty on hand | Notes |
|---|---|---|---|---:|---:|---:|---|---:|---|
| TBD | TBD | TBD | TBD | — | — | — | — | — | Next protection prototyping order |

**Design status:** Provisional simulation BOM, not an as-built or production BOM. Complete cold-start/shutdown convergence with the NE5532 model remains unresolved, and mechanical relay operation and actual clamp characteristics require physical validation. No current supplier availability or pricing has been checked for the next order.
