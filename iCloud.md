Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.icloud

![icloud](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.icloud.png)
**Figure: Service interface overview**

***

### Developer documentation for Nest

Online documentation: [https://github.com/picklepete/pyicloud](https://github.com/picklepete/pyicloud)

# Configuration

Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "icloud",
        "name_long": "iCloud",
        "name_short": "iCloud",
        "groups": [
            "Information"
        ],
        "subservices": [],
        "details": {
            "username": "name@email.co.uk",
            "password": "P@$$w0rd",
            "2fa_default": {
                "deviceType": "SMS",
                "phoneNumber": "********01"
            },
            "calendars": {
                "id1": {
                    "name": "Personal",
                    "colour": "yellow"
                },
                "...": {...}
            }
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
        "service_id": "icloud",
        "name_long": "iCloud",
        "name_short": "iCloud",
        "groups": ["Information"],
        "subservices": []
        ]
    }

### Get devices

GET `/icloud/devices`

Returns all information relating to devices.

Sample response as follows:

    TODO

### Get device location

GET `/icloud/device/<deviceid>/location`

Returns device location relating to specific device based upon `deviceid`.

Sample response as follows:

    TODO

### Get device status

GET `/icloud/device/<deviceid>/status`

Returns device status relating to specific device based upon `deviceid`.

Sample response as follows:

    TODO

### Request device to play sound

POST `/icloud/device/<deviceid>/playsound`

Sends a request to play sound to the specific device based upon `deviceid`.

Sample response as follows:

    TODO

### Request device to enter lost mode

POST `/icloud/device/<deviceid>/lostmode`

Sends a request to start lost mode to the specific device based upon `deviceid`.

Sample response as follows:

    TODO

### Get calendar events

GET `/icloud/events/all`

GET `/icloud/events/today`

GET `/icloud/events/tomorrow`

GET `/icloud/events/date/<dateSpecific>`

GET `/icloud/events/daterange/datefrom/<dateFrom>/dateto/<dateTo>`

Returns calendar events. `dateSpecific`, `dateFrom` and `dateTo` to be in format `YYYY-MM-DD`

Sample response as follows:

    {
        "events": [
            {
                "title": "Example appointment",
                "location": "Leeds, UK",
                "start": "2018-06-05 12-00",
                "end": "2018-06-05 12-30",
                "duration": 30,
                "allDay": false,
                "calendar": {
                    "name": "Work",
                    "colour": "green"
                }
            },
            {...}
        ]
    }

Values for `colour` include:
* red
* orange
* yellow
* green
* blue
* purple
* pink
* brown

### Get birthdays

GET `/icloud/birthdays/all`

GET `/icloud/birthdays/today`

GET `/icloud/birthdays/tomorrow`

GET `/icloud/birthdays/date/<dateSpecific>`

GET `/icloud/birthdays/daterange/datefrom/<dateFrom>/dateto/<dateTo>`

Returns birthdays from contacts. `dateSpecific`, `dateFrom` and `dateTo` to be in format `YYYY-MM-DD`

Sample response as follows:

    {
        "birthdays": [
            {
                "firstName": "John",
                "lastName": "Smith",
                "birthday": "1990-01-01"
            },
            {...}
        ]
    }

# Consumed APIs

All APIs consumed are exposed by the iCloud client service. All interactions are handled by the [PyiCloud](https://github.com/picklepete/pyicloud) library.

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `serviceID` - String Parameter: serviceID that will be used for individual container image
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `fileConfig` - String Parameter: Location of config file on host device
* `folderLog` - String Parameter: Location of log directory on host device