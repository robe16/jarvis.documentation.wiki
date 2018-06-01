
Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.weather

![weather](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.weather.png)
**Figure: Service interface overview**

***

### Developer documentation for metoffice.gov.uk

Online documentation: https://www.metoffice.gov.uk/datapoint/support/api-reference

### Developer documentation for sunrise-sunset.org

Online documentation: https://sunrise-sunset.org/api

# Configuration

Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "weather",
        "name_long": "Weather",
        "name_short": "Weather",
        "groups": [
            "Info"
        ],
        "subservices": [],
        "details": {
            "metoffice_key": "12345678-wxyz-abcd-1234-6b812340dgfd",
            "town": "Leeds"
        },
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }

It is to be noted that the `metoffice_key` (although normally specific to an app and not a single deployment of the app) is not shared and should be entered into the _config.json_ file. It is expected that those wishing to utilise the code in part/full will apply for and use their own API Key.

# Exposed APIs

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "weather,
        "name_long": "Weather",
        "name_short": "Weather",
        "groups": ["Info"],
        "subservices": []
    }

### Get All details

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

### Get Location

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

### Get Forecast

GET `/weather/forecast/<option>`

Values for `option` are as follows:
* all
* 3hourly
* daily

Sample response as follows:

    TODO

### Get Sunrise & Sunset

GET `/weather/sunrise-sunset/<date>`

The `date` variable will be provided in YYYY-MM-DD format. Also accepts other date formats and even relative date formats. If not present, date defaults to current date. Optional.

Sample response as follows:

    {
        "sunrise": "2018-05-12 05:09:29",
        "sunset": "2018-05-12 20:57:27"
    }

# Consumed APIs

All APIs consumed are exposed as exposed by the metoffice and sunrise-sunset.org client services. Details of these APIs can be found at https://www.metoffice.gov.uk/datapoint/support/api-reference and https://sunrise-sunset.org/api.

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `serviceID` - String Parameter: serviceID that will be used for individual container image
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `fileConfig` - String Parameter: Location of config file on host device
* `folderLog` - String Parameter: Location of log directory on host device