# Phase 2 — Power Amplifier and Folded-Cascode Design

This phase report documents the power-amplifier design and the folded-cascode design work included in the submitted Phase 2 report.

## Main topics

- Differential input stage
- BJT push-pull output stage
- Biasing and feedback to reduce crossover dead-zone distortion
- LTspice transient analysis and output-waveform inspection
- Folded-cascode topology and current-mirror biasing
- Closed-loop gain, output swing, power consumption, and THD evaluation

## Reported results

The report records the following results for the corresponding design configurations:

- Closed-loop gain: approximately `1.992`
- Output swing: approximately `17.06 Vp-p`
- Power consumption: approximately `50.146698 mW`
- THD: approximately `0.041338%` at `16.4 Vp-p`

These values are transcribed from the submitted report and are not independently re-simulated as part of this repository packaging.

## Files

- `report/phase-2-report.pdf` — submitted Phase 2 report (Persian)
- `ltspice/main-circuit.asc` — original main-circuit schematic
- `ltspice/designed-circuit.asc` — original designed-circuit schematic
- `ltspice/folded-cascode.asc` — original folded-cascode schematic
- `assets/` — selected report-page previews

## Open in LTspice

Open a schematic from the `ltspice/` folder in LTspice. Check the report for model definitions, bias conditions, and simulation settings before running it in another environment.

> The public PDF copy has the student ID removed from its cover page. The technical report content is otherwise retained.
