* The `docker container exec` command runs a new command inside a running container 
* The command started using `docker exec` only runs while the container's primary process (PID 1) is still running  and the exec command doesn't start if the container is restarted. 
* Basically when primary process (PID 1) of a container goes down then the container itself stops and we will be unable to run another command inside container using `docker container exec` command 
* `docker container exec <container 12 or 64 character UUID/container name> <command to run inside container>`
   * The above command will run the specified command inside the container
   * Please make sure that command we are trying to run inside container is already available in container otherwise it will return error 
* Examples - 
   * `docker container exec -it nginx_test bash`
   * `docker container exec nginx_test netstat -ntlp`