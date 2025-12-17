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

Master Server has the following components:
* API Server: The front end for kubernetes control plane. All changes go through the API server.
* Scheduler: Assigns pods to worker servers. Accounts for factors like CPU, System architecture and policies.
* Controller Manager: Responsible for maintaining the desired state of the cluster. It monitors the state of the cluster and makes changes as needed to ensure that the desired state is maintained.
* etcd: A distributed key-value store that stores all the cluster data.

Worker Node has the following components: 



## Namespaces

The main reason to use namespaces is to allow multiple teams or projects to share a single Kubernetes cluster without interfering with each other. Namespaces provide a way to divide cluster resources between multiple users (via resource quota).