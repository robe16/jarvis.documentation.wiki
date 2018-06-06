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