# 01: Login and projects

## Log in

```bash
oc login --web --server=<api-url>        # through the browser
oc login -u <user> --server=<api-url>    # asks for the password
oc logout
```

Don't put a password or token in the command itself. It stays in your shell history.

## Where am I?

```bash
oc whoami                                # user
oc whoami --show-server                  # cluster
oc whoami --show-console                 # web console address
oc project                               # current project
oc version                               # client and cluster versions
```

`oc whoami -t` prints your login token. Treat it like a password.

## Projects

A **project** is a Kubernetes namespace with some extras, such as a display name and access rules.

```bash
oc new-project dev --display-name="Development"
oc get projects                          # the ones you can see
oc project dev                           # switch
oc status                                # overview of the current project
```

## Switch between clusters

```bash
oc config get-contexts
oc config use-context <context>
```

[Back to topics](README.md#topics)
