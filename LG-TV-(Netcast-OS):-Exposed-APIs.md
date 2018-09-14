* [Get Configuration](#get-configuration)
* [Get commands](#get-commands)
* [Send command](#send-command)
  * [Key input](#key-input)
  * [Execute app](#execute-app)
  * [Touch move](#touch-move)
  * [Touch click](#touch-click)
  * [Touch wheel](#touch-wheel)
* [Get apps details](#get-apps-details)
  * [All](#all)
  * [Single](#single)
* [Get 'AppIcon' image](#get-appicon-image)
* [Get volume](#get-volume)
* [Get 3D status](#get-3d-status)
* [Get screenshot](#get-screenshot)

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "lounge_tv,
        "name_long": "Lounge TV",
        "name_short": "TV",
        "groups": ["Lounge"],
        "subservices": [],
        "ui_links": []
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

### Get apps details

#### ALL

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

#### SINGLE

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