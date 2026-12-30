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

[Back to topics](README.md#topics)
