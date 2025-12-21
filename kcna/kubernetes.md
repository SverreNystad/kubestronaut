# Kubernetes

Kubernetes is a portable extensible, open source platform for managing containerized workloads and services, that facilitates both declarative configuration and automation. It has a large rapidly growing ecosystem. Kubernetes services, support and tools are widely available.

Kubernetes (also known as K8s) was originally designed by Google, and is now maintained by the Cloud Native Computing Foundation (CNCF). It was originally developed under the "Borg" internal system at Google, which has been used to run and manage applications at scale for over a decade.


Kubernetes uses a master slave architecture, where the master node manages the cluster and the worker nodes run the applications. The master node is responsible for scheduling, scaling, and managing the overall state of the cluster, while the worker nodes run the actual application workloads.

Kubernetes uses manifest files written in YAML.

Kubernetes key components:
* Master Node:
  * Control plane
  * Responsible for Kubernetes "State"
* Worker Node
  * Responsible for "Workload" of running containers


Pods are the smallest, most basic deployable objects in kubernetes. Pods consists of one or more containers.

The master server is now known as the Control Plane Node.
**Master Server has the following components:**
* API Server: The front end for kubernetes control plane. All changes go through the API server.
* Scheduler: Assigns pods to worker servers. Accounts for factors like CPU, System architecture and policies.
* Controller Manager: Responsible for maintaining the desired state of the cluster. It monitors the state of the cluster and makes changes as needed to ensure that the desired state is maintained.
* etcd: A distributed key-value store that stores all the cluster data.

**Worker Node has the following components:**
* Kubelet: an agent that allows user to interact with the node via KubeCTL.
* Kube Proxy: An application that provides routing and filtering rules for ingress traffic to pods.
* Container Runtime: Software that is responsible for running containers.
* iptebles: 

## Components of Kubernetes

### Cluster
A logical grouping of all components within a cluster


### Namespaces
A named logical grouping of k89s components within a cluster
used to isolate different workloads on the same cluster

```bash
kubectl get namespace
kubectl create namespace <name>
```

Some object "Components" are namespace-scoped and some are cluster-scoped. While some

### Node
A virtual machine or underlying server. There are two types of nodes: Control plane and worker nodes
Worker nodes is where your application or workloads run., Control plane nodes manages the worker nodes.

The main reason to use namespaces is to allow multiple teams or projects to share a single Kubernetes cluster without interfering with each other. Namespaces provide a way to divide cluster resources between multiple users (via resource quota).

### Pod
The smallest unit in k8s. It is an abstraction over a container
Generally defines an application workload

Each pod gets it own private IP address and can contain one or more containers that share the same network namespace (IP address and port space) and storage volumes.

Each pod can have a shared storage volume, which allows data to persist across container restarts. All containers will share the same volume.

If all containers in a pod die, the pod is terminated and removed from the cluster.

IP addresses are ephemeral, (temporary) when a pod dies, its IP address is released and a new pod will get a new IP address.

```bash
kubectl get pod -o wide
```

### Service
A static IP address and DNS name for a set of pods (persists an address even if a pod dies) and a load balancer


### Ingress
Translate HTTP/S rules to point to services

It is often used for exposing HTTP and HTTPS routes from outside the cluster to services within the cluster. For example using an CSP load balancer to route traffic to different services based on the URL path or host.

## API Server
The api server allows users to interact with k8s componets using the KubeCTL or byu sending HTTP reuqests. It is the front end for the k8s control plane. All changes go through the API server.

When watching the default namespace for pods one can see it named as kube-apiserver

### Kubelet
Kublet is an agent installed on all nodes. Kublelet allows users to interact with node via the API server and KubeCTL.

> **_NOTE:_** **What is an agent?** An agent is a program installed on a server to observe what occurs for specific programs, and to communicte information externally or trigger actions to be performed_
![Kubelet](assets/kubelet.png)
![Kubelet messaging](assets/kubelet-dept.png)

It uses the PodSpec (spec:) to ensure that the containers described in the Pod are running and healthy. If a container fails, kubelet will restart it.
* It watches for pod changes
* Configures the container runtime to
  * Pull container images
  * Create namespaces
  * Run containers

### KubeCTL (KubeControl)
A command line interface (CLI) that allows users to interact with the cluster and components via the API server.

They all follow the following syntax:
```bash
kubectl <command> <resource> <name> <flags>
```


Available commands:
* annontation - key value data that can be applied to resources
* apply - Executes manifest files to create, update, or delete resources
* create - Create a resource from a file or from stdin


#### Types
* pods - po
* deployments - deploy
* services - svc
* namespaces - ns
* nodes - no
* persistentVolumes - pv
### Cloud Controller Manager
Allows you to link a Cloud Service Provider (CSP) e.g. AWS, Azure, GCP to levate cloud services.

### Controller manager
A control loop that watches the stat of the cluster and will change the current state back to desired state.

### Scheduler
Determines where to place pods on nodes. Places them in a scheduling queue

### Kube Proxy
An application on worker nodes that provides routing and filtering rules for ingress (incomming) traffic to pods

### Network policy
Acts as a virual firewall as the anmespace-level or pod-level.


### ConfigMap
Allows you to decouple environment-specific configuration from your container images, so that your applications are easily portable. used to store non-confidential data in key-value pairs.

### Secrets
Small amount of sensitive data such as password, a token, or a key

### Volumes
Mounting storage eg. locally on the node or remote to cloud storage.

### StatefulSet
Provides gurantes about the ordering and uniquennes of these pods:
* Think of databases where you have to determine read and write order or limit the amount of containers
* StatefulSets are hard, when you can host your db externall from k8s cluster

It is recommended to rather used a managed database service from your cloud provider or a database running outside the cluster.

### ReplicaSets
Maintain a stable set of replica pods running at a given time. Can provide a grantee of availability

ReplicaSets are stateless.

### Deployments
A deployment is a blueprint for creating pods and replica sets. It provides declarative updates to applications. It will change the actual state to the desired state at a controlled rate.


It is recommended to use deployments instead of directly managing replica sets and pods. Deployments provide a higher level of abstraction and make it easier to manage the lifecycle of your applications.

Kubernetes deployment does not support GitOps natively, but it can be integrated with GitOps tools like ArgoCD, Flux or Jenkins X to enable GitOps workflows for managing Kubernetes deployments.

Specify by using a manifest file in YAML format.Using `kind: Deployment`