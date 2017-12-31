Link to repository: https://github.com/robe16/jarvis.tv_lg_netcast

Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

![tv_lg_netcast](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.tv_lg_netcast.png)
**Figure: Service interface overview**

***

### LG developer documentation for Netcast TVs

LG online documentation: http://developer.lgappstv.com/TV_HELP/index.jsp

Saved pdf version of LG documentation: https://github.com/robe16/jarvis.documentation/blob/master/docs/doc-service-tv_lg_netcast.pdf

# Configuration

Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "lounge_tv",
        "type": "tv_lg_netcast",
        "name_long": "Lounge TV",
        "name_short": "TV",
        "groups": [
            "Lounge"
        ],
        "subservices": [],
        "details": {
            "pairingkey": "123456",
            "ipaddress": "192.168.0.xxx"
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
        "service_id": "lounge_tv,
        "name_long": "Lounge TV",
        "name_short": "TV",
        "groups": ["Lounge"],
        "subservices": []
    }

### Get commands

GET `/commands`

Returns a list of available commands that can be sent to the service using the POST /command/keyInput API.

Sample response as follows:

    {
        "commands": ["power",
                     "0",
                     "1",
                     "2",
                     "3",
                     "4",
                     "5",
                     "6",
                     "7",
                     "8",
                     "9",
                     "up",
                     "down",
                     "left",
                     "right",
                     "ok",
                     "home",
                     "menu",
                     "prev",
                     "volup",
                     "voldown",
                     "mute",
                     "chanup",
                     "chandown",
                     ...]
    }

### Send command

#### KEY INPUT

POST `/command/keyInput`

Sends a keyInput command to the device, returning a HTTP status code in response.

Sample payload to be posted to the service as follows:

    {
        "keyInput": "<key as per GET commands list>"
    }

#### EXECUTE APP

POST `/command/executeApp`

Sends an executeApp command to the device, returning a HTTP status code in response.

Sample payload to be posted to the service as follows:

    {
        "executeApp": "<auid specific to the app to be launched as GET apps details>"
    }

#### TOUCH MOVE

POST `/command/touch/move`

Sends a command to the device instructing it to move the on screen cursor, returning a HTTP status code in response.

Sample payload to be posted to the service as follows:

    {
        "touchMoveX": "<Displacement value of X coordinate>"
        "touchMoveY": "<Displacement value of Y coordinate>"
    }

#### TOUCH CLICK

POST `/command/touch/click`

Sends a command to the device instructing it to click the on screen cursor, returning a HTTP status code in response.

No payload is required for this request, however an empty JSON object is accepted.

#### TOUCH WHEEL

POST `/command/touch/wheel`

Sends a command to the device instructing it scroll in the direction as per the value ('up' or 'down') sent within the payload, returning a HTTP status code in response.

Sample payload to be posted to the service as follows:

    {
        "touchWheelDirection": "<up or down>"
    }

### Get apps details - ALL

GET `/apps/all`

Returns list of all apps for the device.

Sample response as follows:

    {
        "<auid>": {
            "auid": "<auid>",
            "name": "<name>",
            "type": "<type>",
            "cpid": "<cpid>",
            "adult": "<adult>",
            "icon_name": "<icon_name>",
            "image": "<image_uri>"
        },
        "...": {
            "auid": "...",
            "name": "...",
            "type": "...",
            "cpid": "...",
            "adult": "...",
            "icon_name": "...",
            "image": "..."
        },
        ...
    }

### Get apps details - SINGLE

GET `/apps/single/<auid>`

Returns details of specified app for the device.

Sample response as follows:

    {
        "auid": "<auid>",
        "name": "<name>",
        "type": "<type>",
        "cpid": "<cpid>",
        "adult": "<adult>",
        "icon_name": "<icon_name>",
        "image": "<image_uri>"
    }

### Get 'AppIcon' image

GET `/img/appicon/<auid>`

Returns the image for the app that the provided auid relates to.

### Get volume

GET `/volume`

Returns details of current volume status and volume parameters of the TV.

Sample response as follows:

    {
        "mute": <true or false>,
        "minLevel": "<Minimum volume level>",
        "maxLevel": "<Maximum volume level>",
        "level": "<Current volume level>"
    }

### Get 3D status

GET `/3d`

Returns details of current 3D status of the TV.

Sample response as follows:

    {
        "is3D": <true or false>
    }

### Get screenshot

GET `/img/screenshot`

Returns the image for the current view displayed on the TV screen.

# Consumed APIs

### Sending of commands

_TODO_

#### keyInput

_TODO_

#### executeApp

_TODO_

### TV Apps List

http://developer.lgappstv.com/TV_HELP/index.jsp?topic=%2Flge.tvsdk.references.book%2Fhtml%2FUDAP%2FUDAP%2FObtaining+the+Apps+list+Controller+Host.htm

#### Requesting from the TV

Requests are made to the TV using the following request URI:

    http://{target_ip}:{port}/udap/api/data?target=applist_get&type={APPtype}&index={APPindex}&number={APPnumber}

Note - If both index and number are 0, the list of all apps in the category specified by type is fetched.

{APPtype} specifies the category for obtaining the list of apps. The following three values are available.

1. List of all apps
2. List of apps in the Premium category
3. List of apps in the My Apps category

{APPindex} specifies the starting index of the apps list. The value range is from 1 to 1024.

{APPnumber} specifies the number of apps to be obtained from the starting index. This value has to be greater than or equal to the index value. The value can be from 1 to 1024.

#### Returned data from the TV

The data is returned from the TV in the following format:

    <?xml version="1.0" encoding="utf-8"?>
    <envelope>
        <dataList name="App List">
            <data>
                <auid>Unique ID of the app</auid>
                <name>app name</name>
                <type>category of the app</type>
                <cpid>content ID</cpid>
                <adult>whether the app is adult all or not</adult>
                <icon_name> app icon name</icon_name>
            </data>
            <data>
                ...
            </data>
        </dataList>
    </envelope>

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `serviceID` - String Parameter: serviceID that will be used for individual container image
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `fileConfig` - String Parameter: Location of config file on host device
* `folderLog` - String Parameter: Location of log directory on host device