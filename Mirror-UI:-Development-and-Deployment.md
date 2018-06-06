See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

An additional stage is included for this project **reboot mirror** in order to reboot the mirror to ensure the browser window displays the latest interface.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `fileConfig` - String Parameter: Location of config file on host device