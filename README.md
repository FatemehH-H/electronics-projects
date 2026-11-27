# Electronics II — Analog Circuit Design Project

![Electronics II — Analog Circuit Design](assets/banner.png)

A two-phase analog circuit design project completed for the **Electronics II** course. The repository brings together the two corrected phase reports and their LTspice schematic source files.

> **Course:** Electronics II  
> **Project organization:** Phase 1 and Phase 2 are parts of the same course project.

## Project overview

### Phase 1 — MOSFET Differential Amplifier Design

Phase 1 studies MOSFET differential-amplifier topologies and their design trade-offs, progressing through resistive-load, active-load, and current-mirror-based configurations.

The report includes:
- DC operating-point calculations and LTspice verification
- Differential-mode and common-mode gain analysis
- Input and output resistance analysis
- Output swing and power-consumption calculations
- Comparison of hand calculations with simulation results

![Phase 1 differential-pair design](assets/phase-1-differential-pair.png)

![Phase 1 active-load stage](assets/phase-1-active-load.png)

### Phase 2 — Power Amplifier and Folded-Cascode Design

Phase 2 contains the power-amplifier work and a folded-cascode design study documented in the submitted report.

Topics covered include:
- Differential input stage and BJT push-pull output stage
- Biasing and feedback intended to reduce the crossover dead zone
- LTspice transient and frequency-domain analysis
- Folded-cascode topology and current-mirror biasing
- Gain, output swing, power consumption, and THD evaluation

![Phase 2 power-amplifier LTspice schematic](assets/phase-2-power-amplifier.png)

![Phase 2 folded-cascode design](assets/phase-2-folded-cascode.png)

![Phase 2 reported performance](assets/phase-2-results.png)

## Repository structure

```text
electronics-ii-analog-circuit-design/
├── README.md
├── .gitignore
├── assets/
│   ├── banner.png
│   └── phase previews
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
- **PNG** — selected figures extracted from the submitted reports
- **ASC** — LTspice schematic source files

## How to explore

1. Open the relevant phase folder.
2. Read its `README.md` for a short phase-specific guide.
3. Open the PDF report in `report/`.
4. Open the `.asc` schematic files in LTspice to inspect the circuit designs.

Some schematics may rely on model definitions or simulation settings described in the reports. Check those details before running a schematic in a different LTspice environment.

## Notes

- Both submitted reports identify the course as **Electronics II**.
- The original reports are in Persian. The public copies in this repository have the student ID removed from the cover pages; the technical report content is otherwise retained.
- Figures in this repository are previews extracted from the submitted reports. Reported values and plots are presented as documented in those reports; they have not been independently re-simulated as part of preparing this repository.
