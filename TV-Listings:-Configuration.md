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