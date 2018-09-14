* [Get configuration](#get-configuration)
* [Get all details](#get-all-details)
* [Get location](#get-location)
* [Get forecast](#get-forecast)
* [Get sunrise & sunset](#get-sunrise--sunset)

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "weather,
        "name_long": "Weather",
        "name_short": "Weather",
        "groups": ["Info"],
        "subservices": [],
        "ui_links": []
    }

### Get all details

GET `/weather/all`

Sample response as follows:

    {
        "units": {
            "3hourly": {...},
            "daily": {...}
        },
        "days": {
            "2018-05-12": {
                "date": "2018-05-12",
                "nighttime": {...},
                "daytime": {...},
                "3hourly": {...},
                "sunRiseSet": {...}
            },
            ...
        },
        "location": {...}
    }

### Get location

GET `/weather/location`

Sample response as follows:

    {
        "latitude": "53.6995",
        "name": "Brighouse",
        "longitude": "-1.781",
        "unitaryAuthArea": "West Yorkshire",
        "region": "yh",
        "elevation": "54.0"
    }

### Get forecast

GET `/weather/forecast/<option>`

Values for `option` are as follows:
* all
* 3hourly
* daily

Sample response as follows:

    TODO

### Get sunrise & sunset

GET `/weather/sunrise-sunset/<date>`

The `date` variable will be provided in YYYY-MM-DD format. Also accepts other date formats and even relative date formats. If not present, date defaults to current date. Optional.

Sample response as follows:

    {
        "sunrise": "2018-05-12 05:09:29",
        "sunset": "2018-05-12 20:57:27"
    }