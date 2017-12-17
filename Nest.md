
Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.nest

![tv_lg_netcast](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.nest.jpg)
**Figure: Service interface overview**

***

### Developer documentation for Nest

Online documentation: [https://developers.nest.com/](https://developers.nest.com/)

# Configuration

Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "lounge_tivo",
        "name_long": "Lounge Virgin Media",
        "name_short": "Virgin Media",
        "groups": [
            "Lounge"
        ],
        "subservices": [],
        "details": {
            "mak": "1234567890",
            "pin": "0000",
            "ipaddress": "192.168.0.xxx",
            "package": [
                "Full House",
                "movies_sky"
            ]
        }
    }

# Exposed APIs

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "nest_account,
        "name_long": "Nest",
        "name_short": "Home Nest",
        "groups": ["Home"],
        "subservices": [
            {
                "type": "thermostat",
                "id": "peyiJNo0IldT2YlIVtYaGQ",
                "groups": [
                    "Heating",
                    "Landing"
                ]
            },
            {...}
        ]
    }

### Get data - ALL

GET `/all`

Returns all information relating to structures and devices.

Sample response as follows:

    _TODO_

### Get data - DEVICES

GET `/devices`

Returns information relating to all devices (Nest Thermostats, Nest Protects and Nest Cams).

Sample response as follows:

    _TODO_

### Get data - THERMOSTATS/PROTECTS/CAMS

GET `/devices/<device_type>`

Returns information relating to all devices of a specific device type.

Devices dependant on `device_type` value, with acceptable values being:
* thermostats
* protects
* cams

Sample response as follows:

    _TODO_

### Get data - THERMOSTATS/PROTECTS/CAMS

GET `/devices/<device_type>/<device_id>`

Returns information relating to specific device based upon `device_id`.

Devices dependant on `device_type` value, with acceptable values being as per GET `/devices/<device_type>` API detailed above.

The `device_id` value is specific to the device for which information is being requested for.

Sample response as follows:

    _TODO_

# Consumed APIs

_TODO_

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `githubUrl` - String Parameter: GitHub URL for checking out project
* `appName` - String Parameter: Name of application for Docker image and container
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `portApplication` - String Parameter: Port number used by application to expose APIs on
* `fileConfig` - String Parameter: Location of config file on host device
* `folderLog` - String Parameter: Location of log directory on host device