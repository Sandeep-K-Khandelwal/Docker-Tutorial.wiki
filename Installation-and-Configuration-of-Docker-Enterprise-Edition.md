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