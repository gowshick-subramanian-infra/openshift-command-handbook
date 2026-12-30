# 08: Users, RBAC and SCC

## Who exists? (admin)

```bash
oc get users
oc get groups
oc get identity                          # how each user logs in
```

## Give access to a project

| Role | Can do |
|---|---|
| `view` | Look at most things, but not Secrets |
| `edit` | Change apps, but not permissions |
| `admin` | Everything in the project, including permissions |

```bash
oc adm policy add-role-to-user view <user> -n dev
oc adm policy add-role-to-group edit <group> -n dev
oc adm policy remove-role-from-user view <user> -n dev
oc get rolebindings -n dev -o wide
```

## Check access

```bash
oc auth can-i create deployments -n dev
oc auth can-i --list -n dev
oc auth can-i delete pods -n dev --as=<user>
oc adm policy who-can delete pods -n dev
```

`who-can` is the quickest way to answer "who could have deleted this?"

## Groups (admin)

```bash
oc adm groups new developers
oc adm groups add-users developers <user>
```

Give roles to groups, not to single people. It's easier to review.

## Security Context Constraints (SCC)

An SCC decides what a pod may do on the node, such as run as root. By default, OpenShift runs each project's pods with a random, non-root user ID.

```bash
oc get scc
oc describe scc restricted-v2

# Which SCC did this pod get?
oc get pod <pod> -n dev -o jsonpath='{.metadata.annotations.openshift\.io/scc}'

# Which SCC would this app need?
oc adm policy scc-subject-review -f web.yaml -n dev
```

**An image fails because it wants to run as a fixed user?** The better fix is an image that works with any user ID. If you can't change it, give the SCC to a separate service account, never to `default`:

```bash
oc create serviceaccount legacy-app -n dev
oc adm policy add-scc-to-user anyuid -z legacy-app -n dev
oc set serviceaccount deployment/web legacy-app -n dev
```

Avoid `privileged`. It gives the pod almost full control of the node.

[Back to topics](README.md#topics)
