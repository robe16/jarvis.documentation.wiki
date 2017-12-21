Work is underway to automate the continuous development and continuous development of the HomeControl environments.

The following demonstrations the high level process that has been implemented:
![Dev and Deploy Process](https://github.com/robe16/jarvis.documentation/blob/master/images/design/cicd-lifecycle.jpg)


SSH passwordless login has been setup between the CICD server and the server(s) that the Docker images will be deployed on as per the instructions detailed [here](https://www.tecmint.com/ssh-passwordless-login-using-ssh-keygen-in-5-easy-steps/). It is to be noted that the [private key must be placed in the `/var/lib/jenkins/.ssh` directory](https://stackoverflow.com/a/38546769) with the [relevant permissions set](https://stackoverflow.com/a/40258272) in order for passwordless access to be granted.

**It should be noted that to date no tests have been written for any of the HomeControl applications**

## Jenkins
Each repository will contain a Jenkinsfile that is broken down into the following stages:
* Parameters - set the variables passed through from the pipeline configuration
* Checkout - retrieve the repository files from GitHub
* Build - build Docker image and store in Docker registry
* Deploy - run the newly created Docker image on the destination server
* Start Container - start a Docker container from the image created as part of the pipeline build

For simplicity, Jenkins has been configured to poll the GitHub repository as opposed to setting up a hook back to the Jenkins server.

### Parameters
Each service will have parameters configured as part of the pipeline to be passed into the Jenkinsfile. See the individual service Wiki pages for further information.

## Docker
Each repository will contain a Dockerfile that has the required Docker instructions to create an image for deployment to a Raspberry Pi running Raspbian Jessie.


***

## Useful Links
* [https://tech.winton.com/2017/04/continuous-deployment-of-containerised-microservic/](https://tech.winton.com/2017/04/continuous-deployment-of-containerised-microservic/)