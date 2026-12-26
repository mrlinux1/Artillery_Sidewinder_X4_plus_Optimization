# Artillery Sidewinder X4 Plus – Complete Klipper, Moonraker & OrcaSlicer Configuration (v7.4)

> **Important Safety Notice:** Never use `PROBE_CALIBRATE` via the Fluidd console on the stock Artillery firmware! Because Artillery's `[homing_override]` already applies `z_offset` during `G28`, using `PROBE_CALIBRATE` double-counts the offset and shifts the bed mesh into negative values (`-1.5 mm` to `-5.9 mm`), leading to `Move out of range` errors or nozzle crashes into the build plate.  
> **Always set Z-offset via the touchscreen display (or `#*# [probe]` in `printer.cfg`)** and run your **9×9 bed mesh via `G29` in Fluidd**.

---

## Documentation Downloads (v7.4)

* **English Documentation:**
  * [Master Configuration v7.4 (Markdown)](Artillery_Sidewinder_X4_Plus_Master_Configuration_v7.4_EN.md)
  * [Master Configuration v7.4 (PDF)](Artillery_Sidewinder_X4_Plus_Master_Configuration_v7.4_EN.pdf)
* **Deutsche Dokumentation:**
  * [Gesamtkonfiguration v7.4 (Markdown)](Artillery_Sidewinder_X4_Plus_Gesamtkonfiguration_v7.4.md)
  * [Gesamtkonfiguration v7.4 (PDF)](Artillery_Sidewinder_X4_Plus_Gesamtkonfiguration_v7.4.pdf)

---

## What's New in v7.4?

* **Verified Cool Plate (SuperTack) Calibration:** Added the measured delta **`Z_ADJUST=-0.065`** (relative to the `1.090` Textured PEI reference) directly into the OrcaSlicer Machine Start G-Code, plus a reminder to run a fresh `9×9` `G29` bed mesh at `45 °C` when switching plates.
* **Intricate & Articulated Print-in-Place Tuning (e.g., *Infinity Serpent*):** Added dedicated speed/acceleration overrides (`20 mm/s` first layer walls, `30–35 mm/s` first layer infill, `800 mm/s²` first layer accel, `50 %` first layer travel accel, `200 mm/s` travel speed, `0.6 mm` Slope Z-Hop, mandatory `Gyroid` infill, `Avoid crossing walls`, and optional light **3DLAC** mist on SuperTack).
* **Bare Heater Block Emergency Protocol (Missing Silicone Sock):** Documented mandatory `PID_CALIBRATE HEATER=extruder TARGET=215` + `SAVE_CONFIG` and `80 %` max part cooling fan cap when printing PLA without a silicone sock.

---

## What's Included in v7.4?

1. **Klipper & Moonraker Tuning (`printer.cfg` & `moonraker.conf`):**
   * Safe machine limits, stepper `hold_current` fix, `nozzle_wipe` `G90` & `Z0.5` safety fixes, `exclude_object` setup, bare heater block emergency protocol, and LED/gantry light macros.
2. **9×9 Bed Mesh & Z-Offset Workflow:**
   * Optimized `[bed_mesh]` (`mesh_max: 275, 280`, `probe_count: 9, 9`), sign-direction explanation for `z_offset` (larger value = nozzle closer to bed; reference `1.090`), pre-print color-scale safety check, and troubleshooting guide.
3. **6-Point Manual Bed Leveling (`[screws_tilt_adjust]`):**
   * Exact coordinates for all 6 bed screws + center reference point.
4. **Obico Fix, NTP Time Sync & Build Plate Care:**
   * Fixes first-layer scan warnings, syncs real-world ETA in Fluidd, prevents Umlaut issues with `exclude_object`, and details proper cleaning for Textured PEI, Smooth PEI, and Cool Plate SuperTack.
5. **Mechanical Maintenance Schedule:**
   * Step-by-step 150–250 hour maintenance guide for Z-lead screws, X/Y linear rails, belt tensioning, and Input Shaper recalibration.
6. **OrcaSlicer 2.5.4 G-Codes & Filament Matrix:**
   * Custom Start G-Code with verified automatic build-plate Z-offset adjustment (`-0.065` for SuperTack, `+0.03` for Smooth PEI), safe rear-right nozzle wipe & purge line, plus tuned profiles for **PLA**, **Das Filament PLA Multicolor Galaxy** (incl. *Print-in-Place* / articulated dragon settings), **PETG**, **TPU 95A**, and **ASA**.
