This guide will show you how to use a combination of gcode and your printer's start gcode to figure out your bed length, width and height (or diameter for circular beds), the bounding box, and the printable area.

## Step 1 - Prepare your printer
The first thing you will need to do is to make sure that your bed is clear, and that your nozzle is clean.  This is to prevent your printer from hitting anything or dragging on your build plate.

## Step 2 - Record your home position
Using the Octoprint terminal, send the following command to home X, Y and Z:
```
G28 
```
Wait for your printer to home and see where your extruder is.  It should be either in the center of your bed, or at the front left corner.  Make note of the position.  This will be used to set the 'Origin Type' later on.

Now send the following command:
```
M114
```
The terminal should show you the current absolute position of your printer like this:
```
Send: M114
Recv: X:1.68 Y:-2.39 Z:0.15 E:0.00 Count X: 0.00 Y:-4.00 Z:0.28 E:0.00
Recv: ok
```
Don't worry if your response looks a little different, but copy the results.  This is your home position.  Note that the home position can vary somewhat due to auto bed leveling if your printer is equipped with that.

## Step 3 - Determine X Max

In the next few sections we will be determining the maximum values for X.

**WARNING** - Depending on your firmware, it might be possible to run into the end of your an axis, which will cause a grinding noise.  For X and Y this usually isn't much of a problem.  For Z it's EXTREMELY IMPORTANT that you don't run into your bed, because this can cause permanent damage to your printer.  I recommend that have your finger on your printer's power button, and be ready to turn it off when making Z movements.  It's also not a bad idea to put a piece of paper over your bed to reduce (but not eliminate) the chance of damage.

First set your X/Y/Z axis to relative mode by sending the following command:
```
G91
```
Raise your z axis up 5mm with the following command:
```
G0 Z5
```
This will keep your nozzle from dragging across your bed.  Make sure the nozzle is above your bed by around 5MM before continuing.

Now we'll keep moving our X axis towards the right side of your printer by using the following command over and over until the nozzle gets close to the right most edge of your bed (or the endstop, whichever comes first):
```
G0 X10
```
Once it gets close to the right side of the bed, switch to this command, which will move the X axis by 1mm at a time:
```
G0 X1
```
Repeat this command until either the extruder stops moving, or you hear the X axis skip (grinding noise).  If you hear a grinding noise, follow the steps in the next section, otherwise skip to the section called 'Record your X_Max value' below.

### I heard a grinding noise
It's never good to hear a grinding noise, but in this case it isn't so bad.  Follow the steps in this section to discover your X_Max value to within 1 MM

1.  Send the following command:
```
M114
```
Now look at the first X value given by the M114 response.  Write this number down and subtract 1 from it.  For example if you see this response from the M114:
```
Recv: X:251.00 Y:-2.39 Z:0.15 E:0.00 Count X: 0.00 Y:-4.00 Z:0.28 E:0.00
```
Now X_Max = 251.00 - 1, or 250.00  We'll use this value soon (I'm going to refer to it as X_Max).  Next we'll want to re-home the x axis with the following command
```
G28 X Y
```
Now, send the following command to your printer, substituting {X_MAX} with the value you recorded above.
```
G0 X{X_MAX}
```
In my example, X_Max = 250.00, so the full command would be ```G0 X250.00``` in that case.  

After sending the command, listen for any grinding sounds.  If you hear any, repeat all of the steps in the 'I heard a grinding noise' section until you no longer hear it.

### Record your X_Max value
Send the following command to your printer:
```
M114
```
Look at the first X coordinate returned, and record this as your X_Max value.  For example, if you see this response to your M114 command:
```
Recv: X:250.00 Y:-2.39 Z:0.15 E:0.00 Count X: 0.00 Y:-4.00 Z:0.28 E:0.00
```
Record X_Max = 250.00.  This is the value we're interested in!

