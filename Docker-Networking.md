* Docker networking subsystem is pluggable, using drivers.
* There are several drives available default, and provide core networking functionality. 
  * bridge
  * host
  * overlay
  * macvlan
  * none
* `docker network inspect <network name>` - This provide the information like network driver used in the network, container and their IP address etc.
* Bridge network
  * A bridge network uses a software bridge which allows containers connected to the same bridge network to communicate, while providing isolation from containers which are not connected to that bridge network 
  * When a container is created and no network is specified then it automatically get created in bridge network
  * bridge is the default network driver for Docker
  * If you do not specify a driver, this is the type of network you are creating
    * `docker network create net01` This get created using bridge driver as no driver is specified
    * `docker network create --driver overlay none` This get created using overlay driver as overlay driver is specified explicitly
  * When you start Docker, a default bridge network (with bridge) automatically get created, a newly created container connect to it unless otherwise is specified
    * `docker container --run ubuntu01 ubuntu` - This get created in default bridge network as no network is specified
    * `docker container --run ubuntu02 --network bridge01  ubuntu` - This get created in bridge network bridge01
  * We can also create User defined Bridge network which are superior to the default bridge network. There are lot of difference in default and user defined network
  * **User defined bridge network**
    * User defined bridge network provide better isolation and interoperability between containerized applications
    * User defined bridge network provide automatic DNS resolution between containers. We can ping one container from another another container by container name in the same user defined network
    * Containers can be attached and detached from user defined bridge network on fly 
    * Each user defined network creates a configurable bridge 
    * Linked containers on the default bridge share environment variables

* Host network
  * This driver removes the network isolation between Docker host and the Docker containers to use the host's networking directly 
  * If we run a container which bind to port 80 and you use host networking, the container's application will be available on port 80 on host's IP. There is no need to explicitly publish the port while running the container.
    