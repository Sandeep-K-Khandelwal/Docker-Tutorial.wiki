* `Docker container run` 
   * Starts a new container from an image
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
   * Use `docker container rm -f <container ID/Name>` to remove (delete) one or more containers even if they are running 

**Notes** - 
* Ctrl-C on command line sends stop signal to container running in foreground. The container stops after receiving Ctrl-C command.
