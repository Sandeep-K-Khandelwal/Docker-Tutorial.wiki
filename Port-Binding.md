* When we create a container on host machine, Docker container is assigned a Private IP
* By default Docker containers can make connection to outside world, but the outside world cannot connect to containers since it has Private IP
* If we want containers to accept incoming connection from world, we will have to bind it to a host port
* `-p` option is used to bind the Docker container with host port
* In the given example, host port 8080 is bind with container port 80. Any incoming connection on port 8080 on host machine will be directed to port 80 in container <br /> 
`docker container run -dt -p 8080:80 nginx`