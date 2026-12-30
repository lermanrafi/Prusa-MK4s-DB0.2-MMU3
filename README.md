# Prusa MK4S · DiamondBack 0.20 mm · MMU3

Experimental PrusaSlicer 2.9.8 presets for a Prusa MK4S with MMU3, a physical 0.20 mm regular-flow nozzle, and PLA+.

> **Experimental v2, untested.** Prusa does not provide an official 0.20 mm MK4S MMU3 preset. V1 caused an import crash. V2 was rebuilt in the full format of a normal 2.9.8 export and structurally validated, but actual import and physical printing are not yet verified. Confirm the physical nozzle size, compatible firmware, and hardware settings before printing. Do not bypass firmware nozzle or MMU checks. Follow the validation plan before unattended or lengthy prints.

## Files and correct import methods

| File | Import menu |
| --- | --- |
| [Stamp single config](MK4S_MMU3_020_Stamp_Import_Config.ini) | File > Import > Import Config |
| [HueForge single config](MK4S_MMU3_020_HueForge_Import_Config.ini) | File > Import > Import Config |
| [Full configuration bundle](MK4S_MMU3_DiamondBack_020_PrusaSlicer_2.9.8.ini) | File > Import > Import Config Bundle |
| [Validation and calibration plan](MK4S_MMU3_020_Test_Plan.md) | Read before printing |

Start with the **Stamp single config** to isolate the importer problem. Save any successfully imported temporary printer, print, and filament settings as new custom presets. The full bundle supplies one five-slot MMU3 printer, two print presets, and IIID Max PLA+ and Polymaker PLA Pro filament presets.

## What's changed in v2

- Uses complete preset fields and five-element extruder vectors from the PrusaSlicer 2.9.8 export format.
- Retains the installed `Original Prusa MK4S MMU3 0.4 nozzle` system preset identity and variant `0.4` for inheritance compatibility. This is **metadata only**; `nozzle_diameter = 0.2,0.2,0.2,0.2,0.2` determines the actual settings and nozzle validation. Verify all five physical/logical entries after import.
- Keeps all original MK4S/MMU3 machine and nozzle checks, and the conservative experimental prime and tool-change settings from v1.
- Provides sectionless single-config fallbacks and excludes project-only settings from bundle print sections.
- Does not include any other installed presets or physical-printer connection information.

## Before printing

1. Back up existing profiles via **File > Export > Export Config Bundle**.
2. Import the Stamp single config using the matching menu above. Check that the slicer stays open, all five slots are available, and the actual nozzle size is 0.20 mm. Then save new custom presets and/or try the full bundle.
3. Verify your firmware supports your actual installed nozzle, and run the test plan. Use only plain non-filled PLA+ while qualifying the fine nozzle.
4. If PrusaSlicer crashes, record the exact file/menu, operating system, and crash log. Do not use a profile that cannot be imported and verified.

Based on the official [PrusaResearch 2.5.20 settings bundle](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.20.ini), with custom fine-nozzle print and experimental tool-change parameters.
