# General Information:

* Single extruder printer profiles (Micro, M2, M3-SE) have very straightforward starting and ending scripts.
* Dual extruder printer profiles (M2 Dual, M3-ID, Ultra One) use both the [filament profile "Empty - MakerGear"](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki#independent-dual-users)  and an IF-Else statement in order to determine which purge script should be added to your GCode file's starting script. There also is a tool change script to help avoid toolhead collisions.
* Duplication Mode is a firmware feature on the M3-ID and Ultra one that gets activated/deactivated from the starting and ending scripts.

# GCode Scripts:

* Micro GCode Scripts
* [M2 GCode Scripts](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M2))
* [M2 Dual GCode Scripts](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M2-Dual))
* [M3-SE GCode Scripts](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M3-Single-Extruder))
* [M3-ID GCode Scripts](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M3-Independent-Dual))
* [M3-ID (Duplication Mode) GCode Scripts](https://github.com/Garr-R/MakerGear-PrusaSlicer-Profiles/wiki/GCode-Scripts-(M3-ID-Duplication-Mode))
* Ultra One GCode Scripts (coming soon)
* Ultra One (Duplication Mode) GCode Scripts (coming soon)

