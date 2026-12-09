# Manufacturing path

This document turns the FOX archive into a controlled route toward manufacture. It does not authorize a purchase order: the current archive has no released BOM, Gerbers, firmware, validated assembly procedure, or production test fixture.

## Source-of-truth toolchain

The target design sources are:

- [`kicad/`](kicad/) for electrical design: schematics, PCB layout, library references, BOM, fabrication outputs, and test-point definition.
- [`freecad/`](freecad/) for mechanical design: enclosure, mounts, moving parts, assembly, manufacturing drawings, and exported fabrication geometry.

The EAGLE files in `design/` remain valuable evidence and migration input. Do not treat them as the source of a new manufacturing release after the corresponding KiCad design is established.

## Gated route to a China-based fabrication partner

1. **Requirements and safety** — define the physical functions, intended environment, motion envelope, battery and charging approach, materials, target age group, emergency stop/fault state, and acceptance criteria. Freeze the boundary between high-level companion behaviour and embedded motion control.
2. **Design recovery and migration** — recover the EAGLE electrical intent into KiCad and create the mechanical assembly in FreeCAD. Reconcile schematic and layout, document every external library and license, and replace unverified parts with approved, sourceable equivalents.
3. **EVT** — build a controlled engineering prototype. Validate power integrity, motor load, thermals, battery protection, charging, watchdog behaviour, safe stop, connector robustness, and basic enclosure fit. Record every defect against a numbered hardware revision.
4. **DVT** — complete DFM and DFT review with the prospective manufacturer. Lock the electrical and mechanical sources at a tagged revision, then generate a reviewed fabrication package.
5. **PVT** — manufacture a small, traceable pilot using production-intent tooling and process. Check functional yield, incoming-component traceability, end-of-line test coverage, packaging, cosmetic quality, repairability, and feedback from assembly.
6. **Release decision** — approve volume only after the pilot meets the written acceptance criteria and all deviations are resolved or explicitly accepted.

## Required DVT fabrication package

For each locked revision, release:

- KiCad source, schematic PDF, PCB fabrication data (Gerbers or ODB++), drill files, stack-up, fabrication drawing, and assembly drawing;
- BOM with manufacturer part numbers, lifecycle/risk status, approved alternates, and reference designators;
- centroid/pick-and-place data, solder-paste/stencil requirements, panelization guidance, and programming instructions;
- FreeCAD source, assembly, manufacturing drawings, and agreed exports for enclosure and soft-goods/tooling suppliers;
- firmware and test-fixture version, end-of-line test procedure, inspection criteria, packaging specification, and repair instructions;
- a build manifest containing the Git commit, tagged release, package checksum, PCB revision, approved BOM revision, manufacturer feedback, and test results.

## Companion integration boundary

The Rhoda runtime may issue high-level, non-safety-critical intents such as `rest`, `turn-toward`, `explore`, or `acknowledge`. A dedicated embedded controller must own PWM, direction, battery protection, thermal limits, watchdogs, and safe stop. The first integration artifact is a versioned command contract and simulator; no conversational process should directly drive a motor or power rail.
