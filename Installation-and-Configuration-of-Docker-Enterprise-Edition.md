**Docker Enterprise Edition**
* Docker Enterprise Edition (also referred as EE) is designed for Enterprise development as well as IT teams who build, ship and run business critical applications in production at a scale.
* Docker EE is officially support by Docker team
* Docker enterprise has the following features 
  * Container engine and built in orchestration, networking, security 
  * Certified architecture, Plugins and ISV containers
  * Image management
  * Container app management
  * Image security scanning

**Universal Control Plane (UCP)**
* Universal Control Plane (UCP) is the enterprise grade cluster management solution from Docker 
* UCPhelps you manage your Docker cluster and applications through a single UI interface 
* Requirement for UCP setup on a machine 
  * Docker EE engine
  * 8 GB of RAM for Manager Nodes
  * 4 GB of RAM for Worker Nodes
  * 5 GB of free disk space for the /var partition for manager nodes
  * 500 MB of free disk space for the /var partition for worker nodes
  * `docker container run --rm -it --name ucp -v /var/run/docker.sock:/var/run/docker.sock docker/ucp:3.1.4 install --host-address <Host IP Address> --force-minimums`

**Universal Control Plane (UCP) - Access control**
* Docker UCP allows us to provide granular access control. This can help to define the rule like who can create and edit container resources in Swarm etc.
* The granular access control is defined with the help of Subject, Role, Collection and Grant
  * Subject 
     * A Subject represents a user, TEAM or organization
     * A subject in turn granted an appropriate role 
     * User - Individual User
     * Organization - A group of users that share a specific set of permissions, defined by the role of the organization 
     * TEAM - A group of users that share a specific set of permissions in an organization.  A TEAM exists only as part of the organization 
  * Role - A role is a permitted set of operations that you can assign to a specific subject and collection
  * Collection - Docker EE enables controlling access to Swarm resources using collections. Swarm resources that can be placed into a collection include:
    * Physical or Virtual node
    * Containers
    * Services
    * Networks
    * Volumes 
    * Secrets 
    * Application configs 
  * Grant - Grant is used to define mapping between Subject, Role and collection 

**Docker Trusted Registry (DTR)**
  * DTR is enterprise grade image storage solution from Docker 
  * DTR provided many features for enterprise level container management 
    * Security Scanning
    * Single Sign-on 
    * Image signing 
    * Built-in access control
    * Caching images 
  * DTR is containerized application that runs on UCP cluster
  * DTR has following minimum system requirement 
    * 16GB of RAM node running DTR
    * 2 vCPUs for nodes running DTR
    * 10GB of free disk space 
    * To install DTR, the node should be worker node managed by UCP. Also the node should have fixed hostname 
    * Installation command - `docker run -it --rm docker/dtr install --ucp-node node01 --ucp-username admin --ucp-url https://159.89.168.70 --ucp-insecure-tls`
  * DTR Backup
    * Docker DTR has backup command that allows us to take the backup
    * The backup command doesn't cause any downtime for DTR, so we can take frequent backup without affecting users 
    * The backup command only creates backup of configurations and image metadata
    * It doesn't backup user and organizations. Users and organizations could be backed up during UCP backup 
    * It also doesn't backup images stored in the registry 

**Docker Trusted Registry (DTR) - Storage Driver**
  * By default, DTR stores images on the file system of the node where it is running
  * You can configure DTR to use an external storage backend for improved performance and high availability
  * Supported storage systems
    * Local - NFS, Bind mount, Volume
    * Cloud - AWS S3, Azure, Google Cloud, Openstack Swift

**Routing Mesh**
  * There could be multiple node in Swarm cluster 
  * When creating a service, the task can be assigned to any nodes depending on various factors 
  * Routing mesh enable each node in the Swarm cluster to accept connections on the published ports for any service running in the Swarm cluster even if there is no task running on that node