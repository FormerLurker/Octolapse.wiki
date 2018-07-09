Here you can configure and fine-tune your camera.  Octolapse allows you to control the camera settings (if supported by your camera and streamer) before each print, giving you complete control of how your snapshots look.

<details>
	<summary>click to see the tab</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/master/Extras/Wiki/assets/img/settings_tab_camera.png|alt=The main settings tab]]
        <br/>
        <p>You can get to the camera profiles by opening the Octolapse <a href="https://github.com/FormerLurker/Octolapse/wiki/Settings">settings</a> 
and clicking on the 'Camera' tab.
        </p>
</details>
<details>
	<summary>click to see the profile</summary>
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/master/Extras/Wiki/assets/img/settings_profile_camera_1.png|alt=The camera profile Page 1]]
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/master/Extras/Wiki/assets/img/settings_profile_camera_2.png|alt=The camera profile Page 2]]
	[[https://raw.githubusercontent.com/FormerLurker/Octolapse/master/Extras/Wiki/assets/img/settings_profile_camera_3.png|alt=The camera profile Page 3]]
</details>

## Webcam Setup
### Base Address
This is the full path to the web camera.  This address can be used in the Snapshot Address Template and the Camera Settings Request Templates by using the {camera_address} replacement token.

The initial setting (after install or after you restore the default settings) is based on the OctoPrint settings within the 'Webcam & Timelapse' screen.  The OctoPrint default is (I believe) `http://127.0.0.1:8080/`

### Snapshot Address Template
You can either enter the full path for your webcam's snapshot page, or you can use the {camera_address} template.

The default value is {camera_address}?action=snapshot.  

The default full url would be `http://127.0.0.1:8080/webcam/?action=snapshot`

### Test Webcam Snapshot Address
Click this button to make sure a snapshot can be downloaded from the provided Snapshot Address Template.  Octolapse also performs this test at the beginning of a print to make sure the webcam is working.  If it fails the test, the print will be cancelled and you'll receive an appropriate error message.

### Snapshot Delay
This value is in milliseconds, where 1000 milliseconds = 1 second.  The delay will be applied after Octolapse moves the bed and extruder into position, but before a snapshot is taken.  This can be used to give the camera enough time to adjust, keeping your images clear.  If you set this value too high, you're prints will take longer and you may have stringing/quality issues.  The default value is 125, but I've gotten good results with significantly lower values.  Some users have reported needing to double this setting or more.

In general if your delay needs to be very high in order to get a clear image, there may be a few other things going on:

1.  Autofocus is enabled - It takes some time to autofocus.  You will be able to lower your delay by manually focusing your camera.
2.  Other automatic settings - some of these may also impact the delay, but this is unknown.
3.  Low light conditions - some cameras require more light than others, and some cameras automatically adjust the exposure. 
 Increasing the lighting and reducing the exposure time can lower the required delay and improve the output video quality significantly.
4.  SECURE YOUR CAMERA!  A loose or wobbly camera will affect your timelapse.  There is no way to get a smooth timelapse if the camera is bouncing around or sliding.
5.  Consider adding vibration dampening to your camera/printer, or move your camera to another structure. 

### Snapshot Transposition Options
Are your snapshots upside-down, rotated or transposed?  You can fix this with the snapshot transposition option.  These options are available:

* Flip Left and Right
* Flip Top and Bottom
* Rotate 90 Degrees
* Rotate 180 Degrees
* Rotate 270 Degrees
* Transpose

## Custom Image Preferences
When enabled, Octolapse will attempt to apply your custom settings to the camera before every print.  Not all cameras are capable of using all of the settings, sorry.

### Required octopi.txt changes to use custom image preferences

_**these changes are required in order to use the custom image preferences**_

If you are using octopi, to use the custom image preferences you'll need to make a small adjustment to your boot/octopi.txt file.  [See this troubleshooting guide](https://github.com/FormerLurker/Octolapse/wiki/Troubleshooting#why-cant-i-change-contrast-zoom-focus-etc) to enable custom printer settings by allowing access to webcam/control.htm.

### Configuring your image

After you click 'Apply Now' (under general image preferences) you may have very poor image quality visible in your camera stream.  This is because every camera is different, and the default settings will probably make your image look terrible.  Expect to spend 10-15 minutes tweaking your image settings to get a good image.  Make sure you have good lighting, and close the blinds!  Also, it's best if your camera is running at minimum 4FPS (250MS camera delay per frame), preferably 8FPS(125MS camera delay per frame) to get a good image without having a large camera delay.

I recommend the following procedure:

1. Start by making sure the following options are set to automatic:  Auto White Balance Temperature = Checked, Exposure type = Auto, Autofocus Enabled = Checked
2. Click Apply Now and note the image changes in your camera stream.
3. Adjust the brightness, contrast, saturation and sharpness one at a time, clicking 'Apply Now' and checking the image between settings changes.  The goal is not yet to get to the image perfect, just try to improve it a bit.  You'll come back to these later probably.
4. Put an object on your 3d printer in the center of the bed and point your camera right at it.  You want your object and printer bed to be in the same place you want to take a snapshot for your timelapse.  
5. Uncheck 'Autofocus Enabled'.  Set the 'Absolute Focus' to 15 and click 'apply now'. If your image is not sharp (it won't be), increment your focus by about 5 and repeat this step.  Once it gets clear(ish) such that the next adjustment makes the image LESS SHARP, start reducing the focus by 1 or 2 until you are happy with the focus.
6. Set 'Exposure Type' to 'Manual'.  Start with the gain at 0 and exposure at 3.  Keep increasing exposure until you have a good image.  Now bump up the gain by about 20 until the image is both bright enough and has good color.  Then decrease the exposure by 10 and see if raising the gain can give you a good image.  The goal here is to reduce the exposure by as much as possible without having terrible color (due to the gain).
7.  Uncheck 'Auto White Balance Temperature' and change the 'White Balance Temperature' to 2000 and click 'Apply Now'.  Increase the color temp by 500 until the colors start to look accurate.  Note that the colors will shift from blueish to reddish.
8.  Go back to brightness/contrast/saturation and tweak some more.  If you are not satisfied with the color/brightness here try going back to the exposure settings and raise the exposure if the image is too dark or lower it if it's washed out.  Lower the gain/saturation if the colors are fuzzy and over-saturated.
9.  SAVE YOUR CHANGES BEFORE EXITING YOUR PROFILE!  Otherwise you'll have to go through all of this again!

Now you should have a camera profile with no automatic settings at all.  This should (as long as your lighting conditions are stable) minimize change between snapshots, giving you that butter smooth timelapse that you're craving :)

### General Image Preferences
#### Apply Now
You can test your settings by clicking the 'Apply Now' button and looking at your camera's web stream.  It may take a few seconds for the settings to be applied, so be patient.  I recommend using two browser windows, one for the Octolapse settings, and another showing your webcam.  Octolapse does not currently have an image preview, but this is coming.
#### Brightness, Contrast, Saturation, Sharpness
128 is the default (50%) for each setting.
#### JPEG Quality
In theory this should control the quality of the final jpeg image in percent (1-100), but currently I can't tell if it's doing anything at all.  This will be investigated at some point.
### White Balance
#### Auto White Balance Temperature
When enabled the white balance will be adjusted automatically.  This could affect your snapshot delay.
#### White Balance Temperature
This setting is available when Auto White Balance Temperature is disabled.  Here you can color correct your images based on the temperature of your light source in kelvin.  A higher value will give you a more yellow image, while a lower value will give you a bluer image.  This is backwards from how the color temperature is labeled on a light bulb, so make a note of the difference.
### Exposure and Gain
#### Backlight Compensation
Supposedly improved the image if the target is illuminated from behind.

#### Exposure Type
There are four settings here, but I only understand two of them.  It's possible my camera only supports two of the options, which are:
1.  Manual
2.  Auto - Aperture Priority Mode

##### Manual Exposure
If manual exposure is selected, you'll have access to some additional settings

###### Exposure
Higher values will give you longer exposures.  The higher the exposure value the longer the image will take to capture, but the image will be brighter.
###### Gain
Increase the brightness without increasing the exposure.  You can somewhat compensate for lower light levels, but you may notice that some colors tend to wash out if your gain is too high.
###### Exposure Auto Priority
Not sure what this setting does.  If someone knows, please let me know!
### Pan, Tilt and Zoom
Control the pan, tilt and Zoom!  Some cameras have software pan, tilt and zoom, so you might want to try these settings out, even if you don't have a motorized camera with a zoom lens!
### Focus
#### Autofocus Enabled
Autofocus takes time, and it may result in a blurry timelapse if your camera is off or if it focuses on the wrong thing.  A much better option is to manually set your focus.
#### Absolute Focus
If Autofocus is NOT enabled, you can manually set the focus here.  I recommend starting by increasing the focus by units of 5 at first, then reversing direction when the image becomes worse, moving by 1 unit at a time until you either find the best value, or you can't tell a difference anymore.  It helps to put book or something else with printed text EXACTLY where your print will be.  It is much easier to adjust the focus when there is sharp text at the focal point.
### LEDs
In theory these settings control your camera LED.  I've not noticed any effect.  Will try to debug as soon as I get some different cameras to test.
#### LED 1 Mode
Can be Auto, On, Off or Blink.  Not sure if this works (no light on my camera).
#### LED 1 Frequency
I'm guessing this is either the blinking frequency or effectively the LED brightness.  It could be both.  If anyone knows, please let me know
### Misc
#### Powerline Frequency
Supposedly this eliminates flicker according to the frequency of your mains power, but I haven't noticed any effect.  Someone let me know if they notice any effect here.
## Advanced Camera Options
### Security
These are advanced settings that impact the security of Octolapse and Octoprint.  Do NOT use them unless you are sure you need to.  
#### Ignore SSL Errors
If you are using a remote webcam you may want to communicate with it over HTTPS.  Normally a valid SSL certificate is required, but many people are using a self-signed certificate.  You may still see ssl warnings in the log file (plugin_octolapse.log) depending on your debug settings.

Warning:  This option could leave you open to certain kinds of attacks.  If you use this option make sure your local network is secure.
#### User Name
If your camera requires authentication you can provide it here.  WARNING:  Your username is stored in plain text within the settings.json file.  Additionally if you enable certain diagnostic logging (log settings save, log settings load), your username will appear within the log file!  Finally, if you are using a remote webcam without SSL your username will be sent in PLAIN TEXT over the network!

If you leave the username field blank, no sign-in credentials will be sent.

#### Password
If your camera requires a password for basic authentication you can provide it here.  WARNING:  Your password is stored in plain text within the settings.json file.  Additionally if you enable certain diagnostic logging (log settings save, log settings load), your password will appear within the log file!  Finally, if you are using a remote webcam without SSL your password will be sent in PLAIN TEXT over the network!  Please be careful with your passwords and NEVER reuse your webcam password anywhere else!  If you are not using authentication (no user name entered) please erase any password entered here and save over your existing profile.

## Camera Settings Request Templates
I discovered these URLs by watching requests sent to mjpegstreamer when I made changes within the default settings page.  I"m not sure if they are standard, of if they change from camera to camera, so I created templates for each setting.  Hopefully they can be made to work with additional camera servers too.

If you come up with a new or different template that works, please let me know the make and model number of your camera, the new template value (using the {camera_address} token for the base address of the camera), and which setting it changes and I'll see about adding a profile, or updating the default settings.
