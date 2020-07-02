# Docker Introduction 
* Docker is an open platform, once we build a Docker container, we can run it anywhere, say it in Windows, Linux, Mac whether on Laptop, Data Center or in Cloud wherever Docker is supported 
* It follows the build once, run anywhere approach
* Developer point of view - Developer no need to worry about porting the software on different platforms and have to deal with dependency issues. Developers can just create a Docker image of the software and have all the dependencies packaged in the same Docker image. Once the image is created, it can be pulled on any Docker supported platform, the container can be started from the image and the user can start using the software

* User point of view - User need not worry about downloading the installer, installing it, and take care of all the dependencies and fix them one by one. User can just pull the required software Docker image, run container from the image and start using the software

Consider the example of Nginx docker image. Nginx software is not supported on Windows platform and to install Nginx on a supported platform, we need to download and install Nginx installer as well as take care of all dependencies. 

With Nginx Docker image -

* We can pull Nginx image on Windows platform and run Nginx container even Nginx software itself is not supported on Windows
* We just need to run Nginx container from Nginx image in order to use it. We need not worry about downloading and installing Nginx installer and take care of other dependencies 

# Docker Installation 
Docker community edition is available for almost all platforms including 
* Windows
* Mac
* Linux

Please note that _**Hyper-V**_ and _**Containers**_ should be enabled on Windows platform for Docker engine to work

# Images and Containers
* **Docker Image** - Docker image is a file which contains all necessary dependency and configurations which are required to run an application

* **Docker Container** - Docker container is a running instance of an Image