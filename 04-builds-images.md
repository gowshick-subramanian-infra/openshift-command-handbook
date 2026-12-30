# 04: Builds and image streams

- A **BuildConfig** describes how to turn source code into an image.
- An **image stream** is a name that points to images, so apps can follow a tag.

## Build from source

```bash
oc new-app --name=site <builder-image>~<git-url> -n dev    # detects how to build it
oc new-build --name=site-local --binary --strategy=docker -n dev    # build from local files
oc start-build site-local --from-dir=. --follow -n dev
```

## Manage builds

```bash
oc get buildconfigs -n dev
oc get builds -n dev
oc start-build site -n dev               # build again
oc logs -f buildconfig/site -n dev       # follow the latest build
oc cancel-build <build> -n dev
```

## Image streams

```bash
oc get imagestreams -n dev
oc describe imagestream site -n dev
oc import-image httpd:latest --from=registry.access.redhat.com/ubi9/httpd-24 --confirm -n dev
oc tag site:latest site:prod -n dev      # promote an image by giving it a new tag
```

## Look at an image without pulling it

```bash
oc image info registry.access.redhat.com/ubi9/httpd-24
```

## A build failed?

```bash
oc describe build <build> -n dev
oc logs build/<build> -n dev
```

Check the Git address, the source secret, and whether the build ran out of memory.

[Back to topics](README.md#topics)
