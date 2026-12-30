# 12: Troubleshooting

## Is it the app or the cluster?

```bash
oc get clusteroperators                  # any degraded?
oc get nodes                             # any NotReady?
oc get pods -A | grep -Ev 'Running|Completed'
```

Problems in many projects point to the cluster. Problems in one project point to the app.

## One app: first checks, in order

```bash
oc status -n dev --suggest                           # 1. overview, with hints
oc get pods -n dev -o wide                           # 2. what state is it in?
oc describe pod <pod> -n dev                         # 3. what do the events say?
oc logs <pod> -n dev --previous                      # 4. what did it say before it crashed?
oc get events -n dev --sort-by=.lastTimestamp        # 5. what else happened?
oc debug deployment/web -n dev                       # 6. look inside a copy
```

## Common errors

| Error | Usual cause | Look at |
|---|---|---|
| `CrashLoopBackOff` | The app starts and exits | `logs --previous`, exit code in `describe` |
| `CrashLoopBackOff` with "Permission denied" | The image expects root or a fixed user | [SCC](08-users-rbac-scc.md#security-context-constraints-scc) |
| "unable to validate against any security context constraint" | The pod asks for more than its SCC allows | Events on the ReplicaSet |
| `ImagePullBackOff` | Wrong image or tag, or no pull secret | Events in `describe` |
| `Pending` | No room, a taint, or an unbound PVC | Events in `describe` |
| `CreateContainerConfigError` | Missing ConfigMap or Secret | Events in `describe` |
| `OOMKilled` | Went over the memory limit | `oc adm top pod` |
| "Application is not available" | No ready pod behind the route | [Routes](05-routes-networking.md#check-a-route) |
| Node `NotReady` | Kubelet stopped, disk full, or network down | `oc describe node`, `oc adm node-logs` |
| Operator `DEGRADED` | Depends on the operator | `oc describe clusteroperator` |

## There are fewer pods than there should be

If the pod was never created, look at the ReplicaSet:

```bash
oc describe replicaset -n dev -l <label>
oc get resourcequota,limitrange -n dev
```

## Follow the traffic

```bash
oc get route web -n dev                                                # 1. right host?
oc get service web -n dev                                              # 2. right port?
oc get endpointslices -n dev -l kubernetes.io/service-name=web         # 3. any pods behind it?
oc get networkpolicy -n dev                                            # 4. anything blocking it?
oc get pods -n openshift-ingress                                       # 5. routers healthy? (admin)
```

## Who changed it?

```bash
oc get deployment web -n dev -o yaml --show-managed-fields | grep -E 'manager:|time:'
oc rollout history deployment/web -n dev
oc adm node-logs --role=master --path=kube-apiserver/audit.log | grep <name>     # admin
```

## Collect data for support (admin)

```bash
oc adm must-gather --dest-dir=./must-gather
oc adm inspect clusteroperator/<operator> --dest-dir=./inspect
oc adm inspect namespace/dev --dest-dir=./inspect
```

These files can contain host names, IP addresses and app logs. Send them only to your support case, and never put them in a public repo.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                       FROM PROBLEM TO CAUSE ON OPENSHIFT
================================================================================

[ 1. THE APP OR THE CLUSTER? ]
==============================
Purpose: Decide where to look.

  SOMEBODY REPORTS A PROBLEM
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Check the Cluster                                                         │
│    - oc get clusteroperators                                                 │
│    - oc get nodes                                                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Compare the Projects                                                      │
│      Many projects have it : look at the cluster                             │
│      One project has it    : look at the app. Go to section 2.               │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. ONE APP ]
==============
Purpose: Go from the overview to the details.

  THE CLUSTER IS HEALTHY
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Overview                                                                  │
│    - oc status -n dev --suggest                                              │
│    - oc get pods -n dev -o wide                                              │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Events and Logs                                                           │
│    - oc describe pod <pod> -n dev                                            │
│    - oc logs <pod> -n dev --previous                                         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. No Pod at All?                                                            │
│    - oc describe replicaset -n dev -l <label>                                │
│    - Usual reasons: a quota, or the SCC.                                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Pods Are Fine, but Users Can't Reach It?                                  │
│    - Check in this order: route, Service, endpoints, network policy.         │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. ASK FOR HELP ]
===================
Purpose: Collect data for a support case (admin).

  YOU CAN'T FIND THE CAUSE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Collect                                                                   │
│    - oc adm must-gather --dest-dir=./must-gather                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Keep It Private                                                           │
│    - It can contain host names, IP addresses and logs.                       │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

[Back to topics](README.md#topics)
