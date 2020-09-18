# Installing Calico-VPP on a kubernetes cluster

This section describes two ways of testing Calico-VPP, the first one uses our test infrastructure to deploy a VM based test cluster, and the second one shows how to deploy Calico-VPP on an existing cluster. We recommend using the first option for simplicity, unless you want to test a specific hardware configuration.

## VM-based test cluster

In order to test Calico-VPP, you can simply use our test infrastructure to deploy it on a 3-VM cluster.
Requirements:
- an Ubuntu 18.04 or 20.04 machine with (at least):
  - 8 CPU
  - 16 GB RAM
  - 100GB disk
  - kubectl installed: https://kubernetes.io/docs/tasks/tools/install-kubectl/
  - docker installed: https://docs.docker.com/engine/install/ubuntu/

If you are connected to a network that requires the use of a proxy server to reach the public ubuntu repositories, or that restricts the use of the Google public DNS servers, configure the following variables in your environment before running any of the commands below:
```
export DNS_SERVER=8.8.8.8
export VAGRANT_VM_PROXY=http://proxy.corp:80
```

Start by cloning this repository to get all the necessary scripts:
```
git clone --branch release/v0.8.1-calicov3.15.1 git@github.com:projectcalico/vpp-dataplane.git
```

Then run the following commands to setup the test cluster:
```
make install-test-deps
make start-test-cluster
```

At this point, you should be able to interact with the new cluster using kubectl, but the cluster won't have a CNI configured yet.
```
kubectl get nodes -o wide
```

Finally, you can install Calico with the VPP dataplane using:
```
make test-install-calicovpp
```

## Existing cluster / baremetal setup

If you already have a clean Kubernetes cluster available for testing, ensure the following on all nodes:
- At least 128 2MB hugepages are available
- The uio_pci_generic kernel module is loaded
- Swap is disabled
This can be done with:
````bash
sysctl -w vm.nr_hugepages=128
modprobe uio_pci_generic
swapoff -a
````

Then start by getting the Calico-VPP YAML file:
```
wget https://raw.githubusercontent.com/projectcalico/vpp-dataplane/release/v0.8.1-calicov3.15.1/yaml/generated/calico-base-latest.yaml
```

Two things need to be configured in the ConfigMap that is defined at the top of this file:
- The physical interface that VPP will use: `vpp_dataplane_interface`. This needs to be the name of a configured Linux interface. VPP will replicate the configuration of this interface, including addresses and routes.
- The Kubernetes service CIDR: `service_prefix`. You can retrieve it by running:
```kubectl cluster-info dump | grep -m 1 service-cluster-ip-range```

You can additionally customize the IP range for the default Calico IPv4 pool, `default_ipv4_pool_cidr`.

We recommend creating a kustomization with the specific parameters for your cluster, so that you can simply apply these changes to future versions of Calico-VPP.

Then apply the configuration. If you edited the YAML file directly:
```
kubectl apply -f calico-base-latest.yaml
```
Or if you created a kustomization in the current directory:
```
kubectl kustomize . | kubectl apply -f -
```

This will create the Calico resources and deploy a DaemonSet that runs VPP on all the nodes in the cluster, and configure the CNI to connect the new containers through VPP.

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

# Testing

You can now create pods on this kubernetes cluster, just as you would on any cluster. Pod interfaces will be tap interfaces provided by VPP.


# Known limitations

This early release has a number of limitations:
- Calico policies are not yet implemented
- VXLAN encapsulation is not yet supported. All Calico IP Pools must have `vxlanMode` set to `Never`
- DualStack is supported, but without cross family translations (a.k.a NAT46 or NAT64)
