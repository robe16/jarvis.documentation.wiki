Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.webserver

![webserver](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.webserver.png)
**Figure: Service interface overview**

# Configuration

Service configuration should be located either directly in the /config/config.json directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    }
        "service_id": "webserver",
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }

It is to be noted that the only configuration required for this service is the port numbers to be broadcast (i.e. to be used by clients) and the port number(s) the Bottle functionality will use. Linking the two sets of ports will be a load balancer such as [nginx](https://www.nginx.com/).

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

Removes the service from the _webserver_ service's cache of available services. The service will only be made available once it is re-discovered from the service broadcast functionality.

### Group Page

GET `/group/page/<group_id>`

<kbd>![Group Page](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.webserver.screenshot.group_browser.png)</kbd>
**Figure: Group page (Browser)**

### Service Page

GET `/service/page/<service_id>`

<kbd>![Group Page](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.webserver.screenshot.service_browser.png)</kbd>
**Figure: Service page (Browser)**

### Send Service Command

POST `/service/command/<service_id>`

Relays the command to the relevant service. Different services require different payload structures, examples as follows:

**tv_lg_netcast**

Sending of key (numbers, power, direction, etc.):

    {
        "command": "keyInput",
        "key": "<key>"
    }

Execution of app:

    {
        "command": "executeApp",
        "auid": "<auid>"
    }

Move on-screen cursor:

    {
        "command": "touchMove",
        "touchMoveX": "<touchMoveX>",
        "touchMoveY": "<touchMoveY>"
    }

Click on-screen cursor:

    {
        "command": "touchClick"
    }

Scroll page:

    {
        "command": "touchWheel",
        "touchWheelDirection": "<up or down>"
    }

**virginmedia_tivo**

Sending of key (numbers, power, direction, etc.):

    {
        "command": "command",
        "code": "<code>"
    }

Sending of channel name for service to instruct device to change channel:

    {
        "command": "channel",
        "channel": "<channel_name>"
    }

Instruct service to send required numbers to enter pin number into device:

    {
        "command": "enterpin"
    }

### Get Service Image

GET `/service/image/<service_id>/<filename>`

Relay request to return image from service.

HTTP header `Cache-Control` is set to `public, max-age={age}`, where _age_ is set within the _parameters.py_ variable _bottle_resource_cache_life_.

### Get Favicon

GET `/favicon.ico`

Return favicon image held within the _webserver_ service.

HTTP header `Cache-Control` is set to `public, max-age={age}`, where _age_ is set within the _parameters.py_ variable _bottle_resource_cache_life_.

### Get Image

GET `/image/<category>/<filename>`

Return images held within the _webserver_ service.

HTTP header `Cache-Control` is set to `public, max-age={age}`, where _age_ is set within the _parameters.py_ variable _bottle_resource_cache_life_.

### Get Resource

GET `/resource/<type>/<filename>`

Returns resource files, such as CSS, JS and font files, held within the _webserver_ service.

HTTP header `Cache-Control` is set to `public, max-age={age}`, where _age_ is set within the _parameters.py_ variable _bottle_resource_cache_life_.

# Consumed APIs

All APIs consumed by the _webserver_ service are as per the **exposed APIs** documentation for each service (e.g. _virginmedia_tivo_ and _tv_lg_netcast_).

As such, there is no detail to document here.

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `serviceID` - String Parameter: serviceID that will be used for individual container image
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `fileConfig` - String Parameter: Location of config file on host device
* `folderLog` - String Parameter: Location of log directory on host device