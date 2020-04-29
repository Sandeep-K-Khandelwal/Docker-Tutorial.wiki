* **Listing of containers**
  * List all running container <br>
`docker container ls`
  * List all containers (running, stopped etc.) <br>
`docker container ls -a` <br>
`docker container ls --all`
* **Stop container**
  * Stop a container <br>
`docker container stop <container ID/container name>`
* **Remove a container**
  * Remove a container not in running state <br>
`docker container rm <container ID/container name>`
  * Remove a container forcefully which is in running state <br>
`docker container rm -f <container ID/container name>`<br>
`docker container rm --force <container ID/container name>`