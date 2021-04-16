## Requirements

Beforehand, you should have 

* The `aws` CLI installed on your system or alternatively `eksctl`
* A version of `kubectl` that support that of your EKS cluster
* An EKS cluster provisionned (without Fargate)

## Installation 

### On an existing cluster (e.g. provisioned via the interface)

First, make sure that no nodes are running in you EKS cluster. Deploying with running nodes will disrupt pods that are already running.

Then you'll need to setup you kubectl credentials, and disable the aws-node daemonset that conflicts with our CNI.
````bash
aws eks --region some-region update-kubeconfig --name <YOUR CLUSTER NAME>
kubectl -n kube-system delete daemonset aws-node
# You can then apply the yaml for Calico-VPP
kubectl apply -f https://raw.githubusercontent.com/projectcalico/vpp-dataplane/master/\
yaml/generated/calico-vpp-eks.yaml
````

We also support a DPDK-based setup on AWS, that should provide better performance
````
kubectl apply -f https://raw.githubusercontent.com/projectcalico/vpp-dataplane/master/\
yaml/generated/calico-vpp-eks-dpdk.yaml
````

### Provisionning with eksctl

#### Creating a EKS cluster, with AF_PACKET
````bash
export CLUSTER_NAME=test-eks
eksctl create cluster --name=$CLUSTER_NAME --version=1.17 --without-nodegroup
set -x KUBECONFIG ~/.kube/eksctl/clusters/$CLUSTER_NAME
kubectl delete daemonset -n kube-system aws-node
kubectl apply -f https://raw.githubusercontent.com/projectcalico/vpp-dataplane/master/\
yaml/generated/calico-vpp-eks.yaml
eksctl create nodegroup --cluster $CLUSTER_NAME --nodes 2 --ssh-access --ssh-public-key=<MYKEY>
````
#### Creating a EKS cluster, with DPDK
This configuration should provide better performance, but will still be capped by the instance capacity
````bash
export CLUSTER_NAME=test-eks-dpdk
eksctl create cluster --name=$CLUSTER_NAME --version=1.17 --without-nodegroup
set -x KUBECONFIG ~/.kube/eksctl/clusters/$CLUSTER_NAME
kubectl delete daemonset -n kube-system aws-node
kubectl apply -f https://raw.githubusercontent.com/projectcalico/vpp-dataplane/master/\
yaml/generated/calico-vpp-eks-dpdk.yaml
eksctl create nodegroup --cluster $CLUSTER_NAME --nodes 2 --ssh-access --ssh-public-key=<MYKEY>
````

## Regarding performance

A few points regarding performance tuning :
* The first limiting factor might be the instance network capacity if you're starting with the default in `eksctl`
* Using the DPDK driver should provide good performance, but it doesn't yet support interrupt mode. [A patch](https://github.com/amzn/amzn-drivers/issues/168) is open that should add this capability
* Alternatively `AF_XDP` could be used if the kernel version is recent enough. `$(uname -r) >= 5.4` and the ena driver includes [this patch](https://github.com/amzn/amzn-drivers/commit/d6abd61df5ee1630b0e56a6847c3e9dd811e79a3) (a.k.a `$(modinfo -F version ena) >= 2.3.0`)  

## Further configuration

* [More info on how to configure the way vpp consumes its primary interface](https://github.com/projectcalico/vpp-dataplane/wiki/Main-interface-configuration)
* Node to node transport can be [made to use IPsec](https://github.com/projectcalico/vpp-dataplane/wiki/Enabling-IPsec)