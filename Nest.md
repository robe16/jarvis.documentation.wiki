
Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.nest

![nest](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.nest.png)
**Figure: Service interface overview**

***

### Developer documentation for Nest

Online documentation: [https://developers.nest.com/](https://developers.nest.com/)

# Configuration

Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "nest_account",
        "name_long": "Household Nest",
        "name_short": "Nest",
        "groups": [
            "Home"
        ],
        "subservices": [
            {
                "type": "thermostat",
                "id": "peyiJNo0IldT2YlIVtYaGQ",
                "groups": [
                    "Heating",
                    "Landing"
                ]
            },
            {
                "type": "protect",
                "id": "RTMTKxsQTCxzVcsySOHPxKoF4OyCi001",
                "groups": [
                    "Smoke Detectors",
                    "Kitchen"
                ]
            },
            {
                "type": "protect",
                "id": "RTMTKxsQTCxzVcsySOHPxKoF4OyCi002",
                "groups": [
                    "Smoke Detectors",
                    "Landing"
                ]
            },
            {...}
        ],
        "details": {
            "oauth_tokenexpiry": "24/01/2027 22:21:19",
            "oauth_token": "c.f7lcKL6sDT7QWI2wrG1g... ...mgr7m0NA",
            "oauth_state": "STATE",
            "client_id": "12345678-432a-0000-aa37-abcdefghijkl",
            "client_secret": "6Nq1234Fah4k3218abdcbcdTI"
        },
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }

It is to be noted that the `client_id` and `client_secret` (although normally specific to an app and not a single deployment of the app) are not shared and should be entered into the _config.json_ file. It is expected that those wishing to utilise the code in part/full will apply for and use their own API Keys and Client IDs/Secrets.

# Exposed APIs

For the fields `structures`, `thermostats`, `smoke_co_alarms` and `cameras`, the child fields will match those as per the Nest APIs (see section 'Consumed APIs'). Some data stripping is undertaken to the data prior to sending to the client - see `data_stripping.py`for further details.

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

    {
        "structures": {...},
        "thermostats": {...},
        "smoke_co_alarms": {...},
        "cameras": {...}
    }

### Get data - DEVICES

GET `/devices`

Returns information relating to all devices (Nest Thermostats, Nest Protects and Nest Cams).

Sample response as follows:

    {
        "thermostats": {...},
        "smoke_co_alarms": {...},
        "cameras": {...}
    }

### Get data - THERMOSTATS/PROTECTS/CAMS

GET `/devices/<device_type>`

Returns information relating to all devices of a specific device type.

Devices dependant on `device_type` value, with acceptable values being:
* thermostats
* protects
* cams

Sample response as follows:

    {
        "<device_type>": {
            "<device_id>": {...},
            ...
        }
    }

### Get data - SPECIFIC DEVICE

GET `/devices/<device_type>/<device_id>`

Returns information relating to specific device based upon `device_id`.

Devices dependant on `device_type` value, with acceptable values being as per GET `/devices/<device_type>` API detailed above.

The `device_id` value is specific to the device for which information is being requested for.

Sample response as follows:

    {
        "<device_type>": {
            "<device_id>": {...}
        }
    }

# Consumed APIs

All APIs consumed are exposed as exposed by the Nest client service. Details of these APIs can be found at  [https://developers.nest.com/](https://developers.nest.com/).

The service uses both REST APIs for individual requests and REST Streaming APIs to receive updates in real time from the Nest server and broadcast them to clients.

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `serviceID` - String Parameter: serviceID that will be used for individual container image
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `fileConfig` - String Parameter: Location of config file on host device
* `folderLog` - String Parameter: Location of log directory on host device