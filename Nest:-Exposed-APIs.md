* [Get configuration]()
* [Get data](#get-data)
  * [All](#all)
  * [All devices](#all-devices)
  * [Device type](#device-type)
  * [Specific device](#specific-device)
  * [All structures](#all-structures)
  * [Specific structure](#specific-structure)
* [Send device update](#send-device-update)

For the fields `structures`, `thermostats`, `smoke_co_alarms` and `cameras`, the child fields will match those as per the Nest APIs (see section 'Consumed APIs'). Some data stripping is undertaken to the data prior to sending to the client - see `data_stripping.py`for further details.

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "nest_account,
        "name_long": "Nest",
        "name_short": "Home Nest",
        "groups": ["Home"],
        "subservices": [
            {
                "type": "thermostat",
                "id": "peyiJNo0IldT2YlIVtYaGQ",
                "groups": [
                    "Heating",
                    "Landing"
                ]
            },
            {...}
        ],
        "ui_links": []
    }

### Get data

#### All

GET `/all`

Returns all information relating to structures and devices.

Sample response as follows:

    {
        "structures": {...},
        "thermostats": {...},
        "smoke_co_alarms": {...},
        "cameras": {...}
    }

#### All devices

GET `/devices`

Returns information relating to all devices (Nest Thermostats, Nest Protects and Nest Cams).

Sample response as follows:

    {
        "thermostats": {...},
        "smoke_co_alarms": {...},
        "cameras": {...}
    }

#### Device type

GET `/devices/<device_type>`

Returns information relating to all devices of a specific device type.

Devices dependant on `device_type` value, with acceptable values being:
* thermostats
* protects
* cams

Sample response as follows:

    {
        "<device_type>": {
            "<device_id>": {...},
            ...
        }
    }

#### Specific device

GET `/devices/<device_type>/<device_id>`

Returns information relating to specific device based upon `device_id`.

Devices dependant on `device_type` value, with acceptable values being as per GET `/devices/<device_type>` API detailed above.

The `device_id` value is specific to the device for which information is being requested for.

Sample response as follows:

    {
        "<device_type>": {
            "<device_id>": {...}
        }
    }