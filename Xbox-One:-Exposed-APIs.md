* [Get configuration](#get-configuration)
* [Get power status](#get-power-status)
* [Send command](#send-command)
* [Get configuration update web UI](#get-configuration-update-web-ui)
* [Send configuration update](#send-configuration-update)

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "lounge_xboxone,
        "name_long": "Lounge Xbox One",
        "name_short": "Xbox One",
        "groups": ["Lounge"],
        "subservices": []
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

### Get configuration update web UI

GET `/news/config.html`
GET `/news/config.js`

Retrieves HTML and Javascript files for the web UI for the updating of configuration - categories, language, country and sources.

### Send configuration update

POST `/news/config/update`

Sends configuration to be updated in _config.json_ file.

    {
        "type": "object",
        "sources": {"type" : "array", "items": {"type": "string"}},
        "categories": {"type": "array", "items": {"type": "string", "enum": ["business", "entertainment", "general", "health", "science", "sports", "technology"]}},
        "language": {"type" : "string", "enum": ["ar", "de", "en", ...]},
        "country": {"type" : "string", "enum": ["ae", "ar", "at", "au", ...]},
        "required": ["sources", "categories", "language", "country"]
    }