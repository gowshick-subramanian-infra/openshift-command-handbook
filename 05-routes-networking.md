# 05: Routes and networking

A **route** gives a Service an address people can reach from outside the cluster.

## Create a route

```bash
oc expose service web -n dev                                         # plain HTTP
oc create route edge web-secure --service=web -n dev                 # HTTPS
oc create route edge web-redirect --service=web --insecure-policy=Redirect -n dev
```

| TLS type | Where the encryption ends |
|---|---|
| `edge` | At the router. Traffic to the pod is plain HTTP |
| `reencrypt` | At the router, then encrypted again to the pod |
| `passthrough` | At the pod. The router doesn't open it |

## Check a route

```bash
oc get routes -n dev
oc describe route web -n dev
oc get route web -n dev -o jsonpath='{.spec.host}'
curl -I http://<route-host>
```

**"Application is not available"** comes from the router, not your app. It usually means no ready pod is behind the Service:

```bash
oc get endpointslices -n dev -l kubernetes.io/service-name=web
```

## Services

```bash
oc get services -n dev
oc describe service web -n dev
oc port-forward service/web 8080:8080 -n dev     # test without a route
```

## Network policies

```bash
oc get networkpolicy -n dev
oc describe networkpolicy <policy> -n dev
```

If a policy blocks all incoming traffic, routes stop working too. The policy must allow the ingress routers.

## The routers (admin)

```bash
oc get pods -n openshift-ingress -o wide
oc get ingresscontroller -n openshift-ingress-operator
oc logs -n openshift-ingress deployment/router-default --tail=50
```

## DNS (admin)

```bash
oc get pods -n openshift-dns -o wide
oc get clusteroperator dns
```

[Back to topics](README.md#topics)
