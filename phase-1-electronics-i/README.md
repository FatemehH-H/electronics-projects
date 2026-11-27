# Electronics I — Project Phase 1

**Topic:** MOSFET differential-amplifier design and analysis  
**Simulation tool:** LTspice

## Scope

The submitted report and LTspice schematics cover a staged MOSFET differential-amplifier design, including:

- Differential pair analysis and biasing
- Resistive-load and active-load configurations
- Current-mirror implementation
- DC operating-point verification
- Differential/common-mode gain
- Input and output resistance
- Output swing and total power
- LTspice simulation checks against hand calculations

## Files

### LTspice schematics

| File | Description |
|---|---|
| `ltspice/part-1.asc` | First circuit stage from the submitted project |
| `ltspice/part-2.asc` | Second circuit stage |
| `ltspice/part-3.asc` | Third circuit stage |
| `ltspice/part-4.asc` | Fourth circuit stage |
| `ltspice/output-resistance-test.asc` | Output-resistance test circuit |

The schematic files are preserved from the supplied archive; their filenames were normalized for readability.

### Report

`docs/electronics-i-phase-1-report.pdf` contains the original report, including calculations, handwritten derivations, LTspice screenshots, and simulation discussion.

## Project screenshots

![Differential amplifier gain](assets/screenshots/differential-amplifier-gain.png)

![Output swing](assets/screenshots/output-swing-and-power.png)

![Total power simulation](assets/screenshots/total-power.png)

![Current mirror simulation](assets/screenshots/current-mirror-simulation.png)

## Open and simulate

1. Install LTspice.
2. Open any `.asc` file from the `ltspice/` directory.
3. Inspect the circuit and its directives/models.
4. Run the simulation using the LTspice Run command.
5. Compare the resulting plots with the original report.

The `.asc` files are the simulation schematics. The report remains the reference for the project's calculations and recorded results.
