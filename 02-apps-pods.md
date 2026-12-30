# 02: Apps and pods

## Create an app

```bash
# From an image: creates a Deployment and a Service
oc new-app --name=web --image=registry.access.redhat.com/ubi9/httpd-24 -n dev

# Preview it first
oc new-app --name=web --image=registry.access.redhat.com/ubi9/httpd-24 -n dev --dry-run -o yaml
```

`new-app` doesn't make the app public. For that, add a [route](05-routes-networking.md).

## List and inspect

```bash
oc get pods -n dev
oc get pods -n dev -o wide               # adds IP and node
oc get all -n dev                        # leaves out ConfigMaps, Secrets and PVCs
oc describe pod <pod> -n dev             # state, exit code, probes, events
```

## Logs

```bash
oc logs <pod> -n dev
oc logs deployment/web -n dev -f         # follow
oc logs <pod> -n dev --previous          # the container that crashed
oc logs <pod> -n dev -c <container>      # one container
oc logs <pod> -n dev --tail=50 --since=10m
```

## Get inside

```bash
oc rsh -n dev <pod>                      # open a shell
oc rsh -n dev deployment/web             # a shell in one of its pods
oc exec <pod> -n dev -- env              # run one command
```

## Copy files

```bash
oc cp dev/<pod>:/tmp/report.txt ./report.txt
oc rsync ./site/ <pod>:/tmp/site -n dev
```

## Debug a pod that keeps crashing

```bash
oc debug deployment/web -n dev           # a copy of the pod, with a shell instead of the app
```

`oc debug` ignores the app's start command and probes, so the copy stays up while you look around.

[Back to topics](README.md#topics)
