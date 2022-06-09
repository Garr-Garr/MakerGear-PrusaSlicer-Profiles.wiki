# Table of Contents:

* [Starting Script Part 1: Pre-heat and home](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M3-Independent-Dual)#part-1-pre-heat-and-home)

* [Starting Script Part 2: Purging script (Single mode - Left Extruder)](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M3-Independent-Dual)#part-2-purging-script-single-mode---left)
* [Starting Script Part 2.1: Purging script (Single mode - Right Extruder)](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M3-Independent-Dual)#part-21-purge-script-single-mode---right)
* [Starting Script Part 2.2: Purging script (Dual mode)](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M3-Independent-Dual)#part-22-purge-script-dual-mode)
* [Ending Script](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M3-Independent-Dual)#ending-script)
* [Tool Change Script](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M3-Independent-Dual)#tool-change-script)

# Starting Script

## Part 1. Pre-heat and home

> ;M3 Independent Dual Startup Script

> ; Turn off hotends to reduce ooze on the bed during startup

> ; NOTE: this does not explicitly wait for the hotends to completely cool down

> M104 T0 S0

> M104 T1 S0

> M140 S[first_layer_bed_temperature]     ; Set bed temperature

> M190 S[first_layer_bed_temperature]	; Wait for bed to reach temperature

> M605 S0    ; Set to full independent control on x axes

> T0         ; Switch to left hotend

> G28        ; Home all axes probe/mesh if available

> ; Set hotend temperature

> M104 T0 S{first_layer_temperature[0]}

> M104 T1 S{first_layer_temperature[1]}

> ; Wait for hotends to reach temperature

> M109 T0 S{first_layer_temperature[0]}

> M109 T1 S{first_layer_temperature[1]}

## Part 2. Purging script (Single Mode - Left)

> ; Purge Scripts

> {if temperature[1] == 0}

> ; **Single Mode - Left Purge**

> M211 S0 ; Turn off software endstops

> G1 X205 Y210 Z0.1 F10000 ; Move off the bed and bring the bed up

> G92 E0 ; Zero extruder

> G1 X195 Z0.1 F1000 ; Scrape off any ooze

> G1 Z10 ; Lift bed

> G1 X160 Y240 F10000 ; move to unused front edge

> G1 Z0.30 F1000

> G1 X40 E20 F1000

> G1 X30 Z0.05 F1000 ; wipe off tail

> G1 Z10

> G92 E0{endif}

## Part 2.1. Purge Script (Single mode - Right)

> {if temperature[0] == 0}

> ; Single Mode - Right Purge

> M211 S0 ; Turn off software endstops for purge moves

> G1 X25 F9000 ; Nove T0 past bedclips as to not damage probe

> T1 ; Switch to right hotend

> G1 X205 Y210 Z0.1 F10000 ; Move off the bed and bring the bed up

> G92 E0 ; Zero extruder

> G1 X195 Z0.1 F1000 ; Scrape off any ooze

> G1 Z10 ; Lift

> G1 X100 Y240 F10000 ; Move to unused front edge

> G1 Z0.30 F1000

> G1 X180 E9.25  F1000 ; Deposit extrusion line

> G1 Y239  E9.45 F1000 ; Move Y-axis and extrude

> G1 X130 E17.05; lift 

> F1000 ; deposit extrusion line

> G1 X120 Z0.05 F1000 ; wipe off tail

> G92 E0; zero extruder

> G1 Z10 Y230 ; move back to safe bounds

> T0

> G1 X-25 ; move T0 back home

> T1{endif}

## Part 2.2. Purge Script (Dual Mode)

> {if temperature[0] > 0 and temperature[1] > 0}

> ; M3-ID T0/T1 Starting Script

> G1 X25 F9000; move T0 past bedclips as to not damage probe

> T1 ; Switch to left extruder

> G1 X215 Y210 Z0.1 F10000 ; move off the bed and bring the bed up

> G92 E0 ; zero extruder

> G1 X195 Z0.1 F1000; scrape off any ooze

> G1 Z10 ; lift

> M211 S0 ; turn off soft endstops for purge moves

> G1 X100 Y240 F10000; move to unused back edge

> G1 Z0.30 F1000

> G1 X180 E9.25  F1000; deposit extrusion line

> G1 Y239  E9.45 F1000 ; move  and extrude y

> G1 X130 E17.05; lift F1000; deposit extrusion line

> G1 X100 Z0.05 F1000 ; wipe off tail

> G92 E0; zero extruder

> G1 Z10 Y225 ; move back to safe bounds

> G1 X252 F4800; move T1 home

> T0;

> G1 X205 Y210 Z0.1 F10000 ; move off the bed and bring the bed up

> G92 E0 ; zero extruder

> G1 X195 Z0.1 F1000; scrape off any ooze

> G1 Z10 ; lift

> G1 X100 Y240 F10000; move to unused back edge

> G1 Z0.30 F1000

> G1 X20 E9.25  F1000; deposit extrusion line

> G1 Y239  E9.45 F1000 ; move  and extrude y

> G1 X70 E17.05; lift F1000; deposit extrusion line

> G1 X100 Z0.05 F1000 ; wipe off tail

> G92 E0; zero extruder

> G1 Z10 Y225 ; move back to safe bounds

> G1 X0 F4800 ; move T0 home

> G92 E0{endif}

> ; ok now you can start

# Ending Script:

> M104 S0 ; turn off extruder

> M104 S0 T0 ; turn off extruder

> M104 S0 T1; turn off extruder

> M140 S0 ; turn off bed

> M106 S0 ; turn off cooling fan

> G91 ; relative mode

> G1 Z20 ; move Z down 20mm if possible Max endstop will catch it if it is to far

> G90;  absolute mode

> G28 X ; home tool/s

> T0 ; defualt tool should always be T0

> G1 Y230 F10000 ; move build plate out

> M84 ; disable motors

# Tool Change Script

> {if next_extruder == 0}

> T1 ; makes sure T1 is active

> G1 X252 F4800 ; move T1 home

> {endif}

> {if next_extruder == 1}

> T0 ; makes sure T0 is active

> G1 X0 F4800 ; move T0 home

> {endif}
