# Table of Contents:

* [Starting Script Part 1: Pre-heat and home](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M2-Dual)#part-1-pre-heat-and-home)

* [Starting Script Part 2: Purging script (Single mode - Left Extruder)](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M2-Dual)#part-2-purging-script-single-mode---left)
* [Starting Script Part 2.1: Purging script (Single mode - Right Extruder)](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M2-Dual)#part-21-purge-script-single-mode---right)
* [Starting Script Part 2.2: Purging script (Dual mode)](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M2-Dual)#part-22-purge-script-dual-mode)
* [Ending Script](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M2-Dual)#ending-script)


# Starting Script:

## Part 1: Pre-heat and home

> M108 S0 ; Turn on M2 fans

> ; Turn off hotends to reduce ooze on the bed during startup

> ; NOTE: this does not explicitly wait for the hotends to completely cool down

> M104 T0 S0

> M104 T1 S0

> M140 S[first_layer_bed_temperature] ; Set bed temperature

> M190 S[first_layer_bed_temperature]	; Wait for bed to reach temperature

> T1 ; Switch to right extruder offsets for homing

> G28 ; Home all axes

> T0 ; Switch to left extruder

> G1 X0 Y50 Z0.3 F9600 ; Move forward to avoid binder clips

> G1 X200 Z10 F3600 ; Move off platform

> ; Set hotend temperature

> M104 T0 S{first_layer_temperature[0]}

> M104 T1 S{first_layer_temperature[1]}

> ; Wait for hotends to reach temperature

> M109 T0 S{first_layer_temperature[0]}

> M109 T1 S{first_layer_temperature[1]}

## Part 2: Purging script (Single Mode - Left)

> {if temperature[1] == 0}

> ; Single Mode - Left Purge script

> G1 Z0.4 ; Position nozzle above buildplate

> G92 E0 ; Zero extruder

> G1 E25 F225 ; Purge left extruder

> G92 E0 ; Zero extruder

> G1 X160 Z0.1 E1.0 F1200 ; Slow wipe

> G1 X140 Z0.25 ; Lift

> {endif}

## Part 2.1: Purge Script (Single Mode - Right)

> {if temperature[0] == 0}

> ; Single Mode - Right Purge Script

> G1 Z0.4 ; Position nozzle above buildplate

> T1 ; Switch to right extruder

> G92 E0 ; Zero extruder

> G1 E25 F225 ; Purge right extruder

> G92 E0 ; Zero extruder

> G1 X160 Z0.1 E1.0 F1200 ; Slow wipe

> G1 X140 Z0.25 ; Lift

> {endif}

## Part 2.2: Purge Script (Dual Mode)

> {if temperature[0] > 0 and temperature[1] > 0}

> ; Dual Mode - Purge Script

> G1 Z0.4 ; Position nozzle above buildplate

> G92 E0 ; Zero extruder

> G1 E25 F225 ; Purge left extruder

> G92 E0 ; Zero extruder

> T1 ; Set right extruder

> G1 E25 F225 ; Purge right extruder

> G92 E0 ; Zero extruder

> G1 X160 Z0.1 E1.0 F1200 ; Slow wipe

> G1 X140 Z0.25 ; Lift

> T0

> G92 E0 ; Zero extruder

> {endif}

# Ending Script:

> M104 S0 T1 ; turn off right extruder

> M104 S0 T0 ; turn off left extruder

> M140 S0 ; turn off bed

> G91 ; relative mode

> G1 Z10 ; lift 10mm

> G90 ; absolute mode

> G28 X0 ; home X axis

> M84 ; disable motors