# 03: Deployments and rollbacks

## Look and scale

```bash
oc get deployments -n dev
oc describe deployment web -n dev
oc scale deployment/web --replicas=3 -n dev
oc autoscale deployment/web --min=2 --max=5 --cpu=75% -n dev
```

On older versions of `oc`, the last option is `--cpu-percent=75`.

## Update

```bash
oc set image deployment/web <container>=<image>:<tag> -n dev
oc set env deployment/web LOG_LEVEL=debug -n dev
oc set env deployment/web --list -n dev
oc rollout status deployment/web -n dev
```

## Roll back

```bash
oc rollout history deployment/web -n dev
oc rollout undo deployment/web -n dev                    # previous version
oc rollout undo deployment/web --to-revision=1 -n dev
oc rollout restart deployment/web -n dev                 # new pods, same version
```

If the app is deployed through GitOps, roll back in Git. Otherwise the tool may put the broken version back.

## Requests, limits and probes

```bash
oc set resources deployment/web -n dev --requests=cpu=100m,memory=128Mi --limits=memory=256Mi
oc set probe deployment/web -n dev --readiness --get-url=http://:8080/ --period-seconds=10
oc set probe deployment/web -n dev --liveness --get-url=http://:8080/ --initial-delay-seconds=30
```

The **readiness** probe decides when a pod gets traffic. The **liveness** probe restarts it.

## Work with YAML

```bash
oc create deployment web --image=<image>:<tag> -n dev --dry-run=client -o yaml > web.yaml
oc diff -f web.yaml                      # what would change?
oc apply -f web.yaml
oc get deployment web -n dev -o yaml     # what's running now
```

## Older apps

`DeploymentConfig` is deprecated since OpenShift 4.14. Use a Deployment for new apps.

```bash
oc get deploymentconfigs -A              # find the ones that are left
```

[Back to topics](README.md#topics)
