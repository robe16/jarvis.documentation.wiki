* [Get configuration](#get-configuration)
* [Get devices](#get-devices)
* [Get device location](#get-device-location)
* [Get device status](#get-device-status)
* [Request device to play sound](#request-device-to-play-sound)
* [Request device to enter lost mode](#request-device-to-enter-lost-mode)
* [Get calendar events](#get-calendar-events)
* [Get birthdays](#get-birthdays)

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "icloud",
        "name_long": "iCloud",
        "name_short": "iCloud",
        "groups": ["Information"],
        "subservices": [],
        "ui_links": [
            {"label": "Authentication (2FA)",
            "description": "Undertake two-factor authentication (2FA) to allow access to iCloud account.",
            "uri": "/icloud/authentication/2fa/2fa.html"}
        ]
    }

### Get devices

GET `/icloud/devices`

Returns all information relating to devices.

Sample response as follows:

    TODO

### Get device location

GET `/icloud/device/<deviceid>/location`

Returns device location relating to specific device based upon `deviceid`.

Sample response as follows:

    TODO

### Get device status

GET `/icloud/device/<deviceid>/status`

Returns device status relating to specific device based upon `deviceid`.

Sample response as follows:

    TODO

### Request device to play sound

POST `/icloud/device/<deviceid>/playsound`

Sends a request to play sound to the specific device based upon `deviceid`.

Sample response as follows:

    TODO

### Request device to enter lost mode

POST `/icloud/device/<deviceid>/lostmode`

Sends a request to start lost mode to the specific device based upon `deviceid`.

Sample response as follows:

    TODO

### Get calendar events

GET `/icloud/events/all`

GET `/icloud/events/today`

GET `/icloud/events/tomorrow`

GET `/icloud/events/date/<dateSpecific>`

GET `/icloud/events/daterange/datefrom/<dateFrom>/dateto/<dateTo>`

Returns calendar events. `dateSpecific`, `dateFrom` and `dateTo` to be in format `YYYY-MM-DD`

Sample response as follows:

    {
        "events": [
            {
                "title": "Example appointment",
                "location": "Leeds, UK",
                "start": "2018-06-05 12-00",
                "end": "2018-06-05 12-30",
                "duration": 30,
                "allDay": false,
                "calendars": [
                    "id1": {
                        "name": "Work",
                        "colour": "green"
                    },
                    ...
                ]
            },
            {...}
        ]
    }

Values for `colour` include:
* red
* orange
* yellow
* green
* blue
* purple
* pink
* brown
* teal
* white
* black

### Get birthdays

GET `/icloud/birthdays/all`

GET `/icloud/birthdays/today`

GET `/icloud/birthdays/tomorrow`

GET `/icloud/birthdays/date/<dateSpecific>`

GET `/icloud/birthdays/daterange/datefrom/<dateFrom>/dateto/<dateTo>`

Returns birthdays from contacts. `dateSpecific`, `dateFrom` and `dateTo` to be in format `YYYY-MM-DD`

Sample response as follows:

    {
        "birthdays": [
            {
                "firstName": "John",
                "lastName": "Smith",
                "birthday": "1990-01-01"
            },
            {...}
        ]
    }