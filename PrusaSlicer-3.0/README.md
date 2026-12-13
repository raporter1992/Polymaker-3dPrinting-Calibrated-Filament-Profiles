# PrusaSlicer 3.0 Filament Profiles

> **These files are for PrusaSlicer 3.0 only.** They will not load in PrusaSlicer 2.x.
> If you use PrusaSlicer 2.x, use the `.ini` profiles in the [`Core-One/`](../Core-One) and [`MK4S/`](../MK4S) folders instead.

> **PrusaSlicer 3.0 is still a preview release** (alpha at the time of writing). The profile format may change before the stable release, and these files may need updating when it does.

## What's different from the 2.x profiles

PrusaSlicer 3.0 replaces the old `.ini` preset files with a new YAML format, and the biggest change is that **one filament profile can now support multiple printers and nozzles in a single file**.

**In PrusaSlicer 2.x**, a filament profile applies to one printer/nozzle combination. Calibrating the same filament on a Core One 0.4 and an MK4S HF0.4 meant two separate `.ini` files. That's why the 2.x profiles in this repository are split into `/<Printer>/<Nozzle>/<Filament>/` folders.

**In PrusaSlicer 3.0**, a single filament file can hold settings for every printer and nozzle it supports. It does this with three parts:

- **`condition`** at the top of the file lists which printers and nozzles the profile is available for. On any other printer or nozzle, the profile doesn't appear.
- **`values`** at the top level are shared by every supported printer and nozzle (for example density, cost, spool weight and retraction).
- **`variants`** are nested blocks, each with its own `condition`, that override values for a specific printer, then for a specific nozzle on that printer. PrusaSlicer picks the variant that matches the printer and nozzle you have selected.

Simplified example from the Panchroma PLA profile:

```
values:                                # shared by all printers/nozzles
  filament_density: 1.32
variants:
- condition: printer.base_model == "COREONE"
  variants:
  - condition: tool.nozzle_diameter == 0.4
    values:
      filament_max_volumetric_speed: 20  # Core One 0.4 only
- condition: printer.model=~/(MK4S|MK3.9S)/
  variants:
  - condition: tool.nozzle_diameter == 0.4
    variants:
    - condition: tool.nozzle_high_flow
      values:
        filament_max_volumetric_speed: 27  # MK4S HF0.4 only
```

So in this folder there is **one file per filament** that covers the Core One and the MK4S, instead of one file per printer/nozzle/filament combination. In PrusaSlicer 3.0 you install one file and select your printer and nozzle as usual, and the correct calibrated values are applied automatically.

Each file only sets two kinds of values explicitly:

1. **Vendor data** — from Polymaker's published specifications and the measured spool.
2. **Calibrated values** — from the calibration process described in the [root README](../README.md#calibration-methodology).

Everything else is inherited from Prusa's own system filament profiles (Generic PLA / PETG and their parents) that ship with PrusaSlicer 3.0. The files depend on those system profiles being present.

## Coverage

| Printer | Nozzle | Source of values |
|---|---|---|
| Prusa Core One / Core One+ | 0.4 mm standard | Core One 0.4 calibration |
| Prusa MK4S / MK3.9S | 0.4 mm High Flow | MK4S HF0.4 calibration |
| Prusa MK4S / MK3.9S | 0.4 mm standard | Core One 0.4 calibration (same hotend, heater and standard nozzle); not separately tested on an MK4S |

**Not covered yet:** the MK4S 0.6 mm High Flow profiles from the 2.x set have not been converted to 3.0. Use the 2.x `.ini` files for that nozzle.

## Folder Layout

The 2.x profiles are organized by printer, then nozzle, then filament. A 3.0 file covers every supported printer and nozzle at once, so the printer and nozzle levels are dropped here and each filament gets its own folder:

```
/PrusaSlicer-3.0/<Filament>/<Filament>_PrusaSlicer-3.0_04mm_vX.yaml
```

Filament folder names match the ones used by the 2.x profiles. The `04mm` part of the filename means the file covers 0.4 mm nozzles only.

| Folder | Filament |
|---|---|
| `Panchroma-PLA/` | Panchroma PLA |
| `Panchroma-Matte/` | Panchroma Matte PLA |
| `Panchroma-PLA-Celestial/` | Panchroma Celestial PLA |
| `Panchroma-CoPE/` | Panchroma CoPE |
| `Polymaker-HT-PLA/` | Polymaker HT-PLA |
| `Polymaker-PETG/` | Polymaker PETG |

## Versioning

Versioning follows the same per-filament `vX` scheme as the rest of the repository (see [Versioning](../README.md#versioning)). The 3.0 profiles start at `v1.0`, independent of the version numbers of the 2.x `.ini` files.

## Scope

The same hardware scope and disclaimer as the rest of this repository apply. See [Scope and Disclaimer](../README.md#scope-and-disclaimer) and [Testing Environment](../README.md#testing-environment).
