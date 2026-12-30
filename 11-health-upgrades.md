# 11: Health and upgrades (admin)

## Five-minute health check

```bash
oc get clusterversion                    # 1. version, and any upgrade running
oc get clusteroperators                  # 2. all available, none degraded
oc get nodes                             # 3. all Ready
oc get machineconfigpool                 # 4. all updated, none degraded
oc get pods -A | grep -Ev 'Running|Completed'    # 5. pods with a problem
```

Then look at firing alerts in the web console, under **Observe > Alerting**.

## Before an upgrade

- [ ] The health check above is clean
- [ ] You've read the release notes
- [ ] No app uses an API the new version removes
- [ ] Installed operators support the new version
- [ ] PodDisruptionBudgets won't block node drains
- [ ] You have a fresh etcd backup

```bash
# APIs that will be removed, and how often they're used
oc get apirequestcounts -o jsonpath='{range .items[?(@.status.removedInRelease!="")]}{.status.removedInRelease}{"\t"}{.status.requestCount}{"\t"}{.metadata.name}{"\n"}{end}'

# ALLOWED DISRUPTIONS of 0 blocks a node drain
oc get pdb -A
```

## Back up etcd

```bash
oc debug --as-root node/<control-plane-node> -- chroot /host /usr/local/bin/cluster-backup.sh /home/core/assets/backup
```

Copy the backup off the node. It contains the cluster's Secrets, so store it safely.

## Upgrade

```bash
oc adm upgrade                           # current version, channel and available updates
oc adm upgrade channel stable-4.<minor>  # change channel
oc adm upgrade --to=<version>            # start
```

Use only a version that `oc adm upgrade` offers. Don't use `--force`, because it skips the safety checks. **You can't go back to the old version afterwards.**

On ROSA, upgrades are scheduled with the `rosa` tool or the web console.

## Watch it

```bash
oc get clusterversion --watch
oc get clusteroperators
oc get machineconfigpool
oc get nodes
```

The cluster operators update first. Then the nodes restart, one at a time in each pool by default.

## It looks stuck

```bash
oc describe clusterversion version
oc get clusteroperators | grep -v 'True.*False.*False'
oc describe machineconfigpool worker
oc get pdb -A
```

| Stuck on | Common reason |
|---|---|
| An operator | It's degraded. Read its conditions and logs |
| A worker node | A PodDisruptionBudget blocks the drain |
| A pool | It's paused, or one node is degraded |

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                           OPENSHIFT CLUSTER UPGRADE
================================================================================

[ 1. BEFORE ]
=============
Purpose: Start only from a healthy cluster.

  AN UPDATE IS PLANNED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Health Check                                                              │
│    - Cluster operators, nodes and machine config pools are all fine.         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Will Anything Block It?                                                   │
│    - Removed APIs:  oc get apirequestcounts                                  │
│    - Node drains:   oc get pdb -A                                            │
│    - Do the installed operators support the new version?                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Back Up etcd                                                              │
│    - Run cluster-backup.sh, and copy the backup off the node.                │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. DURING ]
=============
Purpose: Start the update, then watch it in this order.

  EVERYTHING IS READY
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Start                                                                     │
│    - oc adm upgrade                                                          │
│    - oc adm upgrade --to=<version>                                           │
│    - Use only a version it offers. Don't use --force.                        │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Cluster Operators Update                                                  │
│    - oc get clusteroperators                                                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Nodes Restart                                                             │
│    - oc get machineconfigpool                                                │
│    - One at a time in each pool, by default.                                 │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. IF IT LOOKS STUCK ]
========================
Purpose: Find what it's waiting for.

  NO PROGRESS FOR A LONG TIME
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Read the Message                                                          │
│    - oc describe clusterversion version                                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. What Is It Waiting For?                                                   │
│      An operator : it's degraded. Read its conditions and logs               │
│      A worker    : a PodDisruptionBudget blocks the drain                    │
│      A pool      : it's paused, or one node is degraded                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. You Can't Go Back                                                         │
│    - There's no way back to the old version. Repair it, or open a support    │
│      case.                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

[Back to topics](README.md#topics)
