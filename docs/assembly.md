# Assembly

Step-by-step build of the actively heated chamber for the Flashforge
Adventurer 5X (AD5X) on Kiln OS.

> **Safety first.** Mains and 24 V wiring, a heater element and a hot chamber
> are involved. Work with the printer unplugged. If you are not sure about the
> electrical side, have someone qualified check it. A heater without a working
> temperature sensor and a working cooling fan can be dangerous.

## Before you start

- Buy the parts in [`BOM.md`](../BOM.md).
- Print the parts from [`3d models/stl/`](../3d%20models/stl/):
  - `Heater_part1_AD5X.STL`
  - `Heater_part2_AD5X.STL`
  - `PT1000_AD5X.STL`
- Read [`wiring.md`](wiring.md) once before touching the wiring.

A finished build looks like this:

![Assembled hot chamber](img/assembled_overview.jpg)
![Assembled hot chamber, second view](img/assembled_overview_2.jpg)

Inside the chamber:

![Inside view 1](img/inside_view_1.jpg)
![Inside view 2](img/inside_view_2.jpg)

## 1. Print the parts

1. Print `Heater_part1_AD5X.STL` and `Heater_part2_AD5X.STL` — the heater mount.
2. Print `PT1000_AD5X.STL` — the sensor holder.
3. Use an engineering filament (ABS/ASA/PC) for parts close to the heater
   element. PLA will soften in a heated chamber.
4. Check the printed parts fit together before installing anything.
5. Fit the threaded **heat inserts** into the printed case where the screws go
   ([photo 1](img/heat_insert_case_1.jpg), [photo 2](img/heat_insert_case_2.png)),
   so the printed parts can be fastened and re-opened without stripping the
   plastic.

## 2. Mount the heater element

1. The heater is a **PTC heating element, 24 V, 70 W**
   ([photo](img/heater_ptc_24v_70w.png)).
2. Fit the heater element into `Heater_part1` and secure it with
   `Heater_part2`. See the mounted heater:
   [heater view](img/heater_view.jpg).
3. Route the element's power leads away from moving parts and sharp edges.
4. Do not connect power yet.

## 3. Mount the sensors

1. Mount the **PT1000 RTD (2-pin)** ([photo](img/pt1000_2pin.png)) in
   `PT1000_AD5X.STL`. It measures the **air temperature** in the chamber and is
   the heater's feedback sensor.
   See the installed sensor: [photo](img/pt1000_installed.jpg).
2. Mount the **ATC Semitec 104GT-2 (104NT-4-R025H42G) thermistor in a sleeve,
   or an equivalent NTC 3950** ([photo](img/ntc_104gt2_sleeve.png)) so it
   measures the **heater element's own temperature**. The cooling fan uses it.
   See the heater with the thermistor fitted:
   [photo](img/heater_thermistor.jpg).
3. Keep the PT1000 away from the element itself, so it reads the chamber air,
   not the heater.

## 4. Mount the cooling fan

1. Mount the 24 V cooling fan so it blows over the heater element.
2. This fan runs on its own, driven by the element temperature, and keeps
   running after the heater is switched off until the element cools below the
   target (40 °C by default).

## 5. Mount the EBB42

1. Fix the EBB42 (STM32G0B1) in place
   ([photo 1](img/ebb42_1.jpg), [photo 2](img/ebb42_2.jpg)).
2. Wire it as in [`wiring.md`](wiring.md). Power comes from the AD5X DC 24 V
   header — see [power photo](img/ebb42_power.jpg).
3. Connect the EBB42 to the AD5X **J28 USB** port. The EBB42 runs the **USB**
   firmware (not CAN).

## 6. First power-on

1. Double-check every connection against [`wiring.md`](wiring.md).
2. Power the printer.
3. In Kiln OS, check that the chamber sensor reads a sensible temperature and
   that the heater and fan behave as expected.
4. Run the heater's PID calibration (see the plugin's README) before relying on
   the chamber temperature.

## Related

- [Wiring](wiring.md) — pins and connections.
- [Bill of materials](../BOM.md) — parts list.
- [hot-chamber plugin](https://github.com/alexshev86/hot-chamber) — the Klipper
  config and code.
