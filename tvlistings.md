
Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.tvlistings

![tvlistings](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.tvlistings.png)
**Figure: Service interface overview**

***

### Developer documentation for bleb.org

Online documentation: [http://bleb.org/tv/]

# Configuration

Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "tvlistings",
        "name_long": "TV Listings",
        "name_short": "TV Listings",
        "groups": [
            "Info", "Home Cinema"
        ],
        "subservices": [],
        "details": {
            "developer_email": "example@email_provider.co.uk"
        },
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }

It is to be noted that the `developer_email` (although normally specific to an app and not a single deployment of the app) is not shared and should be entered into the _config.json_ file. It is expected that those wishing to utilise the code in part/full will use their own email address in this field.

# Exposed APIs

All child fields within the `articles` field will be as per bleb.org API schema.

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "tvlistings,
        "name_long": "TV Listings",
        "name_short": "TV Listings",
        "groups": ["Info", "Home Cinema"],
        "subservices": []
    }

### Get TV Listings - all channels

GET `/tvlistings/all`

Sample response as follows:

    TODO

### Get TV Listings - specified channel

GET `/weather/channel/<channame>`

The `channame` variable will be the channel name as used consistant across the Jarvis systems (i.e. same as Jarvis:Virgin Media, etc.)

Sample response as follows:

    TODO

# Consumed APIs

All APIs consumed are exposed as exposed by thebleborg client services. Details of these APIs can be found at [http://bleb.org/tv/].

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `serviceID` - String Parameter: serviceID that will be used for individual container image
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `fileConfig` - String Parameter: Location of config file on host device
* `folderLog` - String Parameter: Location of log directory on host device