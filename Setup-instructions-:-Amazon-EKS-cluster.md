## Amazon EKS Cluster

First you'll need to setup you kubectl credentials, assuming you have 
the AWS CLI installed as well as kubectl on your system

````
aws eks --region some-region update-kubeconfig --name your-cluster-name
kubectl -n kube-system delete daemonset aws-node
````
You can then apply the yaml for Calico-VPP

````
git clone git@github.com:projectcalico/vpp-dataplane.git
cd vpp-dataplane
kubectl kustomize yaml/overlays/eks-dpdk/ | kubectl -n kube-system apply -f -
````