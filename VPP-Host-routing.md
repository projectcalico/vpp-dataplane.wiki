The VPP-Host connection is a bit particular in the sense that the address of the physical interface is shared by both VPP and linux.
Let's say the physical interface (uplink interface on the schema below) is called `enp216s0f1` and configured with an `192.168.0.1/24` address.

This address is also often the one the api-server will be listening on, as the first address of the uplink (a.k.a main interface for the host)

![Network architecture](https://user-images.githubusercontent.com/3398628/108213969-e1c33380-712f-11eb-8786-32d817cf5ab8.png)

### When VPP starts : 
* It grabs the physical interface with the chosen driver, removing it from linux 
* Configures it in VPP with the same configuration (addresses, routes)

So issuing `show int addr` in VPP will give something like
````
vpp# sh int addr
avf-0/d8/a/0 (up):
  L3 192.168.0.1/24
````
* It creates a tun interface between VPP and the host. 
* It's called `vpptap0` in linux - a not so well chosen name as the interface type is `tun`
  * Also, as the interface is a L3 `tun` interface - without L2 - the `/24` address is translated into a `/32` and a `dev vpptap0` route

````bash
>> ip addr show vpptap0
172: vpptap0: <POINTOPOINT,MULTICAST,NOARP,UP,LOWER_UP> mtu 1440 qdisc mq state UNKNOWN group default qlen 500
    link/none
    inet 192.168.0.1/32 scope global vpptap0
       valid_lft forever preferred_lft forever

>> ip route
192.168.0.1/24 dev vpptap0
${POD_CIDR}/16 dev vpptap0
${SERVICE_CIDR}/16 dev vpptap0
...
````

* In VPP you will find it with the name `tun0`
  * It is configured unnumbered, as a child of the main physical interface `avf-0/d8/a/0`
````
vpp# sh int addr
tun0 (up):
  unnumbered, use avf-0/d8/a/0
  L3 192.168.0.1/24
````
* It is also registered as the default punt path
  * Meaning all traffic that doesn't have a fib entry (in `sh ip fib`) will be passed to this interface, so to the host
````bash
vpp# sh ip punt redirect
 rx local0 via:
   path-list:[21] locks:1 flags:no-uRPF, uPRF-list:17 len:1 itfs:[2, ]
    path:[27] pl-index:21 ip4 weight=1 pref=0 attached:  oper-flags:resolved,
       tun0
 forwarding
  [@1]: ipv4 via 0.0.0.0 tun0: mtu:9000 next:5
# For the v6 configuration, use
vpp# sh ip6 punt redirect
````

### Packet flow - incoming packet on the uplink

A packet destined to the host arrives on the uplink, let's say it has `src=192.168.0.2,dst=192.168.0.1`
* VPP receives it, sees that the destination address is the one configured on its interface
* As it doesn't have any forwarding info for the packet, it looks up the punt path, and sends it into `tun0`
* Linux receives it on `vpptap0` which is configured with `192.168.0.1/32` so processes it normally

The reply is now emitted by the host with `src=192.168.0.1,dst=192.168.0.2`
* Linux looks up the route for `192.168.0.0/24`, forwards it into `vpptap0`
* VPP receives it on the interface `tun0`
* It looks up `192.168.0.2` in the fib, finds the uplink interface (configured with `192.168.0.1/24`)
* The packet is sent back on the uplink

### Packet flow - pod talking to the api-server

Let's say the api server lives on `Node A`

If a pod on `Node B` wants to talk to the api-server on `Node A`, the packet flow will be the same as described above.
* In `Node B`, standard routing happens (`sh ip fib <someip>` will give details on this node)
* When reaching `Node A` we're in the same situation as previously


If a pod on `Node A` wants to talk to the api-server on `Node A`, let's say the packet is `src=10.0.0.1,dst=192.168.0.1` with `10.0.0.1` being the pod address. 
* Things happen exactly the same way as if the packet was coming from the uplink
* This time packets come into vpp through `tunN` corresponding to the pod interface

