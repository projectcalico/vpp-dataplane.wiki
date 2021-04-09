## Requirements

Beforehand, you should have 

* The AWS CLI installed on your system
* A version of kubectl installed, that support that of your EKS cluster
* An EKS cluster configured (without Fargate)

## Installing Calico-VPP on a EKS cluster

First, make sure that no nodes are running in you EKS cluster. Deploying with running nodes will disrupt pods that are already running.

Then you'll need to setup you kubectl credentials, and disable the aws-node daemonset that conflicts with our CNI.
````
aws eks --region some-region update-kubeconfig --name your-cluster-name
kubectl -n kube-system delete daemonset aws-node
````
You can then apply the yaml for Calico-VPP

````
git clone --branch release/v0.13.0-calicov3.17.1 git@github.com:projectcalico/vpp-dataplane.git
cd vpp-dataplane
kubectl kustomize yaml/overlays/eks/ | kubectl -n kube-system apply -f -
````

### With DPDK

We also support a DPDK-based setup on AWS, that should provide better performance
````
kubectl kustomize yaml/overlays/eks-dpdk/ | kubectl -n kube-system apply -f -
````


## Further configuration

* [More info on how to configure the way vpp consumes its primary interface](https://github.com/projectcalico/vpp-dataplane/wiki/Main-interface-configuration)
* Node to node transport can be [made to use IPsec](https://github.com/projectcalico/vpp-dataplane/wiki/Enabling-IPsec)


## Usecase specific instructions & support

The following deployment options have been tested on AWS :
### Running with a EKS cluster, with DPDK
````bash
export CLUSTER_NAME=test-dpdk
eksctl create cluster --name=$CLUSTER_NAME --version=1.17 --without-nodegroup --auto-kubeconfig
kubectl --kubeconfig delete daemonset -n kube-system aws-node
kubectl kustomize ./yaml/overlays/eks-dpdk | kubectl --kubeconfig apply -f -
eksctl create nodegroup --cluster $CLUSTER_NAME --nodes 2 --ssh-access --ssh-public-key=<MYKEY>
````
Tested / Supported with `docker.io/calicovpp/{calico,vpp}:latest`
````
✅ kube-system pods
✅ user pods
✅ iperf node-node
✅ nslookup
✅ curl http://
✅ remove / reinstal
⚠️ Still some stability issues (spurious disconnects) 
````
### Running with a EKS cluster, with AF_PACKET
````bash
export CLUSTER_NAME=test-dpdk
eksctl create cluster --name=$CLUSTER_NAME --version=1.17 --without-nodegroup --auto-kubeconfig
kubectl --kubeconfig delete daemonset -n kube-system aws-node
kubectl kustomize ./yaml/overlays/eks | kubectl --kubeconfig apply -f -
eksctl create nodegroup --cluster $CLUSTER_NAME --nodes 2 --ssh-access --ssh-public-key=<MYKEY>
````
Tested / Supported with `docker.io/calicovpp/{calico,vpp}:latest`
````
❓ kube-system pods
❓ user pods
❓ iperf node-node
❓ nslookup
❓ curl http://
❓ stability / remove / reinstall
````