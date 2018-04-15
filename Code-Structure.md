All services will use the following template for the file structures of the micro service.

    jarvis.<service_type>
    ├── src
    │   ├── common functions
    │   │   ├── query_to_string.py
    │   │   ├── redirect_url.py [*]
    │   │   ├── time_functions.py [*]
    │   │   ├── urlencode.py
    │   ├── config
    │   │   ├── config.json
    │   │   ├── config.py
    │   ├── discovery
    │   │   ├── broadcast.py
    │   │   ├── discovery.py [*]
    │   ├── log
    │   │   ├── logfiles
    │   │   │   ├── ...
    │   │   ├── log.py
    │   ├── resources
    │   │   ├── 
    │   ├── service
    │   │   ├── <service_type>.py
    │   │   ├── ...
    │   ├── validation
    │   │   ├── global_resources
    │   │   │   ├── broadcast.py
    │   │   │   ├── exposed_apis.py
    │   │   │   ├── log_vars.py
    │   │   │   ├── variables.py
    │   │   │   ├── ... [*]
    │   │   ├── lang
    │   │   │   ├── enGB
    │   │   │   │   ├── logs.py
    │   │   │   │   ├── ... [*]
    │   ├── parameters.py
    │   ├── portlistner.py
    │   ├── run.py

Note:
* Items marked [*] are optional as required by each service
* Items with <> will be named according to the service
