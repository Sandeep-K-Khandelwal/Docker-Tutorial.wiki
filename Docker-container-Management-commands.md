* `docker container run` 
   * Starts a container from an image
      * `docker container run --publish 80:80 --name webhost --detatch nginx:1.11 nginx -T`
         * Looks for the image in image cache. Use the image from the cache if found else look into remote image repository (defaults to Docker Hub)
         * Use from cache/Download from image registry, the nginx image of specified version 1.11 (latest version if not specified any version)
         * Create new container with name webhost (specified as `--name`) based on the image and prepares to start. User random name if no name is specified using `--name`
         * Gives it a virtual IP on a private network inside Docker engine
         * Opens up port 80 on host and forward to port 80 in container (specified using `--publish` or `-p`). If no port mapping is specified then no port will be opened in container
         * Starts container by using the `nginx -T` command. Use CMD in the image Dockerfile is no command is specified while starting container
         * `--detatch` or `-d` option is for detached mode. If not specified then container will start running in attached/foreground mode (log will be displayed in the command output). If `-d` option is specified then container will run in background and will return to command prompt
* `docker container ls` 
   * Display all running containers
   * Use `docker container ls -a` to display all running and stopped containers
* `docker container stop <container ID/Name>` 
   * Stop the running container but doesn't remove/delete it
* `docker container run` 
   * Always starts a **new** container
* `docker container start <container ID/Name>` 
   * Starts an existing stopped container
* `docker container logs <container ID/Name>` 
   * Display the logs from container
* `docker container top <container ID/Name>` 
   * Display running process in container
* `docker container rm <container ID/Name>` 
   * Remove (delete) one or more containers. It can remove only stopped containers and will throw error if the container is running
   * Use `docker container rm -f <container ID/Name>` to remove (delete) one or more containers forcefully even if they are running 

**Notes** - 
* Ctrl-C on command line sends stop signal to container running in foreground. The container stops after receiving Ctrl-C command.
