<details>
	<summary>click to see Simplify 3D settings within the Octolapse printer profile</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d.png|alt=Printer Profile - Simplify 3D Settings]]
        <br/>
</details>

## Extruder - Ooze Control
<details>
	<summary>click to see 'Ooze Control' settings within Simplify 3D.</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d_extruder_ooze_control.png|alt=Printer Profile - Simplify 3D Ooze Control Settings]]
        <br/>
</details>

### Retraction Distance

### Retraction Vertical Lift

### Retraction Speed

## Layer
<details>
	<summary>click to see 'Layer' settings within Simplify 3D.</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d_layer_first_layer_settings.png|alt=Printer Profile - Simplify 3D Layer Settings]]
        <br/>
</details>

### First Layer Speed Multiplier
The speed multiplier used to calculate the first layer printing speed.  This speed is calculated in the following way:
```[First Layer Speed Multiplier] * [Default Printing Speed] = [First Layer Speed]```
You must fill in the 'Default Printing Speed' for this to work.

## Additions
<details>
	<summary>click to see 'Additions' settings within Simplify 3D.</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d_additional.png|alt=Printer Profile - Simplify 3D Additions Settings]]
        <br/>
</details>

### Above Raft Speed Multiplier
The speed multiplier used to calculate above raft printing speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Above Raft Speed Multiplier] * [Default Printing Speed] = [Above Raft Speed]```
You must fill in the 'Default Printing Speed' for this to work.

### Prime Pillar Speed Multiplier
The speed multiplier used to calculate prime pillar printing speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Prime Pillar Speed Multiplier] * [Default Printing Speed] = [Prime Pillar Speed]```
You must fill in the 'Default Printing Speed' for this to work.

### Ooze Shield Speed Multiplier
The speed multiplier used to calculate ooze shield printing speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Ooze Shield Speed Multiplier] * [Default Printing Speed] = [Ooze Shield Speed]```
You must fill in the 'Default Printing Speed' for this to work.

## Speeds
<details>
	<summary>click to see 'Speeds' settings within Simplify 3D.</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d_speeds.png|alt=Printer Profile - Simplify 3D Additions Settings]]
        <br/>
</details>

### Default Printing Speed
The speed at which default printing occurs.  Also affects the following speeds via a speed multiplier:
* First Layer Speed
* Above Raft Speed
* Prime Pillar Speed
* Ooze Shield Speed
* Outline Speed
* Solid Infill Speed
* Support Structure Speed
* Bridging Speed

### Outline Underspeed
The speed multiplier used to calculate outlines printing speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Outline Underspeed] * [Default Printing Speed] = [Outline Speed]```
You must fill in the 'Default Printing Speed' for this to work.

### Solid Infill Speed Multiplier
The speed multiplier used to calculate solid infill speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Solid Infill Speed Multiplier] * [Default Printing Speed] = [Solid Infill Speed]```
You must fill in the 'Default Printing Speed' for this to work.

### Support Structure Underspeed
The speed multiplier used to calculate support structure speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Support Structure Underspeed] * [Default Printing Speed] = [Support Structure Speed]```
You must fill in the 'Default Printing Speed' for this to work.

### X/Y Axis Movement Speed
This setting controls both Octolapse travel speed as well as feature detection within the snapshot profile.  Higher values here will reduce the amount of time Octolapse adds to a print. 

### Z Axis Movement Speed
The speed at which Octolapse will lift.  Used with the 'Lift Before Move' and 'Feature Detection' settings within the snapshot profile quality settings.

## Other
<details>
	<summary>click to see 'Other' settings within Simplify 3D.</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_simplify_3d_other_bridging.png|alt=Printer Profile - Simplify 3D Additions Settings]]
        <br/>
</details>

### Bridging Speed Multiplier
The speed multiplier used to calculate bridging speed.  This setting is used for 'Feature Detection' print quality settings within the snapshot profile.  This speed is calculated in the following way:
```[Bridging Speed Multiplier] * [Default Printing Speed] = [Support Structure Speed]```
You must fill in the 'Default Printing Speed' for this to work.