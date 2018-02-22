
Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.xbox_one

![xbox_one](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.xbox_one.png)
**Figure: Service interface overview**

***

### Developer documentation for Xbox One devices

Online documentation: _TODO_

# Configuration

Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "lounge_xboxone",
        "name_long": "Lounge Xbox One",
        "name_short": "Xbox One",
        "groups": [
            "Lounge"
        ],
        "subservices": [],
        "details": {
            "ipaddress": "192.168.0.xxx",
            "live_id": ""
        },
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }

# Exposed APIs

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "lounge_xboxone,
        "name_long": "Lounge Xbox One",
        "name_short": "Xbox One",
        "groups": ["Lounge"],
        "subservices": []
    }

### Get power status

GET `/powerstatus`

Returns a current power status of the device.

Sample response as follows:

    {
        "isOn": True
    }

### Send command

POST `/command`

Sends command to the device, returning a HTTP status code in response.

Schema for the payload to be posted to the service as follows:

    {
        "type": "object",
        "command": {"type" : "string", "enum": ["powerOn"]},
        "required": ["command"]
    }

# Consumed APIs

_TODO_

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `serviceID` - String Parameter: serviceID that will be used for individual container image
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `fileConfig` - String Parameter: Location of config file on host device
* `folderLog` - String Parameter: Location of log directory on host device