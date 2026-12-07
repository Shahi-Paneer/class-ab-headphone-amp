---

## 2026-11-23 — Rev 2: Bias Network Optimization

### Objective

Improve the adjustment range of the VBE multiplier, reduce the maximum achievable quiescent current and simplify physical implementation using available component values.

### Changes

- Increased R9 from 1.47 kΩ to 2 kΩ.
- Revised R10 to incorporate a 1 kΩ fixed resistor, a 220 Ω fixed resistor and a 1 kΩ trimmer.
- Established a nominal trimmer resistance of approximately 200 Ω.
- Retained the 5 Ω emitter resistors.

### Results

The initial revised bias network permitted a maximum quiescent current of approximately 35 mA at minimum trimmer resistance. Adding a 220 Ω series resistor reduced this maximum to approximately 15 mA under nominal simulation conditions.

| Parameter | Before Optimization | After Optimization |
|---|---:|---:|
| Maximum nominal quiescent current | 35 mA | 14.9 mA |
| Target quiescent current | 5 mA | 5 mA |
| Nominal trimmer resistance | ~400 Ω | ~200 Ω |
| Minimum quiescent current | Near cutoff | Near cutoff |

The maximum nominal adjustable current was reduced by approximately 57%.

A subsequent thermal simulation using an assumed thermal coupling factor of 0.65 produced a quiescent current ranging from approximately 4.85 mA to 4.00 mA over an output transistor temperature range of 25°C to 75°C.

### Analysis

The original VBE multiplier configuration provided an unnecessarily large adjustment range. Introducing additional fixed resistance limits the maximum bias voltage while preserving sufficient adjustment capability.

The revised network also simplifies physical implementation by using readily available resistor values rather than extensive series resistor combinations.

The maximum bias current remains dependent on transistor characteristics and temperature. The fixed resistor therefore limits the nominal adjustment range but does not constitute an absolute current-limiting mechanism.

### Next Steps

- Evaluate output-stage conduction under sinusoidal excitation.
- Characterize harmonic distortion across multiple output amplitudes.
- Investigate large-signal behaviour and capacitive load stability.

---

## 2026-11-23 — Rev 2: Capacitive Load Instability and Mitigation

### Objective

Characterize the amplifier's large-signal response, identify the source of observed high-frequency oscillations and develop a practical stabilization strategy.

### Changes

- Introduced sinusoidal input excitation at 1 kHz.
- Performed transient analysis across multiple input amplitudes.
- Introduced an output error trace to compare the simulated output against the ideal amplified signal.
- Added 47 Ω base stopper resistors to the BD139 and BD140.
- Investigated the effect of removing the simulated load capacitance.
- Introduced an output isolation resistor outside the global feedback loop.
- Added a separate VLOAD node to distinguish amplifier output voltage from headphone terminal voltage.

### Results

Initial transient simulations demonstrated clean amplification at low and moderate signal amplitudes. Both output transistors remained continuously conducting at sufficiently low output levels.

At higher amplitudes, high-frequency oscillation appeared during portions of the positive half-cycle.

At a 3 V peak input amplitude, the following behaviour was observed:

- Output voltage error approaching ±250 mV.
- Repeated high-frequency oscillation bursts.
- Elevated NPN emitter current.
- Stable operation during most of the negative half-cycle.

Reducing the simulation timestep did not eliminate the observed behaviour.

| Experiment | Observation |
|---|---|
| Reduced simulation timestep | Oscillation persisted |
| Added 47 Ω base stoppers | Minor improvement |
| Removed 1 nF load capacitance | Oscillation eliminated |
| Added 3.3 Ω output isolation | Minor residual high-frequency activity |
| Added 4.7 Ω output isolation | No visible oscillation at the initial test amplitude |
| Increased isolation to 10 Ω | Improved large-signal damping and overload behaviour |

A load capacitance sweep was subsequently conducted using the 4.7 Ω isolation resistor.

| Load Capacitance | Visible Sustained Oscillation |
|---|---|
| 100 pF | None |
| 220 pF | None |
| 470 pF | None |
| 1 nF | None |
| 2.2 nF | None |
| 4.7 nF | None |
| 10 nF | None |

Test conditions: 300 Ω resistive load, 1 kHz input frequency and 3 V peak input amplitude.

### Analysis

Removing the simulated load capacitance eliminated the observed instability, identifying capacitive loading as a significant contributing factor.

The output isolation resistor reduces the interaction between the amplifier output stage and capacitive load. Positioning the resistor outside the global feedback loop improved simulated stability at the expense of increased output impedance.

The asymmetric behaviour of the amplifier may also be influenced by differences between the NPN and PNP drive paths introduced by the VBE multiplier architecture.

Although 4.7 Ω initially eliminated visible oscillation during sinusoidal testing, subsequent large-signal and square-wave tests demonstrated limited damping margin.

A 10 Ω isolation resistor was ultimately selected as a practical compromise between output impedance, stability and circuit complexity.

Further compensation circuitry was considered but deferred pending physical measurements.

### Next Steps

- Characterize harmonic distortion following stabilization.
- Establish the maximum usable output voltage.
- Evaluate frequency response, output impedance and noise.
- Investigate clipping and overload recovery.

---

## 2026-11-23 — Rev 2: Amplifier Performance Characterization

### Objective

Quantitatively characterize the simulated electrical performance of the revised amplifier under representative headphone loading conditions.

### Changes

No major topology changes were introduced during initial performance characterization.

LTspice transient, Fourier, AC and noise analyses were used to investigate:

- Voltage gain.
- Harmonic distortion.
- Maximum output voltage and power.
- Frequency response.
- Output impedance.
- Output noise.
- Square-wave response.
- Overload behaviour and recovery.

### Results

**Harmonic Distortion and Output Power**

The following measurements were obtained using a 300 Ω load, 1 nF parallel load capacitance, 4.7 Ω output isolation resistance and a 1 kHz sinusoidal input.

| Input Peak Voltage | Output RMS Voltage | Output Power | Partial THD |
|---:|---:|---:|---:|
| 3.000 V | 4.177 V | 58.16 mW | 0.000083% |
| 4.000 V | 5.569 V | 103.39 mW | 0.000110% |
| 4.250 V | 5.917 V | 116.72 mW | 0.000128% |
| 4.375 V | 6.092 V | 123.69 mW | 0.000388% |
| 4.500 V | 6.261 V | 130.65 mW | 0.236306% |

The partial harmonic distortion values represent the harmonic components calculated through the twentieth harmonic.

At 4.375 V peak input, minor irregularities became visible in the output error waveform. Increasing the input amplitude to 4.5 V produced renewed oscillation and the onset of negative-side clipping.

A conservative output power objective of approximately 100 mW into 300 Ω was retained.

**Frequency Response**

Small-signal AC analysis demonstrated an approximately flat frequency response across the audible spectrum.

| Parameter | Simulated Result |
|---|---:|
| Passband voltage gain | 1.969 V/V |
| Passband gain | 5.885 dB |
| Audio-band magnitude variation | Visually below 0.001 dB |
| Phase shift at 20 kHz | Approximately −0.31° |

These measurements were obtained using the 4.7 Ω isolation resistor.

**Output Impedance**

Output impedance was characterized by injecting a normalized 1 A small-signal AC current at the headphone output with the input stimulus disabled and the simulated load disconnected.

| Frequency | Intrinsic Output Impedance | Total Output Impedance |
|---|---:|---:|
| 20 Hz | 0.130 mΩ | ~4.700 Ω |
| 1 kHz | 1.314 mΩ | ~4.700 Ω |
| 20 kHz | 26.16 mΩ | ~4.700 Ω |

The intrinsic output impedance was substantially lower than the total impedance introduced by the isolation resistor.

An initial measurement incorrectly indicated approximately 6.7 Ω of output impedance because the input AC stimulus remained enabled. Correcting the test configuration resolved the discrepancy.

**Noise Analysis**

| Parameter | Simulated Result |
|---|---:|
| Output noise spectral density | 29.12 nV/√Hz |
| Estimated integrated noise, 20 Hz–20 kHz | 4.12 µV RMS |
| Estimated SNR at 1 V RMS | 107.7 dB |
| Estimated SNR at 100 mW | 122.5 dB |

The nearly constant simulated noise spectral density permitted an approximate calculation of integrated RMS noise.

The accuracy of these results depends on the noise modelling capabilities of the available semiconductor and operational amplifier models.

**Square-Wave Response**

Square-wave testing was conducted at 10 kHz using input amplitudes of ±0.5 V and ±3 V.

The lower-amplitude test exhibited minor overshoot and rapidly decaying ringing.

The higher-amplitude test revealed more pronounced ringing during the positive-going transition, with an approximate ringing frequency of 6.6 MHz.

Increasing the output isolation resistance from 4.7 Ω to 10 Ω substantially improved damping. A further increase to 22 Ω was investigated but was not selected due to the additional output impedance.

**Overload Behaviour**

The amplifier was subsequently tested using the selected 10 Ω isolation resistor.

| Input Peak Voltage | Output RMS Voltage | Output Power | Reported Total THD |
|---:|---:|---:|---:|
| 4.5 V | 6.154 V | 126.23 mW | 0.230626% |
| 5.0 V | 6.704 V | 149.80 mW | 3.475448% |

Both conditions exhibited clipping but no visible sustained oscillation or high-frequency oscillation bursts.

Asymmetric clipping produced a non-zero average output voltage during sustained overload.

An additional recovery test applied a 5 V peak input for three milliseconds before reducing the amplitude to 0.5 V at a zero crossing.

The amplifier returned to normal signal tracking without visible persistent oscillation or abnormal recovery behaviour at the examined time scale.

### Analysis

The amplifier demonstrated promising simulated linearity, bandwidth and output capability into the intended 300 Ω load.

The output isolation resistor introduced a trade-off between low output impedance and capacitive load stability. Given the relatively high impedance of the intended headphones, a 10 Ω output resistance was considered an acceptable provisional design compromise.

The extremely low simulated harmonic distortion figures must not be interpreted as verified hardware performance. Model limitations, numerical precision, component tolerances, electrical noise and physical construction may substantially influence actual performance.

Additionally, several performance measurements were obtained before the final isolation resistor was selected. These measurements remain useful for documenting development but require confirmation using the finalized circuit configuration.

### Next Steps

- Complete final thermal characterization.
- Establish the final nominal DC operating point.
- Repeat representative performance measurements using the 10 Ω isolation resistor.
- Prepare the design for physical implementation.

---

## 2026-11-23 — Rev 2: Final Thermal Verification and Simulation Milestone

### Objective

Verify the thermal sensitivity and nominal DC operating point of the finalized circuit before proceeding to breadboard construction.

### Changes

- Finalized the output isolation resistor at 10 Ω.
- Retained the 47 Ω base stopper resistors.
- Retained the adjustable VBE multiplier and 5 Ω emitter resistors.
- Conducted uniform temperature and independent output transistor heating simulations.
- Established the final nominal operating point at 25°C.

### Results

**Uniform Temperature Sweep**

| Temperature | Approximate Quiescent Current |
|---:|---:|
| 0°C | 7.30 mA |
| 25°C | 4.75 mA |
| 50°C | 2.93 mA |
| 75°C | 1.72 mA |

The bias network exhibited decreasing quiescent current under uniform heating.

**Independent Output Transistor Heating**

Q1 and Q2 were subjected to increasing temperatures while Q3 was maintained at 25°C to represent an adverse thermal tracking condition.

| Output Transistor Temperature | Nominal Bias | Maximum Adjustable Bias |
|---:|---:|---:|
| 25°C | 4.75 mA | 14.45 mA |
| 75°C | 10.8 mA | 21.8 mA |

At the highest imposed temperature and maximum adjustable bias, the combined output transistor idle dissipation was approximately 523 mW.

These simulations characterize sensitivity to imposed transistor temperatures but do not model dynamic self-heating or establish immunity to thermal runaway.

**Final DC Operating Point**

Test conditions: ±12 V supply, 25°C, zero input voltage, 300 Ω load and 200 Ω nominal trimmer resistance.

| Parameter | Result |
|---|---:|
| Q1 emitter current | 4.75029 mA |
| Q2 emitter current | 4.74994 mA |
| Current mismatch | 0.0074% |
| Output DC offset | 31.33 µV |
| Bias network voltage | 1.72255 V |
| Emitter resistor voltage drop | ~23.75 mV |
| Positive rail current | 13.5223 mA |
| Negative rail current | 13.5272 mA |
| Total idle power per channel | 324.59 mW |

**Final Component Configuration**

| Component | Value |
|---|---|
| U1 | NE5532 |
| Q1 | BD139 |
| Q2 | BD140 |
| Q3 | 2N3904 |
| R1, R2 | 5 Ω |
| R3 | 300 Ω simulated load |
| R4, R5 | 10 kΩ |
| R6 | 5 kΩ |
| R7, R8, R9 | 2 kΩ |
| R10 | 1 kΩ + 220 Ω + 1 kΩ trimmer |
| R11, R12 | 47 Ω |
| R13 | 10 Ω |
| C1 | 1 nF simulated load capacitance |
| C2, C4 | 10 µF |
| C3, C5 | 100 nF |
| Supply | ±12 V DC |

R3 and C1 represent external headphone loading conditions and are not permanent amplifier components.

### Analysis

Revision 2 addresses several fundamental limitations identified during Revision 1, particularly quiescent current adjustment, bias sensitivity and capacitive load stability.

The finalized circuit achieves the nominal bias target within approximately 5% under simulation conditions.

Although imperfect thermal tracking produces an increase in quiescent current, the imposed temperature tests did not reveal excessive current within the examined conditions. Physical thermal coupling and self-heating must nevertheless be evaluated experimentally.

Further simulation optimization was deferred in favour of physical validation. Additional circuit complexity is not justified until actual hardware measurements establish a need for it.

### Outcome

Initial simulation characterization of Revision 2 is complete.

The circuit topology is provisionally frozen pending breadboard validation. The amplifier has not yet been demonstrated to meet its performance objectives in physical hardware.

### Next Steps

- Construct a single-channel breadboard prototype.
- Verify component pinouts, supply polarity and circuit continuity before applying power.
- Initialize the bias trimmer at maximum resistance.
- Apply current-limited power with zero input voltage.
- Adjust quiescent current using the voltage measured across the emitter resistors.
- Monitor quiescent current and transistor temperature during warm-up.
- Verify output DC offset before connecting sensitive equipment.
- Perform oscilloscope-based stability and waveform testing using a 300 Ω dummy load.
- Compare physical measurements against LTspice predictions.
- Verify power-on and power-off transients before connecting headphones.
- Proceed to stereo implementation and PCB development following successful physical validation.

## 2026-11-24 — Rev 2 Hardware Implementation and DC Validation

### Objective

Construct a single-channel breadboard prototype of the Revision 2 Class AB headphone amplifier, establish the intended DC operating point, and verify the thermal stability of the adjustable VBE multiplier bias network.

The target quiescent current was approximately 5 mA per output transistor, corresponding to a voltage drop of 25 mV across each 5 Ω emitter resistor.

### Changes

- Implemented the Revision 2 circuit on a breadboard following LTspice simulation and characterization.
- Constructed each 5 Ω emitter resistor using two 10 Ω resistors in parallel.
- Implemented the adjustable VBE multiplier using a 2N3904 transistor and a 1 kΩ multiturn trimmer.
- Installed individual heatsinks on the BD139 and BD140 output transistors.
- Extended the resistance range of R10 to accommodate differences between simulated and physical transistor characteristics.
- Calibrated the quiescent current using measured voltage drops across R1 and R2.

### Results

Initial hardware testing revealed excessive quiescent current, even with the bias adjustment resistance at its intended maximum. Voltage drops of approximately 50–60 mV were initially observed across the emitter resistors.

Troubleshooting identified several issues:

- Improper seating of the trimmer in the breadboard.
- Inconsistent resistance measurements caused by alternative current paths through the circuit.
- Unstable voltage measurements during initial testing.
- Differences between simulated and measured transistor base-emitter voltages.
- Insufficient bias adjustment range for the physical output transistors.

After correcting the connections and extending the bias adjustment range, the intended operating point was successfully established.

#### DC Operating Point

| Parameter | Simulated | Measured |
|---|---:|---:|
| R1 voltage | 23.75 mV | 25.1 mV |
| R2 voltage | 23.75 mV | 25.2 mV |
| Q1 quiescent current | 4.750 mA | 5.020 mA |
| Q2 quiescent current | 4.750 mA | 5.040 mA |
| Positive rail current | 13.52 mA | 13 mA |
| Negative rail current | 13.53 mA | 13 mA |
| Output DC offset | 31.33 µV | 0 mV displayed |

#### Thermal Stability Test

A 10-minute warm-up test was conducted with zero input voltage and no headphones connected. The bias adjustment was left unchanged throughout the test.

| Elapsed Time | R1 Voltage |
|---|---:|
| 5 seconds | 24.9 mV |
| 1 minute | 25.2 mV |
| 2 minutes | 25.6 mV |
| 3 minutes | 26.0 mV |
| 4 minutes | 26.3 mV |
| 5 minutes | 26.1 mV |
| 6 minutes | 26.2 mV |
| 7 minutes | 26.4 mV |
| 8 minutes | 26.3 mV |
| 9 minutes | 26.2 mV |
| 10 minutes | 26.3 mV |

The quiescent current increased from approximately 4.98 mA to 5.26 mA, representing a thermal drift of 5.62%.

The bias appeared to stabilize after approximately four minutes. At the conclusion of testing, R2 measured 26.2 mV and the output DC voltage remained below the displayed resolution of the multimeter.

### Analysis

The primary discrepancy between the simulated and physical circuits appears to originate from differences in the base-emitter characteristics of the output transistors.

| Transistor | Simulated VBE Magnitude | Measured VBE Magnitude |
|---|---:|---:|
| BD139 | 835 mV | 633 mV |
| BD140 | 838 mV | 620 mV |

The measurements were taken at different quiescent currents and therefore do not constitute a controlled transistor characterization. However, the lower measured junction voltages are consistent with the excessive bias current observed in the physical circuit.

Increasing R10 reduced the voltage generated by the VBE multiplier, allowing the output stage to be calibrated to the intended quiescent current without fundamentally modifying the amplifier topology.

The initial thermal stability test demonstrated bounded current drift under idle conditions. The closely matched emitter resistor voltage drops and near-zero measured DC output offset provide preliminary evidence that the output stage and global negative feedback network are operating as intended.

High-frequency oscillation, stability under signal loading, and actual AC amplification have not yet been verified.

### Next Steps

- Record the final physical resistance values of the revised R10 network.
- Update the LTspice schematic to reflect the physical implementation.
- Verify the absence of high-frequency oscillation using an oscilloscope.
- Perform initial sinusoidal signal amplification tests into a 300 Ω dummy load.
- Verify voltage gain, clipping behaviour, and transient response.
- Investigate thermal stability under sustained signal loading.
- Conduct an initial HD 600 listening test following successful electrical validation.

**Status:** Initial hardware DC validation completed successfully. AC characterization pending.

---

## 2026-11-30 — Rev 2: Hardware AC Characterization and First Listening Test

### Objective

Validate the single-channel breadboard amplifier under AC excitation and representative headphone loading conditions, compare physical performance against the LTspice predictions, and establish whether the prototype can reproduce audio through the intended Sennheiser HD 600 headphones.

### Changes

- Introduced a Hantek DSO2D15 oscilloscope and its integrated function generator for physical waveform testing.
- Identified that the initial DC tests had been conducted with direct global feedback. Restored the 10 kΩ feedback resistor to establish the intended nominal voltage gain of 2 V/V.
- Connected a nominal 300 Ω resistive dummy load for initial AC characterization.
- Corrected oscilloscope probe attenuation settings and adjusted probe compensation.
- Shortened signal wiring and investigated measurement-system noise and ringing.
- Introduced a temporary 100 pF capacitor in parallel with the dummy load to investigate capacitive loading.
- Connected a PC analog audio output and a REAN NYS230 stereo headphone jack for functional listening tests.

### Results

#### Initial AC Amplification and Frequency Response

A sinusoidal input was applied at a nominal amplitude of 500 mV peak-to-peak. The amplifier was operated from nominal ±12 V supply rails with a 300 Ω dummy load connected.

| Frequency | Measured Output (Vpp) | Nominal Gain (V/V) | Relative Output at 1 kHz |
|---|---:|---:|---:|
| 20 Hz | 0.992 V | 1.984 | +0.285 dB |
| 100 Hz | 0.960 V | 1.920 | 0.000 dB |
| 1 kHz | 0.960 V | 1.920 | 0.000 dB |
| 10 kHz | 0.960 V | 1.920 | 0.000 dB |
| 20 kHz | 0.976 V | 1.952 | +0.144 dB |

The output amplitude varied by approximately 0.285 dB across the five tested frequencies. No obvious clipping or crossover discontinuities were visible at the examined signal level.

The gain values are calculated using the function generator's displayed amplitude rather than independently measured input amplitudes at each frequency. These results establish preliminary audio-band operation but do not constitute a calibrated frequency-response or distortion measurement.

#### Large-Signal Amplification

An amplitude sweep was conducted at 1 kHz with the 300 Ω dummy load connected.

| Nominal Input (Vpp) | Measured Output (Vpp) | Nominal Gain (V/V) | Calculated Output (Vrms) | Calculated Load Power |
|---|---:|---:|---:|---:|
| 1.00 V | 1.96 V | 1.960 | 0.693 V | 1.60 mW |
| 2.00 V | 3.92 V | 1.960 | 1.386 V | 6.40 mW |
| 3.00 V | 5.88 V | 1.960 | 2.079 V | 14.41 mW |
| 5.00 V | 9.84 V | 1.968 | 3.479 V | 40.34 mW |
| 7.00 V | 13.68 V | 1.954 | 4.837 V | 77.98 mW |

RMS voltage and load power were calculated from the measured peak-to-peak voltage assuming sinusoidal waveforms and a nominal 300 Ω load.

The amplifier maintained an approximately constant nominal gain of 1.96 V/V throughout the sweep. No obvious clipping was visible at the highest tested amplitude, although the 2 Vpp input capture placed the output peaks close to the screen limits.

The highest tested output corresponded to approximately 4.84 V RMS and 78 mW into 300 Ω, or 96.7% of the original 5 V RMS design objective. The function generator reached its available 7 Vpp amplitude limit; the actual amplifier clipping threshold was not established. The later 100 mW simulated power objective also remains unverified in hardware.

The displayed PSU current remained stable, reaching approximately 18 mA during the highest-amplitude test. This is a supply display reading, not a measurement of instantaneous output current.

#### Post-Load DC Verification

The input stimulus was removed and the DC operating point was rechecked following large-signal testing.

| Parameter | Measured Result |
|---|---:|
| Output DC offset | −0.8 mV |
| R1 voltage drop | 25.1 mV |
| R2 voltage drop | 25.1 mV |
| Nominal quiescent current (assuming 5 Ω per emitter resistor) | 5.02 mA per transistor |

Both emitter resistor voltage drops remained consistent with the previously established bias point, within the resolution of the multimeter. No bias adjustment was required.

The current calculation assumes the nominal 5 Ω emitter resistors documented in the November 24 hardware entry. An earlier in-circuit resistance reading of approximately 7.7 Ω would imply approximately 3.26 mA instead; the actual resistance must be confirmed out of circuit before assigning a definitive measured quiescent current.

#### Idle High-Frequency Stability and Instrumentation

The amplifier output was examined with no input stimulus. Initial full-bandwidth acquisitions displayed approximately 23.2 mVpp and 10.16 mVpp of apparent noise under different probe and vertical-scale settings. Similar fluctuations were observed with the amplifier powered off and with the probe tip shorted to its ground connection.

These comparisons suggest that a substantial portion of the observed noise originated from the measurement system or environmental pickup. Automatic frequency readings on these noise traces were not interpreted as valid oscillation frequencies.

No sustained idle oscillation was visibly identified above the measurement noise floor. The amplifier's actual output noise and signal-to-noise ratio remain unquantified.

#### Square-Wave Response and Capacitive Loading

Square-wave testing was performed using a nominal 500 mVpp input at 1 kHz. Fast transitions were examined at 200 ns/div using acquisition rates up to 1 GSa/s.

Initial measurements revealed overshoot on the oscilloscope calibration signal. Probe compensation was adjusted before repeating the amplifier measurements. Subsequent measurements also revealed high-frequency ringing at the amplifier input that was substantially reduced when the function generator was measured directly, away from the breadboard.

| Load Configuration | Captured Output Vpp | Estimated Overshoot | Estimated Settling | Visible Sustained Oscillation |
|---|---:|---:|---:|---|
| 300 Ω | 1.20 V | ~20–22% | ~0.5 µs | None |
| 300 Ω ∥ 100 pF | 1.17 V | ~20% | ~0.5 µs | None |

Overshoot and settling values are approximate visual estimates rather than cursor-based measurements. The captured peak-to-peak values include transient excursions.

The response remained damped following the introduction of 100 pF of parallel load capacitance, without an obvious increase in overshoot or settling time. This provides preliminary evidence of stability under the specific tested load and signal conditions, but does not establish unconditional stability or phase margin. The input ringing and measurement setup prevent the amplifier's intrinsic step response from being isolated conclusively.

#### Power-On and Power-Off Transients

Power-cycling tests were conducted using single-trigger acquisitions with the function generator disconnected. The oscilloscope was configured for DC coupling, 500 mV/div, 100 ms/div and approximately 2.5 kSa/s, using positive and negative trigger thresholds.

| Load Configuration | Startup Transient (Vpp) | Shutdown Transient (Vpp) |
|---|---:|---:|
| 300 Ω | 1.88–1.90 V | 0.280 V |
| 300 Ω ∥ 100 pF | 1.56 V | 0.100 V |

Startup exhibited brief positive and negative excursions, followed by a temporary negative output voltage that returned toward zero within approximately 120 ms. Shutdown produced a smaller excursion in the recorded captures.

The measurements demonstrate the need for startup muting and headphone protection. Unequal supply-rail sequencing is a possible contributor but was not independently verified. The relatively low sampling rate may have missed shorter transients. Differences between the two load configurations are not sufficient to conclude that the capacitor improved power-cycling behaviour.

During testing, an accidental short caused by a conductive object near the breadboard temporarily resulted in a supply reading of approximately 6 V and 32 mA. Removing the object restored operation. No permanent damage was apparent during subsequent functional testing.

#### PC Audio Input Validation

A 1 kHz sine wave from the PC's analog audio output was measured before applying the signal to the amplifier.

| Parameter | Approximate Result |
|---|---:|
| PC output at maximum volume | 2.16 Vpp |
| Amplifier output into dummy load | 4.40 Vpp |
| Calculated voltage gain | 2.04 V/V |
| Calculated output power into 300 Ω | 8.07 mW |

The input and output were measured sequentially, so the calculated gain assumes that the PC output amplitude remained approximately unchanged under the amplifier's input loading. The result nevertheless agrees closely with the intended nominal gain of 2 V/V.

#### First HD 600 Listening Test

Following electrical validation, the amplifier was connected to one HD 600 driver through a temporary 1 kΩ series protection resistor. Music was reproduced successfully. The resistor was subsequently reduced to 100 Ω and the single-channel listening test was repeated.

The single-channel configuration produced subjectively clear audio without noticeable background hiss or hum at the tested listening level.

A temporary dual-mono configuration was subsequently implemented using individual 350 Ω series resistors to drive both headphone channels from the same amplifier output. With nominal 300 Ω drivers and no additional dummy load, this configuration represents a combined nominal load of approximately 325 Ω. Stereo audio was summed to mono in EasyEffects before being supplied to the single amplifier channel.

An initial right-channel connection problem was traced to incomplete insertion of the headphone plug into the REAN NYS230 jack. Resistance measurements initially indicated approximately 300 Ω from each signal contact to sleeve and a short between the tip and ring contacts. Measuring directly at the disconnected headphone plug returned approximately 600 Ω between the two signal contacts. Fully seating the plug resolved the connection issue.

Both earcups subsequently reproduced audio. The dual-mono configuration exhibited some audible static and was subjectively less clear than the single-channel configuration, although bass reproduction was described as punchy. The cause of the static remains unresolved.

The listening tests were qualitative and not level-matched. The temporary series resistors, frequency-dependent headphone impedance, mono summing and physical construction prevent these observations from being interpreted as a definitive assessment of amplifier transparency.

### Analysis

The Revision 2 physical prototype successfully demonstrated the intended amplification behaviour under both controlled sinusoidal excitation and an actual audio source. The measured output swing, near-constant nominal gain and post-load DC measurements provide evidence that the revised bias network, discrete output stage and global negative feedback network are functioning in hardware.

The observed square-wave overshoot indicates that transient damping deserves further investigation. The 100 pF load test was encouraging, but the actual hardware base-stopper and output-isolation resistor values should be recorded before making direct comparisons with the simulated 4.7 Ω and 10 Ω isolation configurations.

The observed power-cycling transients and absence of dedicated DC fault protection remain important limitations. Temporary series resistors and connecting headphones only after stabilization were used to reduce risk during listening tests; these measures do not replace a proper protection circuit.

Quantitative hardware THD+N, output impedance, noise, clipping threshold and sustained-load thermal performance have not yet been established. The extremely low simulated distortion and noise figures remain simulation results only.

### Outcome

Revision 2 has achieved functional single-channel hardware prototype status. The amplifier successfully reproduced music through the intended HD 600 headphones and delivered approximately 78 mW into the nominal 300 Ω dummy load without visually apparent clipping at the highest tested amplitude.

This milestone establishes physical proof of concept rather than completion of the final stereo amplifier design.

### Next Steps

- Record the as-built component values and reconcile the physical circuit with the LTspice schematic, including R10, emitter resistors, base stoppers and output isolation resistance.
- Repeat calibrated gain and frequency-response measurements using measured input and output amplitudes.
- Investigate square-wave overshoot, input ringing and the static observed during dual-mono playback.
- Repeat stability testing with representative capacitive loads and sustained sinusoidal excitation.
- Characterize startup and shutdown transients at higher sampling rates and investigate supply-rail sequencing.
- Develop output muting and DC fault protection before unprotected headphone operation.
- Measure output impedance, clipping threshold, noise and harmonic distortion using suitable instrumentation.
- Construct and independently validate the second amplifier channel, then evaluate stereo operation.
- Proceed to PCB design following resolution of the remaining stability and protection issues.

**Status:** Functional single-channel prototype and first headphone listening test completed successfully. Detailed characterization, protection circuitry, stereo implementation and PCB development pending.


## 2026-12-06 — Protection Rev 1: Startup Muting, Relay Driver and Timer Reset

### Objective

Develop and independently validate a relay-based headphone protection subsystem for the Revision 2 Class AB amplifier. The design is intended to isolate the HD 600 headphones during startup and provide a common disconnection mechanism for subsequent DC fault detection.

The previous hardware tests recorded startup excursions of approximately 1.88–1.90 Vpp and settling within approximately 120 ms into a nominal 300 Ω load.

### Changes

- Created `headphone-protection-rev1.asc` as a standalone LTspice development schematic.
- Implemented a 39 kΩ / 100 µF RC startup timer with an LMx93 comparator representing the LM393.
- Added a 1 MΩ / 1 MΩ timer voltage divider and a 30 kΩ / 10 kΩ reference divider to keep the comparator inputs within their intended common-mode range during normal powered operation.
- Added a 10 kΩ open-collector output pull-up and a 2N7000 low-side relay driver with a 100 Ω gate resistor and 1 MΩ gate pull-down.
- Initially represented the relay coil with a 576 Ω resistor, then introduced a provisional 500 mH series inductance and a 1N4007 flyback diode.
- Modelled normally open relay contacts using a current-derived behavioural voltage source and a hysteretic voltage-controlled switch.
- Added a second 2N7000 MOSFET with a 100 Ω discharge resistor, 100 Ω gate resistor and 100 kΩ gate pull-down to reset the timing capacitor.
- Introduced a temporary fault pulse and switch to independently force relay disconnection and exercise timer reset.

### Results

#### Startup Timing and Relay Driver

| Parameter | Theoretical / Nominal | Simulated (Approx.) |
|---|---:|---:|
| Supply voltage | 12 V | 12 V |
| Timer charging time constant (unloaded) | 3.9 s | — |
| Comparator reference | 3.0 V | 3.0 V |
| Startup switching time | 2.73 s | 2.7185 s |
| CTRL high with driver connected | ~12 V | 11.88 V |
| Energized coil current | 20.83 mA | 20.7 mA |
| Coil electrical time constant | 0.868 ms | Consistent with waveform |

The comparator and MOSFET driver produced the intended switching response. Introducing the inductance changed the coil current from an approximately instantaneous transition to an exponential rise, while retaining the intended steady-state current.

#### Inductive Switching and Flyback Protection

A temporary forced shutdown was introduced at 3.5 s while the positive supply remained energized.

| Parameter | With Flyback Diode | Without Flyback Diode |
|---|---:|---:|
| Peak simulated drain voltage | ~12.7 V | ~60 V |
| Coil current immediately before shutdown | ~20.7 mA | ~20.7 mA |
| Coil current decay with diode | ~2.7 ms | — |

Removing the diode in simulation produced a substantial drain voltage excursion and ringing. The peak approached the nominal 60 V drain-source rating of the 2N7000, potentially indicating avalanche behaviour in the device model. The result demonstrates the importance of inductive suppression but does not establish actual avalanche energy or hardware reliability.

The diode was restored after testing. Residual ringing may involve model parasitics or numerical integration effects; its physical significance has not been established.

#### Relay Contact and Audio Switching Validation

The relay contact model used a behavioural source proportional to coil current (`V=I(L1)*1000`) and the following switch model:

```spice
.model RELAY_SW SW(Ron=0.1 Roff=1G Vt=10 Vh=5)
```

The assumed pickup and dropout currents were 15 mA and 5 mA respectively. A 2 V peak, 1 kHz source represented the amplifier output, with a 10 Ω isolation resistor and 300 Ω dummy headphone load.

The simulated load remained disconnected until approximately 2.72 s, reproduced the input waveform while the relay was energized, and returned to near zero following the forced shutdown at 3.5 s. The expected connected load amplitude was approximately 1.935 V peak, calculated from the resistive divider.

The coil inductance, contact resistance and pickup/dropout thresholds are provisional modelling assumptions. Mechanical travel, contact bounce and actual relay release times were not modelled.

#### Rapid Capacitor Reset and Fault Recovery

A temporary fault signal was applied using:

```spice
PULSE(0 5 3.5 1u 1u 1 10)
```

Initial reset testing failed because the pulse source negative terminal was floating. The differential control input of the test switch operated correctly, but the discharge MOSFET did not receive a valid ground-referenced gate voltage. Grounding the pulse source resolved the issue.

| Event | Simulated Time (Approx.) |
|---|---:|
| Initial relay activation | 2.72 s |
| Fault assertion | 3.50 s |
| Timing capacitor discharge | Within approximately 50 ms |
| Fault clearance | 4.50 s |
| Relay reactivation | 7.21 s |
| Restart delay | 2.71 s |

The nominal discharge time constant is 10 ms, excluding MOSFET resistance and the existing charging path. The timer restarted following the fault rather than permitting immediate reconnection.

### Analysis

The protection architecture separates timing, switching and fault response from the audio amplification circuitry. The relay contacts are intended to be installed after the existing 10 Ω isolation resistor and outside the global feedback loop. A future stereo implementation can share one DPDT relay, timer and driver while independently monitoring each amplifier output.

The startup delay provides substantial margin relative to the previously observed amplifier settling time. The forced shutdown and reset tests establish the intended response to an externally supplied fault signal but do not demonstrate automatic shutdown detection or reset during loss of the protection supply.

Dedicated rail monitoring was deferred pending integrated power-cycling tests. A relay powered by the positive rail will eventually release on power loss, but whether it disconnects before the amplifier produces a shutdown transient remains unverified.

### Outcome

The startup muting, relay driver, inductive suppression and externally triggered reset subsystems have been functionally demonstrated in LTspice.

### Next Steps

- Interface the bipolar DC detector with the relay inhibit and active-high RESET nodes.
- Select a physical signal relay and verify coil requirements, contact ratings and release timing.
- Validate actual supply collapse, rapid power cycling and unequal rail sequencing; add shutdown or rail monitoring if required.
- Verify discharge MOSFET current and gate drive under worst-case conditions.

**Status:** Startup protection and externally triggered fault recovery validated in simulation. Automatic fault interface and hardware implementation pending.

---

## 2026-12-06 — Protection Rev 1: Bipolar DC Fault Detection and Threshold Optimization

### Objective

Develop an analog DC fault detector capable of identifying sustained positive and negative amplifier output offsets without interrupting normal audio playback. Optimize the nominal detection threshold for the intended 300 Ω headphone load and characterize response to sudden faults.

### Changes

- Initially implemented a 100 kΩ / 10 µF low-pass filter with a nominal cutoff frequency of 0.159 Hz.
- Verified extraction of zero, positive and negative DC offsets from a 20 Hz sinusoidal signal.
- Moved the detector into `dc-detection-dev.asc` to reduce simulation overhead from the relay and switching circuitry.
- Replaced the initial filter with a combined low-pass and resistive level-shifting network.
- Implemented a bipolar window comparator using two LMx93 comparator models with shared open-collector outputs and a 10 kΩ pull-up.
- Generated comparator thresholds from the same 12 V supply as the level-shifting network.
- Corrected reversed input connections on the lower-limit comparator following initial negative-fault and normal-audio tests.
- Evaluated continuous low-frequency signals, delayed bass onset and short bass bursts.
- Increased the nominal amplifier-referred fault threshold from ±100 mV to ±200 mV following false triggering at high audio amplitudes.
- Characterized dynamic fault response using a stepped behavioural voltage source and automated LTspice transient measurements.

### Results

#### DC Extraction and Level Shifting

The original 100 kΩ / 10 µF filter produced approximately ±16 mV of residual steady-state ripple for a 2 V peak, 20 Hz signal. Applied DC offsets of ±1 V were retained at the filter output.

The revised network uses 30 kΩ from VAMP to VDC, 30 kΩ from the positive supply to VDC, 15 kΩ from VDC to ground and a 100 µF capacitor from VDC to ground.

Under nominal 12 V supply conditions, the steady-state relationship is:

`VDC = 3 V + 0.25 × VAMP_DC`

| Parameter | Nominal Value |
|---|---:|
| Equivalent filter resistance | 7.5 kΩ |
| Filter time constant | 750 ms |
| Cutoff frequency | 0.212 Hz |
| Zero-offset operating point | 3.0 V |
| DC scaling factor | 0.25 V/V |

| Applied DC Offset | Simulated Mean VDC | Approximate Residual Ripple |
|---|---:|---:|
| −1 V | 2.750 V | ±5.3 mV |
| 0 V | 3.000 V | ±5.3 mV |
| +1 V | 3.250 V | ±5.3 mV |

The level shift permits bipolar output monitoring using comparators operated from +12 V and ground. Initial tests used a constant supply; input behaviour during supply collapse remains unverified.

#### Window Comparator Validation

The initial comparator window was 2.975–3.025 V, equivalent to an amplifier-referred DC threshold of ±100 mV.

The upper comparator compares VHIGH at its non-inverting input against VDC at its inverting input. The lower comparator compares VDC at its non-inverting input against VLOW at its inverting input. Both open-collector outputs share the DC_OK node.

Initial testing identified reversed lower-comparator inputs. Following correction, the detector produced a high output during normal audio and a low output for both positive and negative 1 V offsets.

Dynamic ±1 V fault tests at the initial threshold produced visually estimated detection delays of approximately 68 ms and 85 ms for positive and negative faults respectively.

#### Bass Immunity and Threshold Optimization

| Test Signal | Initial ±100 mV Threshold | Revised ±200 mV Threshold |
|---|---|---|
| 2 V peak, 20 Hz | No visible false triggering | Not separately repeated |
| 5 V peak, 20 Hz | Brief initial false triggering | Not separately repeated |
| 7.07 V peak, 20 Hz | Initial false triggering for ~0.8 s | No visible false triggering |
| 9 V peak, 20 Hz | Initial false triggering for ~2.1 s | No visible false triggering |
| 7.07 V peak, 10 Hz | Continuous false triggering | Initial false triggering for ~0.75 s |
| 7.07 V peak, delayed 20 Hz onset | Not tested | No visible false triggering |
| 7.07 V peak, 250 ms, 20 Hz burst | Not tested | No visible false triggering |

Durations were estimated visually from the submitted transient plots. The delayed onset and burst began at 2 s following silence.

The wider window was selected as a provisional compromise between fault sensitivity and immunity to large low-frequency audio signals. At a nominal 300 Ω load, a sustained 200 mV DC voltage corresponds to approximately 0.133 mW of resistive dissipation; this calculation does not establish a safe DC exposure rating for the actual headphones.

#### Dynamic Fault Response — Revised Threshold

The following behavioural source applied a DC step at 2 s while retaining a 2 V peak, 20 Hz audio signal:

```spice
V=2*sin(2*pi*20*time)+if(time>2,{Vfault},0)
```

```spice
.step param Vfault list -12 -5 -1 1 5 12
.tran 0 3 0 100u
.meas tran Ttrip WHEN V(dc_ok)=6 FALL=1 TD=2
.meas tran Tdelay PARAM Ttrip-2
```

| Applied DC Fault | Measured Trip Time (s) | Simulated Detection Delay | Ideal Calculated Delay |
|---|---:|---:|---:|
| −12 V | 2.012811 | 12.81 ms | 12.61 ms |
| −5 V | 2.032777 | 32.78 ms | 30.62 ms |
| −1 V | 2.149564 | 149.56 ms | 167.36 ms |
| +1 V | 2.163841 | 163.84 ms | 167.36 ms |
| +5 V | 2.027434 | 27.43 ms | 30.62 ms |
| +12 V | 2.012564 | 12.56 ms | 12.61 ms |

The ideal calculation assumes a pure DC step, nominal components and a 750 ms filter time constant. Residual audio ripple and comparator model behaviour can account for differences in detection timing.

Nominal rail-level DC faults were detected within approximately 13 ms under the tested conditions. These measurements end at the DC_OK transition through 6 V and exclude fault-interface propagation, coil discharge and mechanical relay release. The ideal test source can exceed the physical amplifier rails when audio is superimposed on a ±12 V offset; the test is a detector stimulus rather than a model of a specific amplifier failure.

#### Provisional Component Configuration

| Component / Function | Value |
|---|---|
| R2 — audio sensing resistor | 30 kΩ |
| R4 — positive level-shift resistor | 30 kΩ |
| R5 — ground level-shift resistor | 15 kΩ |
| C1 — detection filter capacitor | 100 µF |
| R6 — upper reference resistor | 35.8 kΩ |
| R7 — reference window resistor | 400 Ω |
| R8 — lower reference resistor | 11.8 kΩ |
| R9 — DC_OK pull-up | 10 kΩ |
| U1, U2 | LMx93 (LM393 equivalent model) |
| Supply | +12 V DC |
| VHIGH / VLOW | 3.050 V / 2.950 V |
| Nominal amplifier-referred DC threshold | ±200 mV |

Component identifiers refer to the standalone DC detection schematic and may change during integration.

### Analysis

The combined filtering and level-shifting network successfully attenuated the tested audio signals while preserving the DC component in a range suitable for a single-supply window comparator. Widening the detection threshold resolved the observed 20 Hz false triggering at the tested amplitudes. High-amplitude 10 Hz onset remains a limitation.

The narrow comparator-level window of ±50 mV requires evaluation of resistor ratio tolerances, comparator offset and input bias current, capacitor leakage and capacitance variation. In particular, leakage through the 100 µF capacitor may shift the nominal detection voltage. Hysteresis or other measures may be required to prevent chatter near the detection boundaries.

The current DC_OK output is active-low on fault. The intended integration will permit the open-collector detector outputs to inhibit the shared relay control and generate an active-high timer reset. This interface has not yet been implemented or tested.

### Outcome

Independent startup protection and bipolar DC detection subsystems have both achieved nominal simulation proof of concept. A ±200 mV amplifier-referred detection threshold has been provisionally selected for integration.

### Next Steps

- Implement the automatic fault interface connecting DC_OK to relay inhibition and timer reset.
- Evaluate component tolerances, capacitor leakage, comparator offset and threshold hysteresis.
- Retest fault onset, sustained faults and fault clearance with the integrated protection circuit.
- Verify power-on, power-off, brief power interruptions and asymmetric rail collapse; reconsider dedicated shutdown detection if needed.
- Integrate protection with the actual Class AB amplifier and repeat audio stability and transient tests.
- Extend DC detection independently to both stereo channels while sharing one relay and startup timer.
- Select hardware components and validate the complete protection circuit into dummy loads before connecting headphones.

**Status:** Nominal standalone protection subsystems validated in LTspice. Automatic fault interface, integrated power-cycling validation, component tolerance characterization and physical implementation pending.