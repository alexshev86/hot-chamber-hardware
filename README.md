# hot-chamber-hardware

Hardware and mechanical files for the **hot-chamber** project: an actively
heated chamber for the Flashforge Adventurer 5X (AD5X) running Kiln OS.

This repository holds everything that is **not** needed on the printer:

- **`3d models/`** — printable and CAD parts (see below).
- **`docs/`** — assembly and wiring documentation.
- **`BOM.md`** — bill of materials (the parts to buy).

The Klipper plugin itself (config and code) lives in the separate
[hot-chamber](https://github.com/alexshev86/hot-chamber) repository. Kiln OS
clones a plugin repository **in full** onto the printer, with no way to exclude
files, so the 3D models and hardware documentation are kept here instead.

## Contents

| Path | What it is |
|---|---|
| `3d models/stl/` | STL files for 3D printing |
| `3d models/sld/` | SolidWorks source files (`.SLDPRT`) |
| `docs/assembly.md` | How to assemble the heated chamber |
| `docs/wiring.md` | How to wire the EBB42 to the AD5X |
| `docs/img/` | Photos of the parts |
| `BOM.md` | Bill of materials |

## 3D models

`3d models/stl/` — print-ready STL files:

- `Heater_part1_AD5X.STL`
- `Heater_part2_AD5X.STL`
- `PT1000_AD5X.STL`

`3d models/sld/` — SolidWorks source files for the same parts:

- `Heater_part1_AD5X.SLDPRT`
- `Heater_part2_AD5X.SLDPRT`
- `PT1000_AD5X.SLDPRT`

Print the STL files directly. Open the `.SLDPRT` files in SolidWorks to change
the models.

## Documentation

- [Bill of materials](BOM.md) — parts to buy.
- [Assembly](docs/assembly.md) — step-by-step build.
- [Wiring](docs/wiring.md) — EBB42 connections and pins.

## Related

- **Plugin (software):** [hot-chamber](https://github.com/alexshev86/hot-chamber)
  — the Kiln OS plugin: `[heater_generic chamber]`, PT1000/MAX31865 sensor,
  heater cooling fan and `[verify_heater chamber]`.

## Licence

GPL-3.0, as Kiln OS and the hot-chamber plugin.
