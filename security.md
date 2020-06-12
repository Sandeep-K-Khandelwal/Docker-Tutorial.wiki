**Container security scanning**
  * Docker containers can have security vulnerability
  * If blindly pulled and if containers are running into production, it can result in breach
  * DTR allows us to perform security scan for containers - Automated on Push or Manual

**DTR Webhooks**
  * We can configure DTR to automatically post-event notifications to a Webhooks URL
  * This webhook option can be enabled at repository level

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
  * Control groups (groups) is a Linux kernel feature that limits, accounts for, and isolate the resource usage (CPU, memory, disk I/O, network etc.) of a collection of a process
  * Limiting CPU for containers - There are various ways by which we can limit the number of CPUs for containers 
    * `docker container run -dt --name constraint01 --cpus=1.5 busybox sh` - Will assign 1.5 CPU
    * `docker container run -dt --name constraint02 --cpuset-cpus=0,1 busybox sh` - will assign 1st and second CPU to the container 





 
