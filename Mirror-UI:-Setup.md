The following setup steps have been used for a deployment on a Raspberry Pi running Raspbian OS. The steps _should_ work with other versions of Linux.

### Rotate screen

If the mirror is to be portrait in orientation, the following command should be used to rotate the screen:

`display_rotate=X`

Where X is on of the following values:
* `0` for Normal
* `1` for 90 degrees
* `2` for 180 degrees
* `3` for 270 degrees
* `0x10000` for horizontal flip
* `0x20000` for vertical flip

### Disable screen blanking

In order to disable screen blanking, the **/etc/lightdm/lightdm.conf** should be updated with the following:

    [SeatDefaults]
    xserver-command=X -s 0 -dpms

### Set Chromium to autorun on startup

Use the `sudo nano /home/pi/.config/lxsession/LXDE-pi/autostart` command and add the following line to the file:

`@chromium-browser --kiosk --incognito --disable-infobars http://localhost:8080`

* `--kiosk` - opens Chromium in kiosk mode, thereby hiding menu and address bars and displaying only the browser's page window.
* `--incognito` - opens Chromium in incognito mode, which removes the 'restore previous pages' message when incorrectly shut down.
* `--disable-infobars` - removes info bars from view.

### Hide cursor

Use `sudo apt-get install unclutter` to install Unclutter.

Following this, use the `sudo nano /home/pi/.config/lxsession/LXDE-pi/autostart` command and add the following line to the file:

`@unclutter -idle 0.1`