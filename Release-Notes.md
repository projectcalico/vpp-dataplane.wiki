### Calico-VPP v0.18.1

* Fix issues when deploying on Kind
* Handle updates in the BGPConfiguration
* VPP bugfixes

### Calico-VPP v0.18.0

* Add tests: kind environment, simple VCL container, testpmd serviceIP
* Use per tap VRF for host traffic
* Support BGPPeering features
* Add hostPort/hostIP support in pods
* Add support for host policies
* Watch available buffers for interfaces
* Partial support for multi tx infra

### Calico-VPP v0.17.0
* Upgrade Calico to v3.20.2
* Add memif interface support for the pods
* Add support for exposing the VPP transport stack (host stack) in the pods
* Add prometheus exporter for pod network stats
* Add support for multiple interfaces in VPP
* Fix wireguard connectivity with node churn
* Enable compatibility with NSM
* Bind BGP listener to node address only (fixes a crash on nodes with IPv6 disabled)
* Fix packet drops with the af_packet driver and GRO

### Calico-VPP v0.16.0
* Upgrade Calico to v3.20.0
* Add kind support
* Support service-based policy rules
* Fix MTU configuration in VPP
* Fix chained buffers handling with RDMA interfaces
* Fix IPsec support in interrupt mode in AWS

### Calico-VPP v0.15.0
* Upgrade Calico to 3.19.1
* Support named ports in services
* Add RDMA and vmxnet3 drivers
* Use a launch template instead of a configuration container on EKS
* Add DPDK interrupt mode support for ENA on EKS
* Fix state reconciliation with VXLAN encapsulation
* Fixes for chained buffers with IPsec (IPsec now supports MTU > buffer size)

Known issues
* Chained buffers are not supported with RDMA interfaces. Ensure the MTU is smaller that the VPP buffer size (2048 bytes by default) when using RDMA interfaces (Mellanox CX series).
* IPsec is not supported with DPDK in interrupt mode on EKS

### Calico-VPP v0.14.0
* Tech-preview release for Calico 3.19.0
* Changed deployment model to a daemonset separate from calico-node
* Changed uplink connectivity to L2 and to reuse the original interface name for better compatibility with pre-existing network configuration systems.
* Add async crypto support for IPsec
* Upgrade gobgp to v2.25.0
* Improved MTU handling

### Calico-VPP v0.13.0
* Support for maglev load-balancing for services
* Checksum offloads fix
* Various bugfixes (ipsec, ping, interface deletion)

### Calico-VPP v0.12.1
* Add interrupt mode support for the DPDK driver
* Fixes for IPsec encryption
* Checksum offload fix for virtio interfaces
* Graceful recovery if the number of queues cannot be configured with af_xdp

### Calico-VPP v0.12.0
* Full calico policies support
* Support LoadBalancer / ExternalIP services
* Support externalTrafficPolicy=local for services
* Support MTU autodetection
* VPP: reduce CPU consumption
* Add IPv6 tests
* Fixes for AVF, af_packet and af_xdp drivers
* Support custom VXLan port

### Calico-VPP v0.11.1
* Update to calico v3.17.1
* Fix bug on link-local address configuration on vpptap0
* Fix vpp-manager crash on config generation failure
* Improve / cleanup YAML deployment manifest

### Calico-VPP v0.11.0
* Policies support
* Containerd compatibility

### Calico-VPP v0.10.0
* MTU configuration
* Wireguard support (inter-operable with calico linux/eBPF nodes)
* Updated yaml templates

### Calico-VPP v0.9.0
* Driver autodetection & unified integration
* Integrated support for VPP native AVF driver
* Calico Policies support alpha
* Usability improvements

### Calico-VPP v0.8.2
* State reconciliation : allow calico-vpp agent restart
* Added several performance tuning parameters

### Calico-VPP v0.8.1
* AF_XDP support
* ICMP translation support (natOutgoing, serviceIP errors)

### Calico-VPP v0.8.0
* VXLAN support
* tun (L3) interfaces for containers instead of tap (L2)
* Support for natOutgoing for services with backends outside of the cluster (required for EKS)
* Fix default route installation and restoration on the nodes
* Fix UDP packet punting to the nodes

### Calico-VPP v0.7.1
* Fix ipsec support in v6 and dualstack

### Calico-VPP v0.7.0
* Support for natOugoing v4 & v6
* Support of Dualstack clusters (also with ipip or ipsec between nodes)
* More configuration params: default routes, buffer tuning, etc..

### Calico-VPP v0.6.1
* Upgrade to Calico v3.15.1
* Support for virtio interfaces
* Smaller and simpler test setup (it can run on a laptop!)
* Kustomize-based configurations
* Automated end-to-end testing