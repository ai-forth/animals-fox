# KiCad electrical source

This directory is the target source of truth for FOX electronics. It is intentionally a migration workspace until the current EAGLE designs have been recovered, reviewed, and validated in KiCad.

## First migration release

1. Import or recreate the AP3429 power design and TB6612FNG motor-control design from `../design/`.
2. Replace inherited symbols and footprints with versioned, reviewed KiCad libraries.
3. Reconcile every net, component value, footprint, connector pin, and power-domain assumption against the source materials.
4. Run ERC and PCB design-rule checks; add test points for power, motor supply, logic supply, reset, programming, and safety signals.
5. Produce a peer-reviewed schematic PDF, BOM, and fabrication outputs only after the electrical design has a tagged revision.

Do not place manufacturing orders from an imported board alone. The electrical design must pass the EVT and DVT gates in [`../MANUFACTURING.md`](../MANUFACTURING.md).
