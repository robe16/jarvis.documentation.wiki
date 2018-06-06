Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "lounge_tv",
        "type": "tv_lg_netcast",
        "name_long": "Lounge TV",
        "name_short": "TV",
        "groups": [
            "Lounge"
        ],
        "subservices": [],
        "details": {
            "pairingkey": "123456",
            "ipaddress": "192.168.0.xxx"
        },
        "port": {
            "broadcast": 8080,
            "listen": [8081, 8082, ...]
        }
    }