# Two-stage Miller op-amp, GPDK090 (design log, frozen schematic)

Library `ANA90` (attached to gpdk090). Virtuoso 6.1.5, Spectre. VDD = 1.0 V. Cells: `opamp`, `opamp_tb` (AC, L/C loop-break), `opamp_tb_tran`, `opamp_tb_dc`.

## Frozen design
- Topology: NMOS input pair M1/M2, PMOS mirror load M3/M4, NMOS tail M5, PMOS common-source second stage M6, NMOS current-source load M7, bias diode M8. All L = 1 um. Unit width 2 um (netlist uses multiplier m).
- m values: M1=4, M2=4, M3=4, M4=4, M5=4, M6=20, M7=10 (20 um total), M8=2.
- Ibias = 16 uA (external ideal source into pin IBIAS), CL = 1 pF.
- Compensation: Rz = 3.5 kohm `resnsppoly` (13.125 x 1.5 um, ~400 ohm/sq, pins PLUS/MINUS/B with B to VSS), Cc = 1.0 pF as two `mimcap` in parallel (500 fF each, 22.165 x 22.16 um, ~1.02 fF/um2). Capacitor plate orientation is tentative (MINUS to VOUT), unverified.
- Inverting input is M1 gate (VINN), non-inverting is M2 gate (VINP).

## Results with real R and C (AC, gain / fu / PM)
| Condition | Gain | fu | PM |
|---|---|---|---|
| NN 27C | 77.99 dB | 36.45 MHz | 74.02 deg |
| SS 125C | 79.3 dB | 18.7 MHz | 75.4 deg |
| FS 27C | 76.9 dB | 38.52 MHz | 63.97 deg (worst) |
| FF -40C | 75.67 dB | 58.24 MHz | 70.65 deg |
Slew SS 125C (real parts): 20.78 V/us (spec >= 20).
Not re-run with real parts: SS -40C and SF 27C (ideal-part PM was 74.8 and 82.6 deg).

## Other measurements (ideal R and C, nominal)
- Power 129.8 uW (Spectre reports negative sign for a delivering source).
- CMRR 67.3 dB at 1 kHz. PSRR+ 83.1 dB at 1 kHz and 31.0 dB at 1 MHz (follower, ideal bias, optimistic).
- Follower tracking range within 5 mV: 0.049 V to 0.897 V.
- Systematic offset about 60 uV.
- Slew SS 125C with ideal parts at Ibias 12 uA was 17.3 V/us (failed), at 16 uA 21.56 V/us.

## Caveats
- PDK has no mismatch or statistics models (grep count 0): no Monte Carlo. Random offset about 2 mV is a Pelgrom estimate with an assumed A_VT of 3.5 mV um, not measured.
- Bias current is an ideal source and does not vary with PVT. Slew margin at SS 125C is only about 4%.
- Noise not measured.
- Model sections available: NN, SS, SF, FS, FF (plus _highPerf variants, unused).

## Post-layout results (Assura RCX, av_extracted; gain / fu / PM)
| Condition | Pre-layout | Post-layout |
|---|---|---|
| NN 27C | 77.99 dB / 36.45 MHz / 74.02 deg | 78.01 dB / 36.13 MHz / 70.52 deg |
| SS 125C | 79.3 dB / 18.7 MHz / 75.4 deg | 79.3 dB / 18.5 MHz / 73.1 deg |
| FS 27C | 76.9 dB / 38.52 MHz / 63.97 deg | 76.9 dB / 37.4 MHz / 60.4 deg |
| FF -40C | 75.67 dB / 58.24 MHz / 70.65 deg | 75.7 dB / 57.6 MHz / 65.8 deg |
Slew SS 125C: 20.78 V/us pre-layout, 20.1 V/us post-layout (spec >= 20, margin about 0.5%).
DRC and LVS clean (reported by user). Post-layout PM at SS -40C and SF 27C: 81 deg and 82.03 deg (assumed order). Layout size 95.63 x 25.6 um (about 2448 um2) including resistor and capacitors.
Margins are thin: PM 60.4 deg at FS and slew 20.1 V/us at SS 125C. More Ibias helps slew but lowers PM; more Cc does the opposite.

## Open items
- Schematic fixes (PMOS drain/source, M7 w=2u m=10) were requested before layout; LVS is clean.
- Record layout details: finger pattern, dummies (not confirmed), tap cells, final size, GDS export and release package.
- Build the release package (GDSII via XStream, RCX netlist, DRC/LVS/RCX reports, README, tarball).
- Phase 2: LDO using this op-amp.
