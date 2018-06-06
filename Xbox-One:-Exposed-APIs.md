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