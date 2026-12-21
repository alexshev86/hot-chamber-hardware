# Bill of materials

Parts needed to build the actively heated chamber for the Flashforge
Adventurer 5X (AD5X) on Kiln OS.

## Electronics

| # | Part | Qty | Notes |
|---|---|---|---|
| 1 | BigTreeTech EBB42 (STM32G0B1) | 1 | Second MCU; USB firmware (not CAN). Carries the on-board MAX31865 |
| 2 | PT1000 RTD temperature sensor, 2-pin | 1 | Air temperature in the chamber. See [`docs/img/pt1000_2pin.png`](docs/img/pt1000_2pin.png) |
| 3 | Thermistor ATC Semitec 104GT-2 (104NT-4-R025H42G) in a sleeve, or equivalent | 1 | Heater element temperature (for the fan). See [`docs/img/ntc_104gt2_sleeve.png`](docs/img/ntc_104gt2_sleeve.png) |
| 4 | PTC heating element, 24 V, 70 W | 1 | Driven from `EBB42:PB13`. See [`docs/img/heater_ptc_24v_70w.png`](docs/img/heater_ptc_24v_70w.png) |
| 5 | Cooling fan, 75 × 75 × 30 mm, 24 V DC, 2-pin | 1 | Protects the heater element; `EBB42:PA0`. See [`docs/img/fan_75x75x30_24v_2pin.png`](docs/img/fan_75x75x30_24v_2pin.png) |
| 6 | USB cable to J28 | 1 | EBB42 to the AD5X J28 USB port |
| 7 | Power wiring, ferrules, connectors | — | Sized for the heater current |

## Printed and mechanical parts

See [`3d models/`](3d%20models/) for the STL and SolidWorks files.

| # | Part | Source |
|---|---|---|
| 1 | Heater mount part 1 | `3d models/stl/Heater_part1_AD5X.STL` |
| 2 | Heater mount part 2 | `3d models/stl/Heater_part2_AD5X.STL` |
| 3 | PT1000 sensor holder | `3d models/stl/PT1000_AD5X.STL` |
| 4 | Threaded heat inserts for the printed case | Local supply. See [`docs/img/heat_insert_case_1.jpg`](docs/img/heat_insert_case_1.jpg) and [`docs/img/heat_insert_case_2.png`](docs/img/heat_insert_case_2.png) |
| 5 | Fasteners (screws) | Local supply |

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
