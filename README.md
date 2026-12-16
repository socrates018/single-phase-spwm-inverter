# Single-Phase SPWM Inverter (MATLAB/Simulink)

MATLAB/Simulink study of a single-phase full-bridge DC-AC voltage-source inverter (VSI) using bipolar sinusoidal PWM (SPWM).

> Archived course project, published later for reference.

![Simulink schematic](media/schematic.png)

## Overview

This project models and analyzes a full-bridge (H-bridge) inverter that converts DC voltage to AC using bipolar SPWM. The work includes:

- Bipolar SPWM control signal generation (sine reference vs triangular carrier)
- Full-bridge power stage simulation in Simulink/Simscape
- Output voltage/current waveform and FFT harmonic analysis
- Effect of modulation indices `ma` and `mf`
- Output filter comparison (L, LC, LCL)

## Simulink Model

- Main model: [`spwm_inverter.slx`](spwm_inverter.slx)

### Main parameters (Mohan example 8-2 baseline)

| Parameter | Value |
|---|---:|
| DC input voltage (`Vd`) | 300 V |
| Fundamental frequency (`f1`) | 47 Hz |
| Amplitude modulation index (`ma`) | 0.8 |
| Frequency modulation index (`mf`) | 39 |
| Switching frequency (`fs = mf*f1`) | 1833 Hz |

## Theory

### DC-AC inverter basics

VSI inverters convert DC to AC with controlled frequency/amplitude. Common PWM categories include square-wave, PWM (SPWM), and voltage-cancellation methods.

![Square-wave output waveform](media/fig-01.jpg)

### Bipolar SPWM (full-bridge)

A sinusoidal control signal `vcontrol` is compared with a triangular carrier `vtri`. Diagonal switch pairs operate together (`S1,S4` and `S2,S3`), so the output switches between `+Vd` and `-Vd`.

- `vcontrol > vtri` => `+Vd`
- `vcontrol < vtri` => `-Vd`

![Bipolar SPWM](media/fig-02.png)

### Inverter topologies

The report summarizes half-bridge, full-bridge, and push-pull single-phase VSI topologies.

![Single-phase inverter topologies (half-bridge / full-bridge)](media/fig-03.png)

![Push-pull inverter topology](media/fig-04.png)

For comparison, unipolar SPWM uses two opposite references and produces three output levels (`+Vd, 0, -Vd`).

![Unipolar SPWM](media/fig-05.png)

### Key relations

- Amplitude modulation index: `ma = Vcontrol_peak / Vtri_peak`
- Frequency modulation index: `mf = fs / f1`
- Fundamental output peak (linear region, `ma <= 1`): `(Vo1)_peak = ma * Vd`
- Fundamental output RMS: `Vo1_rms = ma * Vd / sqrt(2)`

For the baseline case (`Vd=300 V`, `ma=0.8`): `Vo1_rms ≈ 0.707 * 0.8 * 300 ≈ 169.7 V`.

### Harmonics (bipolar SPWM)

Harmonics appear around the switching frequency and its multiples:

`fh = (j*mf ± k) * f1`

where `j = 1,2,3,...` and sideband index `k` follows the usual SPWM odd/even pattern. Increasing `mf` pushes harmonics to higher frequencies, making filtering easier.

## Simulation Setup (Simulink/Simscape)

- Power stage: full-bridge with 4 ideal switches (`Ideal Switch`)
- DC source: ideal DC voltage source (`Vd`)
- PWM generation:
  - `Sine Wave` amplitude = `ma`, frequency = `2*pi*f_sin`
  - `Repeating Sequence` triangular carrier in `[-1, 1]` with period `Ttri`
  - `Relational Operator` + `NOT` to generate complementary gate signals
- Solver/config:
  - Fixed-step simulation
  - Simscape `Solver Configuration` in local mode with Backward Euler
  - Sample time `1e-6 s` (1 us)
  - Stop time `0.5 s`
- Measurements/analysis:
  - `PS-Simulink Converter` + `Scope`
  - `Spectrum Analyzer` (Welch, rectangular window, RMS view) for harmonic inspection

## Results

### FFT / harmonic spectrum (baseline)

The Spectrum Analyzer output confirms the expected harmonic placement around `mf` and its sidebands.

![Output voltage spectrum (baseline example)](media/fig-06.png)

Example comparison (Mohan 8-2 baseline):

| Component | Theoretical RMS | Simulated RMS (Spectrum Analyzer) | Ratio (theory/sim) |
|---|---:|---:|---:|
| Fundamental (`47 Hz`) | 169.7 V | 102.4 V | ~1.657 |
| Switching harmonic (`mf`, `1833 Hz`) | 173.5 V | 105.7 V | ~1.641 |

The ratio is approximately constant (~1.65), indicating consistent spectral shape/relative harmonic placement while absolute RMS scaling differs (likely due to analyzer/windowing/measurement settings).

### Time-domain output

The output waveform alternates between `+Vd` and `-Vd` as expected for bipolar SPWM.

![Time-domain output waveform (bipolar SPWM)](media/fig-07.png)

## Output Filter Design

Load assumption used for filter examples: `R = 100 Ω`.

### L filter

- Criterion: limit current ripple `ΔIL`
- For bipolar full-bridge, max ripple near output zero-crossing gives:
  - `L = Vd / (2 * fs * ΔIL_max)`
- Example (`ΔIL_max = 2 A`): `L ≈ 40.9 mH`

![Harmonics with L filter](media/fig-08.png)

### LC filter

- Chosen cutoff: `fc ≈ 300 Hz` (satisfies `f1 << fc << fs`)
- `fc = 1 / (2*pi*sqrt(L*C))`
- With `C = 10 uF`: `L ≈ 28.1 mH`
- Provides strong attenuation of switching harmonics and a much cleaner output waveform.

![Harmonics with LC filter](media/fig-09.png)

![Filtered output waveform with LC filter](media/fig-10.png)

### LCL filter

- Resonance target: `10*f1 < fres < 0.5*fs` (selected `fres ≈ 600 Hz`)
- Asymmetric design (`L1 = 3*L2`, `C = 10 uF`) gives:
  - `L2 ≈ 9.38 mH`
  - `L1 ≈ 28.14 mH`
- Higher roll-off than LC, better high-frequency attenuation.

![Harmonics with LCL filter](media/fig-11.png)

## Increasing `mf` (example)

For `f1 = 47 Hz` and `mf = 100`:

- `fs = 4700 Hz`
- With LC cutoff `fc = 300 Hz`, switching harmonic is ~1.2 decades above cutoff
- LC (2nd order, -40 dB/decade) gives ~48 dB attenuation, strongly suppressing switching harmonics

![Output waveform for mf=100 with LC filter](media/fig-12.png)

## References

- N. Mohan, T. Undeland, W. Robbins, *Power Electronics: Converters, Applications, and Design*, 3rd ed., Wiley, 2003 (Ch. 8-9).
- R. Palanisamy, S. Vijayalakshmi, "Harmonic Analysis of Single Phase Full Bridge Inverter Using SPWM Technique," IJIRST, 2014.
- M. Liserre, F. Blaabjerg, S. Hansen, "Design and control of an LCL-filter-based three-phase active rectifier," IEEE Trans. Industry Applications, 2005.
