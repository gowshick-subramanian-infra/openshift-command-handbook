# 13: Shortcuts and cleanup

## Find and filter

```bash
oc get pods -A | grep web
oc get pods -n dev -l app=web --show-labels
oc get pods -A --field-selector=status.phase=Pending
oc get pods -A --sort-by='.status.containerStatuses[0].restartCount'
oc get pods -n dev -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
oc get pods -A -o custom-columns='PROJECT:.metadata.namespace,NAME:.metadata.name,NODE:.spec.nodeName'
```

## Help in the terminal

```bash
oc explain route.spec.tls
oc api-resources | grep openshift
oc <command> --help
```

## Tab completion

Add this to `~/.bashrc`:

```bash
source <(oc completion bash)
```

## Short names

| Short | Full | Short | Full |
|---|---|---|---|
| `po` | pods | `co` | clusteroperators |
| `deploy` | deployments | `mcp` | machineconfigpools |
| `svc` | services | `mc` | machineconfigs |
| `cm` | configmaps | `csv` | clusterserviceversions |
| `pvc` | persistentvolumeclaims | `ip` | installplans |
| `is` | imagestreams | `bc` | buildconfigs |

## Clean up

Deleting can't be undone. Check where you are, and what will match, first:

```bash
oc whoami --show-server
oc get all -n dev -l app=web                       # see what a label matches
oc delete deployment web -n dev --dry-run=client   # shows it, deletes nothing
```

```bash
oc delete pod <pod> -n dev                         # a Deployment will create a new one
oc delete route web -n dev
oc delete all -n dev -l app=web                    # leaves ConfigMaps, Secrets and PVCs
oc delete project dev                              # removes everything in the project
```

Never delete a project whose name starts with `openshift-` or `kube-`. The cluster needs them.

[Back to topics](README.md#topics)
