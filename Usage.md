## Pre-Flight Checklist

1.  Is the proper version of OctoPrint installed and configured correctly?  [If not, here are the instructions.](https://octoprint.org/download/).  Note that Octolapse requires OctoPrint 1.3.7 or higher.
2.  Is Octolapse installed?  [If not, you can learn how to install Octolapse here.](https://github.com/FormerLurker/Octolapse/wiki/Installation)  Make sure you follow the [Steps prior to installation](https://github.com/FormerLurker/Octolapse/wiki/Installation#steps-prior-to-installation) and the [Steps after installation](https://github.com/FormerLurker/Octolapse/wiki/Installation#steps-after-installation)
3.  Have you selected and configured a printer profile within the Octolapse settings?  Octolapse will not work if your printer profile is not selected and properly configured.  [Learn how to do this.](https://github.com/FormerLurker/Octolapse/wiki/Printer-Profiles)
4.  Have you done a [test print with test mode enabled?](https://github.com/FormerLurker/Octolapse/wiki/Debug-Profiles#test-mode)  This is recommended.

# Start Your Octolapse!

Once Octolapse is enabled and configured, you're all set!  [Printing from the printer's internal SD card is not supported](https://github.com/FormerLurker/Octolapse/issues/18), so be sure you're printing a local file.  You can filter from the file browser in Octoprint by clicking the wrench icon and selecting 'Only show files stored locally'.

After print starts Octolapse will do its magic.  You'll be able to tell that it is running by looking at the [Octolapse Tab.](https://github.com/FormerLurker/Octolapse/wiki/Octolapse-Tab)  Hover over the icons to see a tool tip that will help you interpret the meaning of each icon.  Additionally, the second O in OCTOLAPSE in the menu bar will change to a camera icon while the timelapse is active.

If Octolapse detects a critical issue and cannot start the timelapse, it will report the issue and cancel the print automatically, letting you know why the print was stopped.  If you want to print anyway, you'll need to disable Octolapse within the [Main Settings](https://github.com/FormerLurker/Octolapse/wiki/Main-Settings) page.  In general, Octolapse will not cancel a print once it's started, even if there is an exception.  Instead it will try to disable the timelapse and continue the print.

Once the print is completed or cancelled or otherwise ended, Octolapse will inform you that your timelapse is rendering via the web client.  If synchronization is enabled, your video will be available within the default timelapse plugin, otherwise your timelapse will be in the Octolapse data folder.
