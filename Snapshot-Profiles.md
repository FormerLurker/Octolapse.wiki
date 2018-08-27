Here you can define exactly when a snapshot will be triggered.  There are 3 triggers available currently:
1.  Layer/Height trigger
2.  Timer Trigger
3.  Gcode Trigger

<details>
	<summary>click to see the tab</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/master/Extras/Wiki/assets/img/settings_tab_snapshot.png|alt=The snapshot settings tab]]
        <br/>
        <p>You can get to the snapshot profiles by opening the Octolapse <a href="https://github.com/FormerLurker/Octolapse/wiki/Settings">settings</a> 
and clicking on the 'Snapshot' tab.
        </p>
</details>

<details>
	<summary>click to see the profile</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/master/Extras/Wiki/assets/img/settings_profile_snapshot.png|alt=The snapshot profile]]
</details>

## Layer/Height Trigger
This is the trigger you'll probably use most often.  You can trigger on every layer or at specific height increments.

### Trigger Height
To detect a layer Octolapse watches for extrusion.  After Octolapse detects that all axes are homed to a known position, it watches for extrusion below the priming height (see priming height in the printer profile settings).  The height of this extrusion determines the current layer height.  The next time an extrusion is performed on a higher layer, Octolapse will detect a layer change.

#### Trigger on all layers
To trigger on all layers, set the trigger height to 0.  Warning:  if you are printing in vase mode settings height = 0 will cause Octolapse to trigger with every movement, causing serious performance issues.  

#### Trigger on height incriments
Height changes are detected in much the same way as layer detection, except Octolapse will take at most one snapshot every increment.  For example, if your model is sliced with a layer height of 0.2mm and you set set the Trigger Height to 0.3mm, Octolapse will take a snapshots on the following layers:

Before the first layer, the increment height is 0.0mm

layer 1 - z=0.2 - Increment Height:0.3 since 0.0 <= z 

layer 2 - z=0.4 - Increment Height:0.6 since 0.3 <  z 

layer 3 - z=0.6 - Increment Height:0.6 since 0.6 <  z is FALSE

layer 4 - z=0.8 - Increment Height:0.9 since 0.6 <  z 

layer 5 - z=1.0 - Increment Height:1.2 since 0.9 <  z 

layer 6 - z=1.2 - Increment Height:1.2 since 0.9 <  z is FALSE

layer 7 - z=1.4 - Increment Height:1.5 since 1.2 <  z 


You may want to set the trigger height to a value higher than 0 the following situations:
1.  Vase Mode - You MUST set a trigger height here, else a snapshot will be taken after EVERY extrusion!
2.  Variable Layer Height - Your timelapse may appear to speed up and slow down when printing with variable layer height.
3.  Infill on different layers - Sometimes infill/support is printed at a different heights which can cause a lot more snapshots to be generated than you'd normally expect.
4.  Very tall items - If you want to keep your FPS reasonable and your timelapse length reasonable for a very tall print, you may want to set a height increment to a value slightly larger than your layer height.  This will reduce total snapshot time too!

See Other Trigger Options below for details about Z-Hop Only and Advanced Layer/Height Trigger Options

## Timer Trigger
The timer trigger allows you to take snapshots on a time interval.  This is useful for prints that are short, or prints that have a large surface area.  It allows you to capture more frames than the layer trigger.  The resulting timelapses will speed up on layers that take less time to print, so it gives you a pretty good sense of how long the different layers took to print.

### Seconds to Trigger
Octolapse will wait at least this amount of time before taking a snapshot.  If the print is paused, the timer stops.  The timer also stops while the snapshot is being taken.

Don't set this value too low, especially for a very long print, else you might have way too many snapshots and poor quality.

See Other Trigger Options below for details about Z-Hop Only and Advanced Timer Trigger Options

## Gcode Trigger
This trigger is designed to be used with custom gcode.  You can add the snapshot command (see printer profile settings) to the gcode anywhere you like, and Octolapse will take a snapshot.

See Other Trigger Options below for details about Z-Hop Only and GCode Trigger Options

Warning - This is the least tested trigger, and was developed WAY back in the beginning.  I plan on running more tests, but until then use with caution.

## Print Quality Settings
There are many settings available to improve print quality.  Octolapse can restrict snapshots only to certain positions, or while printing certain features (infill, perimeters, etc), and can optionally lift and retract before a snapshot.  Depending on the settings it is possible that Octolapse will not take snapshots on some layers, so make sure you understand these settings before using them.

### Extruder State Requirements

Here you can tell Octolapse to wait for certain extruder conditions before taking a snapshot.  This can improve print quality.  If used incorrectly, you might not get any snapshots at all.  There are three options for each extruder state:

* Ignore - Do nothing in this state.  If ALL extruder states are set to Ignore, Octolapse will take snapshots without consulting the current extruder state.
* Trigger - If the extruder is in the given state, allow snapshots, unless it is also in a forbidden state.
* Forbidden - If the extruder is in this state no snapshots will be taken under any circumstances.

For example, if you are printing a spiral vase and you have the 'During Extrusion' requirement set to 'Forbidden' you won't get any snapshots.

Each extruder state can be true or false.  Here are the available extruder states:

* Extrusion Starting
* During Extrusion - This is also true when 'Extrusion Starting' is true
* On Extruder Primed - True if there is currently no extrusion or retraction
* Start Retracting
* Retracting - This is also true when 'Start Retracting' is true
* Partially Retracted - This is true if there is some retraction, but it is below the 'Retraction Length' in your current printer profile
* Fully Retracted - This is true if your extruder is retracted by at least the 'Retraction Length' in your current printer profile
* Start Detracting
* Detracting - Also true if Start Detracting is true
* On Detracted - True when the extruder had some retraction, but now does not.  Primed is true when On Detracted is true.

In many cases you'll want to set all of these to either 'Trigger' or 'Ignore'.  This is usually true for spiral vases, or prints that have no retraction at all.  In other cases you'll want to trigger snapshots only when the extruder is fully retracted and lifted.  This is also possible.

There are currently many combinations that don't make any sense at all.  I would like to compile a list viable extruder states for the various scenarios so that I can add some presets.

### Feature Detection

If your printer profile speed settings match your slicer settings (and your current gcode file), these settings will allow you to enable or prevent snapshots from occurring over certain elements.  Feature detection works best if every feature is set to a unique speed.  If more than one element is printed at the same speed, Octolapse will use the most permissive setting.  For example, if you are printing infill and solid infill at the same speed, but only have enabled 'Solid Infill' within the feature detection, Octolapse will take pictures over both features.

If you have auto-cooling enabled, or any other feature that slows (or speeds up) the current layer, Octolapse will not be able to detect the features, or may misidentify the feature being printed.

The features that can be detected vary by the slicer type selected within your printer profile, and each feature is named to correspond as closely as possible with the slicer terminology.  If you change your slicer, be sure to update the slicer type and settings within your printer profile, and be sure to adjust any feature detection settings you have configured within your snapshot profile.  See the links below for slicer specific details:

* [Cura](https://github.com/FormerLurker/Octolapse/wiki/Feature-Detection-for-Cura)
* [Simplify 3D](https://github.com/FormerLurker/Octolapse/wiki/Feature-Detection-for-Simplify-3D)
* [Slic3r Prusa Edition](https://github.com/FormerLurker/Octolapse/wiki/Feature-Detection-for-Slic3r-PE)
* [Other (generic) Slicer](https://github.com/FormerLurker/Octolapse/wiki/Feature-Detection-for-Other-Slicers)

### Lift and Retract
Here you can enable lift and/or retract before Octolapse movements, or restrict snapshots to be taken ONLY when z-hop (z-lift) is detected.

#### Trigger on Z-Hop Only
If this option is enabled, Octolapse will monitor the gcode looking for Z-Hops, and will only trigger a snapshot while lifted, according to your Print Profile settings.

The lift distance is calculated by looking at the z height of the most recent extrusion.  If this is equal to or above the Z-Hop print profile setting, a snapshot can proceed, else Octolapse will wait for a z-hop before triggering a snapshot

If you use this option incorrectly no snapshots will be taken.  For example, if there are no z-hops in your print, and this setting is enabled, no snapshots will be taken.  However, if there are a LOT of z-hops, this can improve quality.

#### Retract Before Move
Enabling this option will cause Octolapse to retract before moving to the snapshot position, and to detract after returning to the print position.  Retraction happens before lift, if both options are enabled.  Octolapse will detract after the snapshot movement is complete and after returning to the original z height.

To configure the retraction distance and the retraction/detraction speed, go to your printer profile within the Octolapse settings screen.  You want to set 'Retraction Length', 'Retraction Speed' and 'Detraction Speed' to control this behavior.

#### Lift Before Move
Enabling this option will cause Octolapse to lift, if possible, before moving to the snapshot position, and to detract after returning to the print position.  The Lift movement happens after retraction, if both options are enabled.  Octolapse will return to the original z-height after the snapshot movement is complete, and before detracting.

To configure the retraction distance and the retraction/detraction speed, go to your printer profile within the Octolapse settings screen.  You want to set 'Retraction Length', 'Retraction Speed' and 'Detraction Speed' to control this behavior.

## Advanced Trigger Options

## Position Restrictions
These are a gem, and can dramatically increase print quality depending on the settings.  They can also hog a lot of CPU time if you add too many of them.

A position restriction can be used to restrict any snapshot motions to a specific area on your print bed, or to completely prevent any snapshots from being taken within a given area.

Use Cases:  

* Limit snapshots to a part of your print where quality doesn't matter as much.  
* Prevent snapshot movements over critical parts of your print.
* Minimize your movements by putting a position restriction very near to your snapshot location.
* In some cases you can use position restrictions to keep marks off of the outside of spiral vases!  It doesn't work for every print due to the complicated geometry, but when it does it is great!

You can add as many position restrictions as you like, and they apply to all of the triggers (timer, GCode, layer/height).

### Position Restriction Type
You have two options:

1. Must be inside - The print head MUST be exactly on or inside the given shape in order to trigger
2. Cannot be inside - The print head must be completely outside of the given shape

Please note that there is some rounding going on when calculating positions along the boundary of the shape.  The edge cases I have tested have worked, but I haven't been able to test all possible cases yet.  I will add any additional details as I learn/test more.

### Position Restriction Shape
Controls the size and position of your shape.  All coordinates are absolute!

Two shapes are currently supported:

1.  Rectangle - The rectangle is defined by two corners, and is always axis aligned (no rotation option yet). A line is also permitted here (though not yet tested), but you either need to land exactly on the line, or you have to enable 'Calculate Intersections' to make this useful.
2.  Circle - Defined by the X,Y coordinate of the center and a radius (Not the diameter, this is very important).

### Calculate Intersections
This brand new (Alpha) feature is very interesting.  Without this option, Octolapse only looks at the coordinates AFTER GCode is executed to determine if the point is within the position restriction.  When this option is enabled, Octolapse will look at the path of travel from the current position to the final position after executing the current GCode command.  Octolapse will calculate all intersections with any position restrictions, and will determine if any of these points are pass your position restriction tests.  If so, Octolapse will break up the current GCode commands into 2, and will take a snapshot starting from the intersection point.  

Octolapse searches the first in-position intersection point at the moment, since it seems efficient and simple.

Here is an example using absolute X and Y, and relative E coordinates:
Previous GCode Command:  G1 X0.000 Y10.000
Current X,Y position: 0,10
Current Position Restriction:  'Must Be Inside' Rectangle from (5,5) to (15,15) with 'Calculate Intersections' enabled.
Current GCode command (not yet sent to printer):  G1 X25.000 Y10.000 E1.00000
Two intersection points are available:  5,10 and 20,10
Since both 5,10 and 20,10 are in position (not overlapping any forbidden areas), Octolapse will break the current GCode command into 2.  Assuming Octolapse finds the position 5,10 first the following two GCode commands will be created:

G1 X5.000 Y10.000 E0.40000
G1 X25.000 Y10.000 E0.60000

Octolapse will execute the first command before any snapshot commands are sent, and will send the second command after all of the snapshot GCodes are executed, including changes to absolute/relative mode, speed, etc.

This option is GREAT if you want to take snapshots only around a very small area of you print, say one with only infill under a solid surface.  It does use a lot of processing power, so it might be best to limit this option to better hardware.  If you run into problems with stuttering, either upgrade your hardware, reduce the complexity of your GCode (turning detail too high can cause problems on any print done over a serial connection!), or turning this option off.  See performance considerations for more details (If I've created that page yet).

### Adding and removing position restrictions
You MUST click 'Add Position Restriction' and save your profile before using any position restrictions.  This will add the new restriction to a list of active restrictions.  Always double check ALL your values before saving your profile (it is easy to get this wrong, unfortunately).  After adding your position restriction verify it in the table before saving the profile.

To delete a restriction just click the 'Remove' button next to the 'Current Position Restriction' table.  If you do NOT see the 'Current Position Restriction' table, you do not have any currently enabled.

### Notice of active position restrictions
It's easy to forget that you have position restrictions enabled, and they often need to be customized/removed for certain types of prints.  Because of this (and a request from a very nice and helpful user who will get a shout out if I get permission to do so), I've added a little reminder that appears at the top and bottom of the Snapshot Profile Edit screen.  If you have 1 restriction enabled you'll see this:

There is currently no notification on the Octolapse tab or within the Snapshot Profiles list, but I'm thinking about adding this too!  If you'd like to see this please create an issue and I may accelerate the implementation.

## Snapshot Image Removal
Here you can control how often your snapshots are deleted.  You can even disable removal entirely if you just want the snapshot images.  Unfortunately there is no way to access these images through the User Interface, but they are within the Octolapse data directory, and can be accessed directly there.  This location varies depending on your environment, but I'll add instructions for accessing these files in some of the more common scenarios.  Let me know if I'm taking too long!

Note that currently ALL snapshots are deleted, not just the snapshots for the current timelapse!  Sorry about that, but I hope to improve this later.

### Clean Snapshots After Rendering
When this is enabled, Octolapse will delete ALL snapshots after a successful render operation.  This includes any snapshots from OTHER TIMELAPSES, not just the current one.

### Clean Snapshots After Rendering Failure
When this is enabled, Octolapse will delete ALL snapshots after a failed render operation.  Enable this if you don't plan to ever access the temporary timelapses.  If you disable this option you'll have a chance to access the images after an unexpected rendering failure.  However, make sure you download the images BEFORE starting a new timelapse, else they may be deleted by Octolapse, depending on these settings.
