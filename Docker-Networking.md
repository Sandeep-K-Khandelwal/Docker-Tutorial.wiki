* Docker networking subsystem is pluggable, using drivers.
* There are several drives available default and provide core networking functionality. 
  * bridge
  * host
  * overlay
  * macvlan
  * none
* `docker network inspect <network name>` - This provides information like the network driver used in the network, containers launched in this network, and their IP address, etc.
* Bridge network
  * A bridge network uses a software bridge that allows containers connected to the same bridge network to communicate while providing isolation from containers that are not connected to that bridge network 
  * When a container is created and no network is specified then it automatically gets created in the bridge network
  * bridge is the default network driver for Docker
  * If you do not specify a driver, this is the type of network you are creating
    * `docker network create net01` This gets created using bridge driver as no driver is specified
    * `docker network create --driver overlay net02` This gets created using overlay driver as overlay driver is specified explicitly
  * When you start Docker, a default bridge network (with bridge) automatically gets created, and a newly created container connects to it unless otherwise is specified
    * `docker container --run ubuntu01 ubuntu` - This gets created in the default bridge network as no network is specified
    * `docker container --run ubuntu02 --network bridge01 ubuntu` - This get created in bridge network bridge01
  * We can also create a User-defined Bridge network that is superior to the default bridge network. There is a lot of differences between default and user-defined bridge network
  * **User-defined bridge network**
    * User-defined bridge network provides better isolation and interoperability between containerized applications
    * User-defined bridge network provides automatic DNS resolution between containers. We can ping one container from another container by container name in the same user-defined bridge network
    * Containers can be attached and detached from user-defined bridge network on the fly 
    * Each user-defined bridge network creates a configurable bridge 
    * Linked containers on the default bridge share environment variables

* Host network
  * This driver removes the network isolation between the Docker host and the Docker containers to use the host's networking directly 
  * If we run a container that binds to port 80 and you use host networking, the container's application will be available on port 80 on the host's IP. There is no need to explicitly publish the port while running the container.

* None network
  * If you want to completely disable the networking stack on a container, you can use the none network 
  * This mode will not configure any IP address for the container. This container does not have any access to the external network as well as other containers 
  * This type of driver can be used when we want to perform malware testing etc

* Publish all ports of a container 
  * We use the `-p` option to publish ports from the container to the host. This is also called Publish list and it publishes only the list of ports specified 
  * We can use the `-P` option to publish all exposed ports of a container to the host. This is also referred to as publish all as it publishes all exposed ports of a container to a random port on the host

* a Legacy approach for linking containers 
  * `--link` option can be used to link one container with another container in such a way that newly container can access the linked container by name in the default bridge network
  * This is similar to a user-defined bridge network where one container can access another container by name
  * `docker container --link <container name: container alias> --run <new container name>` - In this command new container can access linked container by its alias name specified 
    