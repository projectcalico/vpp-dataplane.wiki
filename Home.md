Welcome to the Calico VPP dataplane wiki! This wiki documents the integration of VPP, a fast userspace networking stack, as a dataplane for Calico.

## Integration goals

The main goal of this integration is to accelerate the networking of k8s clusters that use Calico thanks to [FD.io VPP](https://fd.io/docs/vpp/master/). Nodes running the VPP dataplane will provide faster networking to their pods, without requiring any changes to the applications running in the pods. 

This integration aims to be as transparent as possible. In particular, the VPP dataplane does not have any additional requirements compared to regular Calico. All the networking configuration, including traffic encapsulation, IP Pools, BGP Configuration, etc. will be done through regular Calico means. As a result, this wiki will only describe the VPP-specific configuration.

VPP-enabled nodes will also be entirely compatible with regular Calico nodes - meaning that it will be possible to have a cluster with some VPP-enabled nodes and some regular nodes. This makes it easy to migrate a cluster from Linux or eBPF Calico networking to VPP-accelerated networking.

In addition to that, the VPP Dataplane will provide additional features that are not available in Calico. For instance, we currently support very fast container traffic encryption with IPsec. Network intensive applications will also be able to require `memif` packet interfaces for optimized user-space networking.

Finally, our goal is to make the deployment of Calico-VPP as simple as applying a YAML file through kubectl.

## Setup instructions

This section describes various ways of testing Calico-VPP. If you want to try this CNI, we recommend using the VM-based setup for the sake of simplicity. If you already have your own cluster or want to test a specific hardware configuration, then a Baremetal setup would be best.

* [Baremetal Cluster setup](https://github.com/projectcalico/vpp-dataplane/wiki/Setup-instructions-:-baremetal-cluster)
* [VM-based Cluster setup](https://github.com/projectcalico/vpp-dataplane/wiki/Setup-instructions-:-VM-based-cluster)
* [Amazon EKS Cluster setup](https://github.com/projectcalico/vpp-dataplane/wiki/Setup-instructions-:-Amazon-EKS-cluster)
* [Existing Calico Cluster Migration](https://github.com/projectcalico/vpp-dataplane/wiki/Migrating-an-existing-Calico-cluster-to-VPP)


## Architecture

Calico and k8s have several components that need to configure VPP in order for a VPP accelerated node to be functional. The following components are adapted to configure VPP instead of the kernel:
* CNI : the CNI plugin is adapted to create a VPP tap interface instead of a veth. A patched version of the regular Calico CNI sends a gRPC request on an unix socket (CNI socket) to request the creation and configuration of a VPP tap. 
* BGP routing : GoBGP is embedded in the Calico VPP agent and is configured according to the contents of the Calico datastore. It programs learned routes in VPP and announces prefixes assigned to the local node.
* Felix : felix is Calico's policy agent. A VPP specific dataplane will be implemented for Felix to configure stateful VPP ACLs instead of iptables rules.
* Kube-proxy : an equivalent of kube-proxy configures load balancing and DNAT rules in VPP for Kubernetes services.

All these components, and VPP itself, run in a single DaemonSet pod on all VPP-enabled nodes - extending the calico-node pod.

![Implementation architecture](https://user-images.githubusercontent.com/4441775/71731165-52cc5c80-2e44-11ea-8fb7-8a3b881d625d.png)

## Known limitations

This early release has a number of limitations:
- Calico policies are not yet implemented
- DualStack is supported, but without cross family translations (a.k.a NAT46 or NAT64)

