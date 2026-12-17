# ISR301BB36F-A1A2A100 · 3 kW UPS simulation report

**[Open the study summary](https://josephkbingham.github.io/UPS-/)** · [Download the standalone HTML](https://github.com/josephkbingham/UPS-/raw/refs/heads/main/index.html)

[![Study summary with the battery drawer warning, rack support comparison, ISR3001 lab results and exhaust temperatures](preview.png)](https://josephkbingham.github.io/UPS-/)

The report opens on **Summary**. It shows the four findings together and defines the units below them. Each study starts with an explanation and includes the assumptions below the charts. The simulations and 3D assembly work offline in the downloaded file.

| Study | What to try | Key finding |
|---|---|---|
| [Shock](https://josephkbingham.github.io/UPS-/#shock) | Replay the pendulum, change the mounting angle and jump to first contact. | Group III peak stresses in the steel battery tray and shelf reach **900–3,900 MPa** in the linear model, many times typical yield strength. Verify contact timing with a nonlinear analysis or a physical test. |
| [Vibration](https://josephkbingham.github.io/UPS-/#vibration) | Select vertical input and switch from side and front support to front ears alone. | Lid resonance drops from **30.7 to 6.4 Hz**. Vertical truck motion at the lid rises from **3 to 15 mm RMS**. Across all 18 pendulum cases, peak ear-screw loads rise from **6.5 to 16 kN**. Both load maxima occur in Group II. |
| [Cable EMI](https://josephkbingham.github.io/UPS-/#emi) | Select **Route scan** and compare the twisted pair with a wide loop. | The related **ISR3001** passed RE101 with about **0.7 dB** of clearance near **80 kHz** and **failed CE101**. These are whole-unit lab results. The cable simulation estimates a 31 dB reduction in midspan field from twisting at 1 MHz. |
| [Heat and airflow](https://josephkbingham.github.io/UPS-/#heat) | Increase grille resistance or vary efficiency, load, inlet temperature and heat split. | At 3 kW, 85% efficiency and 25 °C inlet, mixed exhaust rises from 39.7 °C to 43.7 °C with the higher grille loss. |

## Cable model

The input breaker and line filter connect through a documented twisted 10 AWG pair. The electrical model uses 508 mm per lead, with a separate longer-length sensitivity. The example assumes six turns, a 10 mV RMS differential drive, 1 Ω source resistance and a 50 Ω load with a 100 nF series RLC branch in parallel. The sweep covers 10 kHz to 10 MHz. A separate QSPICE run checks current and voltage at four frequencies.

At 1 MHz the six-turn example gives 0.0945 nT at midspan and a maximum of 1.08 nT among 37 probes. The installed twist pitch, switching spectrum and terminal impedance need measurement. The free-space field calculation excludes shielding, common mode and chassis return paths. The mechanical and airflow studies use their own independent assumptions. The simulations cannot establish equipment qualification, damage, compliance margins or component temperatures.

Use a current browser with JavaScript. WebGL 2 enables rotation of the schematic 3D model. The public file includes sampled plot and animation data. Detailed CAD, production records, exact internal layouts, engineering archives and analysis programs stay outside this repository.
