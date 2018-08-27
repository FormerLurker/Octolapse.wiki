Here you can configure retraction length, speed, axis speeds, home position, print volume, the printer snapshot command, as well as other printer/slicer related settings. It is very important that the printer profile is correctly configured.

<details>
	<summary>click to see the tab</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/master/Extras/Wiki/assets/img/settings_tab_printer.png|alt=The main settings tab]]
        <br/>
        <p>You can get to the printer profiles by opening the Octolapse <a href="https://github.com/FormerLurker/Octolapse/wiki/Settings">settings</a> 
and clicking on the 'Printer' tab.
        </p>
</details>
<details>
	<summary>click to see the profile</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/master/Extras/Wiki/assets/img/settings_profile_printer.png|alt=The printer tab]]
</details>

## Current Slicer Settings

Octolapse requires some information from your slicer in order to perform some critical actions like lifting and retracting before movement, and to properly detect the extruder state and the currently printing features.  It is extremely important that you fill in all of the values exactly.

### Slicer Type
Octolapse will be easier to configure if you select the slicer you are using.  You have the following options:

* Cura
* Slic3r Prusa Edition
* Simplify 3D
* Other Slicer (generic slicer)

#### Cura
<details>
	<summary>click to see Cura settings within the Octolapse printer profile</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_cura.png|alt=Printer Profile - Cura Settings]]
        <br/>
</details>

##### Cura Material Settings
<details>
	<summary>click to see the material settings within the Cura slicer</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_cura_material.png|alt=Printer Profile - Cura Material Settings]]
        <br/>
</details>

###### Retraction Distance
Controls the retraction distance for Octolapse moves.  Also used for 'Extruder State Requirements' quality setting within the snapshot profiles.

###### Retraction Retract Speed
Determines the retraction speed for Octolapse moves.  Also used to detect retraction within the snapshot 'Feature Detection' quality settings.

###### Retraction Prime Speed
Determines the detraction (prime) speed for Octolapse moves.  Also used to detect detraction within the snapshot 'Feature Detection' quality settings.

##### Cura Speed Settings
Determines the travel and lift speeds for Octolapse moves.  These settings are also used in conjunction with the 'Feature Detection' quality settings within the snapshot profile.  These can be used to dramatically increase print quality when using Octolapse.
<details>
	<summary>click to see the speed settings within the Cura slicer</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_cura_speed.png|alt=Printer Profile - Cura Speed Settings]]
        <br/>
</details>

###### Print Speed

The general printing speed.  Cura will use this speed for normal printing.
###### Infill Speed

The speed at which infill will be printed.

###### Outer Wall Speed

The speed at which outer walls (exterior perimeters) will be printed.

###### Inner Wall Speed

The speed at which inner walls (perimeters)  will be printed.

###### Top/Bottom Speed

The speed at which top and bottom layers will be printed.

###### Travel Speed

This setting controls both Octolapse travel speed as well as feature detection within the snapshot profile.  Higher values here will reduce the amount of time Octolapse adds to a print.

###### Initial Layer Print Speed

The speed at which the initial layers will print.

###### Initial Layer Travel Speed

The travel speed for the initial layers.

###### Skirt/Brim Speed

The speed at which skirts and brims will be printed.

###### Maximum Z Speed

If the travel speed is above this value, z moves will be printed at this speed, else the travel speed will be used.

##### Travel

<details>
	<summary>click to see the travel settings within the Cura slicer</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_cura_travel.png|alt=Printer Profile - Cura Settings]]
        <br/>
</details>

###### Z-Hop Height

The height that Octolapse will lift before moving when 'Lift Before Move' is enabled within the snapshot profile.  Also used to detect lifting for use with the 'Trigger on Z-Hop' only snapshot profile setting.  If set to 0, lifting and lift detection will be disabled.

#### Simplify 3D Settings
<details>
	<summary>click to see Simplify 3D settings within the Octolapse printer profile</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d.png|alt=Printer Profile - Simplify 3D Settings]]
        <br/>
</details>

##### Extruder - Ooze Control
<details>
	<summary>click to see 'Ooze Control' settings within Simplify 3D.</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d_extruder_ooze_control.png|alt=Printer Profile - Simplify 3D Ooze Control Settings]]
        <br/>
</details>

###### Retraction Distance

###### Retraction Vertical Lift

###### Retraction Speed

##### Layer
<details>
	<summary>click to see 'Layer' settings within Simplify 3D.</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d_layer_first_layer_settings.png|alt=Printer Profile - Simplify 3D Layer Settings]]
        <br/>
</details>

###### First Layer Speed Multiplier
The speed multiplier used to calculate the first layer printing speed.  This speed is calculated in the following way:
```[First Layer Speed Multiplier] * [Default Printing Speed] = [First Layer Speed]```
You must fill in the 'Default Printing Speed' for this to work.

##### Additions
<details>
	<summary>click to see 'Additions' settings within Simplify 3D.</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d_additional.png|alt=Printer Profile - Simplify 3D Additions Settings]]
        <br/>
</details>

###### Above Raft Speed Multiplier
The speed multiplier used to calculate above raft printing speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Above Raft Speed Multiplier] * [Default Printing Speed] = [Above Raft Speed]```
You must fill in the 'Default Printing Speed' for this to work.

###### Prime Pillar Speed Multiplier
The speed multiplier used to calculate prime pillar printing speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Prime Pillar Speed Multiplier] * [Default Printing Speed] = [Prime Pillar Speed]```
You must fill in the 'Default Printing Speed' for this to work.

###### Ooze Shield Speed Multiplier
The speed multiplier used to calculate ooze shield printing speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Ooze Shield Speed Multiplier] * [Default Printing Speed] = [Ooze Shield Speed]```
You must fill in the 'Default Printing Speed' for this to work.

##### Speeds
<details>
	<summary>click to see 'Speeds' settings within Simplify 3D.</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d_speeds.png|alt=Printer Profile - Simplify 3D Additions Settings]]
        <br/>
</details>

###### Default Printing Speed
The speed at which default printing occurs.  Also affects the following speeds via a speed multiplier:
* First Layer Speed
* Above Raft Speed
* Prime Pillar Speed
* Ooze Shield Speed
* Outline Speed
* Solid Infill Speed
* Support Structure Speed
* Bridging Speed

###### Outline Underspeed
The speed multiplier used to calculate outlines printing speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Outline Underspeed] * [Default Printing Speed] = [Outline Speed]```
You must fill in the 'Default Printing Speed' for this to work.

###### Solid Infill Speed Multiplier
The speed multiplier used to calculate solid infill speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Solid Infill Speed Multiplier] * [Default Printing Speed] = [Solid Infill Speed]```
You must fill in the 'Default Printing Speed' for this to work.

###### Support Structure Underspeed
The speed multiplier used to calculate support structure speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Support Structure Underspeed] * [Default Printing Speed] = [Support Structure Speed]```
You must fill in the 'Default Printing Speed' for this to work.

###### X/Y Axis Movement Speed
This setting controls both Octolapse travel speed as well as feature detection within the snapshot profile.  Higher values here will reduce the amount of time Octolapse adds to a print. 

###### Z Axis Movement Speed
The speed at which Octolapse will lift.  Used with the 'Lift Before Move' and 'Feature Detection' settings within the snapshot profile quality settings.

##### Other
<details>
	<summary>click to see 'Other' settings within Simplify 3D.</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d_other_bridging.png|alt=Printer Profile - Simplify 3D Additions Settings]]
        <br/>
</details>

###### Bridging Speed Multiplier
The speed multiplier used to calculate bridging speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Bridging Speed Multiplier] * [Default Printing Speed] = [Support Structure Speed]```
You must fill in the 'Default Printing Speed' for this to work.

## Axis Settings

Set the default axis mode, control detraction/retraction speed and length. Used for both snapshot GCode generation and position/state detection.

### Slicer Speed Settings
It is very important that you copy all speed Octolapse needs to know about your axis speeds so that it can retract, lift, and travel at the proper speeds.  Improper settings here can slow down your prints and reduce quality, so be sure to check your slicer settings for the correct settings.  
#### Axis Speed Display Units
This option allows you to switch between millimeters per minute (mm/min) and millimeters per second (mm/sec).  Some small rounding changes can occur when switching to/from each unit.
#### Movement Speed
Also called travel speed.  This is the speed Octolapse will use for travel when taking a snapshot.  It is also used detect movement/travel for 'feature detection' within the snapshot profile.
#### Retraction Speed
This is the speed Octolapse will use when retracting.  It is also used detect movement/travel for 'feature detection' within the snapshot profile.
#### Detraction Speed
This is the speed Octolapse will use for detracting. If you are unsure of this setting, use the retraction speed.  It is also used detect movement/travel for 'feature detection' within the snapshot profile.
#### Z Movement Speed
When performing a Z-Hop, Octolapse will use the speed provided here.  This value can be hard to find without looking through sliced gcode, but is generally the same as the Movement (travel) speed.  It is also used detect movement/travel for 'feature detection' within the snapshot profile.
#### Perimeter Speed
The speed at which perimeters are printed.  An optional settings used for 'feature detection'.
#### Small Perimeter Speed
The speed at which small perimeters are printed.  These are often external perimeters too!  This is an optional settings used for 'feature detection'.
#### External Perimeter Speed
The speed at which the all-important external perimeters are printed.  This is an optional settings used for 'feature detection'.
#### Infill Speed
The speed at which non-solid infill is printed.  This is an optional settings used for 'feature detection'.
#### Solid Infill Speed
The speed at which solid infill is printed.  This is an optional settings used for 'feature detection'.
#### Top Solid Infill Speed
The speed at which top solid infill is printed.  This is an optional settings used for 'feature detection'.
#### Support Speed
The speed at which supports are printed.  This is an optional settings used for 'feature detection'.
#### Bridging Speed
The speed at which bridges are printed.  This is an optional settings used for 'feature detection'.
#### Gap Fill Speed
The speed at which gaps are filled.  This is an optional settings used for 'feature detection'.
#### First Layer Speed
Some slicers allow you to set a fixed first layer speed.  This is an optional settings used for 'feature detection'.
#### Speed Tolerance
A tolerance that can be applied when checking to see if your current printer speed matches the speed settings above.  This is useful to handle rounding and precision error when converting to and from mm/min to mm/sec.

### Axis Mode
Set the default axis relative/absolute mode. It is highly recommended that you require explicit commands to set the axis modes, but some slicers do not do this by default. Use caution when settings a default mode.
#### X/Y/Z Axis Mode
This is the default mode (relative/absolute) for the X,Y and Z axes.  The safest setting here is 'Require Explicit G90/G91', which means that Octolapse will not track the bed/extruder position before it receives a G90 or G91 command.  This is a good practice.
#### E Axis Mode
This is the default mode (relative/absolute) for the extruder.  The safest setting here is 'Require Explicit M82/M83', which means that Octolapse will not track the extruder position before it receives an M82 or M83 command.  This is a good practice.
#### G90/G91 influences extruder
This setting can be used to override the setting for this feature within OctoPrint.  For some printers running a G90 or G91 also sets the extruder mode (like M82 or M83).  This was mostly included to make users aware of the impact of this setting, and to make it easier to switch printers.
#### Default Units
This should be set to Millimeters for most printers.  Octolapse does NOT work with imperial units (yet, it may at some point), and will stop the timelapse if any position altering commands are detected while in 'Inches' mode.  However, if your printer does default to inches (is this true for any printer out there?), it is still possible to make a timelapse by including the G21 command before any position altering commands.
## Home/Mesh Bed Leveling Position
Octolapse can detect the origin position in two ways:
1.  Auto-Detect Position
2.  Enter a known origin
3.  Search for absolute positions within the gcode

### Auto Detect Position
This is the preferred option.  In this mode Octolapse will wait for a home command, and will then request a position once the home is complete.  I have tested this on several printers and it seems to work well.
### Enter a known origin
However, if your printer homes to the same coordinates every time, you can use option 2 to save a bit of time.
### No 'Auto-Detect Position' and no known origin
Without auto detection and a known origin, you can let Octolapse discover the position by watching the gcode commands.  This doesn't work if your gcode uses relative coordinates, however.  This feature may be deprecated at some point since the addition of the 'Auto Detect Position' option.
### Additional Location Detection Commands
Some commands change the bed/extruder position in a similar way to the home command (G28) or mesh bed leveling (G29).  The MK2 and MK3 allow M80 to trigger mesh bed leveling.  Adding that command here will cause Octolapse to query a position (m114) before continuing.  So far I have not found this necessary for getting good timelapses, but this could help with some edge cases.
## Print Volume
Octolapse will not take a snapshot out of the bounds of the printer.  The print volume is especially important if you are taking snapshots on the edge of the printer.  

Please note that some printers allow negative axes.  For example, the Prusa Mk2 can print on the Y axis from about -3 to 210, though the space between -3 and 0 is typically reserved for priming.  It's important to include this space within the print volume, else Octolapse may report out-of-bounds errors and will be unable to take snapshots within this area.

### Override OctoPrint Printer Profile
Octolapse can either use the default printer profile volume, or you can customize the volume here.  When enabled the print volume within your current OctoPrint Printer Profile will be overridden. This does not affect the function of OctoPrint, only the Octolapse plugin.

When entering a print volume, keep in mind that some printers use auto-leveling, which can slightly change the reported bed coordinates.  If you have problems with out-of-bounds positions, either expand the volume, or move your snapshot position away from the edge of the bed.

### Abort Snapshot When Out-Of-Bounds
When this is enabled, octolapse will skip any snapshots that put the extruder or bed in an out of bounds position.  When disabled, Octolapse will use the nearest in-bounds position.

## Miscellaneous Settings
### Printer Position Tolerance
Octolapse needs to compare lots of floating point numbers.  Also, your printer is likely reporting positions that are slightly different than what you'd expect based on the GCode commands you've sent due to mechanical limitations.  When appropriate, Octolapse will use this tolerance to determine if two values are close enough to be considered equal.  If you absolutely must change this value, try using 0.001 or 0.01

### Snapshot Command
When GCode Triggering is enabled (snapshot settings) This command will be detected by Octolapse.  When it appears in the gcode file, a snapshot will be taken (depending on the gcode trigger settings).

### Priming Height
Some printers prime at some height above the print bed.  This confuses Octolapse's layer trigger into believing that layer 1 is at this priming height.  The priming height must be set HIGHER than your layer height but AT OR BELOW the height at which your printer primes.  The default profiles use 0.75mm as a default since this is usually well above the maximum layer height, and well below the height at which your printer primes.

Note that some printers prime directly on the bed (Prusa MK2/MK3 as an example), usually at a slightly higher level than your first layer height.  This can cause a snapshot to be taken BEFORE the prime when using a layer/height trigger.  If this is a problem, you can set the priming height to match the priming layer height exactly providing that the priming is taking place ABOVE your first layer height.  Generally this doesn't cause a problem, though.

### Suppress Snapshot Command When Disabled
This feature will prevent the snapshot pseudo-gcode command from being sent to the printer even when Octolapse is not enabled.  Note that this setting will NOT work if Octolapse is disabled through the plugin manager, but only through the Octolapse main settings or on the Octolapse tab.

### Use Retraction/Detraction Settings for Firmware Retract/Detract
When enabled Octolapse will assume that your firmware is set to use the same retraction/detraction settings (except z-lift) as your Octolapse profile. It is always a good idea to include an M207 and or M208 in your start gcode if you are using firmware retract/detract so that Octolapse knows what values to use when tracking position.

### Use Z-Hop (Z-Lift) settings for Firmware Retract/Detract
When enabled Octolapse will assume that your firmware is set to use the same zlift value for retraction/detraction settings as your Octolapse profile. It is always a good idea to include an M207 and or M208 in your start gcode if you are using firmware retract/detract so that Octolapse knows what values to use when tracking position.

If this setting ONLY if you are using firmware zlift! If your gcode is performing zlift manually (g0/g1) using absolute coordinates, your nozzle may crash into your part. When in doubt, leave this unchecked!. 
