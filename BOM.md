# Bill of materials

Parts needed to build the actively heated chamber for the Flashforge
Adventurer 5X (AD5X) on Kiln OS.

## Electronics

| # | Part | Qty | Notes |
|---|---|---|---|
| 1 | BigTreeTech EBB42 (STM32G0B1) | 1 | Second MCU; USB firmware (not CAN). Carries the on-board MAX31865 |
| 2 | PT1000 RTD temperature sensor | 1 | Air temperature in the chamber |
| 3 | NTC 3950 thermistor | 1 | Heater element temperature (for the fan) |
| 4 | Chamber heater element | 1 | Driven from `EBB42:PB13` |
| 5 | Cooling fan (24 V) | 1 | Protects the heater element; `EBB42:PA0` |
| 6 | USB cable to J28 | 1 | EBB42 to the AD5X J28 USB port |
| 7 | Power wiring, ferrules, connectors | — | Sized for the heater current |

## Printed and mechanical parts

See [`3d models/`](3d%20models/) for the STL and SolidWorks files.

| # | Part | Source |
|---|---|---|
| 1 | Heater mount part 1 | `3d models/stl/Heater_part1_AD5X.STL` |
| 2 | Heater mount part 2 | `3d models/stl/Heater_part2_AD5X.STL` |
| 3 | PT1000 sensor holder | `3d models/stl/PT1000_AD5X.STL` |
| 4 | Fasteners (screws, inserts) | Local supply |

> Print in a material that withstands the chamber temperature. The chamber
> target is well under 80 °C (see the plugin's `[heater_generic chamber]`
> `max_temp`), but the parts near the element should be printed in an
> engineering filament (e.g. ABS/ASA or PC), not PLA.

## Notes

- The EBB42 runs the **USB** firmware (communication over USB, not CAN).
- The `[mcu EBB42]` section is declared by the hot-chamber plugin, so the
  hardware works standalone; another plugin declaring the same MCU is merged by
  Klipper (a warning, not an error).
- Pin map: see [`docs/wiring.md`](docs/wiring.md).
