Welcome to the K8s-Architecture wiki!


Firstly We need to understand what K8s offers.
1. Cluster: cluster solve the problem of single host nature.
2. Auto healing: if container going to die then without user manual intervention your container should start by it-self that's called auto healing.
3. Auto scaling: As soon as the load get increased on the application we need to increased container manually but K8s has component that increase containers automatically as per requirement that's called Auto scalling.

Now let's start to understand the architecture of K8s:
Kubernetes has a two parts 1)Control plane & 2)Data plane.
There are multiple components come in control plane and data palne

control plane (Master node: It manages and coordinates all the activities within the cluster.)           
> API Server                       
> Etcd                              
> Scheduler                         
> Controller manager 

Data plane (Worker node:  execute the tasks assigned by the master node.) 
> kubelet
> Kube proxy
> Container run-time


Now understand all components and how work all components together.
*  Worker Node:
1. Kube-let:-  kubelet responsible for the creation of pod and it will basically insure that pod is running in the running state if not the kublet inform the API server and API server tell the controller manager to revive or regenerate the container. That's called container Auto Healing.
2. Kube-proxy:- kube proxy is basically responsible for networking like generating the ip addresses or loadbalencing bassically it use ip tables of linux machine for networking related configuration. It enables communication between containers running on different nodes.
3.Container Run-time:- It is the software that runs and manages the containers.

* Master Node:
1.API server:-This acts as a central communication hub. It receives instructions from users or other systems and sends commands to the worker nodes. for example user gives order to create New pod then API sever decide to in which node have create pod and then give the istruction to kublete for create the new pod.it should be a core component in the kubernetes.
2.Scheduler:- The scheduler is responsible for assigning tasks to the worker nodes based on available resources and constraints.
3.etcd:- Act as a backing store of a entire cluster information.
4.Control Manager:-This component monitors the state of the cluster and takes corrective actions if anything goes wrong. It ensures that the desired state of the cluster is maintained.
 


