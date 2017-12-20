The Jarvis system is built using Groups, Services and Sub-services:
* **Services** - An application that is dedicated to the interaction to one device (e.g. TV or TiVo), account (e.g. Nest or iCloud) or information 'theme' (e.g. news or TV listings).
* **Sub-services** - An individual capability of a service. For example, the Nest service is broken into Thermostat and Protect sub-services, and the Philips Hue service is broken into individual bulb sub-services (e.g. lounge lights, kitchen lights, etc.). Sub-services can be part of different groups than the parent service.
* **Groups** - A common grouping of services and sub-services. Such groupings can be based upon room (e.g. lounge, kitchen), grouping of devices (e.g. lounge media station - TV, TiVo, etc.) or a theme (e.g. heating, lights).

The following represents the relationships between Groups, Services and Sub-services:
![Taxonomy](https://docs.google.com/drawings/d/e/2PACX-1vTTEgn3TWOB4ITwx7eY_RxiRuvOkJh2YNZrUiETwRLFpZE7AUDjlwTBfvudky0ywKYIK8RIu5tijcTu/pub?w=769&h=281)

***

An example configuration file demonstrating the above is as follows:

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
        }
    }