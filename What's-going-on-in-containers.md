* `docker container top <container ID/name>` 
   * Show all running processes running inside a container 
* `docker container inspect <container ID/name>` 
   * Show metadata about the container (startup, config, volumes, networking etc.) when it started
* `docker container stats <container ID/name>` 
   * Shows live performance data of specified container- memory, network I/O, Disk I/O. If no container is specified then it shows the data for all running containers