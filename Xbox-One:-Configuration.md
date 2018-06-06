Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "lounge_xboxone",
        "name_long": "Lounge Xbox One",
        "name_short": "Xbox One",
        "groups": [
            "Lounge"
        ],
        "subservices": [],
        "details": {
            "ipaddress": "192.168.0.xxx",
            "live_id": ""
        },
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }