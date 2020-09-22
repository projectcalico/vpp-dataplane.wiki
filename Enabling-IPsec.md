## Prerequisites

When enabled, the IPsec encryption provided by the VPP dataplane works by encrypting all the data that is encapsulated in IPIP tunnels. As a result, the first thing you should do to enable IPsec is to enable IPIP on the Calico IP Pools where you want to encrypt traffic. IPIP is enabled by default, so unless you manually changed it you won't need to do anything.

Secondly, you need to create a Kubernetes secret that contains the PSK used for the IKEv2 exchange between the nodes. You can use this command to create a random PSK. It will generate a unique random key. You may also replace the part after `psk=` with a key of your choice.
```
kubectl -n kube-system create secret generic calicovpp-ipsec-secret \
   --from-literal=psk="$(dd if=/dev/urandom bs=1 count=36 2>/dev/null | base64)"
```

## Configuring calico vpp

Finally, you need to configure the calico-node pod to enable IPsec. If you used a kustomization to deploy Calico-vpp, you can simply 
````bash
kubectl kustomize ./yaml/overlays/ipsec | kubectl apply -f -
````

Otherwise, you can manually apply the contents of this file to the calico-node container using kubectl:
```
kubectl -n kube-system edit daemonset calico-vpp-node
```

## Verifying encryption

At this point, all the communications between containers in IP Pools where IPIP is enabled will be encrypted with IPsec. In order to verify that this is the case, you can open a VPP debug CLI session to check the configuration with [vppdev.sh](https://github.com/projectcalico/vpp-dataplane)
```
./vppdev.sh vppctl myk8node1
```
Then at the `vpp#` prompt, you can run the following commands:
- `show ikev2 profile` will list the configured IKEv2 profiles, one per node in your cluster.
- `show ipsec sa` will list the establish IPsec SA, two per node in your cluster.
- `show interface` will list all the interfaces configured in VPP. The ipip interfaces should be up.

You can also capture the traffic flowing between the nodes to verify that it is encrypted. [More info here](https://github.com/projectcalico/vpp-dataplane/wiki/Debugging)