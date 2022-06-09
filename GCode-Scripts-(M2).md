# Table of Contents

* [Starting Script](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M2)#starting-script)
* [Ending Script](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M2)#ending-script)

# Starting Script:

> M108 S255 ; turn on M2 fans

> G28 ; home all axes

> G1 Y50 Z0.3 F9600 ; move forward to avoid binder clips

> G1 X205 Z10 ; move off platform

> G1 Z0.4 ; position nozzle

> G92 E0 ; zero extruder

> M109 S[first_layer_temperature_[current_extruder]]

> G1 E25 F225 ; purge nozzle

> G92 E0 ; zero extruder

> G1 X190 Z0.1 E1.0 F1200 ; slow wipe

> G1 X180 Z0.25 ; lift

# Ending Script:

> M104 S0 ; turn off extruder

> M140 S0 ; turn off bed

> G91 ; relative mode

> G1 Z10 ; lift 10mm

> G90 ; absolute mode

> G28 X0 ; home X axis

> M84 ; disable motors