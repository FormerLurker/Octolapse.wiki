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
* Mention that the settings were copied from Cura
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

## Simplify 3D

### Step 1 - Edit the process settings
Open Simplify 3D, select the appropriate process under the `Processes` list, and and click on `Edit Process Settings`.

![Edit the Simplify 3D process settings](https://github.com/FormerLurker/Octolapse/blob/new_settings/Extras/Wiki/assets/img/build_volume_simplify3d_step_01.jpg)

Next, Click on the G-Code tab and copy out the following information:
* Machine Type
* `Build volume` for the X-Axis, Y-Axis, and Z-Axis
* `Origin offset` for the X-Axis, Y-Axis, and Z-Axis

![Copy out settings from G-Code tab](https://github.com/FormerLurker/Octolapse/blob/new_settings/Extras/Wiki/assets/img/build_volume_simplify3d_step_02.jpg)

Then, click the Scripts tab and copy out the 
![Copy width, depth, height, bed shape and origin location from cura](https://github.com/FormerLurker/Octolapse/blob/new_settings/Extras/Wiki/assets/img/build_volume_cura_step_03.jpg)

Finally, in the same page, copy out your `Starting Script` and save it for later.

### Step 2 - Determine your Octolapse build volume
This step is a bit tricky.  For now I'll ask that you compile the information above and create an issue within my [github issues](https://github.com/FormerLurker/Octolapse/issues/new) while I work on a video showing how to do this.  Please provide all of the following:

* Mention that the settings were copied from Simplify 3D
* Make of printer
* Model of printer (be as precise as possible here)
* Link to the manufacture's home page for this printer, or the open source plans if it is a custom printer if either are available.
* The `Machine type` setting from the G-Code tab
* Build volume for the X-axis, Y-axis, and Z-axis from the G-Code tab
* Origin offset for the X-axis, Y-axis, and Z-axis from the G-Code tab
* The `Starting Script` from the Scripts tab

I believe that with that information I should be able to extract the absolute coordinates of the build volume, determine the bed shape and origin location.



