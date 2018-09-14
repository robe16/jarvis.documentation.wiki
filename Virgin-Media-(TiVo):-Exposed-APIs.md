* [Get Configuration](#get-configuration)
* [Get commands](#get-commands)
* [Send command](#send-command)
* [Get channels](#get-channels)
* [Send channel](#send-channel)
* [Get current channel](#get-current-channel)
* [Get recordings](#get-recordings)
* [Enter pin](#enter-pin)

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "lounge_tivo,
        "name_long": "Lounge Virgin Media",
        "name_short": "Virgin Media",
        "groups": ["Lounge"],
        "subservices": [],
        "ui_links": []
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

### Get channels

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

### Get current channel

GET `/channel`

Returns a the current channel from the device.

Sample response as follows:

    {
        "channel": {"number": "108",
                    "name": "BBC One,
                    "quality": "hd"}
    }

### Get recordings

GET `/recordings`

Returns a details of the recordings currently stored on the device.

Sample response as follows:

    {
        "timestamp": {"07/12/2017 20:28"},
        "recordings": {
            "0": {
                "folderName": "Marvel's Inhumans",
                "type": "tv"
                "items": {
                    "0": {
                        "episodeTitle": "Divide -- And Conquer",
                        "episodeNumber": {
                            "series": "01",
                            "episode": "03"
                        },
                        "channel": {
                            "name: "Sky1"
                        },
                        "description": "The Inhumans desperately search for each other in the wake of Maximus' coup. They must learn who they can trust on Earth.",
                        "recordingDate": "08-11-2017",
                        "mpaaRating": "",
                    },
                    "1": {...},
                    ...
            },
            "1": {...},
            ...
        }
    }

### Enter pin

POST `/enterpin`

Commands the service to enter the pin number to the device, returning a HTTP status code in response.

No payload is required for this resource.