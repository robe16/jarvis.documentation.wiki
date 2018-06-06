Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "lounge_tivo",
        "name_long": "Lounge Virgin Media",
        "name_short": "Virgin Media",
        "groups": [
            "Lounge"
        ],
        "subservices": [],
        "details": {
            "mak": "1234567890",
            "pin": "0000",
            "ipaddress": "192.168.0.xxx",
            "package": [
                "Full House",
                "movies_sky"
            ]
        },
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }