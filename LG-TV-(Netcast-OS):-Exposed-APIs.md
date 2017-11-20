### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "lounge_tv,
        "name": "Lounge TV",
        "groups": ["Lounge"]
    }

### Get information

GET `/info/<resource_requested>`

Returns requested information from device.

Available resource(s) as follows:
* `applist`

**applist**

Sample response as follows:

    {
        "<auid>": {
            "auid": "<auid>",
            "name": "<name>",
            "type": "<type>",
            "cpid": "<cpid>",
            "adult": "<adult>",
            "icon_name": "<icon_name>"
        },
        "...": {
            "auid": "...",
            "name": "...",
            "type": "...",
            "cpid": "...",
            "adult": "...",
            "icon_name": "..."
        },
        ...
    }

### Get commands

GET `/commands`

Returns a list of available commands that can be sent to the service using the POST /command API.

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

POST `/command`

_todo_

### Get 'AppIcon' image

GET `/img/appicon/<auid>/<name>`

_todo_