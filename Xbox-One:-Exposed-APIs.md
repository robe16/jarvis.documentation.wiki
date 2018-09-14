* [Get configuration](#get-configuration)
* [Get power status](#get-power-status)
* [Send command](#send-command)

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "lounge_xboxone,
        "name_long": "Lounge Xbox One",
        "name_short": "Xbox One",
        "groups": ["Lounge"],
        "subservices": [],
        "ui_links": []
    }

### Get power status

GET `/powerstatus`

Returns a current power status of the device.

Sample response as follows:

    {
        "isOn": True
    }

### Send command

POST `/command`

Sends command to the device, returning a HTTP status code in response.

Schema for the payload to be posted to the service as follows:

    {
        "type": "object",
        "command": {"type" : "string", "enum": ["power"]},
        "required": ["command"]
    }