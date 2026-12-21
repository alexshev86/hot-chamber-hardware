# hot-chamber-hardware

Hardware and mechanical files for the **hot-chamber** project: an actively
heated chamber for the Flashforge Adventurer 5X (AD5X) running Kiln OS.

## ⚠️ Important: power budget

The AD5X has a **150 W power supply**. Never run the **chamber heater and the
nozzle heater at the same time from cold** — the combined inrush trips the PSU
(overpower / undervoltage shutdown). Holding a temperature needs far less power
than the initial warm-up, so warm the chamber first, then print, then re-enable
the chamber:

1. Turn the chamber heater on and set the chamber temperature you want.
2. Wait until the chamber reaches that temperature.
3. Turn the chamber heater **off**.
4. Start the print job.
5. Wait for the start G-code to finish (the nozzle has reached its printing
   temperature).
6. Turn the chamber heater back on at your target temperature.

Once warm, the chamber only needs a fraction of the power to **hold** its
temperature, so it can run together with the nozzle heater during printing.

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
