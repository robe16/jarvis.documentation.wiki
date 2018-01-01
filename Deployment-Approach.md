The Jarvis service components can be deployed in a number of ways, such as on single or multiple hosting platforms.

One example is shown below, with a single server deployment on a Raspberry Pi, utilising a combination of the Jarvis services and a load balancer. Ports are listened to internally by the services (i.e. localhost) and the load balancer will listen to ports externally (i.e. 0.0.0.0).

![Deployment Design](https://docs.google.com/drawings/d/e/2PACX-1vQnPylQLUxdq08WibGnT-txuTjzn5e95GHR1cxFuOc_mJBnPQQ8ITML82E-cecAO9CSM2usaQ737ObL/pub?w=1622&h=889)
**Figure: Single server deployment design**


### TLS

Utilisation of NGINX for TLS. The following instructions have been used as a guide:

[How To Create an SSL Certificate on Nginx for Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-create-an-ssl-certificate-on-nginx-for-ubuntu-14-04)

### Certificate Authority

Own CA for issuing of certificates for use across the Jarvis eco-system has been implemented to ensure secure communication between services. The following instructions have been used as a guide:

[How to Create Your Own SSL Certificate Authority for Local HTTPS Development](https://deliciousbrains.com/ssl-certificate-authority-for-local-https-development/)

### Load balancing

Load balancing across pre-defined ports for each Jarvis service. These ports are setup as part of each services 'config' file and match those in the Nginx configuration. The following instructions have been used as a guide:

[How to Configure Load Balancing with Nginx](https://www.upcloud.com/support/how-to-set-up-load-balancing/)