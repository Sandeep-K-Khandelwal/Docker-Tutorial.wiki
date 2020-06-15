**Container security scanning**
  * Docker containers can have security vulnerability
  * If blindly pulled and if containers are running into production, it can result in breach
  * DTR allows us to perform security scan for containers - Automated on Push or Manual

**DTR Webhooks**
  * We can configure DTR to automatically post-event notifications to a Webhooks URL
  * This webhook option can be enabled at the repository level

**UCP Client Bundles**
  * A UCP client bundle is a group doof certificates downloaded directly from UCP
  * UCP client bundle is associated with a user in UCP
  * Depending on the permission associated with the user, we can execute Docker swarm commands from the local machine that can take effect into a remote cluster
    * We can create SWARM service on UC from the local machine 
    * Login to remote container from the laptop without SSH (using API)

**Integrating UCP with LDAP**
  * UCP can be integrated with LDAP as well as SAML for authorization and authentication

**Linux namespaces**
  * Docker use the namespace to provide an isolated environment for containers 
  * The namespace provides a layer of isolation. Each aspect of a container runs in a separate namespace and its access is limited to that namespace 
  * Currently Linux provides six different types of namespaces
    * Interprocess communication (IPC)
    * Process (paid)
    * Network (net)
    * User ID (uid)
    * Mount (mnt)
    * UTS

**Control groups**
  * Control groups (groups) is a Linux kernel feature that limits, accounts for, and isolate the resource usage (CPU, memory, disk I/O, network, etc.) of a collection of a process
  * Limiting CPU for containers - There are various ways by which we can limit the number of CPUs for containers 
    * `docker container run -dt --name constraint01 --cpus=1.5 busybox sh` - Will assign 1.5 CPU
    * `docker container run -dt --name constraint02 --cpuset-cpus=0,1 busybox sh` - will assign 1st and second CPU to the container

**Limit Vs Reservation** 
  * By default, a container has no resource constraints and can use as much of a given resource as the host's kernel scheduler allows
  * It is important not to allow a running container to consume too much of the host machine's memory 
  * On Linux hosts, if kernel detects that there is not enough memory to perform important system functions, it throws an `Out Of Memory` exception and starts killing processes to free up memory. This is a hard limit
  * Limit imposes an upper limit to the amount of memory that can potentially be used by a Docker container 
  * Reservations on the other hand is less rigid. When the system is running low on memory and there is contention, reservation tries to bring the container's memory consumption at or below the reservation. This is a soft limit
   * `--memory` - Hard limit
   * `--memmory-reservation` - Soft limit

c
  * The nodes in Swarm cluster use `mutual Transport Layer Security` (`MTLS`) to authenticate, authorize and encrypt the communications with other nodes in SWARM cluster
  * By default, the Manager node generates a new root Certificate Authority (CA) along with a key pair, which are used to secure communications with other nodes that join the swarm
  * We can specify our own externally generated root CA, using the `--external-ca` flag of the `docker swarm init` command
  * Each time a new node joins the Swarm, the manager issues a certificate to the node
  * The manager node also generates two tokens to use when you join additionals nodes to the Swarm. One worker token and one manager token
  * Each token includes the digest of the root CA's certificate and a randomly generated secret 
  * When a node joins the swarm, the joining node uses the digest to validate the root CA certificate from the remote manager 
  * Run `docker swam ca --rotate` to generate a new CA certificate and key
  * In the above command, docker generated a cross-signed certificate signed by previously old CA
  * After every node in the Swarm has a new TLS certificate signed by the new CA, Docker forget about the old CA certificate and key material and tells all the nodes to trust the new CA certificate only 
  * Join tokens also changes accordingly
  * By default, each node in SWARM renew its certificates after three month 
  * You can configure this interval by running the `docker swarm update --cert-expiry <TIME Perido>`
  * In the event that a Cluster CA key or a manager node is compromised, you can rotate the Swarm root CA so that none of the nodes trust certificates signed by old root CA anymore
 
**Docker Secrets**
  * Docker secrets are used to manage sensitive data and securely transmit to only those containers that need access to it
  * Secrets are encrypted during transit and at rest in Docker swarm cluster 
  * A given secret is accessible to only those services which have been granted explicit access to it and only while those service tasks are running 
  * `docker secret create <secret name> <file name having sensitive information>` - Create a secret 
  * `docker service create --name webserver --secret <secret name> <image name>` - Use the secret while creating service
  * The secret file will be available in `/run/secrets` directory in docker containers in the service 

**Docker Content Trust**
  * When we download an image from Network, integrity becomes a true concern 
  * Content trust gives you the ability to verify both the integrity and publisher of all the data received from a registry over any channel 
  * This can be achieved using digital signature
  * Docker content trust can be enabled by setting the variable `export DOCKER_CONTENT_TRUST=1` at the client-side. With this variable set, only the images have been signed by trusted root CA will be downloaded otherwise will give an error. 

**Docker groups**
  * Docker process is run by `root` user and that user has access to various docker commands
  * A new user will not have access to various docker commands. The user can be added to the docker group and then the user can access various docker commands

**Linux capabilities to Docker**
  * Thre are several types of capabilities which Linux provides to have granular access at the application level
  * There are few Linux capabilities which are by default assigned and some capabilities not assigned to the container while running it 
  * These capabilities can be explicitly added using using `--cap-add` flag and can be removed using `--cap-drop` flag while running the container 

**Privileged containers**
  * By default container doesn't have all Linux capabilities while running it. Also, by default, Docker containers are not allowed to access all devices 
  * Hence, by default, docker container can not perform various uses cases like running docker container inside a docker container 
  * Prvilieged container can access all the devices on the host as well as have the configuration in AppArmor or SELinux to allow container nearly all the same access to the host as processes running outside containers on the host 
  * Limit that we set for privileged containers will not be followed 
  * Running a container with `--privileged` flag gives all the capabilities to the container 
 

