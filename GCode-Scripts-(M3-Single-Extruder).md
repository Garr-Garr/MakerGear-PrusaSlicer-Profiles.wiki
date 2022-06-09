# Table of Contents

* [Starting Script]()
* [Ending Script]()

# Starting Script:

> G28 ; home all axes

> G1 X215 Y40 Z0.1 F10000 ; move off the bed and bring the bed up

> M109 S[first_layer_temperature_[current_extruder]]

> G92 E0 ; zero extruder

> G1 X195 Z0.1 F1000; scrape off any ooze

> G1 Z5 ; lift

> G1 X170 Y3 F10000; move to unused front edge

> G1 Z0.30 F1000

> G1 X40 E20 F1000

> G1 X30 Z0.05 F1000 ; wipe off tail

> G1 Z1

> G92 E0

> M211 S0 ;disable software endstops

> ; ok now you can start

# Ending Script:

> M104 S0 ; turn off extruder

> M104 S0 ; turn off extruder

> M140 S0 ; turn off bed

> G1 Z200 Y0 X215 F10000

> M106 S0

> M84 ; disable motors