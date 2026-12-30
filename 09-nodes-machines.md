# 09: Nodes and machines (admin)

## Look at nodes

```bash
oc get nodes -o wide
oc describe node <node>                  # conditions, taints, what's running
oc adm top nodes                         # CPU and memory in use
oc get pods -A -o wide --field-selector=spec.nodeName=<node>
```

## Maintenance

```bash
oc adm cordon <node>                     # no new pods here
oc adm drain <node> --ignore-daemonsets --delete-emptydir-data
oc adm uncordon <node>                   # open it again
```

`drain` moves pods off the node, and `--delete-emptydir-data` deletes their temporary data. Drain one node at a time.

## Get into a node

You don't need SSH.

```bash
oc debug node/<node>
chroot /host                             # run this inside the debug pod
```

Then you can use `systemctl status kubelet`, `crictl ps` and `df -h`. Don't change files by hand: the Machine Config Operator manages them.

## Node logs

```bash
oc adm node-logs <node> -u kubelet --tail=50
oc adm node-logs <node> -u crio --tail=50
```

## Machine config pools

A **pool** is a group of nodes that share the same settings, such as `master` and `worker`.

```bash
oc get machineconfigpool                 # UPDATED, UPDATING, DEGRADED
oc describe machineconfigpool worker
oc get machineconfig
```

A new machine config usually restarts the nodes in the pool, one by one.

## Add or remove workers

This works where OpenShift creates its own machines, such as on AWS.

```bash
oc get machinesets -n openshift-machine-api
oc get machines -n openshift-machine-api
oc scale machineset <machineset> --replicas=3 -n openshift-machine-api
```

On ROSA, change machine pools with the `rosa` tool instead.

## A new node doesn't join

It may be waiting for its certificate to be approved:

```bash
oc get csr | grep Pending
oc describe csr <csr>                    # check it's really your node
oc adm certificate approve <csr>
```

Each node usually needs two approvals, one after the other.

[Back to topics](README.md#topics)
