See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `githubUrl` - String Parameter: GitHub URL for checking out project
* `appName` - String Parameter: Name of application for Docker image and container
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `portMapped_application ` - String Parameter: Port number to map to the internal docker port that is used within container by application
* `fileConfig` - String Parameter: Location of service configuration file on host device
* `folderLog` - String Parameter: Location of log directory on host device