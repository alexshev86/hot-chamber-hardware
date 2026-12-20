# Wiring

How to wire the second MCU (EBB42) to the Flashforge Adventurer 5X (AD5X) for
the hot-chamber plugin.

## Overview

A second MCU, a **BigTreeTech EBB42 (STM32G0B1)**, is required.

- **Data connection:** the EBB42 is connected to the **J28 USB** port of the
  AD5X. J28 is a **JST PH 2.0 mm, 5-pin** connector. **It is not fitted on the
  AD5X main board from the factory** — it has to be soldered on.
  (See the Kiln OS pinout:
  <https://github.com/kilnos-labs/kiln-os/blob/main/docs/pinout-ad5x.md>.)
- **Power connection:** the EBB42 is powered from one of the **DC 24 V**
  connectors on the AD5X main board. That connector is a **JST VH 3.96 mm**
  header (socket + plug). **It is not fitted on the AD5X main board from the
  factory** — it has to be soldered on. The matching power plug on the EBB42
  side is **included with the board**.
  See the power photo: [`docs/img/ebb42_power.jpg`](img/ebb42_power.jpg).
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

- Heater used: **PTC heating element, 24 V, 70 W**
  ([photo](img/heater_ptc_24v_70w.png)).
- The heater element's power switching is driven from `PB13`.
- At 24 V, 70 W is about 2.9 A — size the power wiring and the switching
  device (MOSFET/relay) for that current with margin.
- The heater is controlled by the **air temperature** (PT1000), not by the
  element temperature.

### Air temperature sensor — PT1000 via the on-board MAX31865 on `EBB42:PA4`

- Sensor used: **PT1000 RTD, 2-pin** ([photo](img/pt1000_2pin.png)).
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

- Fan used: **75 × 75 × 30 mm, 24 V DC, 2-pin**
  ([photo](img/fan_75x75x30_24v_2pin.png)).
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

### Fan sensor — thermistor on `EBB42:PA3`

- Sensor used: **ATC Semitec 104GT-2 (104NT-4-R025H42G) in a sleeve, or an
  equivalent NTC 3950** ([photo](img/ntc_104gt2_sleeve.png)).
- It measures the **heater element's own temperature** and drives the cooling
  fan.
- The shipped `plugin.cfg` uses `sensor_type: Generic 3950`. This is kept
  deliberately: for this build the `Generic 3950` curve tracks the element
  temperature closely enough for the fan's `target_temp` switching, and it is
  the safer default for generic NTC 3950 replacements.

  ```
  [temperature_fan heater_cooling_fan]
  sensor_type: Generic 3950
  sensor_pin: EBB42:PA3
  ```

  If you use the exact **ATC Semitec 104GT-2** thermistor and want the most
  accurate curve, you can switch to its dedicated Klipper sensor type:

  ```
  [temperature_fan heater_cooling_fan]
  sensor_type: ATC Semitec 104GT-2
  ```

  Both work for the cooling fan: it only switches on/off around `target_temp`,
  so a small reading difference is not critical.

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
