If you're encountering issues with Calico-VPP, feel free to reach out to us either on the [#vpp channel](https://calicousers.slack.com/archives/C017220EXU1) on the Calico slack, or by opening a new issue on this repository.

## Getting logs

To get logs / shells on a running calico-vpp cluster, you can use the wrapper [vppdev.sh](https://github.com/projectcalico/vpp-dataplane/blob/master/test/scripts/vppdev.sh)

````bash
./vppdev.sh log node myk8node1                      # This prints the logs for the vpp-calico-agent, programming serviceIPs, BGP, ... in VPP
./vppdev.sh log vpp myk8node1                       # This prints the VPP logs
kubectl -n kube-system logs calico-vpp-node-abba123 # This gives you calico logs
````

## Accessing VPP cli

To enter a given node's VPP cli use :
````bash
./vppdev.sh vppctl myk8node1
````

You can read [the CLI reference](https://fd.io/docs/vpp/master/reference/cmdreference/index.html)

Or [how to do packet tracing](https://fd.io/docs/vpp/master/usecases/contiv/vpp_packet_tracing_k8s)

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
      volumeMounts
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