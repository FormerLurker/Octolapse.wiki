UNDER CONSTRUCTION

This page is about a feature that is not yet available in any current release.  

Starting with Octolapse V0.4, slicer settings can be extracted directly from your gcode file.  This means no more copying your slicer settings into Octolapse before every print!  This is one of my favorite features, especially since it makes it much easier for new users to get Octolapse working quickly.  It also eliminates typos and missing/incorrect settings.

The following slicers currently support Automatic Configuration Settings:

* Cura -[requires simple configuration change within your slicer](#cura-settings-extraction)
* Simplify 3D
* Slic3r
* Slic3r PE
* PrusaSlicer

If you do NOT have one of these slicers, Automatic Configuration will not work.  Use the **Other** slicer type option instead.

## Enabling Automatic Slicer Configuration
Edit your printer printer profile, find the 'Slicer Type' drop down and select 'Automatic Configuration'.  That's it!

## Cura Settings Extraction
Unlike the other supported browsers, Cura will not work without some minor adjustments.  


default (see [this issue](https://github.com/Ultimaker/Cura/issues/4745) on the Cura github page).  In order to get Cura working you have to do a little bit more work.

I need to update the instructions, but haven't gotten around to it yet.  Basically you need to paste in some code within your start or end gcode.  [Tjjfvi](https://github.com/tjjfvi) has created a template for all settings which you can find [here](https://csi.t6.fyi/).  These settings are kept up to date.  I will create a minimal list for Octolapse soon.  Be sure to give [Tjjfvi](https://github.com/tjjfvi) some love for the template!

