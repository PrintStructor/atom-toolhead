<!-- Counted from the visible parts of the Fusion model "ATOM Toolchanger T0 Assembly" on 28.11.2026 -->

# Bill of materials

Counted from the visible parts of the CAD model (one tool: toolhead + dock, plus the motion parts that exist once per
printer). Screw lengths are measured from the geometry. BHCS = button head (ISO 7380), SHCS = socket head cap screw
(ISO 4762), FHCS = flat head (ISO 10642).

## Toolhead (per tool)

| Qty | Part | Note |
|---:|---|---|
| 1 | BTT EBB36 CAN | toolhead board |
| 2 | Standoffs for the EBB36 | included with the EBB36 (shorten if needed) or printed |
| 1 | Bambu Lab X1 series hotend | |
| 1 | 3010 fan | hotend fan |
| 1 | Sherpa Mini extruder with NEMA14 | see [Sherpa Mini](#sherpa-mini-per-tool) below |
| 1 | OMRON microswitch | tool detection |
| 1 | WS2812B LED | status LED behind the logo / tool number |
| 2 | RGB LED, Sequin size | nozzle light, in the grill shell |
| 3 | Dowel pin 4 × 12 mm, rounded | |
| 2 | M3 × 12 BHCS | 3010 fan |
| 3 | M3 × 6 BHCS | behind the dowel pins |
| 2 | M3 × 6 BHCS | grill, from the side |
| 2 | M3 × 8 FHCS | grill |
| 2 | M2 × 10 self-tapping screw | |
| 1 | PTFE tube 4 mm OD, 37.5 mm | |
| 1 | OMRON microswitch | optional, only for the filament switch housing |

**Plus, depending on the mount version:**

| | Magnet version (recommended) | FHCS version |
|---|---|---|
| STL | `ATOM TC SC Unibody Sherpa 6x3 Magnets.stl` | `[optional]_Atom TC SC Unibody Sherpa FHCS M3.stl` |
| Magnet 6 × 3 mm | 5 | 2 |
| M3 heat-set insert (M3 × 5 × 4) | 7 | 6 |
| Screws for the mount | – | 3 × M3 × 6 FHCS, included with the Fysetc CNC shuttle |

The magnet version holds the toolhead more firmly on the shuttle.

## Sherpa Mini (per tool)

Motor, screws, bearings and gears of the Sherpa Mini follow the official bill of materials in the
[Sherpa Mini repository](https://github.com/Annex-Engineering/Sherpa_Mini-Extruder). A Sherpa Mini kit works as well.

## Dock (per tool)

The hardware is the same for the dock with and without KNOMI.

| Qty | Part | Note |
|---:|---|---|
| 2 | M5 × 10 BHCS | |
| 2 | M3 × 16 SHCS | |
| 2 | M3 × 30 BHCS | |
| 2 | M3 × 8 BHCS | |
| 2 | Magnet 6 × 3 mm | |
| 5 | M3 heat-set insert | |
| 1 | Silicone parking pad (U1 style wiper) | |
| 1 | BTT KNOMI 2 | optional |

## Motion (once per printer)

| Qty | Part | Note |
|---:|---|---|
| 1 | Fysetc CNC shuttle for StealthChanger | not included in this repository |
| 1 | Beacon probe (RevH, low profile) | |
| 1 | OMRON limit switch | X endstop |
| 6 | M3 × 6 BHCS | |
| 3 | M3 × 8 BHCS | |
| 2 | M3 × 16 BHCS | |
| 10 | M3 heat-set insert (M3 × 5 × 4) | |
| 2 | Magnet 6 × 3 mm | |
| 2 | M3 drop-in T-nut for 2020 | |

## Totals for 6 tools (magnet version, without the Sherpa Mini)

| Qty | Part |
|---:|---|
| 82 | M3 heat-set insert |
| 44 | Magnet 6 × 3 mm |
| 36 | M3 × 6 BHCS |
| 15 | M3 × 8 BHCS |
| 12 | M3 × 12 BHCS |
| 2 | M3 × 16 BHCS |
| 12 | M3 × 30 BHCS |
| 12 | M3 × 16 SHCS |
| 12 | M5 × 10 BHCS |
| 12 | M3 × 8 FHCS |
| 12 | M2 × 10 self-tapping screw |
| 18 | Dowel pin 4 × 12 mm |
| 6 | OMRON microswitch |
| 1 | OMRON limit switch (X endstop) |
| 6 | WS2812B LED |
| 12 | RGB LED, Sequin size |
| 6 | Silicone parking pad |
| 6 | PTFE tube 4 mm OD, 37.5 mm |
| 2 | M3 drop-in T-nut for 2020 |
