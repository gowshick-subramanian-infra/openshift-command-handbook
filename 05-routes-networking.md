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
oc describe service web -n dev           # Endpoints is empty if no pod is ready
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

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                          FROM THE BROWSER TO THE POD
================================================================================

[ 1. THE NORMAL PATH ]
======================
Purpose: See which part does what.

  A USER OPENS THE ROUTE'S ADDRESS
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. DNS                                                                       │
│    - Turns the route's host name into the address of the router.             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Router and Route                                                          │
│    - The route tells the router which Service the host name belongs to.      │
│    - edge and reencrypt: the router opens the HTTPS traffic.                 │
│    - passthrough: the router sends it on unopened.                           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Pod                                                                       │
│    - The router sends the request to a Ready pod behind the Service.         │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. "APPLICATION IS NOT AVAILABLE" ]
=====================================
Purpose: Find the broken part.

  THE ROUTER SHOWS A 503 PAGE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Route                                                                     │
│    - oc describe route web -n dev                                            │
│    - Right host, Service and port?                                           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Any Ready Pods Behind the Service?                                        │
│    - oc describe service web -n dev                                          │
│    - Endpoints is empty: check the pods, and the Service selector.           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Network Policy                                                            │
│    - oc get networkpolicy -n dev                                             │
│    - The policy must let the routers in.                                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Routers (Admin)                                                           │
│    - oc get pods -n openshift-ingress -o wide                                │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

[Back to topics](README.md#topics)
