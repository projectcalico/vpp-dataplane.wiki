## Installing Calico-VPP on a kubernetes cluster

This page will point you to the best way of installing Calico-VPP.

If you want to try Calico-VPP and see how it works, we recommend using our [VM-based test setup](https://github.com/projectcalico/vpp-dataplane/wiki/Setup-instructions-:-VM-based-cluster) for the sake of simplicity. This requires an Ubuntu 18.04 or 20.04 host, and will give you a small 3-VM cluster with virtio interfaces that you can play with.

If you are using hosted kubernetes clusters in public clouds, we provide ready-to go configurations for the major cloud platforms:
* [Amazon EKS](https://github.com/projectcalico/vpp-dataplane/wiki/Setup-instructions-:-Amazon-EKS-cluster)
* Google GKE: coming soon!
* Azure AKS: coming soon!

If the above doesn't apply and you want to test on a specific cluster, then the simplest way to go is to use a DPDK-based cluster.
* [DPDK-based Cluster setup](https://github.com/projectcalico/vpp-dataplane/wiki/Setup-instructions-:-DPDK-based-cluster)

If you have a pre-existing Calico cluster, it is also possible to [migrate it to the VPP dataplane](https://github.com/projectcalico/vpp-dataplane/wiki/Migrating-an-existing-Calico-cluster-to-VPP).

## Testing

Once Calico-VPP is up and running, you should be able to create pods and services on this kubernetes cluster, just as you would on any cluster. VPP will handle all the container traffic. You can check that pods can reach each other, and that ServiceIPs are properly balanced across backend pods.

You can use standard Calico tools such as [calicoctl](https://docs.projectcalico.org/getting-started/clis/calicoctl/install) to configure and monitor your network.