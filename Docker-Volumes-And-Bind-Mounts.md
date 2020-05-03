**Challenges**
* By default all files created inside a container are stored on a writable container layer. 
* This means that data doesn't exists when that container no longer exists. And it can be difficult to get the data out of the container if another process needs it
* Writing into container's writable layer requires a storage driver to manage the file system. The storage driver provides a union filesystem, using the Linux kernel. This extra abstraction reduces performance as compared to data volumes, which write directly to the host file system

**Ideal approach for persistent data**
* Docker has two options for containers to store files in the host machine, so that files are persisted even after the container gets deleted. These are volumes and bind mounts
* Volume directories are created in Docker area and whereas Bind mount are directory existed already in the host machine
* Docker on Linux also provide tmpfs mount. However, this is in memory

**Docker Volumes**
  * Important pointers to remember
    * A given volume can be mounted into multiple containers simultaneously
    * When no running container is using a volume, the volume is still available to Docker and is not removed automatically
    * When you mount a volume, it may be named or anonymous. Anonymous volumes are not given an explicit name when they are first mounted into container, so Docker gives them a random name that is guaranteed to be unique within a Docker host

  * Create and attach Volume*
    * `docker volume create <volume_name>`
    * `docker run -d -v <volume_name>:<mount dir in container> <image name>`

**Bid mount**
  * When we use a bind mount, a file or directory on the host machine is mounted into a container
  * The file or directory is referenced by it's full or relative path on host machine
    * Create a bind mount using `-v` option: <br>`docker container run --name <container name> -v <Full or relative path on host>:<path on docker> <image name>`
    * Create a bind mount using `-mount` option: <br>`docker container run --name <container name> --mount type=bind,source=<Full or relative path on host>,target=<path on docker> <image name>`
    * Create a READONLY bind mount using `-mount` option: <br>`docker container run --name <container name> --mount type=bind,source=<Full or relative path on host>,target=<path,readonly on docker> <image name>`