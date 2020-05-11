* **Docker compose**
  * Docker compose is a tool for defining and running multi container Docker applications
  * With Docker compose, we can use a YML file to configure Application services. The YML file name is docker-compose.yml
  * We can start all services defined in YML file with - `docker-compose up`
  * We can stop all services defined in YML file with - `docker-compose down`
  * Docker compose comes along with Docker installation in Mac & Windows. However, it has to be installed separately on Linux environment
* **Deploying Multi Service Application in Swarm Cluster**
  * A specific Web application might have multiple containers that are required as part of build process
  * Whenever we make use of Docker service, it is typically used for single container image in Swarm cluster
  * The `docker stack` can be used to manage multi-service application in Swarm
  * A stack is a group of interrelated services that share dependencies, and can be orchestrated and scaled together
  * A stack can be composed using YAML file like the one defined for Docker compose
 