# Animals — FOX hardware

<p align="center">
  <img src="animals-fox.png" alt="FOX, the animal-robot character" width="420">
</p>

> *An imagined origin story:* FOX began as a sketch of a small companion that
> could make its own way through the woods—curious, sturdy, and a little
> mischievous. The first question was not what it should say, but how it would
> move: two motors, a dependable power rail, and enough room for the next good
> idea. This repository keeps those first practical steps together, from the
> breadboard wiring to the boards that might one day give FOX a path of its own.

This repository is the hardware-design workspace for the FOX animal/robot build. It
currently captures the power and motor-control work needed to turn the early
prototype into a reproducible electronics design.

> **Status:** early design archive. The files are useful references and starting
> points, but this is not yet a production-ready, fully integrated board release.

## What's in here

| Area | Contents |
| --- | --- |
| `board/FOX.dch` | Draft FOX board/schematic source. Keep the original application available before editing; the format is binary. |
| `design/AP3429 3.3 Buck rev A.sch` / `.brd` | EAGLE schematic and PCB layout for an AP3429-based 3.3 V buck regulator. |
| `design/Adafruit_TB6612.sch` / `.brd` | EAGLE reference design for a TB6612FNG dual H-bridge motor driver (two DC motors or one stepper). |
| `design/*.jpg` | Board, schematic, wiring, and build-reference images. |
| `design/*.pdf` | Component datasheets and motor-driver application notes. |

## Design focus

The design is organized around two building blocks:

1. **Power:** an AP3429 switching regulator converts `VIN` to 3.3 V. The
   schematic includes the regulator, 2.2 µH inductor, input/output capacitors,
   feedback resistors, enable control, and a 1×4 header.
2. **Motion:** the TB6612FNG dual H-bridge drives motors through A/B direction
   and PWM signals, with standby, motor-power, and logic-power connections.

![FOX prototype wiring reference](design/henrybear-build.jpg)

## Working with the sources

The editable `.sch` and `.brd` files are EAGLE XML design files and should be
opened together in Autodesk EAGLE (or a compatible importer). Check that the
schematic and board remain synchronized after any change. The images and PDFs
are reference material, not manufacturing outputs.

Before ordering hardware, independently review the schematic/layout, component
ratings, connector pinouts, motor supply range, and thermal behavior. No BOM,
Gerbers, firmware, or validated assembly/test procedure is included yet.

## KiCad, FreeCAD, and manufacturing direction

The next maintained design sources belong in [`kicad/`](kicad/) for electronics
and [`freecad/`](freecad/) for mechanics. The current EAGLE files remain
migration evidence; they are not the source for a new production release once a
reviewed KiCad design exists.

[`MANUFACTURING.md`](MANUFACTURING.md) defines the gated route from design
recovery through EVT, DVT, and a traceable pilot build with a China-based
fabrication partner. It also establishes the safety boundary between a
conversational companion runtime and the dedicated embedded motor controller.

## Repository notes

The motor-driver files are named after Adafruit's TB6612 board and include
Adafruit/microBuilder library content. Preserve applicable upstream attribution
and licensing when redistributing or deriving from them. The repository itself
is distributed under [GPL-3.0](LICENSE).
