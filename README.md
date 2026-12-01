# Wearable Heart Monitor: Real-Time Arrhythmia Detection

Electronics group project (2026-2027): design of the acquisition and processing chain of a portable ECG monitor able to detect arrhythmias in real time.

> **Status: work in progress.** Schematics, simulation results, source code and the final report will be published after the submission deadline.

## Goal

Capture a very small electrical signal from the heart (a few millivolts) buried in ambient noise, then amplify it, filter it, sample it, digitize it and feed it to a processor. The processor runs a lightweight algorithm that computes **heart rate variability** (standard deviation of the time between beats) without overloading the CPU.

The project covers how analog electronics, digital electronics and embedded computing work together in a real system.

## What is measured

Only the **time between two heartbeats** matters, not the shape of the ECG waveform.

- A beat is detected when the signal crosses a threshold.
- A minimum delay of 100 ms between two detections avoids counting the same beat twice.
- Heart rate range: **30 to 300 bpm** (0.5 Hz to 5 Hz).
- Sampling frequency: **1 kHz**, which gives a 1 ms time resolution on beat-to-beat intervals.
- Resolution: **16 bits** (65,536 levels).

## Signal chain

```
Electrodes -> Signal conditioning -> Sample & hold -> SAR ADC -> Interface -> Processor / Algorithm
```

The two skin electrodes see a common body voltage V0 plus the useful differential signal. Noise to remove:

- **Low frequency:** offsets, drifts (close to DC)
- **High frequency:** ambient lighting (above 100 Hz)
- **Common mode:** body voltage and 50 Hz mains interference

## Modules

| # | Module | Tool | Status |
|---|---|---|---|
| A | Op-amp characterization (LT1356): output current limit, input bias currents, slew rate, gain-bandwidth | LTspice | Done |
| B | Signal conditioning: instrumentation amplifier (3 op-amps) + cascaded first-order band-pass filtering, CMRR analysis and resistor tolerance impact | LTspice | Done |
| C | CMOS sample & hold (NMOS + PMOS switch, 1 nF capacitor, 10 us sampling pulse, 990 us hold) | LTspice | Done |
| D | Successive-approximation ADC: logic design (shift register, control logic, comparator feedback) | Logic gates | To do |
| E | ADC-to-processor interface: CMOS switch, inverter chain, cross-coupled inverter I/O port | LTspice | To do |
| F | Arrhythmia detection algorithm: mean and standard deviation over 32-beat series | C | To do |

### A. Op-amp characterization

Characterizing the LT1356 with a follower and an inverting amplifier (gain -100): maximum output current, input leakage currents, slew rate, and bandwidth at a given gain. This identifies which non-idealities actually matter for the rest of the design.

### B. Signal conditioning

- Differential amplification with an overall gain of at least 200 (millivolts in, volts out)
- High-pass cutoff around 0.5 Hz to remove DC offsets without distorting the slowest beats (30 bpm)
- Number of first-order low-pass cells chosen to attenuate noise above 100 Hz
- Common-mode rejection ratio (CMRR) measured with a 50 Hz common-mode signal, then re-evaluated with a 1 % resistor mismatch in the subtractor stage
- Limits of first-order cascades discussed, with higher-order active filters (Sallen-Key, Butterworth, Bessel) as a possible improvement

### C. Sample & hold

A CMOS transmission gate (NMOS and PMOS in parallel) charges a 1 nF capacitor during a very short pulse, then holds the value for the rest of the 1 ms period so the ADC can convert it. The transistor sizing is justified by transient simulation with a source impedance of 10 ohms.

### D. Successive-approximation ADC

Logic-level design of the SAR converter: at each step, a bit is tested from the most significant to the least significant, kept or cleared depending on the comparator result, and a shift register tracks which bit is being evaluated.

### E. ADC-to-processor interface

A CMOS switch forces the digital value from the ADC output (a chain of inverters of increasing size) onto a processor I/O port made of two cross-coupled inverters (SRAM-like latch). The simulation checks that the port flips from high to low and back. The sizing logic (why PMOS is wider than NMOS, why each inverter stage grows by a constant factor) is analyzed in the report.

### F. Algorithm

Real-time standard deviation of beat-to-beat intervals, computed over **series of 32 beats**:

- Each series uses the **mean of the previous series**, so no dead time is needed between series
- 32 is a power of two, so the division for the mean is a 5-bit right shift
- Written to stay close to what a simple processor offers: **integer arithmetic**, additions, subtractions and shifts, with an integer square root
- A 128-interval test sequence (4 phases of 32 beats: regular rhythm, arrhythmia, acceleration, stabilization) validates the behavior, including the expected temporary false positive when the heart rate changes
- Estimated cycle count of the computation

## Optional extension

Discussion of a purely analog alternative (peak detection, integrators, comparators) and its limits in precision and flexibility compared to the digital approach.

## Tools

- **LTspice**: analog and mixed-signal simulation (transient, AC)
- **C**: algorithm and test program

## Repository content

Currently only this README is published. The following will be added after the submission deadline:

```
simulations/   LTspice schematics (.asc) for each module
algorithm/     C source code and test program
report/        Final report (PDF)
```

## Authors

Group work for the Electronics II course, by Tom Ravot and Choaib Akile Razzaq.
