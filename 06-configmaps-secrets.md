# 06: ConfigMaps and Secrets

## Create

```bash
oc create configmap app-config -n dev --from-literal=LOG_LEVEL=info
oc create configmap app-file -n dev --from-file=app.properties
oc create secret generic db-secret -n dev --from-literal=username=admin --from-literal=password=<password>
oc create secret tls web-tls -n dev --cert=tls.crt --key=tls.key
```

## Use them in an app

```bash
# As environment variables
oc set env deployment/web -n dev --from=configmap/app-config
oc set env deployment/web -n dev --from=secret/db-secret --prefix=DB_

# As files
oc set volume deployment/web -n dev --add --name=config --type=configmap --configmap-name=app-file --mount-path=/etc/app
```

Each command starts a new rollout. Editing the ConfigMap later doesn't, so restart the app if it reads environment variables:

```bash
oc rollout restart deployment/web -n dev
```

## Read

```bash
oc get configmap app-config -n dev -o yaml
oc extract configmap/app-config -n dev --to=-
oc extract secret/db-secret -n dev --to=-        # prints the values, already decoded
```

**A Secret is encoded, not encrypted.** Anyone who can read it can see the password. Don't commit Secret YAML to Git or paste this output in a ticket.

## Update one value

```bash
oc set data configmap/app-config -n dev LOG_LEVEL=debug
```

## Private registries

```bash
oc create secret docker-registry my-registry -n dev --docker-server=<registry> --docker-username=<user> --docker-password=<password>
oc secrets link default my-registry --for=pull -n dev
```

[Back to topics](README.md#topics)
