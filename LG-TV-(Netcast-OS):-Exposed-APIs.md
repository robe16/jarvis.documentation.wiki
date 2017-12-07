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

### Send command - KEY INPUT

POST `/command/keyInput`

Sends a keyInput command to the device, returning a HTTP status code in response.

Sample payload to be posted to the service as follows:

    {
        "keyInput": "<key as per GET commands list>"
    }

### Send command - EXECUTE APP

POST `/command/executeApp`

Sends an executeApp command to the device, returning a HTTP status code in response.

Sample payload to be posted to the service as follows:

    {
        "executeApp": "<auid specific to the app to be launched as GET apps details>"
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