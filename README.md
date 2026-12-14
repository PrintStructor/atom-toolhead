# ATOM Toolhead

<p align="center">
  <img src="docs/images/hero.webp" alt="The ATOM toolhead flies apart into its parts" width="100%">
</p>

**A StealthChanger-compatible toolhead for VORON printers.**
Created together with Alex from **APDMachine** and developed further by **PrintStructor**.

> APDMachine × PrintStructor

---

## What is ATOM?

ATOM is a compact toolhead for tool-changing VORON printers. It runs on the **StealthChanger** system and fits the
**Fysetc CNC shuttle**. It has been running in daily use on a 6-tool VORON 2.4.

## Films

### Toolhead

The toolhead up close: Sherpa Mini, EBB36 CAN, Bambu hotend and the status LED.

https://github.com/user-attachments/assets/1596ad11-5953-4502-aec3-9c8f718d6eed

### Motion

The VORON 2.4 motion system with a tool change: 6 and 9 mm belts, FYSETC CNC shuttle, Beacon probe and CPAP cooling.

https://github.com/user-attachments/assets/ca3ec66f-345c-4820-81f2-c7aa2fa98aac

### Dock

The docks with their KNOMI displays.

https://github.com/user-attachments/assets/c02f7507-dd73-4945-9997-e2f44cab3122

<!-- TODO: films on YouTube -->


## Features

**Toolhead**
- Sherpa Mini extruder
- BTT EBB36 CAN toolhead board
- Bambu Lab hotend
- Status LEDs behind the logo on top: it shows the ATOM logo or the tool number (covers 0–6)
- OMRON switch on the extruder for tool detection
- Weight: ~255 g (measured 253–260 g with hotend, EBB36 and cables)

**Motion**
- CPAP part cooling
- Beacon probe
- MGN12 rail
- 6 mm and 9 mm belts, thanks to the Fysetc CNC shuttle

**Dock**
- Simple 4-point dock path, easy to tune
- Optional KNOMI 2 display per dock
- Silicone nozzle wiper

## Gallery

| | | |
|:-:|:-:|:-:|
| [![Status LED showing the ATOM logo or the tool number](docs/images/status-led.jpg)](docs/images/status-led.jpg) | [![ATOM toolhead](docs/images/toolhead.jpg)](docs/images/toolhead.jpg) | [![Exploded view](docs/images/exploded.jpg)](docs/images/exploded.jpg) |
| Status LED: ATOM logo or tool number | Toolhead | Exploded view |
| [![Sherpa Mini extruder](docs/images/extruder.jpg)](docs/images/extruder.jpg) | [![Rear view with the EBB36 CAN board](docs/images/rear.jpg)](docs/images/rear.jpg) | [![Six docks with KNOMI displays](docs/images/docks.jpg)](docs/images/docks.jpg) |
| Sherpa Mini extruder | Rear with EBB36 CAN | Docks with KNOMI |

## Compatibility

| | |
|---|---|
| Printer | VORON 2.4 (other VORONs: not tested yet) |
| Tool changer | StealthChanger |
| Shuttle | Fysetc CNC shuttle for StealthChanger (**not included** – get it from Fysetc) |
| Firmware | Klipper with [klipper-toolchanger-extended](https://github.com/PrintStructor/klipper-toolchanger-extended) |

## Files

```
CAD/                                   STEP files per assembly
  ATOM Toolhead SC CNC Mount.step.zip  toolhead (zipped: 138 MB unpacked, over GitHub's 100 MB limit)
  ATOM Motion.step                     motion parts
  ATOM Dock.step                       dock
STL/                                   print-ready parts
  ATOM TOOLHEAD/
  ATOM MOTION/
  ATOM DOCK/
docs/                                  BOM, printing and assembly guide
klipper/                               pointer to the Klipper configuration
```

**File name prefixes in `STL/`**

| Prefix | Meaning |
|---|---|
| `[optional]_` | alternative or add-on part, only print it if you need it |
| `[opaque]_` | print in an opaque filament |
| `[translucent]_` | print in a translucent filament, so the logo LED shines through |

**Tool number:** `STL/ATOM TOOLHEAD/0.stl` … `6.stl` are the covers for the back-lit logo LED, one per tool number.
Print the one that matches the tool.

**Dock with or without KNOMI:** print `TOP 2020.stl` for the plain dock, or `[optional]_TOP 2020 KNOMI2.stl` plus the
two `[optional]_KNOMI 2 …` parts for the KNOMI version.

## Documentation

- [Bill of materials](docs/BOM.md)
- [Printing](docs/PRINTING.md)
- [Assembly](docs/ASSEMBLY.md)
- [Klipper configuration](klipper/README.md)

## Credits

See [CREDITS.md](CREDITS.md). Third-party parts in the STEP assemblies are listed in [NOTICE.md](NOTICE.md).

## License

[GPL-3.0](LICENSE). Third-party parts keep their own licenses, see [NOTICE.md](NOTICE.md) – this includes one STL
(the optional Sherpa Mini filament switch housing, CC BY-NC-SA 4.0).
