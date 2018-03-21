Here you can control the position of the bed and extruder before each snapshot.  Positions can be fixed or relative.  Fixed coordinates are just like any absolute printer coordinates.  If your print bed is 200mmx200mm, coordinate 100,100 would represent the center of the bed.  When using relative coordinates, the center of the bed is at 50,50, and 0,0 is at the origin (home position).  100,100 would be the corner opposite the origin.

You can also provide a stabilization path.  In this case, each point in the path is used for each subsequent snapshot.  The points can be either fixed or bed-relative coordinates.  Once each coordinate is used once, the final coordinate will be used for each subsequent snapshot.  Selecting the ‘Loop’ option will cause the path to start over from the beginning after the end has been reached.  You can also invert the loop so that once it reaches the end, the path will continue in reverse.  Take a look at the ‘animated’ stabilizations for examples.

<details>
	<summary>click to see the tab</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/settings_tab_stabilization.png|alt=The stabilization profiles tab]]
        <br/>
        <p>You can get to the stabilization profiles by opening the Octolapse <a href="https://github.com/FormerLurker/Octolapse/wiki/Settings">settings</a> 
and clicking on the 'Stabilization' tab.
        </p>
</details>

<details>
	<summary>click to see the profile</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/settings_profile_stabilization.png|alt=The main settings tab]]
</details>


## X and Y Axis Stabilization
Each axis can be controlled individually, or stabilization can be disabled entirely.

### Stabilization Type
There are currently five options:
* Disabled - The snapshot will be taken wherever the axis happens to be when the snapshot is triggered.
* Fixed Coordinate - The snapshot will be taken exactly at the absolute coordinate provided.
* List of Fixed Coordinates - The snapshot will be taken at each position provided in order.  See Stabilization Paths for details.
* Relative Coordinate - The snapshot will be taken at at a position relative to bed size.  Each coordinate is separated by a comma.  These coordinates depend on the print volume.  See Printer Profile Settings for more details.
* List of Relative Coordinates - The snapshot will be taken at each relative coordinate in order.  Each coordinate is separated by a comma.  See Stabilization Paths for details.


### Stabilization Paths
If you select 'List of Fixed Coordinates' or 'List of Relative Coordinates' as your stabilization type, there are some additional options
#### Loop
If Loop is not enabled, the final coordinate will repeat for each subsequent snapshot.  

Take the following X Stabilization Path:
50, 51, 52

If six snapshots are taken, they will be taken at the following coordinates:
50, 51, 52, 52, 52

When Loop is enabled, it will start over at the beginning of the list.  Using the x stabilization path from above, here are the 6 coordinates that would be generated when Loop is enabled
50,51,52,50,51,52

#### Invert Loop
When Loop is enabled you will have the option to invert the loop.  When the loop is inverted, instead of starting over again at the beginning of the loop when the end is reached, the path reverses direction.  Note that the beginning and end coordinates are NOT repeated.

Take the following X Stabilization Path:
49, 50, 51

Here are the snapshot coordinates for 6 snapshots with Invert Loop disabled:
49, 50, 51, 49, 50, 51

Here are the coordinates with Invert Loop enabled:
49, 50, 51, 50, 49, 50 
