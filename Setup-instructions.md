# Step 0 : provision a Kubernetes cluster

If you already have a new Kubernetes cluster available for testing, ensure the following on all nodes:
- At least 1024 2MB hugepages are available (`sysctl -w vm.nr_hugepages=1024`)
- The uio_pci_generic kernel module is loaded (`modprobe uio_pci_generic`)
- Swap is disabled (`swapoff -a`)

You can then skip to the CNI installation.

Otherwise, follow these steps to create a 3-VM (1 master, 2 minions) Kubernetes cluster on a machine.

## Requirements
- Hardware requirements: 16 CPU, 64GB RAM, 100GB disk
- Software requirements: vagrant (2.2+), virtualbox (6.0), openssl, make, git, kubectl

## Cluster setup
Start by downloading a kubeadm wrapper that will allow us to quicly setup a cluster:
```
git clone --branch calicovpp/3.9.1 https://github.com/calico-vpp/k8s-vagrant-multi-node.git calicovpp-test-cluster
cd calicovpp-test-cluster
```

Then load the cluster configuration from calicovpp.env, and start the cluster. This can take several minutes as the nodes are provisioned and configured.

Note: by default, the VMs are configured to use 8.8.8.8 as DNS server. If this server is unreachable in your environment, edit the `DNS_SERVER` variable in `calicovpp.env` before running the following commands. You can only configure one server at this time.
```
source calicovpp.env
make up
```
Check that your cluster is up and running:
```
kubectl get nodes
```
You should see the master and two nodes. They will have the status `NotReady` as the CNI hasn't been configured yet.

You can run `make help` to see additional management commands for the cluster.

# Step 1 : Calico-VPP CNI installation

Start by getting the Calico-VPP YAML file:
```
wget https://raw.githubusercontent.com/projectcalico/vpp-dataplane/release/v0.6.0/etc/k8s/calico-vpp.yaml
```

Two things need to be configured in the ConfigMap that is defined at the top of this file:
- The physical interface that VPP will use: `vpp_dataplane_interface`. This needs to be the name of a configured Linux interface. VPP will replicate the configuration of this interface, including addresses and routes. 
- The Kubernetes service CIDR: `service_prefix`. You can retrieve it by running:
```kubectl cluster-info dump | grep -m 1 service-cluster-ip-range```

You can additionally customize the IP range for the default Calico IPv4 pool, `default_ipv4_pool_cidr`.

The default values are correct for the vagrant test cluster, so you do not need to change anything if you followed the instructions above to create the Kubernetes cluster.

Then apply the YAML file:
```
kubectl apply -f calico-vpp.yaml
```


# Step 2 : Testing

You can now create pods on this kubernetes cluster, just as you would on any cluster. Pod interfaces will be tap interfaces provided by VPP.


# Known limitations

This initial release has a number of limitations:
- Calico policies are not yet implemented
- VXLAN encapsulation and the NAT-Outgoing feature are not yet supported. All Calico IP Pools must have `vxlanMode` set to `Never`, and `natOutgoing` set to `false`


