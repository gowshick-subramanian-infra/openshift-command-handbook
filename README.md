<p align="center">
  <img src="assets/intro.svg" alt="Terminal listing the topics in this repo, from login and projects to shortcuts and cleanup" width="860">
</p>

# OpenShift commands, topic by topic

Everyday `oc` commands for OpenShift 4.x, grouped by the job you're doing. Each page is short, and every command can be copied as it is.

## Topics

| # | Topic | What's inside |
|---|---|---|
| 01 | [Login and projects](01-login-projects.md) | Log in, switch cluster, create projects |
| 02 | [Apps and pods](02-apps-pods.md) | Create apps, logs, shell, copy files, debug |
| 03 | [Deployments and rollbacks](03-deployments.md) | Scale, update, roll back, probes, resources |
| 04 | [Builds and image streams](04-builds-images.md) | Build from source, import and tag images |
| 05 | [Routes and networking](05-routes-networking.md) | Expose apps, TLS routes, network policies |
| 06 | [ConfigMaps and Secrets](06-configmaps-secrets.md) | Create, use in an app, read |
| 07 | [Storage](07-storage.md) | PV, PVC, StorageClass, adding a volume |
| 08 | [Users, RBAC and SCC](08-users-rbac-scc.md) | Give access, check access, security constraints |
| 09 | [Nodes and machines](09-nodes-machines.md) | Drain, node logs, machine config pools, CSRs |
| 10 | [Operators](10-operators.md) | Cluster operators and installed operators |
| 11 | [Health and upgrades](11-health-upgrades.md) | Check the cluster, back up etcd, upgrade |
| 12 | [Troubleshooting](12-troubleshooting.md) | First checks, common errors, must-gather |
| 13 | [Shortcuts and cleanup](13-shortcuts-cleanup.md) | Filter, short names, delete safely |

## How to read the commands

- The examples use an app called `web` in a project called `dev`.
- Replace anything in `<angle brackets>` with your own value.
- **Admin** next to a heading means you need cluster administrator rights.
- `kubectl` commands also work on OpenShift. `oc` adds projects, routes, builds, logins and admin tools.

## Check before you change anything

```bash
oc whoami --show-server
oc project
```

Many mistakes are the right command on the wrong cluster.

## Related

- [kubernetes-command-handbook](https://github.com/gowshick-subramanian-infra/kubernetes-command-handbook): the same idea for plain Kubernetes
- [openshift-lab-notes](https://github.com/gowshick-subramanian-infra/openshift-lab-notes): OpenShift lab notes
- [OpenShift documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/)

These are personal notes. They aren't official Red Hat documentation, and Red Hat hasn't reviewed them.
