# MK4S + MMU3 + 0.20 mm DiamondBack: validation plan (v2)

**Status: experimental v2, not a certified or printer-tested profile.** The v1 bundle caused a PrusaSlicer import crash; the exact cause is not established. V2 matches the full user-exported 2.9.8 profile schema, retains the installed 0.4 mm system variant/inheritance as metadata, and sets actual nozzle diameter independently to 0.20 mm in all five slots. The original nozzle and MMU checks remain enabled. Prusa's published MK4S MMU3 presets are regular-flow 0.4 and 0.6 mm and high-flow 0.4 mm. The custom bundle adapts the official regular-flow 0.4 mm MMU3 machine profile and the 0.25 mm detail print profile. The physical nozzle must actually be 0.20 mm; do not bypass firmware nozzle, model or MMU checks. If your firmware does not let you configure 0.20 mm or rejects the G-code, stop and obtain support for that particular hardware/firmware combination. All machine motion and MMU-specific setup/checks are preserved; the initial extrusion/purge is deliberately slowed and reduced. Toolchange loading/ramming/stamping rates are conservative, unvalidated starting values, not guaranteed to produce usable tips. Keep the same hotend geometry and cooling distances as the MK4S MMU3 original. Never use an abrasive, glitter-filled or other particle-filled material through this experimental 0.20 mm setup. 

## 0. Import and inspect (before heating)

- Back up existing presets: File > Export > Export Config Bundle. Start by importing the sectionless **MK4S_MMU3_020_Stamp_Import_Config.ini** via **File > Import > Import Config** (NOT Import Config Bundle). If it works, save the temporary profiles under new names. Separately try the full **MK4S_MMU3_DiamondBack_020_PrusaSlicer_2.9.8.ini** via **File > Import > Import Config Bundle**. The HueForge sectionless file uses Import Config as well. If either route crashes, record which file/menu was used, OS, and crash log; do not repeatedly import the same failing file.
- Choose **MK4S MMU3 DiamondBack 0.20 - Experimental v2**; confirm 5 logical extruders, each 0.20 mm, single-extruder multi-material enabled, standard (not high-flow) nozzle, 250 x 210 mm bed, wipe tower enabled. Do not confuse the 0.4 mm inherited `printer_variant` identity with actual `nozzle_diameter`, which must be 0.2 on all five logical extruders. Check Printer Settings > Extruder 1 through 5.
- Confirm physical nozzle manufacturer/part number/diameter, correct Nextruder installation, printer and MMU firmware compatibility, and hardware nozzle configuration. Run the manufacturer's MMU calibration and verify FINDA and extruder filament sensors. Keep firmware checks enabled.
- Choose the appropriate filament preset in every slot. Default profile temps are 215°C first layer / 210°C after, 60°C smooth PEI bed, 2.0 mm³/s print volumetric limit, provisional M572 pressure advance 0.10. Confirm filament spool's temperature range. Dry as manufacturer specifies if needed. Select actual spool colors (preset colors are placeholders).
- Slice a single 20 x 20 x 0.24 mm box. Inspect the preview in Extrusion width / Speed / Volumetric flow views, verify only the assigned slot is used and no wipe tower is needed for single-color printing. Save plain-text G-code for inspection (binary G-code is off in this profile); confirm nozzle check commands and correct MK4S/MMU3 identifiers. Do not proceed if the slicer reports errors or printer indicates a mismatch. No G-code is provided with this bundle.

## 1. Single-slot first layer and fine details

**Test:** 20 x 20 x 0.24 mm box, stamp preset; test each PLA+ separately. Monitor the initial purge and first layer continuously. Start with a freshly cleaned smooth PEI sheet. For the stamp, face down, 0.12 mm first layer and 0.08 mm thereafter; nominal external perimeter 0.21 mm, first layer 0.22 mm. A second flat box using HueForge's 0.16 mm first layer / 0.24 mm first-layer width helps verify adhesion at its different first layer.

**Pass:** no grinding/clicking, no repeated underextrusion, reliable initial prime, uniform lines without visible gaps/raised ridges, no nozzle collision. If extrusion is weak or the purge fails to clean the nozzle, cancel, check installation/filament path, then re-test. Do not increase flow to force filament through a suspect nozzle. If elephant foot pinches narrow gaps, tune compensation in 0.02 mm steps (starting 0.06 mm), not global XY scale. Run a small temperature tower and choose the lowest clean, well-bonded temperature within the spool specification; try 200–220°C in 5°C steps for these PLA+ materials (within their labeled ranges).

## 2. Flow and pressure advance (each filament/color)

**Test:** a thin-wall or multi-line calibration coupon, a pressure-advance corner test, and a small 20 x 20 x 4 mm solid tile. Keep speeds, cooling and layer height constant while adjusting flow. Start extrusion multiplier at 1.00; adjust in small increments (~0.01), then verify corners. Starting PA = 0.10 is based on the nearest smaller official 0.25 mm nozzle setting, not calibrated for 0.20 mm; tune with the printer-appropriate calibration procedure. Stay at 2.0 mm³/s until printing reliability is established.

**Pass:** clean top surface with no gaps/ridges, consistent walls and crisp corners. Record final temperature, multiplier and PA individually for IIID Max and Polymaker and for any unusually pigmented color. Use the same print layer height for tests as intended work.

## 3. MMU single swaps and tip formation

**Test:** after the single-slot tests pass, print a small 20 x 20 x 2 mm solid tile at 0.08 mm layers. In Preview assign auto extruder changes at several layer boundaries (not manual M600 color changes). Use two dry, similar PLA spools at first; keep wipe tower on and do not wipe into the model or infill. Inspect the tower placement and monitor each change. Start with 80 mm³ configured purge, 125% wipe-tower flow and 100% filament purge multiplier. Toolchange starting parameters are intentionally conservative: 3 mm/s final loading, 25 mm/s initial loading, 12 mm/s stamping, 3.2–4.8 mm³/s ramming over 3 seconds. The ramming / stamping values are experimental; they are not validated by Prusa for a 0.20 mm nozzle. Cool/unload/parking distances and machine MMU setup remain inherited. The printer's unload/start timing estimate is still inherited.

**Pass:** a single swap completes without intervention; no grinding, jam, sensor fault or tower instability. After unloading a test strand, inspect it with the printer idle/cool enough to handle safely. Look for a clean tip without a long string, large bulb or sharp kink that cannot travel through the filament path. Never pull a hot strand from the print head or force a stuck filament. Repeat ten consecutive swaps between two spools before moving to five-slot testing. If failure is tip-related, stop and diagnose one change at a time (temperature first, then loading/ramming/stamping as needed); do not run a lengthy automated swap sequence while unreliable.

## 4. Five slots and color purity

**Test:** repeat the small tile with a sequence visiting slots 1, 2, 3, 4, 5, then repeat the cycle. Include IIID Max and Polymaker, and a light/dark pair. Use PrusaSlicer's automatic extruder changes (T0–T4) on the vertical Preview layer slider, and verify actual layer boundaries and tool colors. A dark-to-white change is the worst-case contamination check. Default purge is 80 mm³. In Plater > Purging volumes, set custom transition-specific values only after seeing test results; increase dark-to-light by e.g. 20–30 mm³ per retry. Do not reduce purge volume until clean transitions have been proven. Keep tower stability and volume/bed-space in mind; 0.20 mm purge lines are slow. 

**Pass:** all five slots load and unload; at least 10 consecutive automatic tool changes, zero intervention, no off-color streaks at the start of the next layer, purge tower intact. Record specific failed transition(s), purge volumes, number of retries, and tip appearance. If no reliable 0.20 mm toolchange settings can be established, use a supported MMU nozzle/profile instead of forcing the experimental combination.

## 5. Wax seal stamp qualification

- Slice the revised mirrored R & H STL using **0.08mm STAMP DETAIL - MK4S MMU3 0.20 v2** and a single assigned spool. Rotate the face-up STL by 180° so the engraved face is against the clean smooth plate. Use no supports inside the engraving or M8 socket. Review layers 1–12 carefully; ensure open loops, separate R/H/ampersand and separate borders. Rendered geometry: ampersand openings about 0.47 and 0.67 mm, nearest letter gap ~0.86 mm, nearest ring gap ~0.42 mm; microscopic decorative pockets may still not be printable.
- Start with a short lower-section detail test: in the slicer, cut an approximately 1.5–2 mm slice from the face of the stamp (keep face section only). Print, inspect the monogram with magnification, check for blocked holes/stringing. For an M8 fit test, cut the socket-side section or print the whole stamp after the detail test. Use calibrated XY and flow, not a global scale change. Test the M8 x 1.25 handle gently, by hand; if too tight, adjust SCAD thread_clearance in 0.05–0.10 mm diametral increments and re-render. Do not force the screw into the PLA+.
- Pass: legible R & H in wax, open ampersand, clean border, no wax sticking or warping, smooth handle fit without cracking. PLA+ is not a heat-resistant metal stamp: check actual wax temperature against the material's heat limits; use short contact with cooled wax and stop if softening or distortion occurs. For repeat hot-wax use consider a more heat-resistant material or metal stamp.

## 6. HueForge qualification

- Use **0.08mm HUEFORGE - MK4S MMU3 0.20 v2**. It defaults to 0.08 mm layers, 0.16 mm first layer, 100% rectilinear infill, one perimeter, wipe tower on, no wiping into the print, no ironing. Before slicing a HueForge model, match the first layer, regular layer height and Z heights specified in that individual HueForge project. Do not blindly change these on an existing project: color changes depend on exact thickness. Use no variable layer height for HueForge.
- Print a small swatch/stepped tile using the project layer heights and a known color sequence; select actual filament colors and correct transmission distances in HueForge. Use automatic extruder changes on the Preview layer slider, not M600. Compare the assigned slot and Z height of each transition to the HueForge instructions. Test a small crop of the actual artwork before a large print. Ensure no stray purge lines, clean surface, correct colors and blending at the intended layers.
- Pass: five-slot swap test passed, no contamination, uniform opaque/transparent layers as predicted, actual layer changes match the design. Save a project-specific 3MF with the confirmed changes and purge matrix.

## Record after each test

| Date / test | Slot & filament/color | Nozzle temp / flow multiplier / PA | Layer height / line width | From→to purge mm³; number of successful swaps | Surface or tip observations | Pass / fail & next change |
|---|---|---|---|---|---|---|
| | | | | | | |

## References

- Prusa custom nozzle profiles: https://help.prusa3d.com/article/creating-profiles-for-different-nozzles_127540
- Prusa import/export profiles: https://help.prusa3d.com/article/how-to-import-and-export-custom-profiles-in-prusaslicer_382766
- Official PrusaResearch configuration 2.5.20: https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.20.ini
- Prusa MMU purge volumes: https://help.prusa3d.com/article/purging-volumes-mmu_125097
- Prusa MMU ColorPrint: https://help.prusa3d.com/article/colorprint-with-the-mmu_124861
- DiamondBack nozzle general recommendations: https://www.sliceengineering.com/products/diamondback-nozzle
- Polymaker PolyLite PLA Pro: https://polymaker.com/product/polyLite-pla-pro/
- IIID Max PLA+: https://iiidmax.com/collections/iiid-max/products/iiid-max-high-speed-pla (if using non-High-Speed PLA+, confirm your particular spool specification)
