# 10: Operators (admin)

There are two kinds:

- **Cluster operators** run OpenShift itself. They come with the cluster.
- **Installed operators** are extras you add, such as logging or GitOps. The Operator Lifecycle Manager (OLM) looks after them.

## Cluster operators

```bash
oc get clusteroperators
oc describe clusteroperator <operator>
oc get clusteroperator <operator> -o jsonpath='{range .status.conditions[*]}{.type}{"="}{.status}{"  "}{.message}{"\n"}{end}'
```

| Column | Healthy value |
|---|---|
| AVAILABLE | True |
| PROGRESSING | False, or True for a while during a change |
| DEGRADED | False |

## Installed operators

```bash
oc get subscriptions.operators.coreos.com -A     # what's installed, and its channel
oc get csv -A                                    # versions and status
oc get installplans -A                           # updates, approved or waiting
oc get packagemanifests -n openshift-marketplace # what you can install
```

A **CSV** (ClusterServiceVersion) is one installed version of an operator. Its status should be `Succeeded`.

## Approve a waiting update

```bash
oc get installplan <installplan> -n <namespace> -o jsonpath='{.spec.clusterServiceVersionNames}'
oc patch installplan <installplan> -n <namespace> --type=merge -p '{"spec":{"approved":true}}'
```

Read which versions it installs before you approve it.

## An operator won't install

```bash
oc describe subscriptions.operators.coreos.com <subscription> -n <namespace>
oc get pods -n openshift-marketplace
oc logs -n openshift-operator-lifecycle-manager deployment/catalog-operator --tail=50
oc logs -n openshift-operator-lifecycle-manager deployment/olm-operator --tail=50
```

[Back to topics](README.md#topics)
