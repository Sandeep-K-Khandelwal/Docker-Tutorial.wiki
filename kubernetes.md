* **Installation**
  * Managed Kubernetes Service
    * Various providers like AWS, GCP, IBM etc. provide managed Kubernetes Cluster
    * Most of the organization prefer to use this service 
  * Minikube
    * Minikube is a tool that makes it easy to run Kubernetes locally 
    * Minikube runs a single-node Kubernetes cluster inside a VM on the laptop
  * Install and configure Kubernetes manually (Hard way)
    * In this approach, user install and configure components of Kubernetes individually manually 
  * `kubectl --kubeconfig="kubeconfig.yaml" get nodes` - Will return the list of worker nodes in the cluster
  * `kubectl get nodes` - will also return the list of nodes if we have config file with name `config` in `.kube` the directory in HOME dir 

* **Commands**
  * `kubectl run mywebserver --image=nginx` - Will create pod (one Nginx container) in one available worker node
  * `kubectl exec -it podname -- /bin/bash` - Will connect to the pod
  * `kubectl delete pod podname` - Will delete the pod 
  * `kubectl delete pod --all` - Will delete all pods 
  * `kubectl get pods` - Will list all running pods in the worker node where we are running the command 
  *  A pod in K8s represents group of one or more containers are some shared resources for those containers

* **Understanding Kubernetes Objects**  
  * Kubernetes Objects is basically a record of intent that we pass to the Kubernetes cluster. Once we create the object, the Kubernetes system will constantly work to ensure that objects exist 
  * There are various ways in which Kubernetes Object can be defined 
    * using `kubectl` command 
    * Through configuration file written in YAML file 
      *  `kubectl apply -f <file_name>`
  * Delete Kubernetes Object 
      *  `kubectl delete -f <file_name>`

* **ReplicaSet**  
  * a ReplicaSet purpose is to maintain a stable set of replica pods running at any given time. If any of the pod is deleted, an new Pod will be created automatically.
  * `kind=ReplicaSet`
  * `kubectl delete replicateset <replicaset_name>` to delete the repliccaset

* **Deployments**
  * ReplicaSet works well in basic functionality like managing pods, scaling pods etc.
  * Deployments provide replication functionality with the help of ReplicaSets, along with various additional capability like rolling out of changes, rollback changes, if required
  * Deployment ensures that a certain number of pods are down while they are being updated
  * BY default, it ensures that at least 25% of the desired number of pods are available (25% max unavailable)
  * Deployments keep a history of revision which has been made 

* **Deployment Configuration**
  * `maxSurge` - Maximum number of pods that can be scheduled above the original number of pods 
  * `maxUnavailable` - Maximum number of pods that can be unavailable during the update 

* **Kubernetes Secret**
  * A secret is an object that contains a small amount of sensitive data such as password, a token or a key
  * This allows customers to store secrets centrally to reduce risk of exposure
  * Stored in ETCD database
  * Generating Secret Based on Generic - Literal Value - `kubectl create secret generic firstsecret --from-literal=dbpassword=mypassword123`
  * Generating Secret Based on Generic - File - `kubectl create secret generic secondsecret --from-file=./credentials.txt`
  * To View Secret from CLI - `kubectl get secret firstsecret -o yaml`
  
* **Mounting Secret in containers**
  * Once a secret is created it is necessary to have it available in containers. There are two approaches for this -
     * Mount Volume
     * Environment Variable

* **ConfigMap**ype 
  * ConfigMap is used to define the different configuration for different environment images  

* **Kubernetes Service**
  * Kubernetes Service can act as an abstraction which can provide a single IP address and DNS through which pods can be accessed 
  * This layer of abstraction allows us to perform a lot of operations like load balancing, scaling of pods and others 
  * There  are several types of Kubernetes Service available 
    * NodePort
      * It has to be with opening a port on the node 
      * If ServiceType is NodePort, Kubernetes will allocate a port (default 30000-32767) on every worker node
      * Each Node will proxy that port into your service
    * ClusterIP 
      * Whenever the service type is ClusterIP, an internal cluster IP address is assigned to the device
      * Since an internal IP address is assigned, it can only bee reachable from within the cluster 
      * This is the default service type 
    * Load Balancer
    * Cluster name

* **Liveness Probe**
  * Many applications running for long periods of time and eventually transition to broken states, and can't recover except being restarted
  * Kubernetes provided Liveness probes to detect and remedy such situations. There are 3 types of probes which can be used with Liveness -
    * command
    * HTTP
    * TCP

* **Readiness Probe**
  * It can happen that an application is running but unavailable to serve the traffic/request
  * For example, the application is running but loading it's large configuration files from an external vendor 
  * In such cases we don't want to kill the container but we also don't want the container to serve the traffic 
  * Readiness Probe can help in such a scenario 
 
* **DaemonSet**
  * A DaemonSet ensures that each node runs an exact copy of a Pod
  * As nodes are added to the cluster, pods are added that node automatically 
  * This is useful when we want each node to have one copy of pod like antivirus

* **Taints and Toleration**
  * When a node is tainted, no new pods will be scheduled to that node
  * If a node has to be scheduled on a tainted node than it needs a special pass which is called toleration

* **Labels and Selectors**
  * Labels are key-value pairs that are attached to Kubernetes objects like pods - `kubectl label pods <pod_name> env=dev`
  * Labels can be removed using `kubectl label pods <pod_name> env-`
  * Selectors allow us to filter objects based on  labels - `kubectl get pods -l env=dev` or `kubectl get pods -l env!=dev`
  * Display pods with labels attached - `kubectl get pods --show-label`

* **Requests and Limits**
  * Requests ana limits are two ways in which we control the amount of resource that can be assigned to pod (resource like CPU and memory)
  * Requests - Guaranteed to get
  * Limits  - Make  sure that container doesn't take node resource more than the specified limit 
  * if the pod requires 8 GB of RAM and none of the nodes has that much memory, then the pod will not be scheduled 
  
