**_UNDER CONSTRUCTION_**

This page is about a feature that is only available in a devel/rc release, and is still under construction.  Things will change here a lot over the next days and weeks, so be sure to keep checking in!

## INSTALLATION

If OctoPrint is installed on a computer running windows or mac, you will need a C++ compiler installed in order for Octolapse to build properly. Let me know if you are running OctoPrint on Windows or Mac and I can help you find a compiler.  It should work find on a raspberry pi, especially if you are using Octopi.
You can install using the OctoPrint plugin manager by clicking OctoPrint Settings(wrench/spanner icon)->Plugin Manager->Get More… and then pasting the following URL into the "… from URL" box: https://github.com/FormerLurker/Octolapse/archive/rc/devel.zip

Note that installation will take longer than most plugins, as the install is complicated.

If you have a previous version of Octolapse installed, the settings should be upgraded. This is the least tested portion of the program at the moment.  In other words, you can expect a few problems here.  Let me know if you have issues.

## AFTER INSTALLATION

You might want to restore the default settings (Octoprint Settings->Octolapse->Restore Defaults) after you install.  Your original Octolapse settings for V0.3.4 will be backed up in /home/pi/.octoprint/data/octolapse if you ever want to downgrade.
Once you have it installed, you will want to add (or update) your printer profile. The new version allows you to import printer profiles by selecting your make/model from the drop down list at the top of the printer profile.  If your printer is not in the list, let me know and I'll try to create a profile for it.

If you are using Slic3r, Cura or Simplify3d, be sure to set your slicer to "Automatic Configuration" if it is not already (I would like to have this tested too). If you are using Slic3r, Slic3r PE, PrusaSlicer or Simplify 3d, this will work out-of-the-box. If you are using Cura take a look at this brand new (and beta) guide:  https://github.com/FormerLurker/Octolapse/wiki/Automatic-Slicer-Settings
Warning: I've discovered (and fixed) a few issues with the automatic slicer configuration, so if you get an error when starting your print that says something like ‘missing settings’, send me your full gcode file and I'll get it fixed.

If you are using a different slicer, please let me know which one you are using.  I plan to add support for more slicers eventually. If you're using a different slicer you'll need to select 'other slicer' from the drop down and enter your settings as best as you can.  Let me know if you need help with this.

### ENABLING CAMERA IMAGE PREFERENCE CONTROL
If you are using the raspberry pi camera follow this guide (it is beta, but pretty comprehensive):  https://github.com/FormerLurker/Octolapse/wiki/Configuring-a-Raspberry-Pi-Camera

If you are using any other USB camera follow these steps (not beta, but doesn't show how to enable the actual image preferences):  https://github.com/FormerLurker/Octolapse/wiki/Troubleshooting#why-cant-i-change-contrast-zoom-focus-etc

The USB guide is kind of minimal at the moment, and doesn't explain how to edit your camera profile at all.  For now you could use the pi camera guide and follow the last couple of steps, which can be found here (just note that some of this is picam specific):  https://github.com/FormerLurker/Octolapse/wiki/Configuring-a-Raspberry-Pi-Camera#step-7---editing-and-configuring-your-raspberry-pi-camera-profile

Let me know if you are having any problems here.  I plan on adding a USB guide soon.  I've been trying to convince the OctoPi guy to change the config to make setup easier, but so far no luck :(

## THINGS TO WATCH OUT FOR:  

If you are missing buttons on confirmation popups, let me know.  There are a few plugins that remove the default pnotify yes/cancel buttons.  There are probably others.  I'm working on a way to fix this without requiring the plugin authors to change their code (this way I'll break THEIR plugins, lol), but everyone I have contacted has already fixed the problem and released updates (Spaghetti Detective and OctoPrint Anywhere and one other I can't come up with off the top of my head). 

## NEW THINGS TO TRY
There are LOTS of new features in this release you might want to try out:

New image preferences - I already mentioned this in the installation instructions, but you might want to take a close look.  Besides the new universal mjpegstreamer control.htm support (only tested with a few cameras so far), there are some other fun things on that page.  The 'stabilize extruder' is pretty nice, and lets you move the extruder into the snapshot position so that you can more easily adjust your focus.  Note that it won't work (will report an error) if you are using snap-to-print or have stabilizations disabled.  See the end of the Cura 

Smart Trigger - The smart triggers will review all of your GCode before the print starts.  I recommend starting with the 'Smart Trigger - Compatibility' or the ‘snap to print’ preset.  Snap to print is a special configuration of the smart trigger that does not leave the print, and yields interesting results with very little time added or print quality effects. The other smart triggers will try to minimize the travel distance as much as possible while choosing the best possible position to take a snapshot from a quality perspective. It’s a balancing act between quality and speed, but there are lots of options you can explore.
Smart Trigger Snapshot Plan Preview - See all of the snapshots before your print starts, allowing you to cancel if you don't like what you see.  You can even animate the plans.  You have to use one of the smart trigger profiles before this will work.

Built in help system - Now Octolapse will render help in a popup window when you click on help links (question mark) in the settings.  Hopefully this will be useful for you.  I've not scrutinized the documentation, or made sure that absolutely all help files exist.  Let me know if you see any problems here.

Profile import/export/download - export, import, or download profiles from a new profile repository (you'll even be notified of updates for these).  You can export ALL of your settings to be used as a backup, then re-import them at any time.  Or, you could export a single profile you want to share.  When importing settings, you can import everything or just a single profile.

Improved Tab Layout - The Octolapse tab is much prettier now, and is condensed.  There is a larger snapshot preview image and the icons and css has been somewhat improved.

Improved timelapse preview animation - Keep an eye on the 'latest snapshot' within the Octolapse tab.  The new animation is pretty cool, and the play button works as expected now.

Shortcuts on the Octolapse tab - Links have been added to take you directly to the various Octolapse settings pages.

Printer profile has been simplified - There are fewer slicer settings now (if you are unfortunate enough to not be using the automatic configuration).  I've also adjusted the build volume settings to match OctoPrint's interface style.  There are a few new options too that you might want to check out.

Rendering improvements - I fixed a bug that fixed the output frame rate, so now it will render at whatever frame rate you choose.  Also, I added a default font for rendering text overlays, so no additional setup is needed on a raspberry pi (specifically you no longer need to install fontconfig).  You can also exclude the first or last N frames (sometimes useful depending on your start gcode) from the final rendering.

Debug Profile Changes - This has been altered to be module based to more closely match the way things are done in OctoPrint.  Should be self explanatory, and most users won't need to do anything here, but it makes me happy :)  
