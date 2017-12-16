Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.webserver

![webserver](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.webserver.jpg)
**Figure: Service interface overview**

# Configuration

#### No configuration is required for the _webserver_ service.

It is to be noted that this may change in future when handling users and changeable settings (e.g. light/dark UI themes, etc.)

# Exposed APIs

### Home

GET `/`

<kbd>![Home](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.webserver.screenshot.home_browser.png)</kbd>
**Figure: Home page (Browser)**

### Service Status

GET `/services/status`

<kbd>![Service Status](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.webserver.screenshot.servicestatus_browser.png)</kbd>
**Figure: Service Status page (Browser)**

### Remove Service

DELETE `/services/remove/<service_id>`

_TODO_

### Group Page

GET `/group/page/<group_id>``

<kbd>![Group Page](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.webserver.screenshot.group_browser.png)</kbd>
**Figure: Group page (Browser)**

### Service Page

GET `/service/page/<service_id>`

_TODO_

### Send Service Command

POST `/service/command/<service_id>`

_TODO_

### Get Service Image

GET `/service/image/<service_id>/<filename>`

_TODO_

### Get Favicon

GET `/favicon.ico`

_TODO_

### Get Image

GET `/image/<category>/<filename>`

_TODO_

### Get Resource

GET `/resource/<type>/<filename>`

Returns resource files, such as CSS, JS and font files.

# Consumed APIs

All APIs consumed by the _webserver_ service are as per the **exposed APIs** documentation for each service (e.g. _virginmedia_tivo_ and _tv_lg_netcast_).

As such, there is no detail to document here.

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `githubUrl` - String Parameter: GitHub URL for checking out project
* `appName` - String Parameter: Name of application for Docker image and container
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `portApplication` - String Parameter: Port number used by application to expose APIs on
* `folderLog` - String Parameter: Location of log directory on host device