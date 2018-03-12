## Installation
Currently Octolapse is not listed in the [plugin repository](https://plugins.octoprint.org/), but it can be installed either manually or via the bundled [Plugin Manager](https://github.com/foosel/OctoPrint/wiki/Plugin:-Plugin-Manager).

### Steps prior to installation
1.  Make sure your webcam is correctly configured within Octoprint.  Octolapse will try to discover your webcam settings when it is first installed, which will make setup easier.
2.  Make sure FFMpeg is installed.  [It can be found here.](https://ffmpeg.org/)  If you can currently generate timelapses with Octoprint, it is likely already installed.
3.  Make sure your FFMpeg path is correct in the Octoprint 'Timelapse Recordings' settings.  Again, if the built-in timelapse plugin is working, FFMpeg is likely correctly configured.
4.  It's a good idea to look at the [known issues](https://github.com/FormerLurker/Octolapse/issues) before installing Octolapse, especially the [Prusa MK2/MK2S/MK3 firmware issue](https://github.com/FormerLurker/Octolapse/issues/11) since it affects the only printers I've tested.  It just might save you some trouble even if you aren't using Octolapse!

### Steps to install via the plugin manager
1.  Open and sign into Octoprint.
2.  Click the settings icon (wrench) at the top of the page.
3.  Select the 'Plugin Manager' link on the left side of the settings popup.
4.  Click on the 'Get More...' button towards the bottom of the Plugin Manager page.
5.  Paste the following link into the '... from URL' box and click 'Install':  https://github.com/FormerLurker/Octolapse/archive/master.zip
6.  After installation is complete, follow the prompts to restart Octoprint.

If you reinstall or upgrade Octolapse, make sure to refresh your browser (usually CTRL+F5) after Octoprint reboots to ensure that your cache is reset.

### Steps after installation
1.  Make sure to select or add the appropriate printer profile.  As of the time of this writing, only the Prusa Mk2S (with and without the multi material upgrade) has been tested.  Check your slicer settings and your printer's documentation for the appropriate values for your printer.  Note that non-cartesian printers are NOT yet supported, and printers with center origins or inverted axes have NOT been tested.
2.  Make sure your webcam is working by editing the default camera profile and clicking the 'Test Camera Snapshot' button.
3.  Unload any filament from your printer, and run a short print in 'Test Mode' to make sure things are working.  See 'Test Mode' below.
