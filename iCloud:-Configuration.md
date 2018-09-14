Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "icloud",
        "name_long": "iCloud",
        "name_short": "iCloud",
        "groups": [
            "Information"
        ],
        "subservices": [],
        "details": {
            "username": "name@email.co.uk",
            "password": "P@$$w0rd",
            "2sa_default": {
                "deviceType": "SMS",
                "phoneNumber": "********01"
            },
            "calendars": {
                "id1": {
                    "name": "Personal",
                    "colour": "yellow"
                },
                "...": {...}
            }
        },
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }