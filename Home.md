Welcome to the Calico VPP dataplane wiki!

## Integration goals

The goal of the Calico/VPP integration is to accelerate the networking of k8s clusters that use Calico thanks to [FD.io VPP](https://fd.io/docs/vpp/master/). Nodes running this integration will provide faster networking to their pods, and pods will optionally be able to require `memif` packet interfaces for optimized user-space networking.

Additionally, users of this integration will benefit from VPP differentiators, including top performance, great observability and flexible encapsulations.

VPP-enabled nodes will be compatible with regular Calico nodes - meaning that it will be possible to have a cluster with some VPP-enabled nodes and some regular nodes, and that it will be easy to migrate a cluster from regular Calico networking to VPP-accelerated networking.

This integration will not have any additional requirements compared to a regular Calico setup. In particular, it will not be required for the nodes to have a management network interface distinct from the dataplane one, although having one could make node management simpler.

The deployment should be as simple as applying a yaml file for a new cluster.

An additional goal of this project is to propose to Calico the few changes required to have a fully pluggable dataplane interface (for instance [projectcalico/cni-plugin#818](https://github.com/projectcalico/cni-plugin/issues/818)).


## Setup instructions

This describes the various ways of testing Calico-VPP. If you want to try this CNI, we recommand using the VM-based setup for the sake of simplicity. If you already have your own cluster or want to test a specific hardware configuration, then a Baremetal setup would be best.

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

