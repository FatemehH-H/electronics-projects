# Electronics II — Project Phase 2

**Topic:** Feedback-based power-amplifier design  
**Load:** 100 Ω (as specified in the submitted project)  
**Simulation tool:** LTspice

## Scope

The report develops and analyzes a power-amplifier design with a differential input stage, a push-pull BJT output stage, and feedback. The submitted design work includes:

- Initial circuit and operating-point analysis
- Output-stage behavior and dead-zone discussion
- Feedback-based reduction of crossover distortion
- Output swing and common-mode range calculations
- Folded-cascode/high-gain stage design
- Bias and current-mirror implementation
- Power and Fourier/THD analysis
- LTspice validation of the designed circuit

## LTspice schematics

| File | Description |
|---|---|
| `ltspice/main-circuit.asc` | Main/initial amplifier circuit |
| `ltspice/folded-cascode.asc` | Folded-cascode stage |
| `ltspice/designed-circuit.asc` | Designed amplifier circuit |

The filenames were normalized from the supplied archive. Circuit contents were retained.

## Report

`docs/electronics-ii-phase-2-report.pdf` contains the original report, including design calculations, circuit diagrams, waveform plots, and Fourier analysis.

## Project screenshots

![Power amplifier circuit](assets/screenshots/power-amplifier-circuit.png)

![Output waveforms](assets/screenshots/output-waveforms.png)

![Folded cascode stage](assets/screenshots/folded-cascode-stage.png)

![THD analysis](assets/screenshots/thd-analysis.png)

## Selected reported results

These values are transcribed from the submitted report and are not new simulation runs performed during packaging:

- Closed-loop gain: approximately **1.992**
- Output power: approximately **50.1467 mW**
- Total harmonic distortion: approximately **0.041338%**

## Open and simulate

1. Install LTspice.
2. Open the desired `.asc` file from `ltspice/`.
3. Review the component models and simulation directives included in the schematic.
4. Run the simulation and inspect the waveform/Fourier results.
5. Use the PDF report as the reference for the original calculations and recorded plots.

One schematic (`folded-cascode.asc`) was preserved in its original UTF-16LE text encoding from the uploaded archive.
