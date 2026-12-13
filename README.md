# Class AB Headphone Amplifier

An independent engineering project focused on the design, simulation, prototyping, and implementation of a low-distortion stereo headphone amplifier optimized for high-impedance headphones.

![Revision 2 breadboard prototype](docs/images/rev2-breadboard.jpg)

**Revision 2 single-channel breadboard prototype following successful DC validation, preliminary AC characterization, and functional headphone listening tests.**

## Overview

The amplifier combines an NE5532 operational amplifier with a discrete complementary Class AB output stage utilizing BD139 and BD140 bipolar junction transistors.

The project explores analog circuit design, transistor biasing, negative feedback, thermal stability, circuit simulation, hardware debugging, electronic instrumentation, and PCB development.

The current design is optimized around the Sennheiser HD 600 and its nominal impedance of 300 Ω. A functional single-channel breadboard prototype has been constructed and validated through preliminary electrical measurements and listening tests. Stereo implementation remains in development. The single-channel amplifier and its relay-based protection circuitry have now been combined in LTspice, including bipolar DC detection, automatic timer reset and shared positive/negative supply supervision using a TL7700CP functional model. Integrated DC operating-point, 1 kHz amplification and partial brownout tests have been completed. Full power sequencing and physical protection validation remain pending.

## Design Objectives
| Parameter | Target |
|---|---|
| Amplifier topology | Op-amp with discrete Class AB output stage |
| Channels | Stereo |
| Nominal load impedance | 300 Ω |
| Supply voltage | ±12 V DC |
| Frequency response | 20 Hz – 20 kHz |
| Rated output voltage | 5 V RMS |
| Output power at 300 Ω | 83 mW per channel |
| Output current at rated load | 16.7 mA RMS |
| Output impedance | Approximately 10 Ω |
| Voltage gain | 2× nominal |
| Quiescent current | Adjustable, targeting 5 mA |
| DC output offset | < 5 mV magnitude |
| THD+N | < 0.01% |
| Startup muting delay | Approximately 3.9 s nominal main timer delay after protection conditions clear |
| Minimum restart delay after power restoration | At least 2.7 s (provisional minimum) |
| Nominal DC fault threshold | ±200 mV at amplifier output |

These specifications represent design objectives rather than verified final hardware performance.

## Circuit Architecture
- NE5532 operational amplifier voltage gain stage
- BD139/BD140 complementary emitter-follower output stage
- Adjustable 2N3904 VBE multiplier for quiescent current control
- Nominal 5 Ω emitter degeneration resistors for improved bias stability
- 47 Ω base stopper resistors
- 10 Ω output isolation resistor selected in simulation for improved capacitive-load stability
- Global negative feedback
- Dual-rail DC power supply
- Local power supply decoupling

The component values above describe the provisional Revision 2 design. Final as-built component values and feedback/output isolation configuration remain subject to verification against the physical prototype.

## Bill of Materials

See [BOM.md](hardware/BOM.md) for component specifications, procurement history, and prototype requirements.

### Headphone Protection (in development)

The protection architecture uses four LM393 comparator sections (LMx93 models), a level-shifted low-pass filter and bipolar window comparator, a 56 kΩ / 100 µF main timer, 2N7000 MOSFET fault logic and relay driver, and inductive flyback suppression. The DC detector monitors VAMP upstream of the output isolation resistor and relay. A fault pulls the shared open-collector DC_OK node low, asserts active-high RESET, inhibits the relay driver and discharges the main timing capacitor.

A TL7700CP supply supervisor replaces the earlier behavioural power-good block. The positive supply is monitored through a 100 kΩ / 4.75 kΩ sensing divider. The fourth LM393 comparator monitors the negative rail using a level-shifted 3.6 kΩ / 5.6 kΩ sensing network, the existing VREF node and a BAT43 input clamp. Its open-collector output pulls PG_SENSE low during a negative-rail fault, allowing either rail to initiate the supervisor's nominal 100 ms recovery hold. A passive diode and 47 Ω resistor assist main timer discharge during supply collapse.

| Protection parameter | Provisional configuration |
|---|---|
| Main timer (R8 / C2) | 56 kΩ / 100 µF |
| Positive-rail sensing (R27 / R28) | 100 kΩ / 4.75 kΩ |
| Supervisor timing (C4) | 1 µF |
| Negative-rail sensing (R30 / R29) | 3.6 kΩ to VCC / 5.6 kΩ to VEE |
| Negative-input clamp (D3) | BAT43, pending hardware qualification |
| Supervisor | TL7700CP, custom functional model |
| Comparators | Two LM393 packages (four sections in the single-channel design) |
| Relay | Normally open contacts; provisional 576 Ω / 500 mH coil model |

A normally open DPDT relay is intended to disconnect both stereo channels after their output isolation resistors, with a shared timer and driver and independent DC sensing for each channel. The current integrated single-channel simulation (`headphone-amplifier-integrated-rev2.asc`) uses the actual NE5532/BD139/BD140 circuit, one 10 Ω isolation resistor outside global feedback, and a switched 300 Ω ∥ 1 nF dummy load. The relay remains an electrical approximation; physical contact timing, complete startup/shutdown behaviour and independent stereo DC sensing are unverified.

## Design Revisions

### Rev 1.0 — Initial Prototype

The initial design utilized diode-based transistor biasing and was developed around a nominal 51 Ω test load.

Circuit simulation and breadboard experimentation identified limitations in quiescent current control, motivating a redesign of the biasing network.

### Rev 2.0 — High-Impedance Redesign

The second revision targets a nominal 300 Ω headphone load and introduces:
- Adjustable quiescent current through a VBE multiplier
- Increased emitter degeneration
- Improved bias adjustment and thermal behaviour
- Base stopper resistors for improved high-frequency stability
- Output isolation for capacitive-load stability
- Characterization of voltage swing, harmonic distortion, and overload recovery

Initial hardware testing identified differences between simulated and physical transistor bias characteristics. The bias adjustment range was subsequently extended, allowing a stable operating point to be established without altering the fundamental amplifier topology.

Subsequent hardware characterization demonstrated successful AC amplification into a 300 Ω resistive load, consistent output amplitude at representative frequencies across the audible spectrum, and output capability approaching the rated voltage objective.

Functional listening tests were successfully conducted using the Sennheiser HD 600 with temporary series resistors, establishing physical proof of concept.

## Preliminary Validation Results

### Simulation

The Revision 2 circuit has undergone LTspice characterization, including:
- DC operating point analysis
- Uniform and differential temperature sweeps
- Transient response analysis
- Harmonic distortion analysis
- Maximum output voltage characterization
- AC frequency response analysis
- Output impedance characterization
- Noise analysis
- Capacitive-load stability testing
- Square-wave response
- Overload behaviour and recovery

Simulation results informed component selection and design modifications prior to physical implementation. Some measurements were performed on intermediate configurations and remain subject to confirmation using the finalized circuit. Simulated distortion and noise results do not represent verified hardware performance.

### Headphone Protection Simulation (December 6, 2026)

Startup muting and bipolar DC detection were developed in separate LTspice schematics (`headphone-protection-rev1.asc` and `dc-detection-dev.asc`). Nominal simulation results are summarized below.

| Parameter | Simulation result |
|---|---:|
| Initial timer activation | 2.7185 s |
| Relay coil current | Approximately 20.7 mA |
| Peak MOSFET drain voltage with flyback diode | Approximately 12.7 V |
| Peak MOSFET drain voltage without flyback diode | Approximately 60 V |
| Recovery delay following externally triggered reset | Approximately 2.71 s |
| Nominal DC detection threshold | ±200 mV |
| DC filter time constant | 750 ms |
| DC filter cutoff frequency | 0.212 Hz |
| ±1 V DC fault detection | 149.56–163.84 ms |
| ±5 V DC fault detection | 27.43–32.78 ms |
| ±12 V DC fault detection | 12.56–12.81 ms |
| Highest tested 20 Hz amplitude without visible false triggering | 9 V peak |

Dynamic fault measurements used a 2 V peak, 20 Hz sinusoidal signal with a DC step introduced at 2 s. The reported times measure comparator output response, not physical headphone disconnection. The relay coil inductance and contact thresholds are provisional simulation assumptions. Delayed 20 Hz onset and a 250 ms bass burst at 7.07 V peak passed nominal testing; a 7.07 V peak, 10 Hz signal produced initial false triggering. Component tolerances, capacitor leakage, comparator offset and mechanical relay release remain unverified. These standalone results precede the integrated testing described below.

### Integrated Headphone Protection Simulation (December 8–9, 2026)

The startup timer and DC detector were rebuilt in a unified schematic with a transistor-based automatic fault interface. Simulated relay contacts isolate a 300 Ω dummy load through the existing 10 Ω output isolation resistor. The initial ±100 mV reference window was corrected to the intended ±200 mV threshold before final fault characterization.

| Applied DC Fault | Simulated Coil Dropout Delay |
|---:|---:|
| −12 V | 13.786 ms |
| −5 V | 33.693 ms |
| −1 V | 149.648 ms |
| +1 V | 165.341 ms |
| +5 V | 28.850 ms |
| +12 V | 13.763 ms |

Test conditions: 2 V peak, 20 Hz audio with a DC offset applied from 8 s to 9 s, nominal +12 V protection supply, and measured comparator references of 3.050339 V and 2.950339 V. All six nominal cases crossed the simulated relay dropout threshold and exhibited delayed audio recovery. The measurements end at the assumed 5 mA coil dropout threshold, not physical contact opening; mechanical travel and contact bounce are excluded. The ideal injected fault source can exceed the physical amplifier rails. The complete cold-start delay also includes DC filter settling and is longer than the standalone 2.7 s RC timer delay.

#### Positive-Supply Collapse

| Simulated Supply Fall Time (12 V to 0 V) | Coil Dropout Delay |
|---:|---:|
| 1 ms | 1.121 ms |
| 10 ms | 1.284 ms |
| 100 ms | 2.918 ms |
| 500 ms | 9.790 ms |
| 1 s | 17.029 ms |

The integrated circuit disconnected its simulated load in all five collapse tests. The amplifier output was an independent ideal audio source, so these tests do not establish that actual relay contacts open before amplifier shutdown transients.

#### Rapid Power Cycling and Power-Good Reset

Rapid power cycling revealed incomplete discharge of the main timing capacitor. A passive diode discharge path improved the reset but did not restore the intended minimum delay following a 1 ms zero-voltage hold. An additional behavioural undervoltage detector and recovery timer were integrated through the shared DC_OK fault bus.

| Zero-Voltage Hold | Original Restart Delay | With 47 Ω Discharge Path | With Behavioural Power-Good |
|---:|---:|---:|---:|
| 1 ms | 1.931 s | 2.277 s | 2.807 s |
| 10 ms | 3.078 s | 3.078 s | 3.078 s |
| 100 ms | 4.327 s | 4.327 s | 4.327 s |
| 500 ms | 5.283 s | 5.283 s | 5.283 s |
| 1 s | 5.585 s | 5.585 s | 5.585 s |

Each interruption used 10 ms supply fall and rise ramps. Restart times were measured from full supply restoration to the assumed 15 mA coil pickup threshold. The behavioural block provided a 103.09 ms recovery hold and reduced the timing capacitor voltage to approximately 31.4 mV at release. All five nominal tests met the provisional minimum 2.7 s restart-delay criterion. Coil dropout occurred approximately 1.284 ms after the start of supply collapse in these tests.

The TL7700CP (PDIP-8) has been selected for the physical power-good circuit. The proposed 100 kΩ / 4.75 kΩ sensing divider and 1 µF timing capacitor target approximately 11.03 V falling threshold, 11.28 V rising threshold and a 100 ms recovery hold. These were nominal calculations based on the [TI datasheet](https://www.ti.com/lit/ds/symlink/tl7700.pdf). The custom model (`simulation/model/TL7700_functional.lib`) was subsequently validated and integrated on December 12, as documented below.

### Dedicated Supervisor and Dual-Rail Protection (December 12, 2026)

The TL7700 functional model was independently tested and integrated with the shared fault bus. Negative-rail sensing was subsequently routed through PG_SENSE so both supplies share the recovery hold. With the original 39 kΩ main timer resistor, all 15 nominal dual-rail interruption cases met the minimum restart requirement (five zero-voltage hold durations per failure mode).

| Nominal test (10 ms rail transitions) | Minimum restart delay | Coil dropout delay |
|---|---:|---:|
| Positive rail only | 2.804 s | 1.284 ms |
| Negative rail only | 2.803 s | 1.951 ms |
| Both rails | 2.804 s | 1.284 ms |

The six bipolar DC fault cases were also repeated after initial TL7700 integration and reproduced the earlier coil dropout measurements. These regression results precede the final timer and negative-rail sensing component changes.

#### Temperature and Timer Margin

A 0°C / 25°C / 70°C sweep with 80 / 100 / 120 µF timing capacitance exposed insufficient restart margin at 80 µF and inadequate cold-temperature input clamping with the BAT46. R8 was increased to 56 kΩ, the clamp changed to BAT43, and the negative-rail sensing divider impedance reduced to mitigate hot reverse-leakage error.

| Parameter | Latest simulation result |
|---|---:|
| Main timer restart (80–120 µF, 0–70°C, 1 ms positive-rail interruption; before divider change) | 3.221–4.782 s |
| Negative-rail trip at 0°C / 25°C / 70°C (standalone final divider) | −10.999 / −10.992 / −10.738 V |
| Minimum clamp voltage at 0°C (standalone final divider) | −245.64 mV |
| Maximum clamp current (standalone final divider) | 2.088 mA |
| Integrated brownout cases disconnected (−10.5 V, +10.5 V or both, 0–70°C) | 9/9 |
| Minimum brownout restart delay after full restoration | 3.164 s |
| Positive-supply sag immunity at nominal temperature | 50 and 100 mV passed; 200, 300 and 500 mV muted |

Positive-rail brownout can move the DC comparator reference window faster than the 750 ms sensing filter can settle, triggering conservative disconnection before the supervisor threshold. The observed nuisance-muting behaviour is retained as a known limitation pending physical supply characterization.

The TL7700 and BAT43 models are approximations, not guaranteed worst-case device models. The final sensing network meets nominal clamp and threshold criteria in the tested cases but requires physical diode qualification, particularly forward voltage at approximately 2 mA and low temperature. Comparator offset, resistor tolerances, hysteresis, supply-dependent thresholds and mixed/asymmetric rail sequencing remain incompletely characterized.

### Integrated Amplifier and Protection Simulation (December 12, 2026)

The actual amplifier and protection schematics were combined using shared ±12 V supplies. A single 10 Ω isolation resistor and simulated relay contacts separate the amplifier output from the dummy load, without interrupting global feedback.

| Parameter | Integrated simulation result |
|---|---:|
| Amplifier DC output offset | 32.38 µV |
| Load DC offset (operating point) | 31.33 µV |
| NPN / PNP emitter current | 4.701 / 4.801 mA |
| Positive / negative rail idle current | 40.015 / 16.186 mA |
| Total single-channel idle power including protection | 674.4 mW |
| Relay coil current | 20.754 mA |
| Intrinsic / loaded gain (1 kHz, 1 Vpp input) | 1.99993 / 1.93479 V/V |
| Loaded output (300 Ω ∥ 1 nF) | 1.934786 Vpp |
| Load DC offset during 1 kHz test | 31.00 µV |
| Integrated partial brownout cases disconnected | 3/3 |
| Peak load voltage during zero-input partial brownout | 52.71 µV maximum |
| Restart delay after full restoration (partial brownout) | 3.330–4.908 s |

The integrated circuit converges at fully energized rails. A 50 ms sinusoidal test confirmed normal amplification with the relay already energized. Partial brownouts from nominal rails to 10.5 V magnitude were tested independently and simultaneously with zero audio input. These tests do not characterize full power-on or power-off transients.

Cold-start transient analysis did not converge, including attempts to bypass the initial operating point using `uic`. The existing NE5532 model is derived from a compensated NE5534 macromodel and contains fixed internal clamp references that invert when the supply span collapses. This is a plausible cause of the numerical failure, not a conclusively isolated defect. Complete startup/shutdown behaviour must be measured with dummy loads or evaluated with a suitable validated model.

The simulation architecture is provisionally frozen for component selection and breadboard development. No physical protection circuit or integrated stereo amplifier has yet been validated.

### Physical Prototype

Preliminary DC and AC characterization of the single-channel Revision 2 breadboard prototype has been completed using a programmable bench power supply, digital multimeter, oscilloscope, and function generator.

#### DC and Thermal Characterization
| Parameter | Preliminary Hardware Result |
|---|---:|
| Initial NPN emitter resistor voltage | 25.1 mV |
| Initial PNP emitter resistor voltage | 25.2 mV |
| Initial NPN quiescent current (nominal) | 5.02 mA |
| Warm NPN quiescent current (nominal) | 5.26 mA |
| Warm PNP quiescent current (nominal) | 5.24 mA |
| Positive rail idle current | Approximately 13 mA |
| Negative rail idle current | Approximately 13 mA |
| DC output offset (November 30) | −0.8 mV |
| Thermal settling time | Approximately 4 minutes |
| Quiescent current drift over 10 minutes | +5.62% |
| Post-load emitter resistor voltage (R1 and R2) | 25.1 mV each |

Quiescent currents were calculated using the nominal 5 Ω emitter resistor values. The actual installed resistance values remain subject to verification. The measured emitter resistor voltage drops are the primary experimental results.

The prototype demonstrated bounded bias drift during a 10-minute idle warm-up test. Following large-signal testing, both emitter resistor voltage drops returned to approximately 25.1 mV. Extended thermal and reliability testing remains pending.

#### AC Performance Characterization

Test conditions: nominal ±12 V supply, 300 Ω resistive dummy load, and a 1 kHz sinusoidal input unless otherwise specified.
| Parameter | Preliminary Hardware Result |
|---|---:|
| Nominal voltage gain | Approximately 1.96 V/V |
| Tested frequency range | 20 Hz – 20 kHz |
| Relative output amplitude variation (five test points) | 0.285 dB |
| Highest tested output voltage | 13.68 Vpp |
| Highest tested RMS output voltage | 4.84 V RMS |
| Output power into 300 Ω | Approximately 78 mW |
| RMS output current into 300 Ω | 16.1 mA |
| Reported PSU current at highest tested amplitude | Approximately 18 mA |
| Visible clipping | None at tested amplitudes |
| Visible crossover distortion | None at tested amplitudes |

The following output amplitudes were recorded with a nominal 500 mVpp sinusoidal generator setting:
| Frequency | Output Voltage (Vpp) |
|---:|---:|
| 20 Hz | 0.992 V |
| 100 Hz | 0.960 V |
| 1 kHz | 0.960 V |
| 10 kHz | 0.960 V |
| 20 kHz | 0.976 V |

The five-point sweep exhibited approximately 0.285 dB of peak-to-peak output amplitude variation. Gain and frequency response measurements were based on nominal generator settings and require input-referenced verification to establish the amplifier's intrinsic response.

The highest tested output was limited by the available function generator setting of 7 Vpp. The amplifier's actual clipping threshold has not yet been established. RMS voltage, power, and load current were calculated from the measured peak-to-peak voltage, assuming a sinusoidal waveform and nominal load resistance.

#### Stability and Transient Response
| Parameter | Preliminary Hardware Observation |
|---|---|
| Idle oscillation | No sustained oscillation detected above the measurement noise floor |
| Square-wave overshoot | Approximately 20–22% observed |
| Transient settling time | Approximately 500 ns |
| Capacitive load tested | 100 pF in parallel with 300 Ω |
| Capacitive load response | Damped, without visible sustained oscillation |
| Startup transient | Up to 1.90 Vpp observed |
| Shutdown transient | Up to 280 mVpp observed |

Square-wave testing revealed damped overshoot. Ringing was also observed at the amplifier input and in the measurement setup. Probe compensation and wiring adjustments were investigated, but the amplifier's intrinsic transient response has not yet been isolated.

Adding 100 pF in parallel with the resistive load produced no significant visible deterioration in the tested square-wave response. This establishes preliminary stability under the tested conditions rather than across all capacitive loads or output levels.

Power-cycling measurements identified output excursions that motivate the implementation of startup/shutdown muting and DC fault protection. The acquisition rate used during these tests may not capture shorter transients.

#### Functional Audio Validation

The prototype was successfully tested using a PC analog audio source and Sennheiser HD 600 headphones.

A 1 kHz test tone produced approximately 2.16 Vpp at the PC output and 4.4 Vpp at the amplifier output into the dummy load, consistent with the intended 2× voltage gain.

Initial listening tests used a single earcup with a temporary 1 kΩ series resistor, subsequently reduced to 100 Ω. Clear audio reproduction was reported without audible background hiss or hum at the tested listening level.

Dual-mono playback was subsequently demonstrated using separate 350 Ω series resistors for each headphone driver. Some static and tonal differences were reported in this configuration, with the single-earcup configuration subjectively sounding clearer.

The temporary series resistors alter the effective output impedance and headphone frequency response. These listening tests establish functional proof of concept rather than quantitative audio performance or final sound quality. They do not constitute validation of independent stereo operation.

The physical amplifier prototype does not yet incorporate the simulated headphone protection circuit and is not intended for unrestricted use.

### Remaining Performance Characterization

The following parameters remain to be verified in physical hardware:
- Input-referenced frequency response and voltage gain
- Maximum unclipped output voltage and power
- Output impedance across the audible frequency range
- THD+N across frequency and output amplitude
- Integrated output noise and signal-to-noise ratio
- Feedback-loop stability under representative resistive and capacitive loads
- Extended thermal stability and overload recovery
- Startup/shutdown muting and DC fault protection

## Development Roadmap
- [x] Establish preliminary design requirements
- [x] Research amplifier topologies
- [x] Simulate individual amplifier stages
- [x] Integrate voltage and current amplification stages
- [x] Construct initial single-channel breadboard prototype
- [x] Investigate limitations of initial biasing network
- [x] Implement adjustable biasing network
- [x] Perform initial simulation characterization
- [x] Construct revised single-channel breadboard prototype
- [x] Establish physical DC operating point
- [x] Perform initial idle thermal stability testing
- [x] Perform preliminary oscilloscope-based stability testing
- [x] Characterize nominal hardware voltage gain
- [x] Perform preliminary audio-band frequency response testing
- [x] Characterize large-signal output capability
- [x] Perform preliminary capacitive-load stability testing
- [x] Characterize power-on and power-off transients
- [x] Validate operation using a PC analog audio source
- [x] Conduct initial headphone listening tests
- [ ] Verify as-built component values and update the schematic
- [ ] Optimize transient response and feedback stability
- [x] Simulate startup timer, relay driver and flyback protection
- [x] Simulate rapid capacitor reset and delayed recovery using an external fault signal
- [x] Simulate bipolar DC detection and characterize nominal fault response
- [x] Perform nominal bass immunity testing and provisional threshold optimization
- [x] Integrate automatic fault interface, transistor-based logic and relay contact simulation
- [x] Characterize integrated bipolar fault response at the intended ±200 mV threshold
- [x] Characterize nominal positive-supply collapse and rapid power cycling
- [x] Investigate passive timer discharge and validate behavioural power-good reset hold
- [x] Select a breadboard-compatible TL7700CP supervisor and add a preliminary functional model
- [x] Wire and independently validate the TL7700 functional model
- [x] Integrate the dedicated supervisor and repeat nominal fault and power-cycling tests
- [x] Implement dual-rail monitoring and characterize nominal brownouts and repeated interruptions
- [x] Characterize timer capacitance and temperature sensitivity; improve timer margin and negative-rail sensing
- [x] Characterize nominal positive-supply sag immunity
- [ ] Verify comparator hysteresis, remaining tolerance corners, capacitor leakage and clamp performance
- [x] Integrate protection with the actual amplifier simulation; validate powered DC, AC and partial brownout operation
- [ ] Resolve or document complete power-sequencing model limitations and verify full startup/shutdown in hardware
- [ ] Prepare protection BOM and procure breadboard-compatible components
- [ ] Select a physical relay and verify contact timing, coil suppression and discharge current
- [ ] Implement and validate headphone protection in hardware into dummy loads
- [ ] Extend independent DC sensing to both stereo channels
- [ ] Characterize maximum unclipped output voltage
- [ ] Characterize physical output impedance
- [ ] Quantitatively characterize THD+N and output noise
- [ ] Perform extended thermal and reliability testing
- [ ] Develop stereo amplifier circuit
- [ ] Conduct stereo listening tests
- [ ] Design custom PCB in KiCad
- [ ] Manufacture and assemble PCB
- [ ] Characterize final amplifier performance
- [ ] Design and manufacture enclosure

## Repository Structure
| Directory | Description |
|---|---|
| `simulation/` | LTspice schematics, circuit experiments, and component models |
| `hardware/` | Hardware schematics, PCB design files, and bill of materials |
| `testing/` | Simulation results, bench measurements, and validation procedures |
| `docs/` | Design analysis and engineering documentation |
| `images/` | Circuit diagrams and prototype photographs |
| `enclosure/` | Mechanical design and manufacturing files |

## Tools and Equipment
- LTspice — circuit simulation
- KiCad — schematic capture and PCB design
- Hantek DSO2D15 — 150 MHz digital storage oscilloscope with integrated arbitrary/function waveform generator
- Korad KD3303P — programmable bench power supply
- Digital multimeter — DC and resistance measurements
- Resistive and capacitive dummy loads — hardware characterization
- Linux (Fedora / CachyOS) — development and audio testing
- Sennheiser HD 600 — functional audio validation

## Project Status

**Rev 2.0 — Functional Hardware Prototype and Integrated Amplifier/Protection Simulation | December 12, 2026**

The revised single-channel amplifier has completed preliminary physical DC and AC characterization and functional headphone listening tests. The prototype delivered approximately 78 mW into a nominal 300 Ω dummy load without visible clipping at the highest tested amplitude.

The protection circuit now incorporates a dedicated TL7700CP functional model, shared dual-rail supervision, bipolar DC sensing, automatic timer reset and relay control. The revised timer and sensing network have passed targeted nominal temperature and tolerance tests. The combined amplifier/protection simulation has passed powered DC, 1 kHz amplification and three partial brownout tests.

The topology is provisionally frozen for BOM preparation, component procurement and physical protection prototyping. Full rail-collapse behaviour remains unverified due to cold-start model convergence problems. Known limitations include supply-sag nuisance muting, diode and semiconductor model accuracy, incomplete worst-case tolerance analysis, and unverified physical relay timing. The protection circuitry must be validated with dummy loads before unrestricted headphone operation.

Independent stereo DC sensing, stereo implementation, detailed hardware performance characterization and custom PCB development remain pending.

## License

Original project files are licensed under the MIT License. Third-party component models remain subject to their respective licenses.