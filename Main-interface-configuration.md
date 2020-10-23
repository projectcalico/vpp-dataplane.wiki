You can choose different ways to consume the node's main interface, for the sake of performance and/or simplicity. Here are the main supported configurations.

* `DPDK` the interface is removed from linux and consumed with the dpdk library. Performance and support are good, but setup can be hard 
* `AF_PACKET` the interface stays in linux which passes packets to VPP. Performance is low, but it works out of the box with any interface
* `AF_XDP` packets are passed via eBPF. This requires a `>=5.4` kernel, but works out of the box with good performance
* `native drivers` bring better performance than `DPDK` but are also quite complex to setup

## Using DPDK

This is the default setup, in the config yaml the `calico-config` ConfigMap looks like this :

````yaml
vpp_config_template: |-
    unix {
      nodaemon
      full-coredump
      cli-listen /var/run/vpp/cli.sock
    }
    api-trace { on }
    cpu {
        main-core 1
        workers 0
    }
    socksvr {
        socket-name /var/run/vpp/vpp-api.sock
    }
    dpdk {
      dev __PCI_DEVICE_ID__ { num-rx-queues 1  num-tx-queues 1 }
    }
    plugins {
        plugin default { enable }
        plugin calico_plugin.so { enable }
    }
````

## Using AF_PACKET

In order to use AF_PACKET in the deployment, you should remove the `dpdk { ... }` section in `vpp_config_template` and update the `plugins { ... }` definitions as follows.

````yaml
vpp_config_template: |-
    ...
    # removed dpdk { ... }
    ...
    plugins {
        plugin default { enable }
        plugin calico_plugin.so { enable }
        plugin dpdk_plugin.so { disable }
    }
````

You should also pass `CALICOVPP_NATIVE_DRIVER = af_packet` to the `vpp` container
````yaml
kind: DaemonSet
apiVersion: apps/v1
metadata:
  name: calico-vpp-node
  namespace: kube-system
spec:
  template:
    spec:
      containers:
        - name: vpp
          env:
            - name: CALICOVPP_NATIVE_DRIVER
              value: "af_packet"
````

With kustomize use `kubectl kustomize ./yaml/overlays/af-packet | kubectl apply -f -`

## Using AF_XDP

⚠️ Ensure your kernel is at least `5.4` with `uname -r`

In order to use AF_XDP in the deployment, you should remove the `dpdk { ... }` section in `vpp_config_template` and update the `plugins { ... }` definitions as follows.

````yaml
vpp_config_template: |-
    ...
    # removed dpdk { ... }
    ...
    plugins {
        plugin default { enable }
        plugin calico_plugin.so { enable }
        plugin dpdk_plugin.so { disable }
    }
````

* You should also pass `CALICOVPP_NATIVE_DRIVER = af_xdp` to the `vpp` container. 
* Optionally `CALICOVPP_RX_QUEUES` controls the number of queues used, `CALICOVPP_RING_SIZE` their size.
* `CALICOVPP_RX_MODE` controls whether we busy-poll the interface (`polling`), only use interrupts to wake us up (`interrupt`) or switch between both depending on the load (`adaptive`)
* Finally `FELIX_XDPENABLED` should be set to `false` otherwise felix will periodically cleanup our state
````yaml
kind: DaemonSet
apiVersion: apps/v1
metadata:
  name: calico-vpp-node
  namespace: kube-system
spec:
  template:
    spec:
      containers:
        - name: vpp
          env:
            - name: CALICOVPP_NATIVE_DRIVER
              value: "af_xdp"
            - name: CALICOVPP_RING_SIZE
              value: "1024"
            - name: CALICOVPP_RX_QUEUES
              value: "1"
            - name: CALICOVPP_RX_MODE
              value: "polling"
        - name: calico-node
          env:
            - name: FELIX_XDPENABLED
              value: "false"
````

With kustomize use `kubectl kustomize ./yaml/overlays/af-xdp | kubectl apply -f -`

## Using native drivers

We'll take the example of the AVF driver for this, but any vpp driver can be used.

Same as before, you should remove the `dpdk { ... }` section in `vpp_config_template` and update the `plugins { ... }` definitions as follows. And also add a `exec /etc/vpp/startup.exec` entry in `unix { .. }`

````yaml
vpp_config_template: |-
    unix {
      nodaemon
      full-coredump
      log /var/run/vpp/vpp.log
      cli-listen /var/run/vpp/cli.sock
      exec /etc/vpp/startup.exec
    }
    ...
    # removed dpdk { ... }
    ...
    plugins {
        plugin default { enable }
        plugin calico_plugin.so { enable }
        plugin dpdk_plugin.so { disable }
    }
````
Then pass a `CALICOVPP_CONFIG_EXEC_TEMPLATE` variable to pass the interface creation cli.
````yaml
kind: DaemonSet
apiVersion: apps/v1
metadata:
  name: calico-vpp-node
  namespace: kube-system
spec:
  template:
    spec:
      containers:
        - name: vpp
          env:
            - name: CALICOVPP_CONFIG_EXEC_TEMPLATE
              value: "create interface avf 0000:ab:cd.1 num-rx-queues 1"
````

In the specific case of the AVF driver, the PCI id must belong to a VF that can be created with the `avf.sh` [script](https://github.com/projectcalico/vpp-dataplane/blob/master/test/baremetal/utils/avf.sh)
