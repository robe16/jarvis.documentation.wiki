### Get configuration

GET `/config`

Request for information of the service.

Sample response as follows:

    {
        "service_id": "lounge_tv,
        "name": "Lounge TV",
        "groups": ["Lounge"]
    }

### Get information

GET `/info/<resource_requested>`

Request for information from device. Available resource(s) as follows:
* `applist`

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

_todo_

### Send command

POST `/command`

_todo_

### Get image

GET `/img/<filename>`

_todo_