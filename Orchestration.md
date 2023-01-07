* **Container Orchestration**
   * Container Orchestration is all about managing life cycles of containers, specifically large and dynamic environments
   * Container Orchestration can be used to perform lot of tasks, some of them includes -
     * Provisioning and deployment of containers
     * Scaling up or removing containers to spread application load evenly 
     * Movement of containers from one host to another if there is a shortage of resources 
     * Load balancing of service discovery between containers 
     * Health monitoring of containers and hosts
   * There are many container orchestration solutions available, some of the popular one include 
     * Docker Swarm
     * Kubernetes 
     * Apache Meos
     * Elastic Container Service (AWS ECS)
     * There are various container orchestration platforms available like EKS
* **Docker Swarm**
   * Docker Swarm is a container orchestration tool that is natively supported by Docker
   * Initializing Docker Swarm
      * A node is an instance of the Docker engine participating in the Swarm
      * To deploy your application to Swarm, you submit a service definition to a **Manager node** only
      * The **Manager node** dispatches units of work called tasks to **Worker nodes**
      * `docker swarm join-token worker` - Running this command on the manager node will give the command for the worker node to join Swarm
      * `docker swarm join-token manager` - Running this command on the manager node will give the command for the other manager node to join Swarm
      * **Manager node** command to initialize the Swarm- `docker swarm init --advertise-addr <MANAGER-NODE-IP>`
      * **Worker node** command - `docker swarm join --token <MANAGER-TOKEN> <MANAGER-NODE-IP:PORT-NUMBER>`
         * The command for the worker node to join the Manager node will be provided by Manager itself at the time of initialization
      * **Service** 
        * A service is a definition of tasks to be executed on Manager or Worker nodes
        * A service is created on the Manager node using `docker service create --name <service_name> --replicas <num_of_replicas> <image name>`
        * `docker service ls` will give the list of services running in Swarm
        * `docker service ps <service name>` will provide the status of the service, the node on which the containers/tasks are running
        * `docker service rm <service name>` will remove service. All the containers will be removed once the service is removed
        * Docker scale 
          * `docker service scale <service name>=<number of new tasks>` can be used to scale up or down the number of tasks associated with a service. We can define multiple services to be scaled up or down in `scale` command - `docker service scale <service name 1>=<number of new tasks> <service name 2>=<number of new tasks> `
          * `docker service update --replicas <number of replicas> <service name>` can be used to scale up or down the number of tasks associated with only one service. We can specify only one service to be scaled up or down in `update` command

      * **Replicated and Global Service** 
         * For a replicated service we specify the number of identical tasks we want to run. Those tasks will be assigned on nodes randomly - `docker service create --name <service_name> --replicas <num_of_replicas> <image name>`
        * Global Service 
           * A global service is a service that runs one task on every node
           * Each time we add a node to the swarm, the orchestrator creates a task and the scheduler assigns the task to the node
           * `docker service create --name <service_name> --mode global <image name>`
      * **Drain a node from Swarm Cluster**
         * `docker node ls` - List all nodes in a Swarm cluster
         * If a node requires patching, it can be drained so the orchestrator can remove all the running containers from this node and spin new containers in another available node in the cluster
         * Once a node is drained, if we scale up the service by adding more replicas, the new tasks will not be assigned to drained node and will be assigned to only running and available nodes
         * `docker node update --availability drain <node name>` - Used to drain a node from cluster
         * `docker node update --availability active <node name>` - Used to make a node active in cluster
* **Docker Inspect**
   * `docker inspect` command can be used to get detailed information about Docker objects
   * `docker inspect` can provide the information about following objects 
     * Docker Containers
     * Docker Networks
     * Docker Volumes
     * Docker Swarm Services
     * Docker Swarm Nodes
```
Inspecting a Service

docker service inspect demotroubleshoot
docker service inspect demotroubleshoot --pretty
Inspecting a Node

docker node inspect swarm01 
docker node inspect swarm01 -pretty
```
* **Publish Port**
`docker service create --name <service_name> --replicas <number of replicas> --publish published=<host_port>,target=<container_port> <image_name>`

* **Docker Compose**
  * Docker compose is a tool for defining and running multi-container docker applications
  * It is by default installed along with  Docker on Windows and Mac but we need to install it separately on Linux
  * With compose, we use a YAML file to define and configure the application services
  * The default file name having definition is `docker-compose.yml`
  * `docker-compose` deploy all the containers defined in the YML to the same host from where the command was run
  * We can start all services using single command - `docker-compose up`
  * We can stop all services and remove containers using single command - `docker-compose down`
```
version: '3.3'
 
services:
   ngnix:
     image: nginx
 
   database:
     image: wordpress:latest
```
* **Deploying multi-service application in SWARM**
  * A specific web application might have multiple containers that are required as part of the build process
  * The `docker stack` command can be used to deploy the multi-container application in a swarm cluster
  * A stack is a group of interrelated services that share dependencies and can orchestrate and scaled together 
  * A stack compose of YAML files like the one we define for Docker compose 
  * Deploy Stack: `docker stack deploy --compose-file docker-compose.yml mydemo`
  * Remove Stack: `docker stack rm <stack_name>`
  * List Stacks: `docker stack ls`
  * List tasks in Stack: `docker stack ps <stack_name>`
  * List services in Stack: `docker stack services`

* **locking swarm cluster**
  * Swarm cluster contains a lot of sensitive information which includes
     * TLS key used to encrypt communication among Swarm node
     * Keys used to encrypt and decrypt Raft logs on Disk
  * If your Swarm is compromised and if data is stored in plain text, an attacker can get all the information 
  * Docker lock allows us to have control over keys
  * To Retrieve the Key after swam is unlocked - `docker swarm unlock-key`
  * To rotate the key: `docker swarm unlock-key --rotate`
  * Setting up Autolock  - 
```
docker swarm update --autolock=true

systemctl restart docker
docker node ls
docker swarm unlock <you need to provide the key>
```

* **Troubleshooting Swarm Service deployments**
  * A service may be configured in such a way that no node currently in SWARM can run its task. In this case, the service remains in Pending status 
  * There are multiple reasons shy service might go into a pending status 
    * If all nodes are  drained and we create a service, It is pending until a node becomes available 
    * You can reserve a specific amount of memory for a service. If no node in the swarm has the required amount of memory, the service remains in a pending state until a node becomes available which can run its tasks
    * We have imposed some kind of placement constraints 
  * We can use `docker inspect <container_id>` to get more details about the error and can troubleshoot  

* **Mounting volume with Swarm**
  * `docker service create --name myservice --mount type=volume,source=myvolume,target=/mypath nginx`
  * The volume will still be available after deleting the service

* **Control Service Placement**
  * Swarm services provide a few different ways for you to control the scale and placement of services on different nodes 
    * Replicated and Global services 
    * Resource constraints [Requirement of CPU and Memory]
    * Placement constraints [ Only run on nodes with label `pci-compliance` = true]
    * Placement preferences 
  * Creating Service with Node Label Constraints - `docker service create --name myconstraint --constraint node.labels.region==blr --replicas 3 nginx`
  * Add a Label to Node: `docker node update --label-add region=mumbai swarm03`
  * Running Nodes in Mumbai Region - `docker service create --name myconstraint --constraint node.labels.region==mumbai --replicas 3 nginx`

* **Overview of overlay networks**
  * The overlay network driver creates a distributed network among multiple Docker daemon hosts
  * Overlay allows containers running on a different node in the swarm cluster to communicate with each other
  * It is recommended to secure the communication in the overlay network as containers are running in different nodes  
  * overlay networks are used for SWARM mode and have a scope of SWARM
  * To enable encryption, when we create an overlay network pass `--opt encrypted` flag - `docker network create --opt encrypted --driver overlay my-overlay-secure-network`
  * When we create overlay encryption, Docker creates IPSEC tunnel between all nodes where tasks are scheduled for services attached to the overlay network 
  * These tunnels also use the AES algorithm in GCM mode and manager nodes automatically rotate the key every 12 hours 
  * Overlay network encryption is not supported on Windows. If a Windows node attempts to connect to any encrypted overlay network, no error is detected but the node will not be able to communicate 

* **Custom Overlay Networks**
  * Create Service with Custom Overlay Network: `docker service create --name myoverlay --network mynetwork --replicas 3 nginx`

* **Creating Swarm services using templates**
  * We can use of templates while running `docker service create` command in Swarm
  * `docker service create --name demoservice --hostname="{{.Node.Hostname}}-{{.Service.Name}}"`
  * Valid placeholders are - 
    * .Service.ID, .Service.Name, .Service.Labels, .Node.ID, .Node.Name, .Node.Hostname, .Task.ID, .Task.Name, .Task.Slot 
  * Supported flags are - 
    * --hostname, --mount, --env

* **High availability of Swarm managers nodes**
  * Manager nodes are responsible for handling the cluster management tasks
  * Swarm comes with its own fault tolerance features 
  * Docker recommends we implement odd number of nodes according to organizations hight availability requirements
  * Using Raft implementation, the managers maintain a consistent internal state of the entire Swarm all services running on it
  * An N manager cluster tolerates the loss of at most `(N-1)/2` nodes
  
* **Running Manager-Only nodes in SWARM**
  * By default manager node in SWAM works as a worker node also 
  * That means when a service gets created then tasks might run on the manager node also. However, this is not recommended
  * We can drain the manager node in SWARM so that tasks don't run on the manager node 
  * `docker node update --availability drain <node_id>`

* **Forcing new cluster**
  * `docker swarm init --force-new-cluster --advertise-addr 206.189.139.211:2377`

* **Docker System commands**
  * `docker system df` - Show docker disk usage
  * `docker system events` - Get real-time events from the server
  * `docker system info` - Display system-wide information
  * `docker system prune` - Remove unused data

* **Updating image of Swarm service**
  * `docker swarm update --image <image_name>:<tag_name> <service_name>`

