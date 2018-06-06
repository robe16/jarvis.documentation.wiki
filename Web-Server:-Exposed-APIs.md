* [Home](#home)
* [Service status](#service-status)
* [Remove service](#remove-service)
* [Service page](#service-page)
* [Group page](#group-page)
* [Send service command](#send-service-command)
  * [tv_lg_netcast](#tv_lg_netcast)
  * [virginmedia_tivo](#virginmedia_tivo)
  * [nest](#nest)
* [Get service image](#get-service-image)
* [Get favicon](#get-favicon)
* [Get image](#get-image)
* [Get resource](#get-resource)

### Home

GET `/`

<kbd>![Home](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.webserver.screenshot.home_browser.png)</kbd>
**Figure: Home page (Browser)**

### Service status

GET `/services/status`

<kbd>![Service Status](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.webserver.screenshot.servicestatus_browser.png)</kbd>
**Figure: Service Status page (Browser)**

### Remove service

DELETE `/services/remove/<service_id>`

Removes the service from the _webserver_ service's cache of available services. The service will only be made available once it is re-discovered from the service broadcast functionality.

### Service page

GET `/service/page/<service_id>`

<kbd>![Group Page](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.webserver.screenshot.service_browser.png)</kbd>
**Figure: Service page (Browser)**

### Group page

GET `/group/page/<group_id>`

<kbd>![Group Page](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.webserver.screenshot.group_browser.png)</kbd>
**Figure: Group page (Browser)**

### Send service command

POST `/service/command/<service_id>`

Relays the command to the relevant service. Different services require different payload structures, examples as follows:

#### tv_lg_netcast

    {
        "type": "object",
        "command": {"type": "string", "enum": ["keyInput", "executeApp", "touchMove", "touchClick", "touchWheel"]},
        "key": {"type": "string"},
        "auid": {"type": "string"},
        "touchMoveX": {"type": "number"},
        "touchMoveY": {"type": "number"},
        "touchWheelDirection": {"type": "string", "enum": ["up", "down"]},
        "required": ["command"]
    }

* Sending of key (numbers, power, direction, etc.): `command` has value "keyInput" and `key` has value for the required _key_.
* Execution of app: `command` has value "executeApp" and `auid` has value for the required _auid_.
* Move on-screen cursor: `command` has value "touchMove", `touchMoveX` has value for the required _touchMoveX_ and `touchMoveY` has value for the required _touchMoveY_.
* Click on-screen cursor: `command` has value "touchClick"
* Scroll page: `command` has value "touchWheel" and `touchWheelDirection` has value "up" or "down".

#### virginmedia_tivo

    {
        "type": "object",
        "command": {"type": "string", "enum": ["command", "channel", "enterpin"]},
        "code": "<code>",
        "channel": "<channel_name>",
        "required": ["command"]
    }

* Sending of key (numbers, power, direction, etc.): `command` has value "command" and `code` has value for the required _code_.
* Sending of channel name for service to instruct device to change channel: `command` has value "channel" and `channel` has value for the required _channel_name_.
* Instruct service to send required numbers to enter pin number into device: `command` has value "enterpin".

#### nest

    {
        "type": "object",
        "device_type": <device_type>,
        "device_id": {"type" : "string"},
        "label": {"type" : "string"},
        "temperature_scale": {"type": "string", "enum": ["F", "C"]},
        "target_temperature_c": {"type" : "float", "minimum": 9, "maximum": 32},
        "target_temperature_f": {"type" : "integer", "minimum": 50, "maximum": 90},
        "target_temperature_high_c": {"type" : "float"},
        "target_temperature_high_f": {"type" : "integer"},
        "target_temperature_low_c": {"type" : "float"},
        "target_temperature_low_f": {"type" : "integer"},
        "hvac_mode": {"type": "string", "enum": ["heat", "cool", "heat-cool", "eco", "off"]},
        "fan_timer_active": {"type" : "boolean"},
        "fan_timer_duration": {"type" : "integer", "enum": [15, 30, 45, 60, 120, 240, 480, 720]}
        "required": ["device_type", "device_id"]
    }

* Sending of updates for a defined device (thermostat or camera) as per the payload values.

Note: not all values are required - mandatory fields are `device_type` and `device_id`.

### Get service image

GET `/service/image/<service_id>/<filename>`

Relay request to return image from service.

HTTP header `Cache-Control` is set to `public, max-age={age}`, where _age_ is set within the _parameters.py_ variable _bottle_resource_cache_life_.

### Get favicon

GET `/favicon.ico`

Return favicon image held within the _webserver_ service.

HTTP header `Cache-Control` is set to `public, max-age={age}`, where _age_ is set within the _parameters.py_ variable _bottle_resource_cache_life_.

### Get image

GET `/image/<category>/<filename>`

Return images held within the _webserver_ service.

HTTP header `Cache-Control` is set to `public, max-age={age}`, where _age_ is set within the _parameters.py_ variable _bottle_resource_cache_life_.

### Get resource

GET `/resource/<type>/<filename>`

Returns resource files, such as CSS, JS and font files, held within the _webserver_ service.

HTTP header `Cache-Control` is set to `public, max-age={age}`, where _age_ is set within the _parameters.py_ variable _bottle_resource_cache_life_.