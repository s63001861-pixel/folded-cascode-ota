# Fully Differential Folded-Cascode OTA (SCL 180 nm CMOS)

Team course project: design and PVT / Monte Carlo analysis in Cadence Virtuoso and Spectre.

## Results at the nominal corner (1.8 V, 27 C, TT, 1 pF per output)
| Parameter | Result |
|---|---|
| DC gain | 93.97 dB |
| Unity-gain bandwidth | 204 kHz |
| Phase margin | 88.7 deg |
| Power | 2.03 uW |
| Input noise at 1 kHz | 681 nV/sqrt(Hz) |

## Verification
- Targets (gain at least 80 dB, UGB at least 100 kHz, phase margin above 60 deg) met at all 75 PVT corners
- Met in all 200 Monte Carlo runs

## Circuit blocks
Folded-cascode main amplifier, common-mode feedback and bias network.
