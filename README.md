<!-- DRAFT – text and feature list still need approval before publishing -->

# ATOM Toolhead

<!-- TODO: hero loop (MP4) from the ATOM Toolhead film -->
<!-- ![ATOM Toolhead](docs/images/hero.gif) -->

**A StealthChanger-compatible toolhead for VORON printers.**
Created together with Alex from **APDMachine** and developed further by **PrintStructor**.

> APDMachine × PrintStructor

---

## What is ATOM?

ATOM is a compact toolhead for tool-changing VORON printers. It runs on the **StealthChanger** system and fits the
**Fysetc CNC shuttle**. It has been running in daily use on a 6-tool VORON 2.4.

<!-- TODO: links to the three films (Toolhead, Motion, Dock) -->

## Features

**Toolhead**
- Sherpa Mini extruder
- BTT EBB36 CAN toolhead board
- Bambu Lab hotend
- Status LEDs and a back-lit ATOM logo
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

<!-- TODO: renders from the film pipeline (toolhead, motion, dock with/without KNOMI, exploded view) -->
<!-- | ![Toolhead](docs/images/toolhead.jpg) | ![Motion](docs/images/motion.jpg) | ![Dock](docs/images/dock.jpg) | -->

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
| `[diffus_` | print in a diffuse (light-transmitting) filament <!-- TODO: confirm, rename to [diffuse]_ ? --> |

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
