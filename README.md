<p align="center">
  <img src="doc/figures/banner.jpg" alt="PID-RLC" width="100%">
</p>

<p align="center">
  <a href="https://github.com/IKGB105/PID-RLC/actions/workflows/kicad-checks.yml"><img src="https://github.com/IKGB105/PID-RLC/actions/workflows/kicad-checks.yml/badge.svg" alt="KiCad ERC/DRC"></a>
  <img src="https://img.shields.io/badge/KiCad-10.0-314cb0" alt="KiCad 10">
</p>

# Series RLC with Analog PID Control

Analog PID controller (op-amp based) designed to eliminate the step-response overshoot of an
underdamped series RLC circuit, documented as an honest engineering logbook: every result is marked as
calculated, simulated, or pending — no invented placeholder data. First of two related course projects;
the second applies the same PID methodology to a buck converter.

- **Plant:** series RLC, $f_0 \approx$ 5 kHz, $\zeta \approx 0.2$ (clearly underdamped by design)
- **Calculated:** L = 10.13 mH, R = 127.32 Ω, C = 100 nF (fixed) — predicted open-loop overshoot ≈52.7%
- **Goal:** classical PID design (root locus / pole placement) to eliminate that overshoot in closed loop

## Directory structure
```
├── design
│   └── design
│       ├── design.kicad_pcb
│       ├── design.kicad_pro
│       ├── design.kicad_sch
│       ├── readme.md
│       └── src
│           └── logFile
├── doc
│   ├── generalconfig.tex
│   ├── PY2.pdf
│   ├── PY2.tex
│   ├── Requirements.md
│   ├── Requirements.pdf
│   ├── sn-jnl.cls
│   └── src
├── LICENSE
├── README.md
├── scripts
│   ├── bode.ipynb
│   ├── design.ipynb
│   └── PID.m
└── sim
    └── RLC.asc

```

- `design/design/design.kicad_sch` / `.kicad_pcb` / `.kicad_pro` — KiCad design
- `fabrication/` — Gerbers + drill (zip) and BOM, exported with kicad-cli
- `doc/Requirements.pdf` — project requirements
- `doc/PY2.pdf` — project report
- `sim/RLC.asc` — LTspice simulation
- `scripts/` — PID design notebooks (`design.ipynb`, `bode.ipynb`) and MATLAB `PID.m`

## PCB (KiCad)

<p align="center">
  <img src="doc/figures/render_3d.png" width="49%" alt="Raytraced 3D render">
  <img src="doc/figures/render_top.png" width="49%" alt="Top view">
</p>
<p align="center">
  <img src="doc/figures/schematic.svg" width="90%" alt="KiCad schematic">
</p>

**Photos of the built board — coming soon**


### Fabrication

- [`fabrication/design-gerbers.zip`](fabrication/design-gerbers.zip): Gerbers (copper, mask, paste, silkscreen, edge cuts), Excellon drill files and the Gerber job file.
- [`fabrication/design-BOM.csv`](fabrication/design-BOM.csv): bill of materials grouped by value.

### Design checks

A GitHub Actions workflow ([`kicad-checks.yml`](.github/workflows/kicad-checks.yml)) runs KiCad 10 ERC and DRC (with schematic parity) on every push. To run the same checks locally:

```sh
kicad-cli sch erc --severity-error --exit-code-violations design/design/design.kicad_sch
kicad-cli pcb drc --schematic-parity --refill-zones --severity-error --exit-code-violations design/design/design.kicad_pcb
```

**Review fix (Dec 2026).** The board had 100 DRC errors and the schematic 3 ERC errors, all from two setup mistakes, not from the circuit. A keepout on F.Cu, meant to keep tracks on B.Cu (the whole board is routed on the bottom layer), also had "no pads" ticked, so every through-hole pad was flagged. Now it only forbids tracks and vias. The schematic also had no `PWR_FLAG` on VCC/VEE/GND, which only enter through the J2 header; one flag per rail was added.


## Credit
Built as coursework with [DasReyxr](https://github.com/DasReyxr)  and [Kevin Lara](https://github.com/Gyonyu)

<img src="QR.png" width="140" alt="QR code">

## License

MIT — see [LICENSE](LICENSE).
