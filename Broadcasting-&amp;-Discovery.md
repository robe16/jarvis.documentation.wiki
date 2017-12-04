### Service discovery

Services make themselves discoverable by broadcasting their presence across the local network. This broadcast is received by client services and used for presenting UI to users and consuming resources (e.g. retrieval of information or sending of commands).

Pattern for service broadcast as follows:

`jarvis::discovery::{service_id}::{service_type}::{port}`

Where:
* `service_id` - ID reference for the service that is unique to any other services in the Jarvis network.
* `service_type` - Type of service being broadcast (e.g. _tv_lg_netcast_ or _virginmedia_tivo_)
* `port` - Port number that the service's resources are accessed with.

The IP address is retrieved automatically via the Python script, and as such is not required in the broadcast message.

### Other uses

It is proposed that some services utilise the broadcast capability to send notifications or alerts, such as a change in temperature (Nest Thermostat) or a change of channel (Media device). This is still a conceptual idea and has not yet been developed further.