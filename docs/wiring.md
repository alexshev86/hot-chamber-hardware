# Wiring

How to wire the second MCU (EBB42) to the Flashforge Adventurer 5X (AD5X) for
the hot-chamber plugin.

## Overview

A second MCU, a **BigTreeTech EBB42 (STM32G0B1)**, is required.

- **Connection:** the EBB42 is connected to the **J28 USB** port of the AD5X
  (see the Kiln OS pinout:
  <https://github.com/kilnos-labs/kiln-os/blob/main/docs/pinout-ad5x.md>).
- **Firmware:** the EBB42 runs the **USB** firmware (communication over USB,
  **not CAN**).
- **More about the board:** <https://github.com/bigtreetech/EBB>

The `[mcu EBB42]` section is declared by the hot-chamber plugin so it works
standalone. If another plugin (e.g. `power-off-button`) declares the same MCU,
Klipper merges the sections and prints a warning — this is not an error.

## Pin map

| Function | Pin | Sensor / device |
|---|---|---|
| Chamber heater | `EBB42:PB13` | Heater element |
| Air sensor (MAX31865, PT1000, 2-wire) | `EBB42:PA4` | PT1000 RTD (chamber air) |
| Cooling fan | `EBB42:PA0` | 24 V fan over the element |
| Fan sensor (NTC 3950) | `EBB42:PA3` | Element temperature |

## Connections

### Chamber heater — `EBB42:PB13`

- The heater element's power switching is driven from `PB13`.
- Size the power wiring and switching device for the heater's current.
- The heater is controlled by the **air temperature** (PT1000), not by the
  element temperature.

### Air temperature sensor — PT1000 via the on-board MAX31865 on `EBB42:PA4`

- The EBB42 has a **MAX31865** on the board itself, so no separate RTD module
  is needed: connect the PT1000 directly to the board.
- The PT1000 is read in **2-wire** mode.
- Wiring is defined in the plugin's `plugin.cfg`:

  ```
  [heater_generic chamber]
  heater_pin: EBB42:PB13
  sensor_type: MAX31865
  sensor_pin: EBB42:PA4
  spi_bus: spi1
  rtd_nominal_r: 1000
  rtd_reference_r: 4300
  rtd_num_of_wires: 2
  ```

- `rtd_nominal_r: 1000` is the PT1000's 1000 Ω at 0 °C.
- `rtd_reference_r: 4300` is the reference resistor on the EBB42's on-board
  MAX31865. If the readings are wrong, check this value against your board
  revision (a reference of 4300 Ω is for PT1000, not for a PT100).

### Cooling fan — `EBB42:PA0`

- The fan is driven from `PA0`.
- It turns on when the element is hotter than `target_temp` (40 °C by default)
  and off when it cools below it.
- It works independently of the heater state: it keeps running after the heater
  is switched off until the element cools.

  ```
  [temperature_fan heater_cooling_fan]
  pin: EBB42:PA0
  sensor_type: Generic 3950
  sensor_pin: EBB42:PA3
  target_temp: 40
  ```

### Fan sensor — NTC 3950 on `EBB42:PA3`

- The NTC 3950 measures the **heater element's own temperature** and drives the
  cooling fan.

## After wiring

1. Check the `[mcu EBB42]` serial in `plugin.cfg`. It is specific to your
   board:

   ```
   [mcu EBB42]
   serial: /dev/serial/by-id/usb-Klipper_stm32g0b1xx_<serial>-if00
   ```

   Find your serial with `ls /dev/serial/by-id/` on the printer.

2. Restart Klipper and check the sensor readings before enabling the heater.

## Related

- [Assembly](assembly.md) — step-by-step build.
- [Bill of materials](../BOM.md) — parts list.
- [hot-chamber plugin](https://github.com/alexshev86/hot-chamber) — the Klipper
  config and code.
