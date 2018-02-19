
Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.news

![nest](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.news.png)
**Figure: Service interface overview**

***

### Developer documentation for newsapi.org

Online documentation: [https://newsapi.org/docs](https://newsapi.org/docs)

# Configuration

Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "news",
        "name_long": "News",
        "name_short": "News",
        "groups": [
            "Info"
        ],
        "subservices": [],
        "details": {
            "newsapi_key": "0123456789abcdefghijklmnop",
            "language": "en",
            "country": "gb",
            "sources": ["associated-press", "bbc-news", "engadget", "new-scientist", "the-verge"],
            "categories": ["general", "science", "technology"]
        },
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }

It is to be noted that the `newsapi_key` (although normally specific to an app and not a single deployment of the app) are not shared and should be entered into the _config.json_ file. It is expected that those wishing to utilise the code in part/full will apply for and use their own API Key.

# Exposed APIs

All child fields within the `articles` field will be as per newspi.org API schema.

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
        ]
    }

### Get Top Headlines

GET `/news/headlines/<option>`

Values for `option` are as follows, and will be populated using the values held in _config.json_:
* sources
* categories
* country
* language

Returns all information relating to structures and devices.

Sample response as follows:

    {
        "articles": [...],
        "sources": {...}
    }

### Get Top Headlines

GET `/news/headlines/<option>`

Values for `option` are as follows, and will be populated using the values held in _config.json_:
* sources
* categories
* country
* language

Returns all information relating to structures and devices.

Sample response as follows:

    {
        "sources": {
            "<id>": {...},
            ...
        }
    }

# Consumed APIs

All APIs consumed are exposed as exposed by the newsapi.org client service. Details of these APIs can be found at  [https://newsapi.org/docs](https://newsapi.org/docs).

The service uses both REST APIs for individual requests.

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `serviceID` - String Parameter: serviceID that will be used for individual container image
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `fileConfig` - String Parameter: Location of config file on host device
* `folderLog` - String Parameter: Location of log directory on host device