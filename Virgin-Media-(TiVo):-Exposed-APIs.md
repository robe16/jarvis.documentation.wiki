### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "lounge_tivo,
        "name_long": "Lounge Virgin Media",
        "name_short": "Virgin Media",
        "groups": ["Lounge"],
        "subservices": []
    }

### Get commands

GET `/commands`

Returns a list of available commands that can be sent to the service using the POST /command API.

Sample response as follows:

    {
        "commands": ["power",
                     "1",
                     "2",
                     "3",
                     "4",
                     "5",
                     "6",
                     "7",
                     "8",
                     "9",
                     "0",
                     "home",
                     "livetv",
                     "myshows",
                     "info",
                     "zoom",
                     "guide",
                     "subtitles",
                     ...]
    }

### Send command

POST `/command`

Sends command to the device, returning a HTTP status code in response.

Sample payload to be posted to the service as follows:

    {
        "command": "<command as per GET commands list>"
    }

### Get commands

GET `/commands`

Returns a list of available commands that can be sent to the service using the POST /command API.

Sample response as follows:

    {
        "channels": {"BBC One": {"sd": True, "hd": True},
                     "BBC Two": {"sd": True, "hd": True},
                     "ITV": {"sd": True, "hd": True},
                     "Channel 4": {"sd": True, "hd": True},
                     "Channel 5": {"sd": True, "hd": True},
                     "Sky 1": {"sd": True, "hd": False},
                     "Sky 2": {"sd": True, "hd": False}
                     ...}
    }