# ISR301BB36F-A1A2A100 · 3 kW UPS simulation report

**[Open the animated report](https://josephkbingham.github.io/UPS-/)** · [Download the standalone HTML](https://github.com/josephkbingham/UPS-/raw/refs/heads/main/index.html)

[![Animated UPS report showing the input power loop, probe controls and comparative field spectrum](preview.png)](https://josephkbingham.github.io/UPS-/)

The four studies share one offline HTML file. Choose a chapter, change the conditions or pause the animation to inspect a result. The 3D assembly opens from the header.

| Study | What to try | Example result |
|---|---|---|
| [Cable EMI](https://josephkbingham.github.io/UPS-/#emi) | Select **Route scan** in the chart. Compare a twisted pair, a parallel pair and a wide loop at the same frequency. | At 1 MHz the six-turn example gives 0.0945 nT at midspan and a maximum of 1.08 nT among 37 probes. |
| [Heat and airflow](https://josephkbingham.github.io/UPS-/#heat) | Increase grille resistance or vary efficiency, load, inlet temperature and heat split. | At 3 kW, 85% efficiency and 25 °C inlet, mixed exhaust rises from 39.7 °C to 43.7 °C with the higher grille loss. |
| [Shock](https://josephkbingham.github.io/UPS-/#shock) | Replay the pendulum, change mounting orientation and jump to first tray contact. The truck ramp is a separate case. | With side and front support, the first modeled floor contact occurs at 2.05 ms for the level pendulum and 3.82 ms for the truck ramp. |
| [Vibration](https://josephkbingham.github.io/UPS-/#vibration) | Change the input axis and rack support. Freeze the lid at a phase of its harmonic response. | For vertical truck vibration, peak nodal motion is 2.96 mm RMS with side supports and 14.97 mm RMS on the front ears alone. |

## Cable model

The input breaker and line filter connect through a documented twisted 10 AWG pair. The electrical model uses 508 mm per lead, with a separate longer-length sensitivity. The example assumes six turns, a 10 mV RMS differential drive, 1 Ω source resistance and a 50 Ω load with a 100 nF series RLC branch in parallel. The sweep covers 10 kHz to 10 MHz. A separate QSPICE run checks current and voltage at four frequencies.

The installed twist pitch, switching spectrum and terminal impedance need measurement. The free-space field calculation excludes shielding, common mode and chassis return paths. The mechanical and airflow studies use their own independent assumptions. These results cannot establish equipment qualification, damage, compliance margins or component temperatures.

Use a current browser with JavaScript. WebGL 2 enables rotation of the schematic 3D model. The public file includes sampled plot and animation data. Detailed CAD, production records, exact internal layouts, engineering archives and analysis programs stay outside this repository.
