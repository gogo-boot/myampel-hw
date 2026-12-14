# MyAmpel Hardware

Hardware design files for **MyAmpel** — an ESP32-C3 train signal toy for kids.

Firmware lives in a separate repository (`myampel`).

## Contents

| Directory | Description | Tool |
|-----------|-------------|------|
| [`pcb-design/`](pcb-design/) | PCB design: schematic and board layout | [KiCad](https://www.kicad.org/) |
| [`enclosure-design/`](enclosure-design/) | 3D enclosure (case) design | [FreeCAD](https://www.freecad.org/) |

## PCB (`pcb-design/`)

Open `myampel.kicad_pro` in KiCad.

- `myampel.kicad_sch` — schematic
- `myampel.kicad_pcb` — board layout
- `sym-lib-table`, `fp-lib-table` — symbol and footprint library tables

## Enclosure (`enclosure-design/`)

Open `3d.FCStd` in FreeCAD. Export parts as STL/STEP for 3D printing.
