Proposed approach for deployment utilising load balancing onto single Raspberry Pi host:

![Deployment Design](https://docs.google.com/drawings/d/e/2PACX-1vQnPylQLUxdq08WibGnT-txuTjzn5e95GHR1cxFuOc_mJBnPQQ8ITML82E-cecAO9CSM2usaQ737ObL/pub?w=1622&h=889)


***


The following details ongoing thoughts, aspirations and work in progress:

### TLS

Utilisation of NGINX for TLS. The following instructions have been used as a guide:

[How To Create an SSL Certificate on Nginx for Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-create-an-ssl-certificate-on-nginx-for-ubuntu-14-04)

### Certificate Authority

To investigate creating setting up own CA for issuing of certificates for use across the Jarvis eco-system.

Potential guidance to be attempted:

[How to Create Your Own SSL Certificate Authority for Local HTTPS Development](https://deliciousbrains.com/ssl-certificate-authority-for-local-https-development/)

### Load balancing

To investigate load balancing across pre-defined ports for each Jarvis service (to investigate the passing of these through from Jenkins pipeline).

Potential guidance to be attempted:

[How to Configure Load Balancing with Nginx](https://www.upcloud.com/support/how-to-set-up-load-balancing/)