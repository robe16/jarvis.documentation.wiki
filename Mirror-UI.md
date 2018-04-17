Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.mirrorui

![mirrorui](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.mirrorui.png)
**Figure: Service interface overview**

Inspired by the [Magic Mirror](https://magicmirror.builders/) project, this UI is designed to be deployed to a similar physical build but work with the rest of the Jarvis eco-system.

# Configuration

_TODO_

# Consumed APIs

All APIs consumed by the _mirrorui_ service are as per the **exposed APIs** documentation for each service (e.g. _news_ and _weather_).

As such, there is no detail to document here.

# Development and Deployment

_Working notes as cicd approach is developed_

It is proposed to use [Electron](https://electronjs.org/) in order to run the HTML without the need to open within a web browser.

Within Electron, it is possible to package the app into a file and deploy to a specific destination, as detailed [here](https://electronjs.org/docs/tutorial/application-distribution#packaging-your-app-into-a-file). This will allow for the use of Jenkins to package the app and transfer to the defined location via SSH.

### Parameters

_TODO_