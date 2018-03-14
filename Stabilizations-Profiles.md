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
