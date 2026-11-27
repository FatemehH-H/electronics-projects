# Electronics II — Analog Circuit Design Project

![Electronics II — Analog Circuit Design](assets/banner.png)

A two-phase analog circuit design project completed for the **Electronics II** course. This repository contains the corrected reports and LTspice schematic source files for both phases.

> **Important note:** The visual gallery in this README uses **simulation-only images**. Handwritten calculation pages are intentionally excluded.

## Project overview

### Phase 1 — MOSFET Differential Amplifier Design

Phase 1 focuses on MOSFET differential-amplifier analysis and design, moving through several load and biasing configurations.

Main topics:
- DC operating-point analysis
- Differential-mode and common-mode gain
- Input and output resistance
- Output swing and power consumption
- LTspice verification of the analytical calculations

#### Simulation highlights

**Differential-mode and common-mode gain**

![Phase 1 gain simulation](assets/phase-1-gain-simulation.png)

**Input-resistance simulation**

![Phase 1 input-resistance simulation](assets/phase-1-input-resistance-simulation.png)

**Total power simulation**

![Phase 1 total-power simulation](assets/phase-1-total-power-simulation.png)

### Phase 2 — Power Amplifier and Folded-Cascode Design

Phase 2 documents the power-amplifier design and folded-cascode work included in the submitted report.

Main topics:
- Differential input stage and BJT push-pull output stage
- Feedback and biasing to reduce crossover dead-zone distortion
- Output-swing analysis
- Folded-cascode topology and current-mirror biasing
- Gain, power-consumption, and THD evaluation

#### Simulation highlights

**Output-swing simulation**

![Phase 2 output swing simulation](assets/phase-2-output-swing-simulation.png)

**THD circuit and waveform simulation**

![Phase 2 THD circuit simulation](assets/phase-2-thd-circuit-simulation.png)

**THD result summary**

![Phase 2 THD results](assets/phase-2-thd-results.png)

## Repository structure

```text
electronics-ii-analog-circuit-design/
├── README.md
├── .gitignore
├── assets/
│   ├── banner.png
│   └── simulation-only preview images
├── phase-1/
│   ├── README.md
│   ├── report/
│   │   └── phase-1-report.pdf
│   ├── ltspice/
│   │   ├── part1.asc
│   │   ├── part2.asc
│   │   ├── part3.asc
│   │   ├── part4.asc
│   │   └── ROUTC.asc
│   └── assets/
└── phase-2/
    ├── README.md
    ├── report/
    │   └── phase-2-report.pdf
    ├── ltspice/
    │   ├── main-circuit.asc
    │   ├── designed-circuit.asc
    │   └── folded-cascode.asc
    └── assets/
```

## Tools and file formats

- **LTspice** — schematic capture and circuit simulation
- **PDF** — submitted phase reports (Persian)
- **PNG** — selected simulation screenshots extracted from the reports
- **ASC** — LTspice schematic source files

## How to explore

1. Open the relevant phase folder.
2. Read its `README.md` for a short phase-specific guide.
3. Open the PDF report in `report/`.
4. Open the `.asc` schematic files in LTspice to inspect the circuit designs.

## Notes

- Both submitted reports identify the course as **Electronics II**.
- The original reports are in Persian. The public copies in this repository have the student ID removed from the cover pages.
- The README gallery intentionally contains **simulation images only**.
