If you're encountering issues with Calico-VPP, feel free to reach out to us either on the [#vpp channel](https://calicousers.slack.com/archives/C017220EXU1) on the Calico slack, or by opening a new issue on this repository.

## Installing calivppctl

`calivppctl` is a helper bash script shipped alongside vpp container images. It can be installed to your host with the following methods, and helps collecting logs and debugging a running cluster with CalicoVPP installed.

* With curl 
````bash
curl https://raw.githubusercontent.com/projectcalico/vpp-dataplane/master/test/scripts/vppdev.sh \
  | sudo tee /usr/bin/calivppctl
sudo chmod +x /usr/bin/calivppctl
````
* With docker (and a cluster with calico-vpp runnning)
````bash
vppcontainer=$(docker ps | grep vpp_calico-vpp | awk '{ print $1 }')
sudo docker cp ${vppcontainer}:/usr/bin/calivppctl /usr/bin/calivppctl
````
* With kubectl (and a cluster with calico-vpp runnning)
````bash
vpppod=$(kubectl -n kube-system get pods -o wide | grep calico-vpp-node- | awk '{ print $1 }' | head -1)
kubectl -n kube-system exec -it ${vpppod} -c vpp -- cat /usr/bin/calivppctl | sudo tee /usr/bin/calivppctl > /dev/null
sudo chmod +x /usr/bin/calivppctl
````


## Troubleshooting

### Kubernetes Cluster

First you need to make sure Kubernetes is up and running. 
- `sudo service kubelet status` should give you a first hint. 
- Issues should be reported in `sudo journalctl -u kubelet -r -n200`

⚠️ Kubernetes does not run with swap on

### Starting calico-vpp Daemon set

Once the cluster is correctly started, the next issue can come from the Daemonset configuration. 
Best is to start by inspecting the pods : are they running correctly ?
Usually configuration issues (available hugepages, memory, ...) will be reported here
````bash
kubectl -n kube-system describe pod/calico-vpp-node-XXXX
````

⚠️ If at this point you don't have enough hugepages, you'll have to restart kubelet
after allocating them for taking it into account (a.k.a `sudo service kubelet restart`)

### Having VPP up and running

Once the pods don't report any issue, the pods should have started. There are two
containers for each node : VPP that starts the vpp process and setups connectivity,
and the agent handling serviceIPs, BGP, ...

First check VPP is running correctly. If the connectivity configuration, interface naming
is not correct, this will be reported here. Once this is running, you should be able to ping your other nodes through VPP.
````bash
# Print VPP's log : basic connectivity and NIC configuration
calivppctl log -vpp myk8node1
````

Then you can check for any issues reported by the Agent (e.g. BGP listen issue
if the port is already taken, or missing configuration pieces). If this doesn't 
show any errors, you should be able to `nslookup kubernetes.default` from pods.
````bash
# Print the logs for the CalicoVPP Agent, programming serviceIPs, BGP, ...
calivppctl log -agent myk8node1
````

If all this doesn't play well you can always use the export to generate an export.tar.gz
bundle and ask for help on the [#vpp channel](https://calicousers.slack.com/archives/C017220EXU1)
````bash
calivppctl export
````

## Accessing VPP cli

For further debugging, tracing packets and inspecting VPP's internals, you can 
get a vpp shell using the following
````bash
calivppctl vppctl myk8node1
````

### Listing interfaces and basics

To list existing interfaces and basic counters use
````bash
show int
show int addr
````
To get more insights on the main interface (e.g. if you're using dpdk) you can check
for errors & drops in
````bash
show hardware-interfaces
````
Other places to look for errors 
````bash
show log       # VPP startup log
show err       # Prints out packet counters (not always actual errors, but includes drops)
show buffers   # You should have non zero free buffers, otherwise traffic won't flow
````

Finally you can start tracing packets (but it's not exactly tcpdump 😨)
This should show you what happened to packets coming from containers (`tun` interfaces)
````bash
trace add virtio-input 20
show trace
clear trace    # if you want to trace something else
````

To capture packets form the PHY you can use the same cli but with a different source node
a.k.a `dpdk-input` `af-packet-input` `af_xdp-input` `avf-input` instead of `virtio-input`.
`show run` should give you a hint of the `X-input` node you want to trace from.

If you want to dig more, you can read [the CLI reference](https://fd.io/docs/vpp/master/reference/cmdreference/index.html)
and [how to do packet tracing](https://fd.io/docs/vpp/master/usecases/contiv/vpp_packet_tracing_k8s)

## Crashs & coredumps

In order to instruct vpp to leave a coredump on crash, you can pass it the `CALICOVPP_CORE_PATTERN` environment variable
````yaml
kind: DaemonSet
apiVersion: apps/v1
metadata:
  name: calico-vpp-node

...

    - name: vpp
      env:
      - name: CALICOVPP_CORE_PATTERN
        value: "/home/hostuser/vppcore.%e.%p"
      volumeMounts:
      - name: userhome
        mountPath: /home/hostuser

...

volumes:
- name: userhome
  hostPath:
    path: ${SOME_DIRECTORY}
````

This will generate a `vppcore.vpp_main.12345` file in `${DIR}`

To explore it run

````bash
docker run -it --entrypoint=bash -v $DIR/vppcore.vpp_main.12345:/root/vppcore calicovpp/vpp:VERSION
# You should have a shell inside the vpp container
$ apt update && apt install -y gdb
$ gdb vpp ./vppcore
````