# Artillery Sidewinder X4 Plus – Gesamtkonfiguration (v7.4)
**Vollständige Klipper-, Moonraker- & OrcaSlicer-Dokumentation inkl. 9x9-Bed-Mesh, Touchscreen-Z-Offset-Regel, 6-Punkt-Leveling, Obico-Fix, Exclude Object, Zeitsynchronisation, Wartungsplan, Filamentprofilen (inkl. Das Filament PLA Multicolor Galaxy & Print-in-Place-Tuning) & Plattenwechsel-Automatik**

---

## 1. Klipper- & Moonraker-Konfiguration (`printer.cfg` & `moonraker.conf`)

**Firmware- & Software-Stand:** SOC V-1.5.0 / MCU V1.0 / UI V1.2.16 / Fluidd v1.19.0 / OrcaSlicer 2.5.4.  
**Wichtig:** Keine Updates über den Fluidd Update-Manager durchführen, um die proprietäre Touchscreen-Verbindung und Hersteller-Anpassungen (Z-Offset, Filamentsensor) zu erhalten.

### A. Sicherheit, Heizung, Maschinenlimits & Zusatzmodule
* **`#[include plr.cfg]`**: Power-Loss-Recovery deaktiviert (schont eMMC-Speicher und verhindert Z-Nullung ohne Homing). Dafür ganz unten über `SAVE_CONFIG` ergänzen: `[save_variables]` mit `filename = /home/mks/klipper_config/saved_variables.cfg`.
* **Thermistor- & Heizungsschutz**: Unter `[extruder]` und `[heater_bed]` jeweils `min_temp: 5`, `min_extrude_temp: 170`; unter `[verify_heater extruder]` `check_gain_time: 20`.
* **Notfall-Betrieb ohne Silikonsocke**: Falls die Silikonsocke am Heizblock beschädigt ist oder fehlt, vor dem Druck zwingend `PID_CALIBRATE HEATER=extruder TARGET=215` + `SAVE_CONFIG` in der Fluidd-Konsole ausführen und die maximale Bauteillüfter-Drehzahl im Slicer auf **75–80 %** begrenzen (nur für PLA), damit der Doppellüfter den blanken Alu-Heizblock nicht unterkühlt.
* **Z-Achsen-Sicherheitslimit (`[stepper_z]`)**: `position_min: -5` belassen (schützt das Druckbett vor tiefem Eintauchen bei Messfehlern).
* **Maschinenlimits (`[printer]`)**: `max_accel: 5000`, `max_accel_to_decel: 5000` (bzw. `2500`), `max_velocity: 1000` (bzw. `500`), `square_corner_velocity: 5.0`.
* **TMC2209 Steppertreiber**: `hold_current` in allen vier Sektionen (`stepper_x`, `stepper_y`, `stepper_z`, `extruder`) auskommentiert (`#hold_current: 0.8`) gegen Mikroschritt-Versatz bei Pausen/Filamentwechseln.
* **`[gcode_macro PRINT_START]`**: `BED_MESH_CALIBRATE ADAPTIVE=1` entfernt (verhindert „You must home first“-Abbruch vor `G28`).
* **`[gcode_macro nozzle_wipe]`**: Am Anfang und Ende jeweils `G90` ergänzen (erzwingt absolute Koordinaten und verhindert `Move out of range` nach dem Abstreifen). Zudem Eintauchtiefe beim Bürsten von `G1 Z-1` auf `G1 Z0.5` entschärfen, um Bettkratzer auszuschließen.
* **Objekte ausschließen & Statusanzeige (`printer.cfg`)**: Ganz unten über dem `SAVE_CONFIG`-Block müssen beide Sektionen aktiv eingetragen sein: `[display_status]` und `[exclude_object]`.
* **Moonraker Metadaten-Verarbeitung (`moonraker.conf`)**: Unter `[file_manager]` die Zeile `enable_object_processing: True` aktivieren, damit Fluidd Objekt-Umrisse und Slicer-Gesamtzeiten beim Hochladen ausliest.

### B. Druckkopf-LED (`_my_neopixel`) & Portallicht (`gpio79`)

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

## 2. 9x9-Bed-Mesh, Z-Offset-Regel, 6-Punkt-Leveling & Troubleshooting

### A. Optimaler `[bed_mesh]`-Block (300x300 mm Druckbett)
Durch das Erhöhen auf `9,9` (81 Messpunkte) werden lokale Unebenheiten deutlich besser ausgeglichen als im Standard-6x6-Raster. Durch `mesh_max: 275, 280` bleibt der induktive Sensor (`x_offset: -17`) sicher über der Metallplatte und fährt rechts nicht über den Rand.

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

### B. Goldene Z-Offset- & Kalibrierungs-Regel (Touchscreen vs. Fluidd-Konsole)
* **Z-Offset einstellen: Immer über das Touchscreen-Display oder direkt über `#*# [probe]` in der `printer.cfg` (niemals `PROBE_CALIBRATE` in Fluidd).** Vor dem Papiertest sicherstellen, dass die Düsenspitze absolut sauber und auf `< 150 °C` abgekühlt ist.
* **9x9-Bett-Mesh erstellen: Über `G29` in Fluidd starten (und anschließend `SAVE_CONFIG`), da die Touchscreen-Grafik fest auf 6x6 (36 Punkte) programmiert ist und bei 81 Punkten einfrieren kann.**
* **Wirkrichtung von `z_offset` in der `printer.cfg` (`SAVE_CONFIG`-Block):**
  * Durch die Formel `probe_offset = -(z_offset)` im Artillery-`[homing_override]` gilt: **Ein GRÖSSERER Wert (z. B. `1.090` statt `0.905`) fährt die Düse NÄHER ans Bett!** Ein kleinerer Wert vergrößert den Abstand zum Bett.
  * *Verifizierte Referenzwerte:* `#*# z_offset = 1.090` für **Strukturiertes PEI**; `#*# z_offset = 1.155` für **Cool Plate SuperTack** (ergibt `Z_ADJUST=-0.065` im Start-G-Code, wenn `1.090` als Basiswert hinterlegt ist).
* **Technischer Hintergrund:** Das werkseitige `[homing_override]` von Artillery verrechnet den `z_offset` bereits während `G28` über `SET_KINEMATIC_POSITION Z=0`. Wird `PROBE_CALIBRATE` über die Fluidd-Konsole genutzt, wird der Offset doppelt verrechnet – die Mesh-Werte rutschen ins Negative (z. B. `-1,5 mm` oder `-5,9 mm`), was zu `Move out of range` oder Bett-Kratzern führt. Das `G29`-Makro hingegen tastet lediglich die Höhenunterschiede relativ zum gespeicherten Nullpunkt ab.
* **Pflicht-Workflow:**
  1. Vor dem Messen das Bett **5–10 Minuten auf Drucktemperatur (z. B. 60 °C bei PEI, 45 °C bei SuperTack) vorheizen** (*Heat Soak*).
  2. **Z-Offset einstellen:** Über das **Artillery-Touchscreen-Display** kalibrieren (oder feinjustierte Differenz direkt unter `#*# [probe]` -> `z_offset` in der `printer.cfg` eintragen).
  3. **9x9-Auto-Leveling starten:** In der Fluidd-Konsole **`G29`** ausführen und nach Abschluss **`SAVE_CONFIG`** eingeben. *(Hinweis: Beim Wechsel zwischen PEI und SuperTack einmalig ein frisches `G29` + `SAVE_CONFIG` durchführen, um Höhenunterschiede am Plattenrand auszugleichen.)*
  4. **Lebensversicherung vor dem Druck:** In Fluidd unter *Bettnivellierung* die linke Farbskala prüfen. Die Werte müssen um **`0,00 mm`** liegen (z. B. `+0,21` bis `-0,10`). Liegen sie bei `-1,5` oder `-5,9`, **nicht drucken**, sondern den Z-Offset über das Display neu kalibrieren!
  5. **Feintuning im Druck:** Während der ersten Schicht in Fluidd per *Baby-Stepping* (`+0,01` / `-0,01`) den idealen Anpressdruck ermitteln. Wichtig: Da `G28` beim nächsten Druck den Baby-Stepping-Wert zurücksetzt, die ermittelte Differenz anschließend dauerhaft auf `z_offset` in der `printer.cfg` addieren (näher ans Bett = Wert erhöhen) oder im Start-G-Code (`Z_ADJUST`) anpassen.

### C. Troubleshooting-Übersicht
* **`No trigger on probe after full movement`**:
  * Prüfen, ob die Federstahlplatte aufliegt (induktiver Sensor benötigt Metall).
  * Sensor testen: Druckkopf hochfahren, in Konsole `QUERY_PROBE` eingeben (`open`), Metallspachtel unter Sensor halten (rote LED leuchtet) und erneut `QUERY_PROBE` senden (`TRIGGERED`).
  * Falls ein altes 6x6-Mesh Konflikte verursacht: `BED_MESH_PROFILE REMOVE=default` + `SAVE_CONFIG`, danach neu kalibrieren.
* **`Probe triggered prior to movement` am Touchscreen / in Fluidd**:
  * Sensor steht nach dem Homing noch zu tief über dem Bett. In der `printer.cfg` ganz unten unter `#*# [probe]` den Startwert `z_offset` vorübergehend erhöhen (z. B. `z_offset = 2.500`), speichern & neu starten, Drucker kurz aus-/einschalten und Z-Versatz am Display erneut starten.
* **`Option 'z_offset' in section 'probe' must be specified`**:
  * Niemals die Zeile `z_offset` komplett löschen. Im `SAVE_CONFIG`-Block ganz unten muss mindestens `#*# [probe]` mit `#*# z_offset = 1.090` stehen.
* **`Move out of range: ... -10.855`**:
  * Entsteht durch fehlendes `G90` nach `nozzle_wipe` oder ein ins Negative verschobenes Bed-Mesh.

### D. 6-Punkt-Bed-Leveling (`[screws_tilt_adjust]`)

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

## 3. Obico-Fix, Systemzeit (NTP), Exclude Object & Plattenpflege

* **Obico-Korrektur (`moonraker_obico_macros.cfg`)**: `variable_first_layer_scan_enabled: False` setzen und Zeile 31 ändern auf: `{% set current_layer_default = -1 %}` (danach `{% set current_layer = params.CURRENT_LAYER|default(current_layer_default)|int %}`).
* **Systemuhrzeit & Endzeit-Anzeige (SSH-Einrichtung)**: Per SSH (`ssh mks@DRUCKER-IP`, Passwort: `makerbase`) Zeitzone und NTP aktivieren:  
  `sudo timedatectl set-timezone Europe/Berlin`  
  `sudo timedatectl set-ntp true`  
  *Hinweis zur Restzeit:* Fluidd v1.19.0 zeigt während des Aufheizens `--` und blendet danach unter *Gesamt* die reine OrcaSlicer-Druckzeit ein. Die laufende Restzeit inkl. Aufheizen wird auf dem TFT-Display über `M73` angezeigt.
* **Einzelne Objekte im Druck abbrechen (Exclude Object Workflow)**:
  * In OrcaSlicer 2.5.4 unter *Prozess -> Sonstiges -> G-Code-Ausgabe*: Nur den Haken bei **„Objekte ausschließen“** setzen; **„Objekte beschriften“** zwingend deaktiviert lassen.
  * **Keine Umlaute (`ä, ö, ü, ß`) in Objektnamen verwenden:** Fluidd v1.19.0 wandelt Kleinbuchstaben in Großbuchstaben um (`Würfel` -> `WÜRFEL`), wodurch Klipper das Objekt nicht findet. Bauteile immer ohne Umlaute benennen (z. B. `Wuerfel_1`, `Teil_2`).
  * Bedienung im Druck: In der Fluidd G-Code-Vorschau das abgelöste Teil anklicken und bestätigen.
* **PEI-Plattenpflege (Strukturierte & Glatte PEI-Platte)**: Niemals Fensterreiniger verwenden (hinterlässt Silikon-/Tensid-Trennfilm). Grundreinigung mit warmem Wasser & einfachem Spülmittel, zwischendurch mit **99,9 % Isopropanol** abwischen.
* **Cool Plate SuperTack Pflege (Lila PLA-Platte)**: Ausschließlich mit **warmem Wasser und etwas Spülmittel** reinigen (auch bei einer nagelneuen Platte vor der ersten Nutzung). **Kein Aceton oder Isopropanol** verwenden, da Alkohol und Lösungsmittel die spezielle Haftbeschichtung angreifen. Bei großflächigen *Print-in-Place*-Modellen mit vielen winzigen Kontaktflächen sorgt ein dünner Sprühnebel **3DLAC** für zusätzliche Haftung an den Rändern. Nach dem Druck kurz abkühlen lassen und durch leichtes Biegen der Federstahlplatte lösen.

---

## 4. Mechanischer Wartungsplan (alle 150–250 Druckstunden)

* **Z-Gewindestangen reinigen & schmieren**: Alten Abrieb mit fusselfreiem Tuch und Isopropanol entfernen. Anschließend dünn mit **Artillery-Schmierfett (PTFE/Lithium)** einstreichen, die Z-Achse 2–3× komplett hoch- und runterfahren und überschüssiges Fett abwischen.
* **X- & Y-Linearschienen ölen**: Laufbahnen abwischen und einen winzigen Tropfen **feines Maschinenöl / Nähmaschinenöl** auftragen (kein dickes Fett für die Kugellager der Linearschienen verwenden!). Druckkopf und Bett mehrfach von Hand bewegen.
* **Zahnriemen-Spannung prüfen**: Beim Zupfen sollen X- und Y-Riemen leicht nachgeben (ca. 2–3 mm) und einen **tiefen, dumpfen Brummton** erzeugen. Nachjustierung über die Spanner rechts an der X-Achse und vorne unter dem Bett in halben Umdrehungen.
* **Wichtig nach Riemenspannen**: Input-Shaper-Kalibrierung (`SHAPER_CALIBRATE`) neu ausführen, da sich die Resonanzfrequenz durch die veränderte Spannung verschiebt.
* **Routine-Check**: Exzentermuttern/Schlitten auf Spielfreiheit prüfen, Rahmenschrauben nachziehen und Hotend- sowie Mainboard-Lüfter regelmäßig mit Druckluft oder Pinsel entstauben.

---

## 5. OrcaSlicer 2.5.4 Maschinen-G-Codes & Prozesswerte

### Wichtige Profil-Einstellungen
* **Drucker -> Grundlegende Informationen**: G-Code-Typ: `Klipper`; „Deaktiviere die verbleibende Druckzeit“ bleibt aus (`disable_m73 = 0`); unter *Unterstützte Druckbetttypen* `Strukturierte PEI-Platte`, `Glatte PEI-Platte / Hochtemperatur-Platte` sowie `Cool Plate (SuperTack)` aktivieren.
* **Drucker -> Bewegungseinstellungen**: „Werte im G-Code ausgeben“ bleibt deaktiviert (Klipper-Limits greifen).
* **Prozess -> Sonstiges -> G-Code-Ausgabe**: `Objekte ausschließen = Ein`, `Objekte beschriften = Aus`.

### Maschinen-Start-G-Code (inkl. verifizierter Plattenwechsel-Automatik, sicherem Wipe & Purge hinten rechts)

```gcode
PRINT_START ; Setzt Speed/Flow auf 100% und loescht alte Pausen
M104 S150 ; Duese auf 150 Grad vorheizen (kein Tropfen, aber weich zum Abstreifen)
M190 S[first_layer_bed_temperature] ; Bett auf Zieltemperatur heizen und warten
M109 S150 ; Warten bis Duese sicher 150 Grad hat

G28 ; Alle Achsen homen (laedt automatisch dein gespeichertes Bed-Mesh)

; --- Automatische Z-Offset-Anpassung je nach Druckplatte (relativ zu 1.090 PEI-Basis) ---
{if curr_bed_type=="High Temp Plate"}SET_GCODE_OFFSET Z_ADJUST=0.03 MOVE=1{endif}
{if curr_bed_type=="Cool Plate (SuperTack)"}SET_GCODE_OFFSET Z_ADJUST=-0.065 MOVE=1{endif}

; --- Nozzle Wipe hinten am Abstreifer (sicher mit G90 & Z0.5) ---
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

; --- Direkt hinten rechts aufheizen & Purge-Line ziehen ---
G1 X270 Y295 Z5 F6000 ; Sicher auf das hintere Druckbett fahren
M109 S[first_layer_temperature] ; Auf Drucktemperatur heizen

M83 ; Relative Extrusion fuer die Purge-Line
G1 Z0.28 F1200
G1 X150 Y295 E12 F1500 ; Erste Linie nach links (120mm lang)
G1 Y294.6 F3000 ; 0.4mm nach vorne versetzen
G1 X270 Y294.6 E12 F1500 ; Zweite Linie zurueck nach rechts
G1 E-0.5 F2400 ; Kleiner Retract gegen Faeden
G1 Z2.0 F1200 ; Duese anheben vor dem Start
M82 ; Zurueck auf absolute Extrusion
G92 E0 ; Extruder sauber auf 0 setzen
```

### Schichtwechsel-G-Code (für Obico)

```gcode
G92 E0
_OBICO_LAYER_CHANGE CURRENT_LAYER={layer_num + 1}
```

### Prozess-Geschwindigkeiten & Beschleunigungen (Standard vs. Filigrane / Print-in-Place-Modelle)

| Parameter | Standard (PLA & PETG) | Filigrane / Bewegliche Modelle (z. B. *Infinity Serpent*) |
| :--- | :--- | :--- |
| **Erste Schicht (Wand / Infill)** | 30 mm/s / 90 mm/s (Breite 0,50 mm) | **20 mm/s / 30–35 mm/s** (Breite 0,50–0,55 mm) |
| **Anzahl langsamer Schichten** | 2 Schichten | **3 Schichten** |
| **Außenwand / Innenwand** | 120 mm/s / 200 mm/s | 120 mm/s / 200 mm/s |
| **Spärliches Infill / Obere Fläche** | 250 mm/s (**Gyroid**) / 100 mm/s | 250 mm/s (**Gyroid** Pflicht – niemals Gitter!) / 100 mm/s |
| **Leerfahrt (Travel)** | 350 mm/s | **200 mm/s** (reduziert Erschütterung & Luftzug an kleinen Teilen) |
| **Beschleunigung Normal / Außenwand** | 4000 mm/s² / 2500 mm/s² | 4000 mm/s² / 2500 mm/s² |
| **Beschleunigung 1. Schicht / Travel 1. Sch.** | 1500 mm/s² / 100 % | **800 mm/s²** / **50 %** |
| **Skirt-Schleifen, Brim & Wände** | 2 Schleifen (4 mm Abstand) | 2 Schleifen, **Kein Brim**, **Wände nicht überqueren = Ein** |

---

## 6. Abgestimmte Filament-Profile & Druckplatten-Matrix

| Einstellung | PLA Standard | Das Filament PLA Multicolor Galaxy | PETG (Schwarz / Weiß) | TPU 95A | ASA (Acryl-Gehäuse) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Düsentemperatur (1. / Weitere)** | 215 °C / 210 °C | **220 °C / 215 °C** (210 °C weitere auf SuperTack) | Schw: 240 °C<br>Weiß: 245 °C | 225 °C / 220 °C | 260 °C / 255 °C |
| **Bett: Strukturierte PEI-Platte** | 60 °C / 60 °C | **60 °C / 60 °C** | 80 °C / 75 °C (Weiß 80 °C) | 60 °C / 50 °C | 105 °C / 100 °C |
| **Bett: Glatte PEI-Platte** | 55 °C / 55 °C | **55 °C / 55 °C** | 70 °C / 70 °C (+Klebestift) | 50 °C / 45 °C | 100 °C / 95 °C |
| **Bett: Cool Plate (SuperTack)** | **45 °C / 45 °C** (`Z_ADJUST=-0.065`) | **45 °C / 45 °C** (`Z_ADJUST=-0.065`) | *Nur für PLA freigegeben* | *Nur für PLA freigegeben* | *Nur für PLA freigegeben* |
| **Flussverhältnis (Flow)** | 0,98 | **0,98** | 0,98 (bzw. 0,96) | 1,03 | 0,97 |
| **Pressure Advance / Schrumpfung** | 0,035 / 99,8 % | **0,035 / 99,8 %** | 0,05 / 98,73 % | 0,01 / 100 % | 0,035 / 99,3 % |
| **Max. Volumengeschwindigkeit** | 18–20 mm³/s | **15–16 mm³/s** (schont Glitzerfluss) | 14 mm³/s (bzw. 13 mm³/s) | 4,0 mm³/s | 14–15 mm³/s |
| **Lüfter (Aus / Min / Max / Überh.)** | PEI: 1 Sch. / 80 % / 100 % / 100 %<br>SuperTack: 3 Sch. Aus / 80 % / 100 % / 100 % | PEI: 1 Sch. / 80 % / 100 % / 100 %<br>SuperTack: **3 Sch. Aus / 80 % / 100 % / 100 %** *(max. 80 % ohne Socke)* | 3 Sch. / 10 % / 25–40 % / 60 % | 2 Sch. / 50 % / 80 % / 100 % | 4 Sch. / 0 % / 15 % / 25 % |
| **Retract (Länge / Speed / Wiedereinz.)** | 0,7 mm / 45 / 40 mm/s | **0,7 mm / 45 / 40 mm/s** (nicht höher!) | 0,8 mm / 40 / 35 mm/s | 0,5 mm / 25 / 20 mm/s | 0,8 mm / 40 / 35 mm/s |
| **Z-Hub (Z-Hop) & Wischen** | 0,4 mm Schräg + Wischen | **0,4 mm Schräg + Wischen** *(0,6 mm Schräg für Gelenkdrachen)* | 0,4 mm Schräg + Wischen | 0 mm (Aus!) + Wischen | 0,4 mm Schräg + Wischen |
| **Gehäuse & Sonderhinweise** | **Tür offen lassen!** | **Tür offen!** Ideal für 0,4-mm-Düse (keine 0,2-mm-Düse wegen Glitzer) | Tür geschlossen / angelehnt | Tür offen, Idler locker, 35 mm/s | **Tür geschlossen!** 5 mm Brim |

### Hinweise zu den Sonderplatten (315 × 330 mm) & Spezial-Filamenten
* **Glatte PEI-Platte:** Bei PETG auf glattem PEI unbedingt vorher eine dünne Schicht Klebestift als Trennmittel auftragen, damit die PEI-Folie beim Ablösen nicht beschädigt wird. Falls `Z_ADJUST=0.03` auf der neuen Platte minimal zu hoch oder tief ist, den Wert im Start-Code auf `0.02` oder `0.04` anpassen.
* **Artillery Cool Plate SuperTack (lila):** Verifizierter Differenzwert zur `1.090` PEI-Referenz bei `45 °C` beträgt **`Z_ADJUST=-0.065`** (entspricht `z_offset = 1.155` unter `[probe]`). Ausschließlich mit warmem Wasser und Spülmittel reinigen (kein Isopropanol/Aceton). Bei großen Modellen mit winzigen Randgliedern vorab ein frisches `9×9`-`G29`-Mesh bei `45 °C` speichern und optional eine dünne Schicht **3DLAC** auftragen.
* **Das Filament PLA Multicolor Galaxy (Print-in-Place):** Durch die eingebetteten Glitzerpartikel bringt eine etwas höhere Düsentemperatur (`220 °C` erste Schicht / `210–215 °C` weitere Schichten) den Metallic-/Schimmer-Effekt optimal zur Geltung und verbessert die Schichthaftung bei filigranen Gelenken. Bei langen *Print-in-Place*-Modellen (z. B. beweglichen Drachen) den Retract auf `0,7 mm` begrenzen, `0,6 mm` Z-Hub (Schräg) + `Gyroid`-Füllung nutzen und die Druckplatte vor dem Ablösen vollständig abkühlen lassen.
