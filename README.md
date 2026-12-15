# ISR301BB36F-A1A2A100 · 3 kW UPS

**[Open the interactive report](https://josephkbingham.github.io/UPS-/)** · [Download the standalone HTML](https://github.com/josephkbingham/UPS-/raw/refs/heads/main/index.html)

[![UPS engineering report with a schematic rotating assembly and summary of findings](preview.png)](https://josephkbingham.github.io/UPS-/)

## What the calculations suggest

- **Shock.** In the 20 g, 11 ms upward truck pulse, the modeled drawer-to-pan gap closes after about 4.5 ms. Check the clearance with the drawer loaded. The result does not establish damage.
- **Vibration.** For the selected MIL-STD-810H secured cargo spectrum, peak nodal RMS motion under vertical input falls from 14.80 mm on the front ears to 2.98 mm with added side support. Clearances may still be exceeded.
- **Magnetic field.** A reduced RE101 model compares an intact metal disk, a hypothetical opening and an unshielded loop. The opening changes the 10 kHz result by 13.1 dB relative to the intact disk.
- **Electric field.** The RE102 cable example reaches the illustrative exposed-deck curve near 106 MHz at about 5.9 µA common-mode drive. No measured drive spectrum was available.

The truck and shipboard references are independent examples. All results are engineering estimates. They do not establish qualification, equipment-specific emissions margins or field reliability.

## Using the report

Open the HTML in a current browser with WebGL 2 and JavaScript. Rotate the unit, lift the cover or extend the drawer. Change the assumed electromagnetic drive levels and inspect the plotted values. The public 3D illustration uses simplified geometry. Native CAD, exact internal layouts, production documents and cost data are excluded.

The self-contained report also works offline. The plots show simulated responses under stated assumptions. The underlying engineering files and solver code are excluded from this public report.
