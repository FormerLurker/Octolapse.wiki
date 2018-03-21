Here you can define exactly when a snapshot will be triggered.  There are 3 triggers available currently:
1.  Layer/Height trigger
2.  Timer Trigger
3.  Gcode Trigger

<details>
	<summary>click to see the tab</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/settings_tab_snapshot.png|alt=The snapshot settings tab]]
        <br/>
        <p>You can get to the snapshot profiles by opening the Octolapse <a href="https://github.com/FormerLurker/Octolapse/wiki/Settings">settings</a> 
and clicking on the 'Snapshot' tab.
        </p>
</details>

<details>
	<summary>click to see the profile</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/settings_profile_snapshot.png|alt=The snapshot profile]]
</details>

## Layer/Height Trigger
This is the trigger you'll probably use most often.  You can trigger on every layer or at specific height increments.

To detect a layer Octolapse watches for extrusion.  After Octolapse detects that all axes are homed and knows the current position, it watches for extrusion below the priming height (see priming height in the printer profile settings).  The height of this extrusion determines the current layer height.  The next time an extrusion is performed on a higher layer, Octolapse will detect a layer change.

Height changes are performed in much the same way, except Octolapse will take at most one snapshot every increment.  For example, if your layer height is 0.2mm, but you set the Trigger Height to 0.3mm, Octolapse will take a snapshot on layer 1 (height = 0.2), layer 3(height = .6), 


### Layer Trigger
If your trigger 

It is meant to trigger on either a new layer the first time the printer extrudes on a higher level)