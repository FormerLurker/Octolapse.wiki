# UNDER CONSTRUCTION

This page is about a feature that is not yet available in any current release. This feature will be available starting with Octolapse V0.4rc1dev0.

Starting with Octolapse V0.4, the Raspberry Pi camera (tested on the V2 camera) is fully supported.  You can now control the camera settings directly within Octolapse!

# Setting up your Raspberry Pi Camera

Follow the steps below to get your Raspberry Pi Camera (tested with the V2) working with the new custom image preference screen:

## Step 1 - Connect to your Raspberry Pi.  You can do this one of two ways:
    
1.  Connect a keyboard, mouse and monitor directly to your pi.
2.  Connect to a terminal (you can [putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) if you are working in Windows).  To connect, open putty, click on the 'Session' category.  Then enter the IP address of your pi in the **Host Name (or IP address)** box.  Select **SSH** from the **Connection Type** radio button list, and make sure the **Port** is 22.  Then click **Open**.

![Connect to your Raspberry Pi.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/connect_via_putty.jpg?raw=true)

## Step 2 -  Sign into your pi.  
Once you are connected to your PI, you will be asked to sign in.  The default user name is **pi** and the default password is **raspberry**.

![Sign into your Raspberry Pi.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/sign_in.jpg?raw=true)

**Note:  The cursor will NOT change while typing in your password, which makes it difficult to enter correctly.  Alternatively, you can copy your password and paste it into putty with a single right click.**

### Optional Step - Change Password

I strongly recommend that you change your password if you are using the default.  You can use the command [**passwd**]() to change your password.

![Change your rpi password.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/change_password.jpg?raw=true)

## Step 3 -  Upgrade Your Raspberry Pi Software

It is very important that your raspberry pi is on the latest firmware and is running the latest software/distribution.  The required driver does not exist in some older versions.  

The following commands may take a while to complete.  You will probably need to enter your password (the same one you used to connect) at least once when prompted.

**Note:  You can paste copied text into putty with a single right click.**

To upgrade your raspberry pi, enter each of the following commands followed by the enter key:

```
sudo apt-get update
```

![Update installed applications.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/apt-get_update.jpg?raw=true)

You might be asked to confirm the updates at some point.  If so, press **Y** to confirm.
```
sudo apt-get dist-upgrade
```

![Update your distribution.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/apt-get_dist_upgrade.jpg?raw=true)

You might be asked to confirm the updates at some point.  If so, press **Y** to confirm.

```
sudo reboot
```

![Reboot your Raspberry Pi.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/reboot.jpg?raw=true)

The ```reboot``` command will reboot your pi.  If you are using putty, your session will end with an error.  Wait a few minutes for your pi to reboot, then connect again by following [step 1](#Setting-up-your-Raspberry-Pi-Camera) above.  If you are using putty, you can restart your connection by right clicking over the title bar (it will say PuTTY (inactive) in the title bar) and selecting **restart session**.  You will be prompted to sign in again if your pi has booted completely.

## Step 4 -  Edit Your octopi.txt File 
Open your octopi.txt file with the nano editor by entering the following command:

```
sudo nano /boot/octopi.txt
```

![Open octopi.txt in nano.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/open_octopi.txt.jpg?raw=true)

You may be prompted to enter your password.  After the command completes, you will see the nano text editor.  Use the arrow keys and edit this section (it may look slightly different than what is pictured here, but it should be close):

![Default camera settings in octopi.txt](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/octopi.txt_camera_auto.jpg?raw=true)

Change the following text towards the top of the file (note that it may say **auto** and not **raspi**:
```
#camera="raspi"
```
to
```
camera="usb"
```

Be careful to remove any # characters from the beginning of the line!  It should look like this when you are finished:

![Octopi.txt configured for a usb camera.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/octopi.txt_camera_usb.jpg?raw=true)

Next, using the arrow keys move down to the bottom of the octopi.txt file and find the following section: 

![Octopi.txt without access to control.htm.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/octopi.txt_disabled_image_preferences.jpg?raw=true)

change the following text

```
#camera_http_webroot="./www-octopi"
#camera_http_options="-n"
```

to this:

```
camera_http_webroot="./www"
camera_http_options=""
```

It should look like this when you are finished:

Be careful to remove any # characters at the beginning of the lines!

![octopi.txt with control.htm access enabled.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/octopi.txt_enable_image_preferences.jpg?raw=true)

Now we want to save the file and exit nano.  Hold down the ```ctrl``` key and press the letter O (so ctrl+O) to save the file.  Press enter to confirm.  Then press ctrl+Z to exit.

4.  Edit the modules file and add the raspberry pi camera driver.

Next we will add the Raspberry Pi Camera Driver to your modules file, which will cause it to be loaded at boot.  

Open up your modules file in the nano editor with the following command:

```
sudo nano /etc/modules
```

![Open modules file in the nano editor.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/edit_modules.jpg?raw=true)

and press the enter key.  You should see something similar to the following:

![Contents of the /etc/modules file.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/modules_without_picam_driver.jpg?raw=true)

At the very bottom of the file add the following text:

```
bcm2835-v4l2
```

When you are complete your /etc/modules file should look like this:

![ect/modules file with the Raspberry Pi camera driver added.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/modules_add_picam_driver.jpg?raw=true)

Hold down the ```ctrl``` key and press the letter O (so ctrl+O) to save the file.  Press enter to confirm.  Then press ctrl+Z to exit.

Finally, reboot your pi by entering the following command:

```
sudo reboot
```

![Reboot your Raspberry Pi.](https://github.com/FormerLurker/Octolapse/blob/devel/Extras/Wiki/assets/img/putty/reboot.jpg?raw=true)

Press enter to reboot your pi.

4.  Configuring your Raspberry Pi camera within Octolapse

Using your browser, open OctoPrint and click on the Octolapse tab.


Click the edit icon next to your camera profile (or you can add a new profile by clicking on the **Cameras** link, and then clicking 'Add Profile...' button within the camera profiles tab).  Make sure your camera can take snapshots by clicking on the 'Test' button.

Make sure the **Customize Profile** box is checked withing the **Import Camera Profile** section.

Now verify your Base Address, Camera Address and Stream address settings.  They will probably look something like this:

