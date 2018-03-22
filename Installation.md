Currently Octolapse is not currently listed in the [plugin repository](https://plugins.octoprint.org/), but it can be installed either manually or via the bundled [Plugin Manager](https://github.com/foosel/OctoPrint/wiki/Plugin:-Plugin-Manager).

## Steps prior to installation
1.  Update OctoPrint to the latest version.  Octolapse requires OctoPrint 1.3.7 or higher.  You can check your version number by looking in the lower left hand corner of the OctoPrint home page.
2.  Make sure FFMpeg is installed.  [It can be found here.](https://ffmpeg.org/)  If you can currently generate timelapses with Octoprint, it is likely already installed.
3.  Make sure your FFMpeg path is correct in the Octoprint 'Timelapse Recordings' settings.  Again, if the built-in timelapse plugin is working, FFMpeg is likely correctly configured.
4.  Make sure your webcam is correctly configured within Octoprint.  Octolapse will try to discover your webcam settings when it is first installed, which will make setup easier.
5.  It's a good idea to look at the [known issues](https://github.com/FormerLurker/Octolapse/issues) before installing Octolapse, especially the [Prusa MK2/MK2S/MK3 firmware issue](https://github.com/FormerLurker/Octolapse/issues/11) since it affects the only printers I've tested.  It just might save you some trouble even if you aren't using Octolapse!

## Install via the plugin manager
1.  Open and sign into Octoprint.
2.  [Click the settings icon](
https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/settings_open.png)  at the top of the page.
3.  [Select the 'Plugin Manager' link on the left side of the settings popup.](
https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/installation_plugin_manager.png)
4.  [Click on the 'Get More...' button towards the bottom of the Plugin Manager page.](
https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/installation_plugin_manager_get_more.png)
5.  [Type 'octolapse' (without the 's) into the search box and click 'Intall' when the Octolapse plugin appears.](https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/installation_plugin_manager_install_from_repo.png)
6.  After installation is complete, follow the prompts to restart Octoprint.
7.  After OctoPrint reloads clear your browser's cache (instructions vary by browser, but typically pressing ctrl+f5 will work).
9.  If you were using a version of Octolapse prior to 2.1 you MUST restore the default settings, otherwise you may encounter strange issues.  [You can learn how to restore the default settings here.](https://github.com/FormerLurker/Octolapse/wiki/Settings#restoring-default-settings)  You can find the Octolapse version number from within the Octolapse settings in the About tab.

If you want to install a specific branch, see 'Manually installing a specific branch' below
### Steps after installation
1.  Make sure to select or add the appropriate printer profile.  Only the listed printers have been tested.  Check your slicer settings and your printer's documentation for the appropriate values for your printer.  Note that non-cartesian printers are NOT yet supported, and printers with center origins or inverted axes have NOT been tested.  Use extreme caution when attempting to add an unsupported printer.  
2.  Make sure your webcam is working by editing the default camera profile and clicking the 'Test Camera Snapshot' button.
3.  Unload any filament from your printer, and run a short print in 'Test Mode' to make sure things are working.  [See Test Mode in the wiki for instructions.](https://github.com/FormerLurker/Octolapse/wiki/Settings-Profiles-Debug-Profiles#test-mode)

## Manually Install a specific branch via the Plugin Manager
1.  Open and sign into Octoprint. 
2.  [Click the settings icon](
https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/settings_open.png)  at the top of the page.
3.  [Select the 'Plugin Manager' link on the left side of the settings popup.](
https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/installation_plugin_manager.png)
4.  [Click on the 'Get More...' button towards the bottom of the Plugin Manager page.](
https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/installation_plugin_manager_get_more.png)
5.  Copy and paste the following url into the '... from URL' box:  `https://github.com/FormerLurker/Octolapse/archive/BRANCHNAME.zip`
6.  [Replace BRANCHNAME in the URL with the EXACT NAME of the desired branch name and click 'Install'.](https://raw.githubusercontent.com/FormerLurker/Octolapse/NoPause/Extras/Wiki/assets/img/installation_plugin_manager_install_branch.png)
6.  After installation is complete, follow the prompts to restart Octoprint.
7.  After OctoPrint reloads clear your browser's cache (instructions vary by browser, but typically pressing ctrl+f5 will work).
8.  If you were using a version of Octolapse prior to 2.1 you MUST restore the default settings, otherwise you may encounter strange issues.  [You can learn how to restore the default settings here.](https://github.com/FormerLurker/Octolapse/wiki/Settings#restoring-default-settings)

## Notes about branches as of 2018-03-14:

master - https://github.com/FormerLurker/Octolapse/archive/master.zip - Currently contains Octolapse V0.1.0, which is the original Beta version.  This branch is compatible with, at least, OctoPrint 1.3.6.  It also has some issues that could not be solved in the 1.3.6 version of OctoPrint, so use this version with extreme caution.  It has many known issues.

BetaDevelopment - https://github.com/FormerLurker/Octolapse/archive/BetaDevelopment.zip - This repo has the same requirements as the current master branch, but contains numerous enhancements and bug fixes, and additional printer support.  There are still several unsolvable race conditions in this version.  Use with caution.

NoPause - https://github.com/FormerLurker/Octolapse/archive/NoPause.zip - This repo requires OctoPrint V1.3.7, but has most (all hopefully) race conditions eliminated.  A new feature within OctoPrint is utilized (job_on_hold) that allows Octolapse to run without pausing the print, and without dangerous race conditions.