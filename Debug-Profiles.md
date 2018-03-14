<details>
	<summary>click to see the tab</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/settings_tab_debug.png|alt=The debug profiles tab]]
<br/>
        <p>You can get to the main settings by opening the Octolapse <a href="https://github.com/FormerLurker/Octolapse/wiki/Settings">settings</a> 
and clicking on the 'Debug' tab.</p>
 </details>

<details>
	<summary>click to see the profile</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/settings_profile_debug_1.png|alt=The debug profile]]
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/settings_profile_debug_2.png|alt=The debug profile]]
</details>

## Logging Settings
If you are having any issues you can check Octolapse's log.  You can find the log in the main settings page on the left-hand side under (Logs).  The log file is called plugin_octolapse.log.  The log file is useful to help me track down issues, so make sure you download a copy after any problems.

By default, Octolapse will log any errors that occur.  If you need more information to track down an issue you can turn on information logging within the Octolapse settings in the Debug tab.

You can change the logging settings or default debug profile at any time, and the logging settings will take effect immediately.  The only setting in debug that will NOT take effect until the next print is 'Test Mode'.

Please note that some of the options within the debug profile can cause the log file to grow quickly which might affect performance.  Only use information logging when necessary.
## Test Mode
Test mode can be used to try out timelapse settings without printing anything. Test mode must be activated BEFORE starting a print. Changing this setting mid-print won't alter any current prints.

1.  Navigate to the Debug tab and select 'Test Mode'. Note: You shouldn't have to use any of the profiles marked 'Diagnostic' unless you suspect a bug.
2.  UNLOAD YOUR FILAMENT! Even though I attempted to strip all extruder commands, there's a chance that I missed some cases. Please let me know if you see any 'cold extrusion prevented' errors in the terminal window. If you do, please send me your GCode!
3.  Select a local GCode file and click print.

Notes: Pay attention to your printer temps during the test print. Everything should remain cool! If not, please let me know, send me the GCode, and I'll try to remedy the situation. See the known issues for details.
