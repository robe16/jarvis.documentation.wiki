Contents:
* [Overview](#overview)
* [Hardware](#hardware)
* [Setup](#setup)
* [Configuration](#configuration)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.mirrorui

![mirrorui](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.mirrorui.png)
**Figure: Service interface overview**

Inspired by the [Magic Mirror](https://magicmirror.builders/) project, this UI is designed to be deployed to a similar physical build but work with the rest of the Jarvis eco-system.

![mirrorui-screenshot](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.mirrorui.screenshot.general.png)
**Figure: Screenshot of user interface**


# Hardware

The mirror was constructed using an old flat screen monitor, Raspberry Pi Zero W and a 'two-way' mirror.

_TODO - add photo_

# Setup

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

# Configuration

_TODO_

# Consumed APIs

All APIs consumed by the _mirrorui_ service are as per the **exposed APIs** documentation for each service (e.g. _news_ and _weather_).

As such, there is no detail to document here.

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

An additional stage is included for this project **reboot mirror** in order to reboot the mirror to ensure the browser window displays the latest interface.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `fileConfig` - String Parameter: Location of config file on host device