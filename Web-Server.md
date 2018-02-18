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

    {
        "type": "object",
        "command": {"type": "string", "enum": ["keyInput", "executeApp", "touchMove", "touchClick", "touchWheel"]},
        "key": {"type": "string"},
        "auid": {"type": "string"},
        "touchMoveX": {"type": "number"},
        "touchMoveY": {"type": "number"},
        "touchWheelDirection": {"type": "string", "enum": ["up", "down"]},
        "required": ["command"]
    }

* Sending of key (numbers, power, direction, etc.): `command` has value "keyInput" and `key` has value for the required _key_.
* Execution of app: `command` has value "executeApp" and `auid` has value for the required _auid_.
* Move on-screen cursor: `command` has value "touchMove", `touchMoveX` has value for the required _touchMoveX_ and `touchMoveY` has value for the required _touchMoveY_.
* Click on-screen cursor: `command` has value "touchClick"
* Scroll page: `command` has value "touchWheel" and `touchWheelDirection` has value "up" or "down".

**virginmedia_tivo**

    {
        "type": "object",
        "command": {"type": "string", "enum": ["command", "channel", "enterpin"]},
        "code": "<code>",
        "channel": "<channel_name>",
        "required": ["command"]
    }

* Sending of key (numbers, power, direction, etc.): `command` has value "command" and `code` has value for the required _code_.
* Sending of channel name for service to instruct device to change channel: `command` has value "channel" and `channel` has value for the required _channel_name_.
* Instruct service to send required numbers to enter pin number into device: `command` has value "enterpin".

**nest**

    {
        "type": "object",
        "device_type": <device_type>,
        "device_id": {"type" : "string"},
        "label": {"type" : "string"},
        "temperature_scale": {"type": "string", "enum": ["F", "C"]},
        "target_temperature_c": {"type" : "float", "minimum": 9, "maximum": 32},
        "target_temperature_f": {"type" : "integer", "minimum": 50, "maximum": 90},
        "target_temperature_high_c": {"type" : "float"},
        "target_temperature_high_f": {"type" : "integer"},
        "target_temperature_low_c": {"type" : "float"},
        "target_temperature_low_f": {"type" : "integer"},
        "hvac_mode": {"type": "string", "enum": ["heat", "cool", "heat-cool", "eco", "off"]},
        "fan_timer_active": {"type" : "boolean"},
        "fan_timer_duration": {"type" : "integer", "enum": [15, 30, 45, 60, 120, 240, 480, 720]}
        "required": ["device_type", "device_id"]
    }

* Sending of updates for a defined device (thermostat or camera) as per the payload values.

Note: not all values are required - mandatory fields are `device_type` and `device_id`.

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