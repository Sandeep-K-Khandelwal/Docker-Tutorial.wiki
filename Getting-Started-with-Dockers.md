**Docker Introduction** - 
* Docker is an open platform, once we build a Docker container, we can run it anywhere, say it in Windows, Linux, Mac whether on Laptop, Data Center or in Cloud wherever Docker is supported 
* It follows the build once, run anywhere approach
* Developer point of view - 
   * Developer no need to worry about porting the software on different platforms and have to deal with dependency issues. Developers can just create a Docker image of the software and have all the dependencies packaged in the same Docker image. Once the image is created, it can be pulled on any Docker supported platform, container can be started from the image and user can start using the software

* User point of view - 
   * User need not to worry about downloading the installer, installing it and take care of all the dependencies and fix them one by one. User can just pull the required software Docker image, run container from the image and start using the software

Consider the example of Nginx docker image. Nginx software is not supported on Windows platform and to install Nginx on supported platform, we need to download and install Nginx installer as well as take care of all dependencies. 

With Nginx Docker image -

* We can pull Nginx image on Windows platform and run Nginx container even Nginx software itself is not supported on Windows
* We just need to run Nginx container from Nginx image in order to use it. We need not to worry about downloading and installing Ngninx installer and take care of other dependencies 

**Docker Installation** - 
Docker community edition is available for almost all platforms including 
* Windows
* Mac
* Linux

Please note that Hyper-V should be enabled on platform for Docker engine to work

* [Images and Containers](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Images-and-Containers)
* [Container Identification](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Container-Identification)
* [Port Binding](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Port-Binding)
* [Attach and Detached mode](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Attach-and-Detached-mode)
* [Listing, Starting, Stopping and Removing containers
](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Listing,-Stopping-and-Removing-containers)
* [Docker container exec command](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Docker-container-exec)
* [Importance of IT flag](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Importance-of-IT-flag)
* [Default container command](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Default-container-command)
* [Restart policies in Docker](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Restart-policies-in-Docker)
* [Disk Usage Metrics for Docker Components](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Disk-Usage-Metrics-for-Docker-Components)
* [Automatically Delete Container on Exit](https://github.com/Sandeep-K-Khandelwal/Docker-Tutorial/wiki/Automatically-Delete-Container-on-Exit)