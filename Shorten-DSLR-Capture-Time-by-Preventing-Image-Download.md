Note:  These instructions are in beta.  Please notify me with any issues or corrections, or just to say things worked for you.

## Before Using This Guide
This guide assumes you have read and performed all of the steps in the [Configuring an External Camera](https://github.com/FormerLurker/Octolapse/wiki/Configuring-an-External-Camera) tutorial.  If you have not done so, complete the guide now.

## Shortening DSLR Capture Time
The previous DSLR guide explained how to capture and download images taken with a DSLR while preserving all of the functionality of Octolapse, including snapshot previews and rendering the final timelapse video.  However, downloading via USB can be very slow, especially for ultra high resolution images.  In some extreme cases I've seen DSLR snapshots that take 10 to 15 seconds download, which can really affect your print quality.  I've discovered a few ways to reduce the download time, sometimes dramatically, and will share some of them here:

1.  Reduce the size of the captured image
2.  Prevent image download entirely
3.  Defer image download until after the print has completed * preferred option

### Reduce the Size of the Captured Image
Most (all?) digital cameras have settings that can change the size of the images that are captured.  You can try one of the following:

1.  Reduce the resolution of the image.  For example, an image taken at 4K will be 4 times larger than one taken at 1080P.   However, reducing the resolution has some obvious drawbacks.
2.  Increase the image compression.  This can have a fairly large impact on image size too, though it also impacts the quality of the final timelapse.

## Prevent Image Download and Rendering
It is possible to prevent Octolapse from downloading the images from your camera entirely.  Unfortunately this means that you will have to render your timelapse manually, and you won't get any snapshot previews within the Octolapse tab.  However, it is straight forward to get working.  First we have to add a new script, which we'll call our 'Camera Initialization Script'.  This script will tell your camera to save all images to the SD card instead of to internal memory.  IMPORTANT NOTE - Some cameras do NOT support configuration via GPhoto2.  We will run some tests during this tutorial to see if things are working properly.

#### Prevent Image Download and Rendering: Step 1 - Create Camera Initialization Script
Now we need to create the camera initialization script.  I put my script in /home/pi/scripts like so:
```
cd /home/pi/scripts

nano initialize_camera_save_to_sd.sh
```
This will open the nano editor.  Copy the following script and paste it into the nano editor by pressing the right mouse key.

IMPORTANT NOTE:  The very first line `#!/bin/sh` is important, and must be included.
```
#!/bin/sh
# Camera Initialization Script
# Sets the capture target to the SD card
# Written by: Formerlurker@pm.me

# Put the arguments sent by Octolapse into variables for easy use
CAMERA_NAME=$1
# Set camera to save images to flash memory
gphoto2 --set-config capturetarget=2
```
Now we need to save the script.  Press ctrl + o and then Enter to save.  Then press ctrl + x to exit.

Now we need to add execute permission to the script with the following command
```
chmod +x initialize-camera-save-to-sd.sh
```
#### Prevent Image Download and Rendering: Step 2 - Create trigger snapshot script
Next, we will need to create a new script to take the actual snapshot.  Again, we need to create a new file with the nano editor like so:
```
nano trigger-snapshot.sh
```
Again, this will open the nano editor.  Copy the following script and paste it into the nano editor by pressing the right mouse key.

IMPORTANT NOTE:  The very first line `#!/bin/sh` is important, and must be included.
```
#!/bin/sh
# Camera Capture Script - Leave on Camera, Don't download
# Requires a camera initialization script with the following command:  gphoto2 --capture-image --set-config capturetarget=2
# Written by: Formerlurker@pm.me
# Put the arguments sent by Octolapse into variables for easy use
SNAPSHOT_NUMBER=$1
DELAY_SECONDS=$2
DATA_DIRECTORY=$3
SNAPSHOT_DIRECTORY=$4
SNAPSHOT_FILENAME=$5
SNAPSHOT_FULL_PATH=$6

# trigger the camera and exit immediately
gphoto2 --trigger-capture
```
Now we need to save the script.  Press ctrl + o and then Enter to save.  Then press ctrl + x to exit.

We need to add execute permissions to this script as well like so:
```
chmod +x trigger-snapshot.sh

```
#### Prevent Image Download and Rendering: Step 3 - Test Camera Scripts
Finally, we can test our scripts by entering in the following commands:
```
/home/pi/scripts/initialize-camera-save-to-sd.sh
```
you should see the following output:
```
TODO:  FILL THIS IN
```
Next, enter the following commands to test image capture:
```
/home/pi/scripts/trigger-snapshot.sh

```

You should see the following output:
```
Todo:  Fill this out
```

Finally, we will need to configure Octolapse to use these two new scripts.  Open OctoPrint and navigate to the Octolapse tab.  Depending on your OctoPrint settings you may have to sign in before you can change Octolapse settings, so do that now if necessary.  Edit your 'Camera Profile' and change the following settings:


#### Prevent Image Download and Rendering: Step 4 - Configure Octolapse
We're almost done!  Open OctoPrint and edit your current camera settings via the Octolapse tab.  

First, ensure that the camera profile is enabled by checking the 'enabled' checkbox at the top.

Second, make sure the 'Camera Type' drop down box at the top of the page from 'Webcam' to 'External Camera - Script'

Next, type in the following for the 'Snapshot Acquire Script' setting:

```
/home/pi/scripts/take-snapshot.sh
```
Set the 'Snapshot Delay' setting to 0.  This will reduce the total snapshot time since it is unlikely that you will need a delay before attempting to take a snapshot when using a DSLR.

Set the 'Snapshot Timeout' to 10000 (10 seconds).  This can be reduced later, but it's useful for testing.

Now move to the 'Custom Camera Scripts' section and set the 'Before Print Start Script' to the following:
```
/home/pi/scripts/initialize-camera-save-to-sd.sh
```

Make sure all of the other custom script fields are empty (Before Snapshot Script, After Snapshot Script, Before Render Script, After Render Script).

Save your camera profile changes.

Optionally you can edit your rendering settings and uncheck the 'Timelapse Generation' option.  This will prevent a rendering error message from showing up after your prints complete (no images found), but other than that there are no downsides to just skipping this step.  I have forgotten to re-enable timelapse generation when switching from my DSLR profile to my webcam profile, which is more irritating than an error message, so I personally would leave the rendering profile alone.  In the future I plan to add an option to the camera profile to skip the rendering process.

#### Prevent Image Download and Rendering: Step 5 - Test Print
That should be it as far as configuration goes!  Now run a short test print.  Change your 'debug profile' within Octolapse to Test Print - Full Diagnostic.  This option will cause a diagnostic lot to be recorded.  Additionally, test mode will prevent your printer from heating up (bed and extruder) and will strip off all extrusion commands, so you won't waste any time or plastic.  I strongly recommend you unload your filament, though, just in case there is a bug or glitch in the test mode code.  

Octolapse should now run as usual, but should acquire an image from your DSLR instead of the usual webcam, and it will not download any images to your server.  It should take substantially less time to acquire images now that the images aren't being downloaded.  You should hear your camera snapping away during the snapshot phase.  When the test print is completed, check your DSLR to make sure the snapshots are located within the camera's SD card.

If you are having trouble at this point, you might consider opening an issue [here](https://github.com/FormerLurker/Octolapse/issues/new).  Be sure to submit plugin_octolapse.log and your settings.json file, as is requested in the standard issue template.  Please note any deviations from the above instructions or anything else you feel is relevant.  Before creating an issue please re-read the guide to make sure nothing obvious is wrong, look through [Octolapse Issues page](https://github.com/FormerLurker/Octolapse/issues) and check the [gphoto2 website](http://gphoto.org/) and [issues on the gphoto2 github page](https://github.com/gphoto/gphoto2/issues).  It's possible that workarounds already exist!

# Windows Installation

The instructions for this are coming soon!
