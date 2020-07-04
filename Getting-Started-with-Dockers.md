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

# Container Identification
* When we create a Docker container, it is assigned a Universal Unique Identifier (UUID). UUID is 64 characters length
* UUID can help identify Docker container from others
* Docker also allow us to specify container name at the time of starting the container
* By default, if we do not specify the container name at the time of starting the container, Docker supplies randomly generated name from two words joined by an underscore (_)
* By adding `--name=meaningful_name` argument during `docker run` command, we can specify our own name to the containers
* A Docker container can be identified by following three ways. All Docker commands accept all three methods for specifying Docker container -
   * 64 character length UUID
   * 12 characters length short UUID (initial 12 characters of actual 64 length UUID)
   * Container name

# Port Binding 
* When we create a container on the host machine, Docker container is assigned a Private IP which can not be accessed from the internet
* By default Docker containers can make the connection to the outside world, but the outside world cannot connect to containers since it has Private IP
* If we want containers to accept an incoming connection from the world, we will have to bind container port to a host port
* `-p` or `--publish` option is used to bind the Docker container with the host port
* In the given example, host port 8080 is bind with container port 80. Any incoming connection on port 8080 on host machine will be directed to port 80 in container <br /> 
`docker container run -d -p 8080:80 nginx`

# Attach and Detached mode
* **Attach mode**
   * This is also called foreground mode. This is a default mode when we start a container
   * We will not get access back to the terminal 
   * All the container logs will directly come to the terminal
   * If we press Control-C, we get the terminal back and container stops
   * Example `docker container run -p 8080:80 nginx`

* **Detached mode**
   * This is also called background mode. This mode can be achieved by using `-d` or `--detach` option at the time of starting a container
   * We will get the UUID number and will get access back to the terminal 
   * We can use this option when we want a container to run but do not want to view and follow all of its output
   * Example `docker container run -d -p 8080:80 nginx` or `docker container run --detach -p 8080:80 nginx`

# Listing, Stopping and Removing containers
* **Listing of containers**
  * List all running container <br>
`docker container ls`
  * List all containers (running, stopped etc.) <br>
`docker container ls -a` <br>
`docker container ls --all`
* **Start a stopped container**
`docker container start <container ID/container name>`
* **Stop container**
`docker container stop <container ID/container name>`
* **Remove a container**
  * Remove a container not in running state <br>
`docker container rm <container ID/container name>`
  * Remove a container forcefully which is in running state <br>
`docker container rm -f <container ID/container name>`<br>
`docker container rm --force <container ID/container name>`
 
# docker container exec
* The `docker container exec` command runs a new command inside a running container 
* The command started using `docker exec` only runs while the container's primary process (PID 1) is still running and the exec command doesn't start if the container is restarted. 
* Basically when the primary process (PID 1) of a container goes down then the container itself stops and we will be unable to run another command inside the container using `docker container exec` command 
* `docker container exec <container 12 or 64 character UUID/container name> <command to run inside container>`
   * The above command will run the specified command inside the container
   * Please make sure that command we are trying to run inside the container is already available in the container otherwise it will return an error 
* Examples - 
   * `docker container exec -it nginx_test bash`
   * `docker container exec nginx_test netstat -ntlp`

# Importance of IT flag
* `--interactive` or `-i` - It keeps STDIN open of the process even if not attached. It will allow the keyboard input to go to process STDIN
* `--tty` or `-t` - This allocates a pseudo TTY 

# Default container command
* Whenever we run a container, a default command executes which typically runs a PID 1
* This command can be defined while we are defining container image using `CMD` instruction
* The default container command can be overridden while starting the container
* When we start a stopped container, it runs the command which was running when the container was running earlier (will run the default one or the one which was explicitly mentioned at the time of starting the container first time)

# Restart policies in Docker
* By default, Docker containers will not restart when they exit or when Docker daemon is restarted
* Docker provides restart policies to control whether your containers start automatically when they exit, or when Docker restarts
* We can specify restart policy by using `--restart flag` with Docker run command. The flag can have one of the following values
   * `no` - Do not automatically restart the container (the default)
   * `on-failure` - Restart the container if it exists due to an error, which manifests as a non-zero exit code
   * `always` - Always restart the container if it stops. If it is manually stopped, it is restarted only when Docker daemon restarts or the container itself is manually restarted 
   * `unless-stopped` - Similar to always, except that when the container is stopped manually, it is not restarted after Docker daemon restarts.
 
# Disk Usage Metrics for Docker Components
* `docker system df` - This command provides Docker specific disk usage summary in 4 categories 
   * Images
   * Containers
   * Local Volumes
   * Build Cache

* `docker system df -v`/`docker system df --verbose` - This command provides Docker specific disk usage details for each component in 4 categories 
   * Images
   * Containers
   * Local Volumes
   * Build Cache

# Automatically Delete Container on Exit
* `--rm` option while starting a container using `run` command will remove the container once container exit

