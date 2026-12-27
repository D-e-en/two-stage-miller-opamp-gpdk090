# Two-Stage Miller Op-Amp (GPDK090)

Schematic to GDSII export of a two-stage Miller-compensated op-amp.
GPDK090 is an educational PDK; this design is not for fabrication.

**Tools:** Virtuoso IC 6.1.5, Spectre, Assura 4.1 (DRC, LVS, RCX)

## Design
- NMOS input pair, PMOS mirror load, PMOS common-source second stage
- VDD 1.0 V, load 1 pF, bias 16 uA
- All L = 1 um, unit width 2 um
- Multipliers: M1-M5 = 4, M6 = 20, M7 = 10, M8 = 2
- Compensation: Rz = 3.5 kohm (resnsppoly), Cc = 1 pF (2 x 500 fF mimcap)

## Specifications
| Parameter | Target | Worst simulated |
|---|---|---|
| DC gain | >= 60 dB | 75.7 dB (post-layout) |
| Unity-gain frequency | 18-66 MHz | 18.5 to 57.6 MHz (post-layout) |
| Phase margin | >= 60 deg | 60.4 deg (post-layout, FS 27 C) |
| Slew rate | >= 20 V/us | 20.1 V/us (post-layout, SS 125 C) |
| Power | <= 200 uW | 129.8 uW (nominal, pre-layout, ideal R and C) |

## Corner results (gain / fu / PM)
| Corner | Pre-layout | Post-layout (RCX) |
|---|---|---|
| NN 27 C | 78.0 dB / 36.5 MHz / 74.0 deg | 78.0 dB / 36.1 MHz / 70.5 deg |
| SS 125 C | 79.3 dB / 18.7 MHz / 75.4 deg | 79.3 dB / 18.5 MHz / 73.1 deg |
| FS 27 C | 76.9 dB / 38.5 MHz / 64.0 deg | 76.9 dB / 37.4 MHz / 60.4 deg |
| FF -40 C | 75.7 dB / 58.2 MHz / 70.7 deg | 75.7 dB / 57.6 MHz / 65.8 deg |

Post-layout phase margin at SS -40 C and SF 27 C is at least 81 deg.

## Other results (pre-layout, nominal, ideal R and C)
- CMRR: 67.3 dB at 1 kHz
- PSRR+: 83.1 dB at 1 kHz, 31.0 dB at 1 MHz (follower, ideal bias)
- Follower tracking within 5 mV: 0.049 V to 0.897 V

## Layout
- 95.63 x 25.6 um (about 2448 um2), including R and C
- DRC clean, LVS match
- GDSII export (XStream Out): 0 errors, 1 warning (a non-mask
  "instance drawing" layer-purpose pair was not exported)
- Compactness was not a design goal

## Limitations
- Thin margins: phase margin at FS and slew rate at SS 125 C
- Ideal bias current source; no PVT variation of the bias
- No Monte Carlo: the PDK has no mismatch models
- Noise not measured
- Random offset (about 2 mV) is only a Pelgrom estimate with an assumed A_VT

## Contents
- `gds/` : GDSII export
- `netlists/` : schematic (pre-layout) testbench netlists, and the RCX
  `av_extracted` view (OpenAccess cellview, not a text netlist)
- `reports/` : DRC, LVS, RCX and XStream logs
