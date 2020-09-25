## Installing Calico-VPP on a kubernetes cluster

This section describes various ways of testing Calico-VPP. If you want to try this CNI, we recommend using the VM-based setup for the sake of simplicity. If you already have your own cluster or want to test a specific hardware configuration, then a Baremetal setup would be best.

* [Baremetal Cluster setup](https://github.com/projectcalico/vpp-dataplane/wiki/Setup-instructions-:-baremetal-cluster)
* [VM-based Cluster setup](https://github.com/projectcalico/vpp-dataplane/wiki/Setup-instructions-:-VM-based-cluster)
* [Amazon EKS Cluster setup](https://github.com/projectcalico/vpp-dataplane/wiki/Setup-instructions-:-Amazon-EKS-cluster)
* [Existing Calico Cluster Migration](https://github.com/projectcalico/vpp-dataplane/wiki/Migrating-an-existing-Calico-cluster-to-VPP)


## Testing

You can now create pods and services on this kubernetes cluster, just as you would on any cluster. Pod interfaces will be tun interfaces provided by VPP.