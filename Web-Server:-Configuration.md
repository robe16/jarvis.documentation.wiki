Service configuration should be located either directly in the /config/config.json directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    }
        "service_id": "webserver",
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }

It is to be noted that the only configuration required for this service is the port numbers to be broadcast (i.e. to be used by clients) and the port number(s) the Bottle functionality will use. Linking the two sets of ports will be a load balancer such as [nginx](https://www.nginx.com/).