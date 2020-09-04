### Calico-VPP v0.8.0
* natOutgoing fixes for EKS
* Default route fixes for EKS
* VXLAN support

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