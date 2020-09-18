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