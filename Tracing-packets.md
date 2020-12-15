If your traffic happens to be dropped between two of your pods, you can use VPP's trace to find out what is happening to it.

## Adding a trace / capturing traffic

First you need to connect to the VPPctl 
* [Install calicovppctl](https://github.com/projectcalico/vpp-dataplane/wiki/Debugging)
* Run `calicovppctl vppctl NODENAME`
* That will give you a shell inside VPP

### Traffic from a pod

The following snippet will allow you to capture all traffic coming from containers on a particular node, grep from a specific packet, 
and see what happened to it.
````bash
# Make sure that the trace buffer is clean in VPP
calicovppctl vppctl NODENAME trace clear
# Add a trace from the virtio-input input-node
calicovppctl vppctl NODENAME trace add virtio-input 500
# generate some traffic
calicovppctl vppctl NODENAME show trace max 500 > somefile
# Grep for your IPs
cat somefile | grep '1.2.3.4 -> 5.6.7.8' -A40 -B40
````

### Traffic from the phy

If you want to capture traffic coming from the physical NIC, you should use `trace add` but with a different source node a.k.a `dpdk-input` `af-packet-input` `af_xdp-input` `avf-input` instead of `virtio-input`. 

`show run` should give you a hint of the `X-input` node you want to trace from.

## Traffic received in the pods

In order to inspect traffic actually received by the pods if you have `tcpdump` installed in the pod and simply `tcpdump eth0` inside the pod.

### Tcpdump only available on the host

* provided that you have `tcpdump` installed on the host, you could use nsenter to attach to the pod's network namespace and use the host's `tcpdump` against the container's interface.

This works on docker as follows :
````bash
# Find the container ID you want to inspect
$ docker ps
CONTAINER ID        IMAGE                        COMMAND                CREATED              STATUS              PORTS               NAMES
4c01db0b339c        ubuntu:12.04                 bash                   17 seconds ago       Up 16 seconds       3300-3310/tcp       webapp

# Get the container PID out of it
$ docker inspect --format '{{ .State.Pid }}' 4c01db0b339c
12345

# Attach
$ sudo nsenter -t 12345 -n bash
````

### No tcpdump, but we have python !

Open an AF_PACKET socket in python with the following code
and run it attached to the running namespace as previously.
````python
#!/usr/bin/env python
from socket import *
from struct import unpack

IFNAME = "eth0"
N_PKT = 50

sock = socket(AF_PACKET, SOCK_DGRAM, 0x0800)
sock.bind((IFNAME, 0x0800))
for _ in range(N_PKT):
    data = sock.recvfrom(1500, 0)[0]
    src_addr = inet_ntop(AF_INET, data[12:16])
    dst_addr = inet_ntop(AF_INET, data[16:20])
    src_port, = unpack("!H", data[20:22])
    dst_port, = unpack("!H", data[22:24])
    data_len, = unpack("!H", data[24:26])
    cksum, = unpack("!H", data[26:28])

    print("%s:%d -> %s:%d len %d cs %d" % (src_addr, src_port, dst_addr, dst_port, data_len, cksum))
````

You can use `echo "the python blob" | sudo nsenter -t <thePID> -n python`

## Traffic to the k8s agent

As the kubelet agent runs directly on the host without a network namespace, pods talking to it (e.g. coredns resolvers) would go through a specific path. Packets destined to it will be caught by VPP's punt mechanism, and will be forwarded to the host through a tun interface called `vpptap0`.

To debug traffic within VPP, use the trace & check that traffic is correctly punted to a tun interface corresponding to `vpptap0` in linux.

On the host, simply use `tcpdump -ni vpptap0`

## Further documentation

If you want to dig more, you can read [the CLI reference](https://fd.io/docs/vpp/master/reference/cmdreference/index.html)
and [how to do packet tracing](https://fd.io/docs/vpp/master/usecases/contiv/vpp_packet_tracing_k8s)
