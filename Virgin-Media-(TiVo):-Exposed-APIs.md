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

GET `/channels`

Returns a list of channels that can be sent to the service using the POST /channel API.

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

### Send channel

POST `/channel`

Sends channel to the device, returning a HTTP status code in response.

Sample payload to be posted to the service as follows:

    {
        "channel": "<channel name as per GET channels list>"
    }

### Get recordings

GET `/recordings`

Returns a details of the recordings currently stored on the device.

Sample response as follows:

    {
        "recordings": {...}
    }

### Enter pin

POST `/enterpin`

Commands the service to enter the pin number to the device, returning a HTTP status code in response.

No payload is required for this resource.