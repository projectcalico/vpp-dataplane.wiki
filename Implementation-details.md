The calico-vpp integration is split in two components, vpp-manager and calico-vpp-agent. Both processes run in separate containers in the calico-vpp-node pod, which runs in the host networking namespace.

# vpp-manager

VPP Manager is a very light process responsible for the bootstrap of VPP, including uplink interface addressing and routing configuration. It also restores the configuration of linux on shutdown. The code can be found in this directory: https://github.com/projectcalico/vpp-dataplane/tree/master/vpp-manager

On startup, vpp-manager starts by determining the desired configuration for the VPP uplink by checking it's configuration in Linux, including addresses and routes. It then renders an appropriate configuration file for VPP, and starts the VPP process.

Once VPP is running, vpp-manager connects to it using the API and starts configuring the uplink interface as it was configured in linux. Once this is done, it also restores connectivity to the host by creating a tap named `vpptap0`. The initial configuration of the interface is re-applied to `vpptap0`, but with the addresses changed to a /32 (or /128 in IPv6), and the previously directly connected subnets are turned into routes that go through VPP. All the routes' next hops are changed to a link local address configured on the VPP side of the tap. This effectively restores the connectivity of the host, so that the services running in the root network namespace (including kubelet for instance) can communicate normally with the outside.

Once it is running, vpp-manager forwards all received UNIX signals to VPP to handle graceful stops.

When VPP stops, either in reaction to a received signal or in case of a crash, vpp-manager restores the configuration of the Linux interface so that the host recovers its connectivity to the outside through the uplink interface.

vpp-manager is voluntarily maintained as simple as possible, in order to minimize the risk of bugs, as these could leave the host without connectivity.


# calico-vpp-agent

The Calico VPP agent is the process responsible for all the Calico-specific configuration in VPP. Its code lives in this directory: https://github.com/projectcalico/vpp-dataplane/tree/master/calico-vpp-agent

This agent is split in 4 main components, which interact with the k8s and Calico APIs to configure VPP. These components are the routing manager, the CNI server, the services manager and the policies manager.

## Routing manager

The Calico VPP agent embeds a GoBGP daemon, and dynamically updates its configuration (including peers, ASN, etc.) according to the Calico configuration. As the calico-vpp-node pod runs in the host network namespace, the BGP daemon uses the host's TCP stack, and sends and receives traffic through the host's interface `vpptap0`.

When routes are added or removed in BGP, the routing manager reflects the changes in VPP. The routes are installed differently depending on the Calico configuration. If the configuration requires the use of an IPIP or VXLAN tunnel, then the tunnel interface will be created on demand in VPP, and the route will be added through the tunnel. Otherwise, the route is simply added as-is in VPP.

## CNI server

This component implements a server that receives gRPC request from the Calico CNI (configured with a gRPC dataplane) through a unix socket mounted on the host.

When it receives an ADD request, the CNI server creates a tap interface in the container's namespace, and configures it with the IP address and routes chosen by Calico. The routes' next hop is an otherwise unused link-local address, both in IPv4 and in IPv6. A /32 or /128 route is added in VPP as well for the container address through the tap.

When it receives a DEL request, the CNI servers cleans up the tap from VPP and from the container's namespace. 

## Services manager

This component is the equivalent of kube-proxy for VPP, i.e. it configures NAT load-balancing rules to implement kubernetes services in VPP. It watches the k8s Services and Endpoints APIs, and updates the VPP configuration on each change. Service load balancing is implemented with a Calico-specific DNAT plugin in VPP.

## Policies manager

This component is currently being implemented. It uses the dataplane API of felix (Calico's policy agent) to configure ACL rules in VPP that implement Calico policies.