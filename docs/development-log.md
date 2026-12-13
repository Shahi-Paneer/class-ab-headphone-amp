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

---

## 2026-12-08 — Protection Integration: Automatic Fault Response and Relay Switching

### Objective

Integrate the independently developed startup muting and bipolar DC fault detection subsystems into a single protection schematic. Replace the externally generated fault pulse with automatic fault detection and characterize the resulting simulated headphone disconnection and recovery behaviour.

### Changes

- Rebuilt the two protection schematics in a common LTspice development schematic (`Draft1.asc` / `Draft1.raw` during testing), retaining separate functional sections for DC sensing, timing, fault logic and relay control.
- Resolved missing LMx93 symbol references after copying components by adding the parent `simulation/` directory to the LTspice symbol search path. The schematic references `model\LMx93`, while the model and custom symbol reside in `simulation/model/`.
- Recreated the 30 kΩ / 30 kΩ / 15 kΩ level-shifting network and 100 µF DC filter, along with the two LMx93 window comparators and shared 10 kΩ pull-up at DC_OK.
- Recreated the 39 kΩ / 100 µF startup timer, 1 MΩ / 1 MΩ sense divider, 30 kΩ / 10 kΩ reference divider and third LMx93 comparator. Corrected an initial wiring error in which the reference divider was fed by VTIMER rather than the positive supply.
- Added M1 (2N7000) to discharge the timing capacitor through 100 Ω, with a 100 Ω gate resistor and 100 kΩ gate pull-down. Verified timer reset independently using a temporary pulse source.
- Added M2 (2N7000) to immediately inhibit the timer comparator output (CTRL, labelled CNTRL in the integrated schematic) during a fault, without waiting for VTIMER to discharge.
- Initially generated active-high RESET from DC_OK using a behavioural inverter. Replaced the ideal inverter with M3 (2N7000), a 10 kΩ drain pull-up, 100 Ω gate resistor and 1 MΩ gate pull-down.
- Reintroduced the M4 low-side relay driver, 576 Ω / 500 mH provisional coil model and 1N4007 flyback diode.
- Reintroduced the normally open relay contact model, 10 Ω output isolation resistor and 300 Ω dummy load. The DC sensing branch remains connected directly to VAMP upstream of the contacts, independently of the load switching path.
- Corrected the reference divider from the earlier ±100 mV configuration to the intended nominal ±200 mV configuration.

### Results

#### Automatic Fault Inhibition and Recovery

The initial integrated test used a 2 V peak, 20 Hz sinusoidal source with a temporary −1 V DC offset applied from 8 s to 9 s. The behavioural inverter used during development was:

```spice
V=if(V(DC_OK)<6,5,0)
```

A low DC_OK asserted RESET, activating both the capacitor discharge and relay inhibit MOSFETs. Fault clearance allowed a new timer charging cycle rather than immediate reconnection.

| Parameter | Initial integrated test (approx.) |
|---|---:|
| Initial stable DC_OK assertion | 3.75 s |
| Initial CTRL activation | 6.43 s |
| Fault detection | 8.08 s |
| Stable DC_OK recovery | 10.65 s |
| CTRL reactivation | 13.32 s |
| RESET asserted, MOSFET inverter | 10.9 V |
| Energized relay coil current | 20.7 mA |

These observations were made before correcting the reference divider to the ±200 mV window. Comparator chatter was visible during startup and recovery as residual audio ripple crossed the detection boundary. The relay remained inhibited throughout these settling intervals at the examined time scale.

#### Numerical Convergence

After replacing the behavioural inverter with M3, the transient analysis stalled near 3.4696 s using the normal solver and trapezoidal integration. The error log reported successful operating-point convergence through Gmin stepping, followed by repeated tolerance relaxation at timesteps on the order of 10⁻¹⁴ s during comparator switching.

Changing the integration method resolved the observed stall:

```spice
.options method=gear
```

The physical-component inverter then reproduced the intended fault response and recovery. The apparent CTRL voltage spikes observed in the earlier plot were reduced. Gear integration introduces numerical damping; this result does not independently establish physical stability or eliminate the need to investigate comparator chatter.

#### Relay Contact Integration and Fault Sweep

The relay contact model retained the previous electrical assumptions:

```spice
V=I(L1)*1000
.model RELAY_SW SW(Ron=0.1 Roff=1G Vt=10 Vh=5)
```

The simulated pickup and dropout thresholds are 15 mA and 5 mA. The audio path consists of VAMP, a 10 Ω isolation resistor, the normally open contact and a 300 Ω load. The connected load is expected to receive approximately 96.7% of the source voltage under this resistive model.

An initial integrated fault sweep produced unexpectedly short response times. Reference measurements of approximately 3.02534 V and 2.97534 V confirmed that the older ±100 mV threshold had been carried into the rebuilt schematic. The divider was corrected from 35.9 kΩ / 200 Ω / 11.9 kΩ to 35.8 kΩ / 400 Ω / 11.8 kΩ.

| Parameter | Final nominal simulation |
|---|---:|
| VHIGH at 7 s | 3.050339 V |
| VLOW at 7 s | 2.950339 V |
| Window width | 100.000 mV |
| Amplifier-referred nominal window | ±200 mV |

The final integrated sweep used:

```spice
V=2*sin(2*pi*20*time)+if(time>8,if(time<9,{Vfault},0),0)
.step param Vfault list -12 -5 -1 1 5 12
.meas tran Tdisconnect WHEN I(L1)=5m FALL=1 TD=8
.meas tran Tdelay PARAM Tdisconnect-8
.meas tran Vupper FIND V(VHIGH) AT=7
.meas tran Vlower FIND V(VLOW) AT=7
```

| Applied DC Fault | Initial ±100 mV Window Delay | Corrected ±200 mV Window Delay | Previous Standalone Detector Delay |
|---|---:|---:|---:|
| −12 V | 6.350 ms | 13.786 ms | 12.81 ms |
| −5 V | 18.053 ms | 33.693 ms | 32.78 ms |
| −1 V | 85.953 ms | 149.648 ms | 149.56 ms |
| +1 V | 69.380 ms | 165.341 ms | 163.84 ms |
| +5 V | 15.609 ms | 28.850 ms | 27.43 ms |
| +12 V | 8.280 ms | 13.763 ms | 12.56 ms |

All six corrected-threshold tests crossed the simulated relay dropout threshold. The VLOAD traces showed initial muting, audio transmission after startup, disconnection during sustained faults and delayed recovery. The combined startup delay was approximately 5.8 s in the corrected-window configuration, including detector settling; the RC timer itself retains its approximately 2.7 s nominal delay.

### Analysis

The automatic fault interface has successfully combined DC detection, timer reset and relay inhibition using transistor-based logic. The corrected fault sweep agrees closely with the standalone detector results, although the tests were performed in different configurations and the difference cannot be attributed exclusively to relay coil discharge.

The integrated measurements end at the assumed 5 mA coil dropout threshold and do not include physical relay travel, contact bounce or verified relay release time. The ideal amplifier source can exceed the supply rails during ±12 V fault injection. No actual amplifier fault behaviour or headphone exposure limit is established by these tests.

Comparator chatter, tolerance sensitivity, capacitor leakage and model-dependent switching behaviour remain unresolved. The ±200 mV window is retained provisionally because of the previously observed low-frequency false triggering at the narrower threshold.

### Outcome

The core single-channel protection circuit has achieved integrated nominal LTspice proof of concept, including automatic bipolar DC fault inhibition, capacitor reset, relay contact switching and delayed recovery. No protection hardware has been constructed.

### Next Steps

- Characterize positive-supply collapse and rapid power interruptions.
- Investigate partial supply collapse, independent negative-rail loss and amplifier rail sequencing.
- Evaluate comparator hysteresis and component tolerances.
- Integrate the protection subsystem with the actual Class AB amplifier simulation and subsequently validate in hardware.

**Status:** Integrated core protection simulation completed under nominal fault conditions. Shutdown robustness and hardware implementation pending.

---

## 2026-12-09 — Protection Integration: Shutdown Characterization and Rapid Power Cycling

### Objective

Determine whether the integrated protection circuit disconnects the load during positive-supply collapse and reliably resets its startup timer following brief power interruptions.

### Changes

- Replaced the DC fault injection stimulus with a continuous 2 V peak, 20 Hz sinusoidal source.
- Replaced the constant positive rail with a PWL source to characterize shutdown and restoration.
- Introduced automated coil dropout, pickup, restart-delay and timing-capacitor voltage measurements.
- Added a passive timer discharge branch (D2, 1N4007, and R26, initially 47 Ω) across the 39 kΩ charging resistor after observing incomplete timer reset during short power interruptions. The diode cathode faces VCC.
- Swept the discharge resistance and subsequently retained 47 Ω for development of a dedicated power-good reset function.

### Results

#### Positive-Supply Collapse

The supply was ramped from 12 V to 0 V beginning at 8 s. The simulated amplifier output remained an independent ideal audio source.

```spice
PWL(0 0 10m 12 8 12 {8+Tfall} 0 16 0)
.step param Tfall list 1m 10m 100m 500m 1
```

| Supply Fall Time | Simulated Dropout Delay | Calculated Supply Voltage at Dropout |
|---:|---:|---:|
| 1 ms | 1.121 ms | 0 V |
| 10 ms | 1.284 ms | 10.46 V |
| 100 ms | 2.918 ms | 11.65 V |
| 500 ms | 9.790 ms | 11.77 V |
| 1 s | 17.029 ms | 11.80 V |

The load was disconnected for all five simulated collapse profiles. Slower supply collapse produced dropout while the supply was still near its nominal voltage. A likely contributor is the mismatch between the supply-derived comparator references and the slowly changing DC sensing capacitor voltage; this mechanism was not independently isolated.

The 1 ms supply-collapse test crossed the coil dropout threshold after the supply had already reached zero. These results therefore do not establish that relay contacts open before actual amplifier shutdown transients.

#### Rapid Power Interruption — Initial Configuration

The supply was ramped down over 10 ms, held at zero for Toff and then restored over 10 ms:

```spice
PWL(0 0 10m 12 8 12 8.01 0 {8.01+Toff} 0 {8.02+Toff} 12 16 12)
.step param Toff list 1m 10m 100m 500m 1
.tran 0 16 0 100u
.meas tran Tdisconnect WHEN I(L1)=5m FALL=1 TD=8
.meas tran Tdelay PARAM Tdisconnect-8
.meas tran Tconnect WHEN I(L1)=15m RISE=1 TD=8
.meas tran Trestart PARAM Tconnect-(8.02+Toff)
.meas tran Vresidual FIND V(VTIMER) AT={8.02+Toff}
```

All five cases produced approximately 1.2843 ms dropout delay because the falling supply ramp was identical. The shortest interruption did not meet the intended minimum restart delay of approximately 2.7 s.

| Zero-Voltage Hold | Original Residual VTIMER | Original Restart Delay | Residual With 47 Ω Diode Path | Restart With 47 Ω Diode Path |
|---:|---:|---:|---:|---:|
| 1 ms | 2.180 V | 1.931 s | 1.272 V | 2.277 s |
| 10 ms | 2.183 V | 3.078 s | 0.502 V | 3.078 s |
| 100 ms | 2.123 V | 4.327 s | 0.247 V | 4.327 s |
| 500 ms | 1.886 V | 5.283 s | 0.198 V | 5.283 s |
| 1 s | 1.633 V | 5.585 s | 0.170 V | 5.585 s |

Residual voltages were measured at full supply restoration. Restart delay is measured from full restoration to the first simulated 15 mA coil pickup crossing. The 47 Ω path improved capacitor discharge but did not meet the minimum-delay criterion for the 1 ms hold.

#### Passive Discharge Resistance Optimization

The 1 ms zero-voltage hold was repeated with a stepped discharge resistance.

| Discharge Resistance | Residual VTIMER | Restart Delay |
|---:|---:|---:|
| 10 Ω | 0.551 V | 2.531 s |
| 22 Ω | 0.876 V | 2.419 s |
| 33 Ω | 1.086 V | 2.344 s |
| 47 Ω | 1.272 V | 2.277 s |

Resistance assignments follow the ascending order inferred from the step results and the matching 47 Ω baseline. The original step-value mapping was not printed in the supplied measurement excerpt.

Lower resistance improved discharge but none of the tested values achieved the full intended restart delay. Further reduction would increase discharge current and was not pursued. No hardware discharge-current rating or peak diode current was established. The ideal PWL supply can absorb discharge current; a real supply may not behave equivalently.

### Analysis

The existing circuitry provides encouraging simulated positive-supply dropout behaviour. However, rapid cycling exposes a limitation: the reset MOSFET loses gate drive during supply collapse and the main timing capacitor can retain sufficient charge to shorten the subsequent delay. Longer interruptions allow additional detector settling after restoration, masking the residual timer charge in the measured restart delay.

A passive diode discharge path improves reset but cannot ensure that the main timer begins a fresh cycle. A dedicated power-good function that holds the existing reset circuitry active after the supply recovers was selected instead of further reducing the discharge resistance.

### Outcome

Nominal positive-supply shutdown behaviour was characterized over five fall times. A rapid-cycling restart weakness was identified and partially mitigated using a passive discharge path. The 47 Ω branch remains provisional pending power-good supervisor and hardware validation.

### Next Steps

- Develop an undervoltage detector and approximately 100 ms recovery hold.
- Connect its fault output to the existing open-collector fault bus.
- Repeat rapid power-cycling measurements and verify VTIMER at release.
- Evaluate brownout and negative-rail loss separately.

**Status:** Positive-supply collapse and rapid cycling characterized in simulation. Dedicated recovery hold required for reliable nominal restart timing.

---

## 2026-12-09 — Protection Integration: Power-Good Reset and Supervisor Selection

### Objective

Guarantee a fresh nominal startup delay following brief supply interruptions by holding the existing timer reset and relay inhibit circuitry active after supply restoration. Select a breadboard-compatible dedicated supervisor for subsequent implementation.

### Changes

- Added a labelled VCC net and developed an independent power-good block with an 11 V provisional undervoltage threshold.
- Used a behavioural UV_BAD source, a 150 kΩ / 1 µF recovery network and a voltage-controlled discharge switch with 100 Ω on-resistance.
- Generated PG_FAULT from the undervoltage state and the recovery capacitor voltage, using a 6 V release threshold.
- Added M5 (2N7000), with 100 Ω gate resistance and 100 kΩ gate pull-down, to pull the existing DC_OK node low during a power fault. The shared fault logic drives M1 and M2 through the existing M3 inverter.
- Retained the 47 Ω passive discharge path and repeated the five rapid power interruption tests.
- Evaluated a dedicated supervisor approach in place of the ideal sources. A surface-mount TPS37/TPS3760 approach was considered but not selected because direct through-hole breadboard prototyping is preferred.
- Selected the Texas Instruments TL7700CP (8-pin PDIP) and added a preliminary custom functional SPICE model (`simulation/model/TL7700_functional.lib`). Wiring and standalone validation were deferred at the end of the session.

### Results

#### Behavioural Power-Good Block

The independent power-good logic was represented by:

```spice
V=if(V(VCC)<11,5,0)
.model PG_SW SW(Ron=100 Roff=1G Vt=2.5 Vh=0.1)
V=if(V(UV_BAD)>2.5,5,if(V(PG_DELAY)<6,5,0))
```

The recovery capacitor charges through 150 kΩ and discharges through the controlled switch when undervoltage is present. The nominal charging time constant is 150 ms, and the ideal half-supply crossing occurs after approximately 104 ms. The nominal discharge time constant is approximately 100 µs.

The independent waveforms showed undervoltage detection, rapid recovery-capacitor discharge and delayed PG_FAULT release. Following integration through M5, the following measurements were added:

```spice
.meas tran Tpgclear WHEN V(PG_FAULT)=2.5 FALL=1 TD=8
.meas tran Thold PARAM Tpgclear-(8.02+Toff)
.meas tran Vtimerreset FIND V(VTIMER) AT=Tpgclear
```

| Zero-Voltage Hold | Restart Delay With Diode Only | Restart Delay With Power-Good | VTIMER at Full Restoration | VTIMER at PG_FAULT Release |
|---:|---:|---:|---:|---:|
| 1 ms | 2.277 s | 2.807 s | 1.236 V | 31.458 mV |
| 10 ms | 3.078 s | 3.078 s | 0.486 V | 31.427 mV |
| 100 ms | 4.327 s | 4.327 s | 0.240 V | 31.417 mV |
| 500 ms | 5.283 s | 5.283 s | 0.195 V | 31.415 mV |
| 1 s | 5.585 s | 5.585 s | 0.168 V | 31.414 mV |

| Parameter | Simulation Result |
|---|---:|
| Dropout delay (all five cases) | 1.28435 ms |
| Recovery hold after full supply restoration | 103.090 ms |
| Minimum measured restart delay | 2.80750 s |
| VTIMER at power-good release | 31.414–31.458 mV |
| Nominal VHIGH / VLOW | 3.050339 V / 2.950339 V |

All five tests met the provisional minimum 2.7 s restart-delay criterion. In the 1 ms case the recovery hold allowed the main reset MOSFET to discharge VTIMER before a fresh timing cycle began. The longer interruptions were already constrained by the existing DC detector settling time, so their total restart delays were effectively unchanged.

#### Dedicated Supervisor Selection — TL7700CP

The TL7700CP was selected for its through-hole package, adjustable supply threshold, programmable reset duration and active-low open-collector reset output. The proposed circuit would share the existing DC_OK pull-up after standalone validation, replacing the behavioural UV_BAD/PG_FAULT sources, recovery switch and M5 interface.

| Proposed Component / Parameter | Nominal Value |
|---|---:|
| Upper sensing resistor | 100 kΩ, 1% |
| Lower sensing resistor | 4.75 kΩ, 1% |
| CT capacitor | 1 µF |
| VCC decoupling capacitor | 100 nF |
| Standalone RESET pull-up | 10 kΩ |
| Falling supply threshold (calculated) | 11.03 V |
| Supply hysteresis (calculated) | 250 mV |
| Rising supply threshold (calculated) | 11.28 V |
| Nominal recovery hold (calculated) | 100 ms |

The proposed values are derived from the [TI TL7700 datasheet, SLVS220G](https://www.ti.com/lit/ds/symlink/tl7700.pdf), not measured results. The preliminary custom model approximates the 500 mV sense threshold, 2.5 µA hysteresis current, 15 µA timing-capacitor charge current and open-collector output. It is not a manufacturer macromodel, and its switching resistances and behaviour near or below minimum operating voltage are approximations.

At the end of the session the model had been added to the LTspice development environment. The standalone supervisor had not been wired or simulated, and the existing validated behavioural power-good block had not been replaced. Model accuracy, symbol/netlist pin mapping, threshold hysteresis, timing and reset behaviour during very brief interruptions must be checked before integration.

### Analysis

The idealized power-good implementation resolves the observed nominal rapid restart limitation and permits both DC faults and power faults to share a common inhibition and timer-reset mechanism. Its behavioural voltage sources can operate even when the positive supply is absent, so the results cannot establish equivalent performance from a real supply-powered supervisor.

The selected dedicated supervisor is intended to reduce the component count and improve the practicality of the breadboard implementation. Its open-collector output permits wired fault combination, subject to verification of the output voltage/current and low-supply behaviour. A positive-rail supervisor alone does not establish protection against independent negative-rail failure.

### Outcome

The integrated protection circuit, including the provisional behavioural power-good reset, has passed the nominal bipolar fault, positive-supply collapse and five rapid power-cycling tests described above. The TL7700CP has been selected and a preliminary model added; no TL7700 simulation or physical protection testing has yet been performed.

### Next Steps

- Wire the standalone TL7700 test schematic using the proposed sense divider, CT capacitor, supply bypass and RESET pull-up; label the output PG_OK and timing node PG_CT.
- Verify model and symbol pin mapping and characterize falling/rising thresholds, recovery delay, minimum interruption duration and low-supply output behaviour. Refine the unofficial functional model against the datasheet as required.
- Integrate the supervisor's open-collector RESET output with DC_OK only after standalone validation; retain the behavioural baseline for comparison.
- Repeat integrated bipolar fault, shutdown and rapid power-cycling tests; add brownout, repeated interruptions, and independent negative-rail failure tests. Determine whether separate negative-rail monitoring is required.
- Investigate DC comparator hysteresis, audio immunity, capacitor leakage, component tolerances, temperature sensitivity and startup timing margin.
- Integrate with the actual Class AB amplifier simulation and verify relay disconnection relative to amplifier transients under realistic rail sequencing.
- Select a physical relay and characterize contact timing, coil suppression and discharge current; breadboard and validate the complete protection circuit into dummy loads before connecting headphones.
- Extend independent DC sensing to the second amplifier channel while sharing the timer and relay driver.

**Status:** Nominal integrated protection and behavioural power-good reset validated in LTspice. TL7700CP functional model added; standalone wiring, model validation, integration, worst-case characterization and physical implementation pending.

---

## 2026-12-12 — Protection Rev 2: TL7700 Supervisor Validation and Integration

### Objective

Replace the idealized power-good reset with a dedicated breadboard-compatible supervisor, verify the functional model, and confirm that the existing bipolar DC protection and rapid power-cycling behaviour are preserved.

### Changes

- Verified the TL7700 symbol and model interface (`VCC SENSE CT RESET GND` in SPICE order; not the physical PDIP pin numbering).
- Created `tl7700-dev.asc` with a 100 kΩ / 4.75 kΩ sense divider, 1 µF CT capacitor, 100 nF supply bypass and 10 kΩ RESET pull-up.
- Labelled the standalone output PG_OK to distinguish it from the main circuit's active-high RESET.
- Removed B3, B4, S2, the previous recovery RC network, M5 and its gate resistors from the integrated protection circuit.
- Connected the TL7700 RESET output directly to the shared DC_OK bus, reusing R7 (10 kΩ). Labelled the supervisor sense and timing nodes PG_SENSE and CT_PG.
- Retained the original 39 kΩ / 100 µF main timer for the initial regression tests.

### Results

#### Standalone Brownout Characterization

The positive rail was ramped from zero to 12 V, reduced to 10 V and restored using:

```spice
PWL(0 0 100m 12 500m 12 1.5 10 1.7 10 2.7 12 3.2 12)
.tran 0 3.2 0 10u
```

| Parameter | Nominal target | Simulated result |
|---|---:|---:|
| Falling threshold | 11.026 V | 11.025238 V |
| Rising threshold reference | 11.276 V | Used as measurement reference |
| Recovery hold from rising reference | 100 ms | 100.618 ms |
| Calculated hysteresis using rising reference | 250 mV | 250.762 mV |

PG_OK asserted during undervoltage and released after CT recharged. The rising threshold was supplied to the measurement directive rather than independently measured; the reported hysteresis is therefore not an independent two-threshold characterization.

#### Standalone Rapid Power Cycling

The 12 V rail was interrupted at 8 s with 10 ms falling and rising ramps and zero-voltage holds of 1 ms, 10 ms, 100 ms, 500 ms and 1 s.

| Parameter | Result |
|---|---:|
| Recovery hold (all five cases) | 99.911 ms |
| Minimum CT voltage during interruption | 1.497–1.500 mV |
| Nominal timing cases meeting target | 5/5 |

The custom model uses an idealized 100 Ω CT discharge switch and disables active discharge and reset sinking below 1.8 V. The tested 10 ms supply ramps allow CT discharge before the low-voltage region is reached; faster collapses and actual IC behaviour remain unverified.

#### Integrated Positive-Rail Regression

| Zero-Voltage Hold | Behavioural PG Restart (Dec. 9) | TL7700 Restart |
|---:|---:|---:|
| 1 ms | 2.8075 s | 2.8037 s |
| 10 ms | 3.078 s | 3.0775 s |
| 100 ms | 4.327 s | 4.3271 s |
| 500 ms | 5.283 s | 5.2833 s |
| 1 s | 5.585 s | 5.5846 s |

All five cases met the 2.7 s minimum restart criterion with the original main timer. Coil dropout was approximately 1.28429 ms after collapse began, the supervisor hold was 99.911 ms, and VTIMER at CT release was 31.417–31.480 mV. The residual timer voltage immediately after the shortest interruption was 1.236 V, demonstrating the importance of the recovery hold.

#### Bipolar DC Fault Regression

VCC was held at 12 V after startup. The ideal amplifier source provided a 2 V peak, 20 Hz sine wave with a stepped DC offset applied from 8 to 9 s.

| DC Fault | Coil Dropout Delay | Restart After Fault Removal |
|---:|---:|---:|
| −12 V | 13.787 ms | 5.596 s |
| −5 V | 33.693 ms | 4.941 s |
| −1 V | 149.649 ms | 3.734 s |
| +1 V | 165.341 ms | 3.726 s |
| +5 V | 28.850 ms | 4.929 s |
| +12 V | 13.763 ms | 5.581 s |

All six cases reproduced the previous dropout behaviour to the reported precision. VTIMER was 31.408 mV near the end of each fault. Nominal comparator thresholds remained approximately 3.050339 V and 2.950339 V.

### Analysis

The shared open-collector connection allows the dedicated supervisor model to replace the idealized power-good network without introducing additional MOSFET logic. Nominal positive-rail recovery and bipolar DC fault responses remain consistent with the earlier design. Larger DC faults require additional settling of the 750 ms DC filter before the main timer is released.

The TL7700 model is an unofficial functional approximation, not a manufacturer-qualified electrical model. Its threshold, hysteresis, delay and low-supply characteristics must not be interpreted as guaranteed hardware limits. Relay measurements use the assumed 5 mA dropout and 15 mA pickup crossings, not mechanical contact timing.

### Outcome

Standalone TL7700 validation and initial integrated power-cycle and DC fault regression completed. The dedicated supervisor replaces the previous behavioural block in `headphone-protection-rev2.asc`.

---

## 2026-12-12 — Protection Rev 2: Negative-Rail Monitoring and Shared Recovery Timing

### Objective

Detect independent loss of the negative supply and ensure a fresh startup timer cycle after short interruptions of either supply rail without introducing another dedicated timing IC.

### Changes

- Created `negative-rail-dev.asc` using the remaining LM393 comparator section, an 18 kΩ resistor to VCC, a 28 kΩ resistor to VEE and a nominal 3 V reference.
- Connected the non-inverting comparator input to the reference and the inverting input to NEG_SENSE.
- Added a BAT46 Schottky clamp (anode to ground, cathode to NEG_SENSE) to limit negative input excursions when the positive rail is absent.
- Corrected a reversed voltage-source orientation that initially produced +12 V on VEE.
- Integrated the detector using the existing VREF and open-collector fault bus. The added comparator is U4 in the saved protection schematic.
- Corrected the integrated clamp diode orientation after NEG_SENSE was incorrectly limited to approximately +0.3 V.
- Subsequently moved the negative-rail comparator output from DC_OK to PG_SENSE, permitting the TL7700 to provide a shared recovery hold for both rails.

### Results

#### Standalone Negative-Rail Detection

For the original 18 kΩ / 28 kΩ network, the ideal sense voltage is:

`NEG_SENSE = (28 × VCC + 18 × VEE) / 46`

At VCC = 12 V and VREF = 3 V, the nominal trip threshold is −11 V.

| Parameter | Simulated result |
|---|---:|
| Falling-magnitude rail trip | −10.983051 V |
| Recovery threshold | −10.983053 V |
| Normal sense voltage | 2.602527 V |
| Sense voltage at VEE = 0 V | 7.297741 V |
| Fault output voltage | 139.189 mV |

The initial source-polarity error produced a sense voltage of 11.993 V and no valid fault crossings. Correcting the source polarity restored the intended operation.

#### Standalone Asymmetric Supply Clamp

The positive rail was collapsed to zero for 490 ms while VEE remained at −12 V.

| Parameter | BAT46 nominal result |
|---|---:|
| Minimum NEG_SENSE | −286.137 mV |
| Peak clamp current | 402.455 µA |
| NEG_OK following restoration | 12.000 V |

The initial clamp met the provisional −300 mV input limit with only 13.86 mV of nominal margin. Its temperature dependence was investigated later in the session.

#### Independent Negative-Rail Rapid Cycling

Both rails were initially energized, with VCC remaining at 12 V while VEE underwent 10 ms fall/rise transitions and five zero-voltage holds. Initial integration with the output directly connected to DC_OK detected all five faults but failed the minimum restart criterion for the two shortest interruptions.

| Zero-Voltage Hold | Direct DC_OK Restart | Shared TL7700 Restart |
|---:|---:|---:|
| 1 ms | 2.263081 s | 2.803464 s |
| 10 ms | 2.527295 s | 2.803477 s |
| 100 ms | 2.703551 s | 2.803487 s |
| 500 ms | 2.703577 s | 2.803487 s |
| 1 s | 2.703577 s | 2.803487 s |

Routing the negative-rail comparator output to PG_SENSE restored the minimum restart time without adding components.

| Parameter | Shared supervisor result |
|---|---:|
| Negative-rail fault detection (from start of ramp) | 0.849 ms |
| Coil dropout (from start of ramp) | 1.951 ms |
| Normal PG_SENSE | 544.151 mV |
| Fault PG_SENSE | 59.752 mV |
| Recovery hold (relative to nominal negative-rail release reference) | 99.911 ms |
| VTIMER at supervisor CT release | 31.408–31.480 mV |
| Restart delay variation over five cases | Approximately 23.3 µs |

#### Final Nominal Rail-Loss Regression

A nested sweep repeated independent positive-rail and simultaneous dual-rail loss using the same five interruption durations.

```spice
.step param Toff list 1m 10m 100m 500m 1
.step param Both list 0 1
```

| Zero-Voltage Hold | Positive Rail Only Restart | Both Rails Restart |
|---:|---:|---:|
| 1 ms | 2.803709 s | 2.803709 s |
| 10 ms | 3.077529 s | 3.077529 s |
| 100 ms | 4.327080 s | 4.327080 s |
| 500 ms | 5.283267 s | 5.283267 s |
| 1 s | 5.584555 s | 5.584555 s |

All ten cases met the provisional 2.7 s minimum. The coil dropout delay was approximately 1.2843 ms. Independent positive-rail collapse produced a −286.137 mV minimum clamp voltage; simultaneous collapse produced a minimum of approximately 6 µV. PG_SENSE returned to 544.151 mV in normal operation.

### Analysis

The dedicated supervisor now combines positive-rail sensing and the open-collector negative-rail fault indication at PG_SENSE. The 100 ms recovery hold provides sufficient nominal time for the main timer capacitor to reset even after very short rail interruptions. The two DC window comparators remain connected directly to DC_OK.

The negative-rail threshold is dependent on the positive supply because both its level-shift network and reference are derived from VCC. Nominal independent/simultaneous collapse tests do not establish every possible combination of partial rail voltages. The comparator also lacks deliberate hysteresis.

### Outcome

All 15 nominal independent and simultaneous rail interruption cases met the restart requirement with the shared supervisor and original timer. Component tolerances and clamp characteristics required additional investigation before design freeze.

---

## 2026-12-12 — Protection Rev 2: Timer Tolerance, Temperature and Clamp Optimization

### Objective

Improve restart-delay margin against timing capacitor tolerance and characterize the negative-rail clamp and detection threshold across representative temperatures.

### Changes

- Stepped the main timing capacitor through 80 µF, 100 µF and 120 µF, representing a nominal 100 µF capacitor with ±20% variation.
- Stepped temperature through 0°C, 25°C and 70°C during a 1 ms positive-rail interruption with the negative rail maintained at −12 V.
- Increased R8 from 39 kΩ to 56 kΩ after the low-capacitance cases failed the restart requirement.
- Replaced BAT46 with BAT43 after the cold clamp exceeded the provisional −300 mV input limit.
- Characterized BAT43 reverse leakage and negative-rail trip drift in `negative-rail-dev.asc`.
- Reduced both negative-rail sensing resistances by a factor of five, retaining their ratio.
- Updated the integrated circuit to R30 = 3.6 kΩ (VCC to NEG_SENSE) and R29 = 5.6 kΩ (NEG_SENSE to VEE). D3 remains BAT43.

### Results

#### Main Timer and Initial Clamp Sweep

```spice
.step param Ctimer list 80u 100u 120u
.step temp list 0 25 70
```

| Temperature | 39 kΩ / 80 µF | 39 kΩ / 100 µF | 39 kΩ / 120 µF | BAT46 Minimum Clamp |
|---:|---:|---:|---:|---:|
| 0°C | 2.263045 s | 2.803678 s | 3.344184 s | −366.124 mV |
| 25°C | 2.263067 s | 2.803706 s | 3.344217 s | −292.073 mV |
| 70°C | 2.263215 s | 2.803888 s | 3.344430 s | −159.711 mV |

The 80 µF cases failed the minimum 2.7 s restart criterion. The BAT46 model exceeded the input limit at 0°C.

After increasing R8 and replacing the diode (still using the original sensing resistor values):

| Temperature | 56 kΩ / 80 µF | 56 kΩ / 100 µF | 56 kΩ / 120 µF | BAT43 Minimum Clamp |
|---:|---:|---:|---:|---:|
| 0°C | 3.221066 s | 4.001198 s | 4.781171 s | −205.356 mV |
| 25°C | 3.221104 s | 4.001246 s | 4.781228 s | −156.848 mV |
| 70°C | 3.221383 s | 4.001591 s | 4.781637 s | −71.784 mV |

All nine timing cases passed, with a minimum measured restart of 3.221 s (approximately 19.3% above the provisional minimum). VTIMER at supervisor release was approximately 21.86–22.34 mV. Coil dropout ranged from 1.276 to 1.297 ms.

The nominal restart delay after this type of rapid interruption increased to approximately 4.0 s, including the 100 ms supervisor hold. Initial cold-start timing can also include DC filter settling; it is not simply the main RC delay.

#### BAT43 Leakage and Divider Optimization

The initial BAT43 substitution produced a substantial change in NEG_SENSE at 70°C despite improving the forward clamp. A standalone sweep from −12 V to −8 V and back was used to quantify the threshold.

| Temperature | BAT43 Reverse Leakage Magnitude | Trip (18k / 28k) | Trip (3.6k / 5.6k) |
|---:|---:|---:|---:|
| 0°C | 0.102 µA | −10.997001 V | −10.998833 V |
| 25°C | 1.249 µA | −10.964959 V | −10.992484 V |
| 70°C | 46.721 µA | −9.691897 V | −10.737996 V |

The original divider has a Thévenin resistance of approximately 10.96 kΩ. At 70°C the simulated leakage produces approximately 512 mV of sense error. Reducing the impedance to approximately 2.19 kΩ reduces the error by a factor of five without changing the ideal −11 V threshold.

The divider's nominal rail-to-rail current increases from approximately 0.522 mA to 2.609 mA, and its total resistor dissipation increases from approximately 12.5 mW to 62.6 mW.

A combined standalone threshold and asymmetric supply-loss test was then performed:

| Temperature | Normal NEG_SENSE | Minimum Clamp | Peak Clamp Current |
|---:|---:|---:|---:|
| 0°C | 2.608560 V | −245.635 mV | 2.030761 mA |
| 25°C | 2.606046 V | −200.677 mV | 2.051278 mA |
| 70°C | 2.506404 V | −119.610 mV | 2.088272 mA |

The revised network meets the provisional −11 V ±300 mV threshold and preferred −250 mV clamp target across the three nominal model temperatures. Release thresholds differed from trip thresholds by only a few microvolts in simulation, indicating effectively no deliberate comparator hysteresis.

The BAT43 simulation uses the following locally defined model:

```spice
.model BAT43 D(IS=1.5u RS=0.45 N=1.05 BV=30 IBV=100u CJO=7p VJ=0.4 M=0.5 EG=0.69 XTI=2)
```

This parameter set is not a guaranteed manufacturer worst-case model. Physical forward voltage at approximately 2 mA, reverse leakage over temperature and input protection during supply sequencing require verification. The simulated cold-clamp margin relative to −300 mV is 54.4 mV, not a guaranteed hardware margin. In particular, actual BAT43 forward voltage may exceed the model prediction.

### Outcome

R8 = 56 kΩ, R30 = 3.6 kΩ, R29 = 5.6 kΩ and D3 = BAT43 were retained as provisional component values. The capacitor/temperature sweep was performed before the final divider change; a complete combined tolerance regression of the finalized design has not been performed.

---

## 2026-12-12 — Protection Rev 2: Brownout and Supply-Sag Characterization

### Objective

Verify disconnection and delayed recovery during partial supply failure, identify interactions between the DC detector and moving supply references, and establish the nominal supply-sag immunity of the revised circuit.

### Changes

- Applied gradual brownouts to the positive rail, negative rail and both rails simultaneously, reducing affected rail magnitude from 12 V to 10.5 V over one second.
- Held the brownout for one second and restored the rails over one second.
- Repeated each case at 0°C, 25°C and 70°C with a 2 V peak, 20 Hz ideal audio source and the revised protection values.
- Added diagnostic measurements of VDC, VHIGH, VLOW, PG_SENSE and CT_PG at the falling DC_OK crossing.
- Subsequently tested abrupt 50–500 mV positive-rail sags at nominal temperature.

### Results

#### Integrated Brownout Tests with Ideal Audio Source

| Temperature | Negative-Rail Trip | Positive-Rail Trip | Negative-Only Restart | Positive/Both Restart |
|---:|---:|---:|---:|---:|
| 0°C | −10.998 V | 11.765 V | 3.334 s | 4.953 s |
| 25°C | −10.992 V | 11.765 V | 3.330 s | 4.953 s |
| 70°C | −10.740 V | 11.765 V | 3.164 s | 4.954 s |

The trip voltages correspond to DC_OK crossing 6 V, not necessarily the supervisor's own sense threshold. All nine cases crossed the coil dropout threshold, remained de-energized during the examined sustained-fault interval and recovered after supply restoration. Maximum coil current during that interval was approximately 15.15 nA.

The positive rail triggered disconnection earlier than the TL7700's nominal 11.026 V threshold. Diagnostic measurements at 25°C identified the cause:

| Parameter at DC_OK Falling Crossing | Negative Rail Only | Positive Rail Only |
|---|---:|---:|
| VCC | 12.000 V | 11.765318 V |
| VDC | 3.005288 V | 2.990956 V |
| VHIGH | 3.050370 V | 2.990849 V |
| VLOW | 2.950369 V | 2.892802 V |
| PG_SENSE | 488.819 mV | 533.509 mV |
| CT_PG | ~1.600 V | ~1.600 V |

For the positive-rail case VDC exceeded VHIGH by approximately 107 µV, while PG_SENSE remained above the nominal falling threshold. This identifies the upper DC window comparator as the likely initiating fault: the supply-referenced window moves faster than the 750 ms DC filter can settle. For the negative-only case, the sense node crossed the supervisor threshold while VDC remained within the window.

#### Positive-Supply Sag Immunity

A 500 ms positive-rail sag with 10 ms fall and rise transitions was introduced after the relay had energized. VEE remained nominal and the original ideal audio stimulus was retained.

| Supply Sag | Minimum DC_OK | Minimum Coil Current | Result |
|---:|---:|---:|---|
| 50 mV | 11.832 V | 20.667 mA | Remained connected |
| 100 mV | 11.782 V | 20.580 mA | Remained connected |
| 200 mV | 0.139 V | ~0 mA | Muted |
| 300 mV | 0.139 V | ~0 mA | Muted |
| 500 mV | 0.138 V | ~0 mA | Muted |

Normal coil current was 20.753 mA. The tested nuisance-muting boundary lies between 100 and 200 mV for this waveform; it is not a universal sag threshold.

### Analysis

The early DC window response during supply droop is conservative for the tested faults, but may interrupt normal listening if the physical supply sags sufficiently. Reference/filter modifications were deferred until actual supply ripple and transient response can be measured. No comparator hysteresis was added in this session.

### Outcome

The standalone protection circuit was provisionally frozen for amplifier integration and eventual physical prototyping. Nuisance muting, threshold tracking, semiconductor tolerances and actual relay behaviour remain documented limitations.

---

## 2026-12-12 — Rev 2: Integrated Amplifier and Protection Validation

### Objective

Combine the actual Class AB amplifier with the revised protection circuit and establish normal powered operation and response to partial supply failure before physical component procurement.

### Changes

- Created `headphone-amplifier-integrated-rev2.asc` from `amplifier-rev2.asc` and `headphone-protection-rev2.asc`, preserving both standalone development schematics.
- Removed the ideal amplifier stimulus from the protection circuit and the separate amplifier supply sources.
- Connected the amplifier and protection blocks to common VCC, VEE and ground.
- Renumbered amplifier passive components and op-amp into the 100 series to avoid duplicate identifiers.
- Connected VAMP upstream of the 10 Ω output isolation resistor (R113) and relay, retaining global feedback at VAMP.
- Removed the duplicate isolation resistor and placed the 300 Ω / 1 nF parallel dummy load downstream of the relay contacts.
- Retained the existing amplifier bias network, device models and latest protection values.

### Results

#### Initial Power-Sequencing Convergence Failure

The initial transient test attempted to start both supplies at zero and ramp them to ±12 V over 10 ms. Direct Newton iteration, Gmin stepping and source stepping failed to establish an initial operating point. A subsequent `uic` attempt bypassed the DC solution but produced repeated tolerance-relaxation warnings at timesteps on the order of 10⁻¹⁸ to 10⁻¹⁶ s.

Inspection of `NE5532.sub` identified a model derived from an NE5534 macromodel with fixed internal output-clamp references:

```spice
DC    5 53 DX
DE   54  5 DX
VC    3 53 DC 2.700
VE   54  4 DC 2.700
```

With ±12 V rails, the internal clamp reference nodes are nominally +9.3 V and −9.3 V. When both rails collapse to zero, the reference nodes become −2.7 V and +2.7 V, allowing opposing diodes to conduct through ideal internal voltage sources. This is a plausible cause of the convergence problem, but was not independently isolated. The model was not modified merely to force a transient solution.

An initially repeated error log was identified as stale because it still referenced the previous `.tran ... uic` run and its original start time. The simulation was subsequently stopped and reconfigured for a powered operating-point analysis.

#### Powered DC Operating Point

Test conditions: constant ±12 V supplies, 25°C, zero input, Rtrim = 200 Ω and Cload = 1 nF.

| Parameter | Integrated result |
|---|---:|
| VAMP DC offset | 32.3825 µV |
| VLOAD DC offset | 31.3278 µV |
| NPN emitter current (R101) | 4.70100 mA |
| PNP emitter current (R102) | 4.80066 mA |
| Mean emitter current | 4.75083 mA |
| Bias voltage (B_NPN − B_PNP) | 1.722563 V |
| DC_OK | 11.8811 V |
| RESET | 2.64783 mV |
| VTIMER | 11.6731 V |
| PG_SENSE | 544.151 mV |
| NEG_SENSE | 2.60605 V |
| VDC | 3.00031 V |
| Relay coil current | 20.7537 mA |
| Positive rail current magnitude | 40.0145 mA |
| Negative rail current magnitude | 16.1857 mA |
| Calculated total idle power | 674.4 mW |

The operating point converged and the protection circuit was in its normal enabled state. The approximately 0.1 mA emitter current imbalance is consistent with the small DC loading of the amplifier by the protection sensing network. Supply current asymmetry is expected because the relay and protection circuitry are powered from the positive supply.

#### Normal Audio Amplification

A 1 kHz, 0.5 V peak sinusoidal input was applied using constant ±12 V rails and the normal DC operating point. The simulation ran for 50 ms with a 1 µs maximum timestep; measurements were taken over the final 20 ms.

```spice
SINE(0 0.5 1k)
.tran 0 50m 0 1u
.meas tran Vin_pp PP V(VIN) FROM 30m TO 50m
.meas tran Vamp_pp PP V(VAMP) FROM 30m TO 50m
.meas tran Vload_pp PP V(VLOAD) FROM 30m TO 50m
.meas tran Gain PARAM Vload_pp/Vin_pp
.meas tran Vload_dc AVG V(VLOAD) FROM 30m TO 50m
.meas tran Irelay_min MIN I(L1) FROM 30m TO 50m
.meas tran Vbus_min MIN V(DC_OK) FROM 30m TO 50m
```

| Parameter | Simulated result |
|---|---:|
| Input voltage | 0.999996 Vpp |
| Amplifier output | 1.999924 Vpp |
| Load output | 1.934786 Vpp |
| Intrinsic amplifier gain | 1.99993 V/V |
| Loaded gain | 1.93479 V/V |
| Average load output voltage | 31.00 µV |
| Minimum coil current | 20.75368 mA |
| Minimum DC_OK | 11.881077 V |

The loaded gain agrees with the resistive estimate of `2 × 300 / (300 + 10 + 0.1) = 1.93486 V/V`, where 0.1 Ω is the assumed relay contact resistance. No visible clipping, sustained oscillation or unintended relay activation was observed at this signal level. This test starts with the relay energized and does not validate startup muting or full-bandwidth stability.

#### Integrated Partial Brownout Tests

The amplifier input was returned to 0 V. The affected supply rail(s) were reduced from 12 V to 10.5 V magnitude between 2 and 3 s, held until 4 s and restored by 5 s.

```spice
.tran 0 12 0 10u
.step param Mode list 0 1 2
.meas tran Tdisconnect WHEN I(L1)=5m FALL=1 TD=2
.meas tran Tconnect WHEN I(L1)=15m RISE=1 TD=4
.meas tran Trestart PARAM Tconnect-5
.meas tran Vamp_peak MAX abs(V(VAMP)) FROM 2 TO 5
.meas tran Vload_peak MAX abs(V(VLOAD)) FROM 2 TO 5
.meas tran Vdc_min MIN V(VDC) FROM 2 TO 5
.meas tran Vdc_max MAX V(VDC) FROM 2 TO 5
.meas tran Irelay_fault MAX I(L1) FROM 3.2 TO 3.9
```

| Parameter | Negative Rail Only | Positive Rail Only | Both Rails |
|---|---:|---:|---:|
| Coil dropout time (absolute) | 2.673264 s | 2.145976 s | 2.145976 s |
| Coil pickup time (absolute) | 8.330230 s | 9.908441 s | 9.908425 s |
| Restart after full restoration | 3.330230 s | 4.908441 s | 4.908425 s |
| Peak absolute VAMP | 65.231 µV | 32.383 µV | 32.535 µV |
| Peak absolute VLOAD | 52.710 µV | 31.328 µV | 31.328 µV |
| Minimum VDC | 3.000308 V | 2.675019 V | 2.675026 V |
| Maximum coil current during sustained fault | 0.317 nA | 0.305 nA | 0.305 nA |

All three cases exhibited disconnection, a de-energized sustained-fault interval and delayed reconnection. The maximum load excursion remained in the microvolt range within the tested model and zero-input conditions.

The 10 µs maximum timestep required at least 3.6 million steps across the three 12 s runs, excluding smaller adaptive timesteps. Future slow envelope tests may use a coarser maximum timestep where measurement accuracy permits, with targeted finer-resolution runs for switching transients.

### Analysis

The integrated circuit demonstrates normal powered operation and expected loaded gain without compromising the amplifier's nominal DC bias or relay state. Partial brownout protection operates correctly in the tested voltage range. The microvolt output excursions are model-dependent results for slow, partial brownouts at zero input; they do not establish the magnitude of actual shutdown transients, particularly when one or both rails collapse completely.

The physical relay is not yet selected. The simulated current-derived switch does not account for mechanical travel, contact bounce, release delay under diode suppression or contact performance at low audio signal levels. The actual DC detector input voltages during full asymmetric amplifier failure also remain unverified. Independent stereo DC detection is not yet implemented.

### Outcome

The integrated single-channel amplifier and protection architecture has reached a provisional simulation design freeze for component procurement and physical prototype development. Fully powered DC and AC operation and partial brownout response have been validated in LTspice. Complete startup/shutdown simulation remains unresolved due to convergence limitations, and the protection circuit has not yet been constructed physically.

### Next Steps

- Commit the standalone supervisor, negative-rail detector, updated protection schematic, integrated amplifier schematic, component models and revised documentation.
- Prepare a breadboard-compatible BOM, select a physical normally open signal relay and confirm actual coil current, pickup/dropout specifications, release time and contact ratings.
- Verify the physical TL7700 pinout, reset thresholds, timing tolerances and low-voltage output behaviour against its datasheet.
- Qualify the BAT43 clamp forward voltage and reverse leakage, or revise the protection network if hardware margins are insufficient.
- Assemble the protection circuit independently using current-limited supplies and dummy loads. Verify timer, fault thresholds, reset currents, relay switching and asymmetric supply sequencing before attaching the actual amplifier.
- Integrate with the physical single-channel amplifier and capture VAMP, VLOAD and relay contact timing during startup, shutdown, rapid cycling, DC faults and rail loss. Verify detector input limits during these tests.
- Evaluate nuisance muting with measured supply ripple and load transients; address comparator hysteresis, resistor/capacitor tolerances and partial rail-voltage corners as required.
- Reconcile the physical amplifier's as-built component values and finish quantitative performance characterization.
- Extend independent DC monitoring to both amplifier channels, validate stereo operation and proceed to KiCad PCB development after successful dummy-load protection tests.

**Status:** Rev 2 functional single-channel hardware amplifier; provisionally frozen single-channel integrated amplifier/protection simulation. Next milestone: BOM, procurement and physical protection prototype. Headphones should not be connected for unrestricted operation until hardware protection has been validated.