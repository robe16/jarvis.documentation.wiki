Contents:
* [Overview](#overview)
* [Setup](#setup)
* [Configuration](#configuration)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.mirrorui

![mirrorui](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.mirrorui.png)
**Figure: Service interface overview**

Inspired by the [Magic Mirror](https://magicmirror.builders/) project, this UI is designed to be deployed to a similar physical build but work with the rest of the Jarvis eco-system.

This project uses [Electron](https://electronjs.org/) in order to run the HTML without the need to open within a web browser.

# Setup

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

### Install npm

The following command was used to install npm:

`apt-get install npm`

### Install Electron

Installation of Electron is done using the `npm` functionality using the following command

`npm install electron --save-dev --save-exact`

_Note:_ An error was encountered whilst running the second command, therefore it was run in superuser mode (`sudo -s`)

### Install Auto-Launcher

Auto-Launcher is used to auto-launch the Electron application upon startup.

Installation of Auto-Launcher is done using the `npm` functionality using the following command:

`npm install --save auto-launch`

_IN PROGRESS_ - see https://www.npmjs.com/package/auto-launch for further details

# Configuration

_TODO_

# Consumed APIs

All APIs consumed by the _mirrorui_ service are as per the **exposed APIs** documentation for each service (e.g. _news_ and _weather_).

As such, there is no detail to document here.

# Development and Deployment

_Working notes as cicd approach is developed_

Within Electron, it is possible to package the app into a file and deploy to a specific destination, as detailed [here](https://electronjs.org/docs/tutorial/application-distribution#packaging-your-app-into-a-file). This will allow for the use of Jenkins to package the app and transfer to the defined location via SSH.

### Parameters

_TODO_