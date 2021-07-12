Welcome to the Calico VPP dataplane wiki! This wiki documents the integration of VPP, a fast userspace networking stack, as a dataplane for Calico.

***

Note: Since the VPP dataplane for Calico moved to tech preview status, the user documentation is included in the [Calico docs](https://docs.projectcalico.org/getting-started/kubernetes/vpp/getting-started).

This wiki mostly contains VPP-specific [release notes](https://github.com/projectcalico/vpp-dataplane/wiki/Release-Notes), developer documentation and documentation for features that are not yet considered stable.

***

## Integration goals

The main goal of this integration is to accelerate the networking of k8s clusters that use Calico thanks to [FD.io VPP](https://fd.io/docs/vpp/master/). Nodes running the VPP dataplane will provide faster networking to their pods, without requiring any changes to the applications running in the pods. 

This integration aims to be as transparent as possible. In particular, the VPP dataplane does not have any additional requirements compared to regular Calico. All the networking configuration, including traffic encapsulation, IP Pools, BGP Configuration, etc. is done through regular Calico means. As a result, this wiki will only describe the VPP-specific elements.

VPP-enabled nodes are entirely compatible with regular Calico nodes - meaning that it will be possible to have a cluster with some VPP-enabled nodes and some regular nodes. This makes it easy to migrate a cluster from Linux or eBPF Calico networking to VPP-accelerated networking.

In addition to that, the VPP Dataplane provides some additional features that are not available in Calico. For instance, we currently support very fast container traffic encryption with IPsec. Network intensive applications will also be able to require `memif` packet interfaces for optimized user-space networking.

Finally, our goal is to make the deployment of Calico-VPP as simple as applying a YAML file through kubectl.

## Setup instructions

Interested in trying out Calico-VPP? 

* Please see our [Getting started page](https://docs.projectcalico.org/getting-started/kubernetes/vpp/getting-started) for instructions on how to set it up on a cluster.
* If you have questions, feel free to reach out in the [#vpp channel in the Calico Slack](https://calicousers.slack.com/archives/C017220EXU1)

## Software Architecture

For more technical details about the Calico-VPP integration, see this [dedicated page](https://docs.projectcalico.org/reference/vpp/technical-details).

## Resources

Additional resources about this project are listed on [this page](https://github.com/projectcalico/vpp-dataplane/wiki/Resources).

## Known limitations

The current alpha release has a number of limitations:
- Host Endpoint policies are not yet implemented
- Dual stack is supported, but without cross family translations (a.k.a NAT46 or NAT64)

