This guide will help you determine your build volume settings based on your slicer settings for Cura, Simplify3D and Slic3r.

## Cura

### Step 1 - Copy out data from Cura
Open cura, and click on `Settings`, `Printers`, `Manage Printers...`.

![Open printer settings from cura](https://github.com/FormerLurker/Octolapse/blob/new_settings/Extras/Wiki/assets/img/build_volume_cura_step_01.jpg)

Next, select your printer from the list of `Local Printers` and click `Machine Settings`.

![Open machine settings from cura](https://github.com/FormerLurker/Octolapse/blob/new_settings/Extras/Wiki/assets/img/build_volume_cura_step_02.jpg)

Now, copy down the `X (Width)`, `Y (Depth)`, `Z (Height)`, the `Build plate shape` (either Rectangular or Circular), and the `Origin at center` (checked or unchecked).

![Copy width, depth, height, bed shape and origin location from cura](https://github.com/FormerLurker/Octolapse/blob/new_settings/Extras/Wiki/assets/img/build_volume_cura_step_03.jpg)

Finally, in the same page, copy out your start gcode and save it for later.

![Copy start gcode from cura](https://github.com/FormerLurker/Octolapse/blob/new_settings/Extras/Wiki/assets/img/build_volume_cura_step_04.jpg)

### Step 2 - Determine your Octolapse build volume
This step is a bit tricky.  For now I'll ask that you compile the information above and create an issue within my [github issues](https://github.com/FormerLurker/Octolapse/issues/new) while I work on a video showing how to do this.  Please provide all of the following:

* Make of printer
* Model of printer (be as precise as possible here)
* Link to the manufacture's home page for this printer, or the open source plans if it is a custom printer if either are available.
* X Width
* Y Depth
* Z Height
* Build plate shape
* Origin at center (if `Origin at center` the box is checked, origin at center = yes)
* Start G-Code

I believe that with that information I should be able to extract the absolute coordinates of the build volume, determine the bed shape and origin location.



