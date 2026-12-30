# Prusa MK4S · DiamondBack 0.20 mm · MMU3

Experimental PrusaSlicer 2.9.8 configuration for a Prusa MK4S with MMU3, a physical 0.20 mm regular-flow nozzle, and PLA+.

> **Experimental, untested.** Prusa does not provide an official 0.20 mm MK4S MMU3 preset. This custom bundle has been checked structurally, but has not been imported into a running PrusaSlicer instance or tested on a printer. Confirm the actual nozzle size, compatible firmware, and hardware settings before printing. Do not bypass firmware nozzle or MMU checks. Follow the validation plan before unattended or lengthy prints.

## Files

- [PrusaSlicer 2.9.8 configuration bundle](MK4S_MMU3_DiamondBack_020_PrusaSlicer_2.9.8.ini) — five MMU slots, stamp-detail and HueForge print presets, IIID Max PLA+ and Polymaker PLA Pro filament presets.
- [Validation and calibration plan](MK4S_MMU3_020_Test_Plan.md) — first-layer, flow, tool-change, purge, stamp, and HueForge tests.

## Import

1. Back up your existing profiles via **File → Export → Export Config Bundle**.
2. Select **File → Import → Import Config Bundle** and open the INI file.
3. Choose **MK4S MMU3 DiamondBack 0.20 - Experimental v1** and the desired print and filament presets.
4. Verify all five nozzle diameters, MMU3 configuration, and the physical hardware; run the test plan.

Based on the official [PrusaResearch 2.5.20 settings bundle](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.20.ini), with custom fine-nozzle print and experimental tool-change parameters.
