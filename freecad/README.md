# FreeCAD mechanical source

This directory is the target source of truth for FOX/Rhoda mechanical design: enclosure, mounts, drive train, service access, soft-goods interfaces, and the full assembly.

## First mechanical release

1. Define a parametric assembly around the reviewed PCB outline, connector access, battery envelope, motors, wheel or leg geometry, and centre of mass.
2. Model mounting points, cable routing, strain relief, heat paths, service access, and the safe-stop/charging interface before styling the enclosure.
3. Add manufacturing drawings, tolerances, material specifications, finish requirements, and revision identifiers to every fabricable part.
4. Export only reviewable derivative geometry from a tagged FreeCAD source revision; keep the native source files authoritative.

The first physical form should privilege stability, repairability, and safe interaction over cosmetic complexity. Manufacturing release is governed by [`../MANUFACTURING.md`](../MANUFACTURING.md).
