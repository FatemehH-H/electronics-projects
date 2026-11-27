# Electronics Projects


<p align="center">
  <img src="assets/banner.png" alt="Electronics I and II — Analog Circuit Design and Simulation" width="100%">
</p>

This repository groups the two electronics project archives supplied for cleanup. They are kept in separate course/phase folders because the original report covers identify them as **Electronics I — Project Phase 1** and **Electronics II — Project Phase 2**.

## Projects

### 1. Electronics I — Project Phase 1
MOSFET differential-amplifier design, including differential/active-load stages, current mirrors, operating-point analysis, gain, resistance, output swing, and power.

[Open the Phase 1 README](phase-1-electronics-i/README.md)

![Electronics I differential amplifier results](phase-1-electronics-i/assets/screenshots/differential-amplifier-gain.png)

### 2. Electronics II — Project Phase 2
Feedback-based power-amplifier design with a differential input stage, push-pull BJT output stage, folded-cascode/high-gain design, and THD analysis.

[Open the Phase 2 README](phase-2-electronics-ii/README.md)

![Electronics II power amplifier THD analysis](phase-2-electronics-ii/assets/screenshots/thd-analysis.png)

## Repository layout

```text
.
├── phase-1-electronics-i/
│   ├── ltspice/
│   ├── docs/
│   ├── assets/screenshots/
│   └── README.md
└── phase-2-electronics-ii/
    ├── ltspice/
    ├── docs/
    ├── assets/screenshots/
    └── README.md
```

## Requirements

- LTspice for opening and simulating the `.asc` schematics.
- A PDF reader for the submitted reports.

## Notes

- The original report PDFs are preserved.
- LTspice schematic filenames were normalized for readability; the circuit contents were copied from the supplied archives.
- Screenshots in `assets/screenshots/` are cropped from the supplied project reports.
- No new simulation results were generated during packaging.
