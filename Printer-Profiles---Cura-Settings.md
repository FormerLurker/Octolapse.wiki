Your printer profile within Octolapse can be customized to work with Cura, making it easier and more intuitive to copy your slicer settings into Octolapse.  All of the controls have been tailored to match Cura as closely as possible.  Just select 'Cura' from the 'Slicer Type' drop down within your current printer profile.  This will also customize the 'Feature Detection' print quality settings within your snapshot profile to match Cura's terminology.
<details>
	<summary>click to see Cura settings within the Octolapse printer profile</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_cura.png|alt=Printer Profile - Cura Settings]]
        <br/>
</details>

## Cura Material Settings
<details>
	<summary>click to see the material settings within the Cura slicer</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_cura_material.png|alt=Printer Profile - Cura Material Settings]]
        <br/>
</details>

### Retraction Distance
Controls the retraction distance for Octolapse moves.  Also used for 'Extruder State Requirements' quality setting within the snapshot profiles.

### Retraction Retract Speed
Determines the retraction speed for Octolapse moves.  Also used to detect retraction within the snapshot 'Feature Detection' quality settings.

### Retraction Prime Speed
Determines the detraction (prime) speed for Octolapse moves.  Also used to detect detraction within the snapshot 'Feature Detection' quality settings.

## Cura Speed Settings
Determines the travel and lift speeds for Octolapse moves.  These settings are also used in conjunction with the 'Feature Detection' quality settings within the snapshot profile.  These can be used to dramatically increase print quality when using Octolapse.
<details>
	<summary>click to see the speed settings within the Cura slicer</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_cura_speed.png|alt=Printer Profile - Cura Speed Settings]]
        <br/>
</details>

### Print Speed

The general printing speed.  Cura will use this speed for normal printing.
### Infill Speed

The speed at which infill will be printed.

### Outer Wall Speed

The speed at which outer walls (exterior perimeters) will be printed.

### Inner Wall Speed

The speed at which inner walls (perimeters)  will be printed.

### Top/Bottom Speed

The speed at which top and bottom layers will be printed.

### Travel Speed

This setting controls both Octolapse travel speed as well as feature detection within the snapshot profile.  Higher values here will reduce the amount of time Octolapse adds to a print.

### Initial Layer Print Speed

The speed at which the initial layers will print.

### Initial Layer Travel Speed

The travel speed for the initial layers.

### Skirt/Brim Speed

The speed at which skirts and brims will be printed.

### Maximum Z Speed

If the travel speed is above this value, z moves will be printed at this speed, else the travel speed will be used.

## Travel

<details>
	<summary>click to see the travel settings within the Cura slicer</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/devel/Extras/Wiki/assets/img/printer_profile_cura_travel.png|alt=Printer Profile - Cura Settings]]
        <br/>
</details>

### Z-Hop Height

The height that Octolapse will lift before moving when 'Lift Before Move' is enabled within the snapshot profile.  Also used to detect lifting for use with the 'Trigger on Z-Hop' only snapshot profile setting.  If set to 0, lifting and lift detection will be disabled.