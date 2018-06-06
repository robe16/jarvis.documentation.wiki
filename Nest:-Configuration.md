Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "nest_account",
        "name_long": "Household Nest",
        "name_short": "Nest",
        "groups": [
            "Home"
        ],
        "subservices": [
            {
                "type": "thermostat",
                "id": "peyiJNo0IldT2YlIVtYaGQ",
                "groups": [
                    "Heating",
                    "Landing"
                ]
            },
            {
                "type": "protect",
                "id": "RTMTKxsQTCxzVcsySOHPxKoF4OyCi001",
                "groups": [
                    "Smoke Detectors",
                    "Kitchen"
                ]
            },
            {
                "type": "protect",
                "id": "RTMTKxsQTCxzVcsySOHPxKoF4OyCi002",
                "groups": [
                    "Smoke Detectors",
                    "Landing"
                ]
            },
            {...}
        ],
        "details": {
            "oauth_tokenexpiry": "24/01/2027 22:21:19",
            "oauth_token": "c.f7lcKL6sDT7QWI2wrG1g... ...mgr7m0NA",
            "oauth_state": "STATE",
            "client_id": "12345678-432a-0000-aa37-abcdefghijkl",
            "client_secret": "6Nq1234Fah4k3218abdcbcdTI"
        },
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }

It is to be noted that the `client_id` and `client_secret` (although normally specific to an app and not a single deployment of the app) are not shared and should be entered into the _config.json_ file. It is expected that those wishing to utilise the code in part/full will apply for and use their own API Keys and Client IDs/Secrets.