# 07: Storage

- **PersistentVolume (PV):** the actual disk.
- **PersistentVolumeClaim (PVC):** an app's request for a disk.
- **StorageClass:** how new disks get made.

## List and inspect

```bash
oc get storageclass                      # the default one is marked
oc get pvc -n dev
oc get pv
oc describe pvc <pvc> -n dev             # the events say why it's Pending
```

## Give an app a disk

```bash
# Creates the claim and mounts it
oc set volume deployment/web -n dev --add --name=data --type=pvc --claim-name=web-data --claim-size=5Gi --mount-path=/data

oc set volume deployment/web -n dev      # list the app's volumes
```

## How full is it?

```bash
oc exec deployment/web -n dev -- df -h /data
```

## Make it bigger

Works only if the StorageClass allows expansion. A claim can't be made smaller.

```bash
oc get storageclass <storageclass> -o jsonpath='{.allowVolumeExpansion}'
oc patch pvc web-data -n dev -p '{"spec":{"resources":{"requests":{"storage":"10Gi"}}}}'
```

## Common problems

| What you see | Usual reason |
|---|---|
| PVC `Pending`, "waiting for first consumer" | Normal. It binds when a pod uses it |
| PVC `Pending`, StorageClass not found | Wrong class name, or no default class |
| "Multi-Attach error" | The disk is still attached to another node |
| "Permission denied" when writing | The image expects a fixed user. See [SCC](08-users-rbac-scc.md#security-context-constraints-scc) |

Deleting a PVC can delete its data. Check the reclaim policy in `oc get pv` first.

[Back to topics](README.md#topics)
