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


## Software Architecture

Calico and k8s have several components that need to configure VPP in order for a VPP accelerated node to be functional. The following components are adapted to configure VPP instead of the kernel:
* CNI : the CNI plugin is adapted to create a VPP tap interface instead of a veth. A patched version of the regular Calico CNI sends a gRPC request on an unix socket (CNI socket) to request the creation and configuration of a VPP tap. 
* BGP routing : GoBGP is embedded in the Calico VPP agent and is configured according to the contents of the Calico datastore. It programs learned routes in VPP and announces prefixes assigned to the local node.
* Felix : felix is Calico's policy agent. A VPP specific dataplane will be implemented for Felix to configure stateful VPP ACLs instead of iptables rules.
* Kube-proxy : an equivalent of kube-proxy configures load balancing and DNAT rules in VPP for Kubernetes services.

All these components, and VPP itself, run in a single DaemonSet pod on all VPP-enabled nodes - extending the calico-node pod.

![Implementation architecture](https://user-images.githubusercontent.com/4441775/71731165-52cc5c80-2e44-11ea-8fb7-8a3b881d625d.png)

For more details on the different components in this diagram, please check the [implementation details](https://github.com/projectcalico/vpp-dataplane/wiki/Implementation-details) page.

## Network architecture

### Uplink interface configuration

In order to send and receive the packets on behalf on the containers, VPP needs access to one of the host's network interfaces. There are various ways to do so, which differ in performance and configuration complexity:
- AF_PACKET: the slowest option, but also the most universally supported one as it works for every Linux network device. The interface remains visible in the host. VPP uses syscalls to send and receive packets on the specified interface.
- AF_XDP: much more performant than AF_PACKET, but it requires a recent kernel version (5.4 or more recent). The interface remains visible in the host.
- DPDK: VPP can use DPDK to drive interfaces. This is more performant than AF_XDP. DPDK supports a large number of interfaces, but requires hugepages to be configured on the host to work. The interface is bound to a specific PCI driver on startup, and thus disappears from the host.
- VPP native drivers: the most performant option, but a limited number of interfaces are supported. Supported interfaces include Intel AVF, Mellanox Connect-X series, vmxnet3 (VMware) interfaces, and virtio (use by Qemu/KVM and GCE) interfaces. As with DPDK, the interface needs to be bound to a specific PCI driver on startup, and thus disappears from the host.

### Host network access

As VPP grabs an interface from the host when it starts, the host becomes unable to use this interface to send and receive packets. As this interface may be the only available interface on the host, and also to enable the host to communicate with the cluster, on startup VPP creates a special `tun` interface named `vpptap0` in the host's root network namespace. This interface is configured with the address that was initially configured on the uplink interface in linux (converted to a `/32` in IPv4 or a `/128` in IPv6). The routes that were initially configured on the uplink interface are reconfigured on `vpptap0`, and the original interface subnet is configured as a route on that interface as well.

This effectively restores the connectivity of the host, so that the services running in the root network namespace (including kubelet and the Calico services for instance) can communicate normally with the outside.

Specific routes for the Pod CIDR and Service CIDR are added to this interface as well to enable the host to communicate with the cluster.

### Container interfaces

When the a Pod is scheduled on the host, the kubelet service will create the network namespace for the new pod, and then use the CNI to request that Calico configures an interface in this namespace. Calico will first compute the IP configuration for the host (address and routes), and then pass that to the VPP agent. VPP will then create a tun interface in the desired namespace for the container, and configure it with the required address and routes. This makes all the container traffic flow through VPP.

### Container routing & services load balancing

Calico uses BGP to determine on which host each pod is running. Routes learnt from BGP are installed in VPP in order to reach the containers that are running on other nodes. Depending on the Calico configuration, these routes are either to directly connected hosts, or through tunnel interfaces if encapsulation is required.

Services load balancing is implemented with NAT rules in VPP, in a very similar way to what kube-proxy is doing.

Here is the resulting logical network topology:

![Network architecture](https://user-images.githubusercontent.com/4441775/94295769-0987e400-ff62-11ea-9f34-26674b72ec49.png)

## Known limitations

The current alpha release has a number of limitations:
- Calico policies are not yet implemented
- Dual stack is supported, but without cross family translations (a.k.a NAT46 or NAT64)

