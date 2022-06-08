The M3-SE and M3-ID printers have a built-in safety feature called "Software Endstops" that protect the bed clips. While this safety feature is a great way to avoid nozzle collisions, it also introduces issues since the slicer is unaware of the limitations. 

To combat this, I've disabled the software endstop safety feature for these PrusaSlicer profiles. Now, this won't completely disable the safety feature, but any parts you slice with these profiles will allow you to use the entire build plate. Rebooting/resetting the printer will re-enable software endstops.

The (built-in) M2/M3 build plate will give you a representation of where the bed clips are located, so please try to avoid placing parts around the bed clips:

![image](https://user-images.githubusercontent.com/52166834/169386690-ce172dd3-8abe-4db7-975c-7925e2c75828.png)


***

## How to (manually) re-enable software endstops:

![image](https://user-images.githubusercontent.com/52166834/169388017-5e21b71d-2e77-4a9d-b350-27e04b045e76.png)

Change the line "M211 S0" to "M211 S1" to re-enable software endstops.
