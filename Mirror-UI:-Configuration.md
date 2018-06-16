Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "mirrorui",
        "name_long": "Kitchen Mirror",
        "name_short": "Kitchen Mirror",
        "groups": [
            "Kitchen"
        ],
        "subservices": [],
        "details": {
            "modules": [
                "startClock('top-left-1');",
                "startEvents('top-left-2', 'http://192.168.0.xxx:1001');",
                "startBirthdays('top-left-3', 'http://192.168.0.xxx:1001', dividerTop=true);",
                "startWeather('top-right-1', 'http://192.168.0.xxx:1002');",
                "startNews('bottom-left', 'http://192.168.0.xxx:1003');"
            ]
        },
        "port": {
            "broadcast": 8000,
            "listener": [8000]
        }
    }