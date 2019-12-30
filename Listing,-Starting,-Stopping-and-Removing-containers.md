* `docker container ls` - Will list all running containers details 
* `docker container ls -a` - Will list all running and stopped containers details. We can also use `--all` instead of `-a`
* `docker container ls -q` - Will list all running containers 12 digit UUIDs 
* `docker container ls -aq` - Will list all running and stopped containers 12 digit UUIDs 
* `docker container start <container 12 or 64 digit UUID/container name>` - Will start a stopped container
* `docker container stop <container 12 or 64 digit UUID/container name>` - Will stop a running container
* `docker container rm <container 12 or 64 digit UUID/container name>` - Will remove a stopped container and will return error if the container is running
* `docker container rm -f <container 12 or 64 digit UUID/container name>` - Will remove a stopped or running container