# Artillery Sidewinder X4 Plus – Master Configuration (v7.4)
**Complete Klipper, Moonraker & OrcaSlicer Documentation incl. 9x9 Bed Mesh, Touchscreen Z-Offset Rule, 6-Point Leveling, Obico Fix, Exclude Object, NTP Time Sync, Maintenance Schedule, Filament Profiles (incl. Das Filament PLA Multicolor Galaxy & Articulated Print-in-Place Tuning) & Build Plate Automation**

---

## 1. Klipper & Moonraker Configuration (`printer.cfg` & `moonraker.conf`)

**Firmware & Software Versions:** SOC V-1.5.0 / MCU V1.0 / UI V1.2.16 / Fluidd v1.19.0 / OrcaSlicer 2.5.4.  
**Important:** Do not run updates via the Fluidd Update Manager in order to preserve the proprietary touchscreen connection and manufacturer customizations (Z-offset, filament sensor).

### A. Safety, Heating, Machine Limits & Add-on Modules
* **`#[include plr.cfg]`**: Power-Loss Recovery disabled (protects eMMC flash storage and prevents Z-zeroing without homing). Add `[save_variables]` with `filename = /home/mks/klipper_config/saved_variables.cfg` right above `SAVE_CONFIG`.
* **Thermistor & Heater Protection**: Under `[extruder]` and `[heater_bed]` set `min_temp: 5`, `min_extrude_temp: 170`; under `[verify_heater extruder]` set `check_gain_time: 20`.
* **Emergency Operation Without Silicone Sock**: If the hotend silicone sock is damaged or missing, run `PID_CALIBRATE HEATER=extruder TARGET=215` followed by `SAVE_CONFIG` in the Fluidd console before printing, and cap the maximum part cooling fan speed in the slicer at **75–80 %** (PLA only) so the dual blower fans do not overcool the bare aluminum heater block.
* **Z-Axis Safety Limit (`[stepper_z]`)**: Keep `position_min: -5` (protects the print bed from deep nozzle crashes during probing errors).
* **Machine Limits (`[printer]`)**: `max_accel: 5000`, `max_accel_to_decel: 5000` (or `2500`), `max_velocity: 1000` (or `500`), `square_corner_velocity: 5.0`.
* **TMC2209 Stepper Drivers**: Comment out `hold_current` across all four sections (`stepper_x`, `stepper_y`, `stepper_z`, `extruder`) (`#hold_current: 0.8`) to prevent microstep shifting during pauses or filament changes.
* **`[gcode_macro PRINT_START]`**: Remove `BED_MESH_CALIBRATE ADAPTIVE=1` (prevents "You must home first" errors prior to `G28`).
* **`[gcode_macro nozzle_wipe]`**: Add `G90` at both the beginning and end (forces absolute coordinates and prevents `Move out of range` after wiping). Also change the wipe plunge depth from `G1 Z-1` to `G1 Z0.5` to prevent bed scratches.
* **Exclude Object & Display Status (`printer.cfg`)**: Ensure both sections are active right above the `SAVE_CONFIG` block: `[display_status]` and `[exclude_object]`.
* **Moonraker Metadata Processing (`moonraker.conf`)**: Enable `enable_object_processing: True` under `[file_manager]` so Fluidd extracts object outlines and slicer print times upon upload.

### B. Printhead LED (`_my_neopixel`) & Gantry Light (`gpio79`)

```ini
[neopixel _my_neopixel]
pin: PA3
chain_count: 1
color_order: GRB
initial_RED: 1.0
initial_GREEN: 1.0
initial_BLUE: 1.0

[gcode_shell_command caselight_on]
command: sh -c 'echo 1 > /sys/class/gpio/gpio79/value'
timeout: 2.

[gcode_shell_command caselight_off]
command: sh -c 'echo 0 > /sys/class/gpio/gpio79/value'
timeout: 2.

[gcode_macro LIGHT_ON]
variable_state: 0
gcode:
    RUN_SHELL_COMMAND CMD=caselight_on
    SET_GCODE_VARIABLE MACRO=LIGHT_ON VARIABLE=state VALUE=1

[gcode_macro LIGHT_OFF]
gcode:
    RUN_SHELL_COMMAND CMD=caselight_off
    SET_GCODE_VARIABLE MACRO=LIGHT_ON VARIABLE=state VALUE=0

[gcode_macro LIGHT_TOGGLE]
gcode:
    {% if printer["gcode_macro LIGHT_ON"].state == 1 %}
        LIGHT_OFF
    {% else %}
        LIGHT_ON
    {% endif %}
```

---

## 2. 9x9 Bed Mesh, Z-Offset Rule, 6-Point Leveling & Troubleshooting

### A. Optimal `[bed_mesh]` Block (300x300 mm Print Bed)
Increasing `probe_count` to `9, 9` (81 probe points) compensates for local bed warping far more accurately than the stock 6x6 grid. Setting `mesh_max: 275, 280` keeps the inductive probe (`x_offset: -17`) safely over the metal plate without overshooting the right edge.

```ini
[bed_mesh]
speed: 120
horizontal_move_z: 10
mesh_min: 20, 20
mesh_max: 275, 280
probe_count: 9, 9
algorithm: bicubic
bicubic_tension: 0.2
mesh_pps: 4, 4
```

### B. Golden Z-Offset & Calibration Rule (Touchscreen vs. Fluidd Console)
* **Setting Z-Offset: Always use the touchscreen display or edit `#*# [probe]` directly in `printer.cfg` (never use `PROBE_CALIBRATE` in Fluidd).** Ensure the nozzle tip is completely clean and cooled below `150 °C` before running the paper test.
* **Running 9x9 Bed Mesh: Trigger via `G29` in the Fluidd console (followed by `SAVE_CONFIG`), as the touchscreen UI is hardcoded for a 6x6 grid (36 points) and may freeze when receiving 81 points.**
* **Sign Direction of `z_offset` in `printer.cfg` (`SAVE_CONFIG` block):**
  * Due to `probe_offset = -(z_offset)` in Artillery's `[homing_override]`: **A LARGER value (e.g., `1.090` instead of `0.905`) moves the nozzle CLOSER to the bed!** A smaller value increases the gap to the bed.
  * *Verified Reference Values:* `#*# z_offset = 1.090` for **Textured PEI**; `#*# z_offset = 1.155` for **Cool Plate SuperTack** (resulting in `Z_ADJUST=-0.065` in Start G-Code when `1.090` is stored as the base value).
* **Technical Background:** Artillery's stock `[homing_override]` already applies `z_offset` during `G28` via `SET_KINEMATIC_POSITION Z=0`. Running `PROBE_CALIBRATE` from the Fluidd console double-counts the offset, shifting mesh values into negative territory (e.g., `-1.5 mm` or `-5.9 mm`) and causing `Move out of range` errors or bed crashes. Conversely, the `G29` macro only measures surface deviations relative to the saved zero point.
* **Mandatory Workflow:**
  1. Preheat the bed for **5–10 minutes at target printing temperature (e.g., 60 °C for PEI, 45 °C for SuperTack)** (*Heat Soak*) before probing.
  2. **Set Z-Offset:** Calibrate via the **Artillery touchscreen display** (or enter fine-tuned delta directly under `#*# [probe]` -> `z_offset` in `printer.cfg`).
  3. **Run 9x9 Auto-Leveling:** Execute **`G29`** in the Fluidd console and run **`SAVE_CONFIG`** once finished. *(Note: Run a fresh `G29` + `SAVE_CONFIG` when switching between PEI and SuperTack plates to capture edge topology differences.)*
  4. **Pre-Print Safety Check:** Inspect the left color scale in Fluidd under *Bed Mesh*. Values must sit around **`0.00 mm`** (e.g., `+0.21` to `-0.10`). If they show `-1.5` or `-5.9`, **do not print**—recalibrate Z-offset on the touchscreen!
  5. **Live Fine-Tuning:** During the first layer, use *Baby-Stepping* (`+0.01` / `-0.01`) in Fluidd to find the ideal squish. Note: Since `G28` resets baby-stepping on the next print, permanently add the determined delta to `z_offset` at the bottom of `printer.cfg` (closer to bed = increase value) or update `Z_ADJUST` in OrcaSlicer.

### C. Troubleshooting Overview
* **`No trigger on probe after full movement`**:
  * Ensure the spring-steel build plate is installed (inductive probe requires metal).
  * Test the sensor: Raise the printhead, run `QUERY_PROBE` in console (`open`), hold a metal scraper beneath the sensor (red LED turns on), and run `QUERY_PROBE` again (`TRIGGERED`).
  * If an old 6x6 mesh causes conflicts: Run `BED_MESH_PROFILE REMOVE=default` + `SAVE_CONFIG`, then recalibrate.
* **`Probe triggered prior to movement` on Touchscreen / Fluidd**:
  * The probe is still triggered too close to the bed after homing. Temporarily increase `z_offset` under `#*# [probe]` at the bottom of `printer.cfg` (e.g., `z_offset = 2.500`), Save & Restart, power-cycle the printer, and launch Z-Offset calibration on the display again.
* **`Option 'z_offset' in section 'probe' must be specified`**:
  * Never delete the `z_offset` line completely. The `SAVE_CONFIG` block at the bottom must always contain `#*# [probe]` with at least `#*# z_offset = 1.090`.
* **`Move out of range: ... -10.855`**:
  * Caused by a missing `G90` after `nozzle_wipe` or a negatively shifted bed mesh.

### D. 6-Point Bed Leveling (`[screws_tilt_adjust]`)

```ini
[screws_tilt_adjust]
screw1: 152, 165
screw1_name: center
screw2: 35, 40
screw2_name: front left screw
screw3: 265, 40
screw3_name: front right screw
screw4: 35, 165
screw4_name: middle left screw
screw5: 265, 165
screw5_name: middle right screw
screw6: 35, 280
screw6_name: rear left screw
screw7: 265, 280
screw7_name: rear right screw
horizontal_move_z: 10.
speed: 50.
screw_thread: CW-M3
```

---

## 3. Obico Fix, System Time (NTP), Exclude Object & Build Plate Care

* **Obico Fix (`moonraker_obico_macros.cfg`)**: Set `variable_first_layer_scan_enabled: False` and update line 31 to: `{% set current_layer_default = -1 %}` (followed by `{% set current_layer = params.CURRENT_LAYER|default(current_layer_default)|int %}`).
* **System Clock & ETA Display (SSH Setup)**: Connect via SSH (`ssh mks@PRINTER-IP`, password: `makerbase`) to configure timezone and NTP:  
  `sudo timedatectl set-timezone Europe/Berlin`  
  `sudo timedatectl set-ntp true`  
  *Remaining Time Note:* Fluidd v1.19.0 displays `--` during heat-up and then shows pure OrcaSlicer print time under *Total*. Live remaining time including heat-up is shown on the TFT screen via `M73`.
* **Cancel Single Objects Mid-Print (Exclude Object Workflow)**:
  * In OrcaSlicer 2.5.4 under *Process -> Others -> G-code output*: Enable **Exclude objects** only; keep **Label objects** disabled.
  * **Avoid special characters (`ä, ö, ü, ß`) in object names:** Fluidd v1.19.0 converts lowercase letters to uppercase (`Würfel` -> `WÜRFEL`), causing Klipper to miss the object ID. Always use plain ASCII names (e.g., `Cube_1`, `Part_2`).
  * Usage mid-print: Click the detached object in the Fluidd G-code preview and confirm.
* **PEI Build Plate Care (Textured & Smooth PEI)**: Never use glass cleaner (leaves silicone/surfactant residue). Deep-clean with warm water and plain dish soap; wipe between prints with **99.9% isopropyl alcohol**.
* **Cool Plate SuperTack Care (Purple PLA Plate)**: Clean exclusively with **warm water and mild dish soap** (even when brand-new out of the package). **Do not use acetone or isopropyl alcohol**, as solvents degrade the specialized adhesion coating. For extreme print-in-place models with dozens of tiny footprints, a light mist of **3DLAC** provides extra edge security. Allow the plate to cool briefly after printing and flex the spring-steel sheet to release parts.

---

## 4. Mechanical Maintenance Schedule (Every 150–250 Print Hours)

* **Clean & Lubricate Z-Lead Screws**: Wipe off old debris and dark residue using a lint-free cloth and isopropyl alcohol. Apply a thin coat of **Artillery grease (PTFE/lithium)**, run the Z-axis up and down 2–3 times across its full travel, and wipe off excess grease.
* **Oil X & Y Linear Rails**: Wipe the steel rail tracks clean and apply a tiny drop of **light machine oil / sewing machine oil** (do not use thick grease inside linear rail bearings!). Move the printhead and bed back and forth several times by hand.
* **Check Drive Belt Tension**: Plucking the X and Y belts should yield ~2–3 mm of flex and produce a **low, dull bass hum**. Adjust tensioners on the right side of the X-gantry and front under the bed in half-turn increments.
* **Important After Tensioning Belts**: Re-run Input Shaper calibration (`SHAPER_CALIBRATE`) as belt tension changes resonance frequencies.
* **Routine Inspection**: Check eccentric nuts/carriages for play, tighten frame bolts, and blow dust out of hotend and mainboard cooling fans regularly.

---

## 5. OrcaSlicer 2.5.4 Machine G-Codes & Process Settings

### Key Profile Settings
* **Printer -> Basic Information**: G-code flavor: `Klipper`; keep "Disable remaining time" unchecked (`disable_m73 = 0`); enable `Textured PEI Plate`, `Smooth PEI Plate / High Temp Plate`, and `Cool Plate (SuperTack)` under *Supported bed types*.
* **Printer -> Motion Ability**: Keep "Emit to G-code" unchecked (Klipper machine limits apply).
* **Process -> Others -> G-code Output**: `Exclude objects = Enabled`, `Label objects = Disabled`.

### Machine Start G-Code (incl. Verified Plate Z-Offset Automation, Safe Wipe & Rear-Right Purge)

```gcode
PRINT_START ; Reset speed/flow to 100% and clear pauses
M104 S150 ; Preheat nozzle to 150C (no oozing, soft enough to wipe)
M190 S[first_layer_bed_temperature] ; Heat bed to target temp and wait
M109 S150 ; Wait until nozzle reaches 150C

G28 ; Home all axes (automatically loads saved bed mesh)

; --- Automatic Z-Offset adjustment per build plate (relative to 1.090 PEI base) ---
{if curr_bed_type=="High Temp Plate"}SET_GCODE_OFFSET Z_ADJUST=0.03 MOVE=1{endif}
{if curr_bed_type=="Cool Plate (SuperTack)"}SET_GCODE_OFFSET Z_ADJUST=-0.065 MOVE=1{endif}

; --- Nozzle Wipe at rear wiper (safe with G90 & Z0.5) ---
G90
G1 X230 Y300 Z10 F6000
SET_KINEMATIC_POSITION Y=0
G1 Y20 F4000
G1 X230 F4000
G1 Z0.5 F600
G1 X270 F4000
G1 Y25 F4000
G1 X230 F4000
G1 Z10 F1200
G1 Y0 F5000
M400
SET_KINEMATIC_POSITION Y=300
G90

; --- Heat up at rear-right & draw Purge Line ---
G1 X270 Y295 Z5 F6000 ; Move safely onto rear bed area
M109 S[first_layer_temperature] ; Heat to printing temperature

M83 ; Relative extrusion for purge line
G1 Z0.28 F1200
G1 X150 Y295 E12 F1500 ; First line to the left (120mm)
G1 Y294.6 F3000 ; Step 0.4mm forward
G1 X270 Y294.6 E12 F1500 ; Second line back to the right
G1 E-0.5 F2400 ; Small retract to prevent stringing
G1 Z2.0 F1200 ; Lift nozzle before starting print
M82 ; Return to absolute extrusion
G92 E0 ; Reset extruder cleanly to 0
```

### Layer Change G-Code (for Obico)

```gcode
G92 E0
_OBICO_LAYER_CHANGE CURRENT_LAYER={layer_num + 1}
```

### Process Speeds & Accelerations (Standard vs. Intricate / Articulated Print-in-Place)

| Parameter | Standard (PLA & PETG) | Intricate / Articulated Models (e.g., *Infinity Serpent*) |
| :--- | :--- | :--- |
| **First Layer (Wall / Infill)** | 30 mm/s / 90 mm/s (0.50 mm width) | **20 mm/s / 30–35 mm/s** (0.50–0.55 mm width) |
| **Slow Layers** | 2 layers | **3 layers** |
| **Outer Wall / Inner Wall** | 120 mm/s / 200 mm/s | 120 mm/s / 200 mm/s |
| **Sparse Infill / Top Surface** | 250 mm/s (**Gyroid**) / 100 mm/s | 250 mm/s (**Gyroid** mandatory — never Grid!) / 100 mm/s |
| **Travel Speed** | 350 mm/s | **200 mm/s** (reduces vibration & draft on tiny segments) |
| **Normal / Outer Wall Accel** | 4000 mm/s² / 2500 mm/s² | 4000 mm/s² / 2500 mm/s² |
| **First Layer Accel / Travel Accel** | 1500 mm/s² / 100% | **800 mm/s²** / **50%** |
| **Skirt Loops, Brim & Wall Crossing** | 2 loops (4 mm distance) | 2 loops, **No Brim**, **Avoid crossing walls = Enabled** |

---

## 6. Tuned Filament Profiles & Build Plate Matrix

| Setting | PLA Standard | Das Filament PLA Multicolor Galaxy | PETG (Black / White) | TPU 95A | ASA (Acrylic Enclosure) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Nozzle Temp (1st / Other Layers)** | 215 °C / 210 °C | **220 °C / 215 °C** (210 °C other on SuperTack) | Black: 240 °C<br>White: 245 °C | 225 °C / 220 °C | 260 °C / 255 °C |
| **Bed: Textured PEI Plate** | 60 °C / 60 °C | **60 °C / 60 °C** | 80 °C / 75 °C (White 80 °C) | 60 °C / 50 °C | 105 °C / 100 °C |
| **Bed: Smooth PEI Plate** | 55 °C / 55 °C | **55 °C / 55 °C** | 70 °C / 70 °C (+Glue Stick) | 50 °C / 45 °C | 100 °C / 95 °C |
| **Bed: Cool Plate (SuperTack)** | **45 °C / 45 °C** (`Z_ADJUST=-0.065`) | **45 °C / 45 °C** (`Z_ADJUST=-0.065`) | *Approved for PLA only* | *Approved for PLA only* | *Approved for PLA only* |
| **Flow Ratio** | 0.98 | **0.98** | 0.98 (or 0.96) | 1.03 | 0.97 |
| **Pressure Advance / Shrinkage** | 0.035 / 99.8% | **0.035 / 99.8%** | 0.05 / 98.73% | 0.01 / 100% | 0.035 / 99.3% |
| **Max Volumetric Speed** | 18–20 mm³/s | **15–16 mm³/s** (consistent sparkle flow) | 14 mm³/s (or 13 mm³/s) | 4.0 mm³/s | 14–15 mm³/s |
| **Part Cooling (Off / Min / Max / Overh.)** | PEI: 1 Lyr / 80% / 100% / 100%<br>SuperTack: 3 Lyr Off / 80% / 100% / 100% | PEI: 1 Lyr / 80% / 100% / 100%<br>SuperTack: **3 Lyr Off / 80% / 100% / 100%** *(80% max without sock)* | 3 Lyr / 10% / 25–40% / 60% | 2 Lyr / 50% / 80% / 100% | 4 Lyr / 0% / 15% / 25% |
| **Retraction (Length / Speed / Deretract)** | 0.7 mm / 45 / 40 mm/s | **0.7 mm / 45 / 40 mm/s** (do not increase!) | 0.8 mm / 40 / 35 mm/s | 0.5 mm / 25 / 20 mm/s | 0.8 mm / 40 / 35 mm/s |
| **Z-Hop & Wipe** | 0.4 mm Spiral/Slope + Wipe | **0.4 mm Slope + Wipe** *(0.6 mm Slope for articulated models)* | 0.4 mm Spiral + Wipe | 0 mm (Off!) + Wipe | 0.4 mm Spiral + Wipe |
| **Enclosure & Special Notes** | **Keep door open!** | **Keep door open!** Best with 0.4 mm nozzle (avoid 0.2 mm due to glitter) | Door closed / ajar | Door open, loose idler, 35 mm/s | **Door closed!** 5 mm Brim |

### Notes on Specialty Build Plates (315 × 330 mm) & Specialty Filaments
* **Smooth PEI Plate:** Always apply a thin layer of glue stick as a release agent when printing PETG on smooth PEI so the PEI sheet is not damaged during removal. If `Z_ADJUST=0.03` is slightly too high or low on your plate, adjust the value in the start G-code to `0.02` or `0.04`.
* **Artillery Cool Plate SuperTack (Purple):** Verified delta relative to the `1.090` Textured PEI reference at `45 °C` is **`Z_ADJUST=-0.065`** (corresponding to `z_offset = 1.155` under `[probe]`). Clean exclusively with warm water and dish soap (no IPA/acetone). For large models with tiny perimeter segments, run a fresh `9×9` `G29` mesh at `45 °C` and apply a light mist of **3DLAC**.
* **Das Filament PLA Multicolor Galaxy (Print-in-Place):** Printing slightly warmer (`220 °C` first layer / `210–215 °C` other layers) enhances the metallic shimmer of the embedded glitter particles and improves layer adhesion on small articulated hinges. Keep retraction capped at `0.7 mm` to prevent heat-creep clogs during frequent retractions, use `0.6 mm` Slope Z-Hop + `Gyroid` infill to avoid knocking loose small segments, and let the build plate cool down completely before removing parts.
