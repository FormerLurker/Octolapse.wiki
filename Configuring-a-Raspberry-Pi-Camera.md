UNDER CONSTRUCTION

This page is about a feature that is not yet available in any current release.  

Starting with Octolapse V0.4, the Raspberry Pi camera (tested on the V2 camera) is fully supported.  You can now control the camera settings directly within Octolapse!

# Setting up your Raspberry Pi Camera

Follow the steps below to get your Raspberry Pi Camera (tested with the V2) working with the new custom image preference screen:

1.  Connect to your Raspberry Pi.  You can do this one of two ways:
    Connect a keyboard, mouse and monitor directly to your pi.

    or

    Connect to a terminal (you can [putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) if you are working in Windows).  To connect, open putty, click on the 'Session' category.  Then enter the IP address of your pi in the **Host Name (or IP address)** box.  Select **SSH** from the **Connection Type** radio button list, and make sure the **Port** is 22.  Then click **Open**.

2.  Sign into your pi.  The default user name is **pi** and the default password is **raspberry**.  **I strongly recommend that you change your password if you are using the default.  You can use the command [**passwd**]() to change your password.

3.  Edit your octopi.txt file using the following command:

```
```