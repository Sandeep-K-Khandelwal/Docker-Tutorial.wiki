* Docker networking subsystem is pluggable, using drivers.
* There are several drives available default, and provide core networking functionality. 
  * bridge
  * host
  * overlay
  * macvlan
  * none

* Bridge network
  * A bridge network uses a software bridge which allows containers connected to the same bridge network to communicate, while providing isolation from containers which are not connected to that bridge network 
  * When a container is created and no network is specified then it automatically get created in bridge network
  * bridge is the default network driver for Docker
  * If you do not specify a driver, this is the type of network you are creating
  * When you start Docker, a default bridge network (with bridge) automatically get created, a newly created container connect to it unless otherwise is specified
  * We can also create User defined Bridge network which are superior to the default bridge network. There are lot of difference in default and user defined network
  * **User defined bridge network**
    