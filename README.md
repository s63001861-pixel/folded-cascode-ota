# Fully Differential Folded-Cascode OTA (SCL 180 nm CMOS)

Team course project: a single-stage, high-gain OTA for low-frequency, low-power front ends such as biopotential amplifiers. Designed and verified at schematic level in Cadence Virtuoso and Spectre.

## Circuit
- NMOS input pair (W/L = 3/1) with PMOS current sources, PMOS and NMOS cascodes and NMOS sinks
- Common-mode feedback circuit to set the output common mode
- On-chip bias generation
- No output stage or compensation capacitor: the 1 pF load sets the dominant pole

## Nominal results (TT, 1.8 V, 27 C, 1 pF per output)
| Parameter | Target | Result |
|---|---|---|
| DC gain | at least 80 dB | 93.97 dB |
| Unity-gain bandwidth | at least 100 kHz | 204 kHz |
| Phase margin | above 60 deg | 88.7 deg |
| Power | - | 2.03 uW |
| Input noise at 1 kHz | - | 681 nV/sqrt(Hz) |
| Output common mode | - | 0.882 V |

![Frequency response](images/frequency_response.png)

![Noise and noise figure](images/noise.png)

## PVT analysis
5 process corners x 3 supplies (1.62, 1.8, 1.98 V) x 5 temperatures (-40 to 125 C) = 75 corners. Gain, bandwidth and phase margin targets are met at every corner.

| Parameter | Range over 75 corners |
|---|---|
| DC gain | 90.06 to 95.58 dB |
| Unity-gain bandwidth | 148.2 to 713.2 kHz |
| Phase margin | 88.0 to 88.8 deg |
| Power | 1.39 to 6.67 uW |

## Monte Carlo (200 runs)
| Parameter | Mean | Std. dev. |
|---|---|---|
| DC gain (dB) | 93.95 | 0.60 |
| UGB (kHz) | 205 | 21 |
| Phase margin (deg) | 88.70 | 0.05 |
| Power (uW) | 2.04 | 0.14 |
| Input noise (nV/sqrt(Hz)) | 685 | 59 |

![Monte Carlo distributions](images/monte_carlo.png)
