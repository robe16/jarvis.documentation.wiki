The Jarvis service components can be deployed in a number of ways, such as on single or multiple hosting platforms.

One example is shown below, with a single server deployment on a Raspberry Pi, utilising a combination of the Jarvis services and a load balancer. Ports are listened to internally by the services (i.e. localhost) and the load balancer will listen to ports externally (i.e. 0.0.0.0).

![Deployment Design](https://docs.google.com/drawings/d/e/2PACX-1vQnPylQLUxdq08WibGnT-txuTjzn5e95GHR1cxFuOc_mJBnPQQ8ITML82E-cecAO9CSM2usaQ737ObL/pub?w=1622&h=889)
**Figure: Single server deployment design**