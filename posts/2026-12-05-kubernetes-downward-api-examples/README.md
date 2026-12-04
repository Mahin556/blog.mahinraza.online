---
title: "Kubernetes Downward API Examples: Practical YAML Manifests for Pod Metadata, Limits, and Volumes"
description: "Copy-pasteable Kubernetes Downward API YAML examples—covering Pod identity environment variables, container CPU and memory resourceFieldRef limits, single label/annotation lookups, downwardAPI volume files, and sidecar metadata sharing."
date: 2026-12-05
category: "Kubernetes & Containers"
tags:
  - Kubernetes
  - Downward API
  - Containers
  - Pods
  - Volumes
  - YAML
  - DevOps
draft: false
---

The **Kubernetes Downward API** lets containers read runtime metadata about their own Pod and resource limits—such as Pod IP, node placement, labels, annotations, and CPU/memory limits—without calling `kube-apiserver` or granting extra RBAC permissions.

Below are five ready-to-run YAML manifests covering the most common Downward API patterns using both **environment variables** and **`downwardAPI` volumes**. *(For a deeper architectural breakdown of supported fields and `kubelet` sync behavior, see [How to Expose Pod and Container Metadata Using the Kubernetes Downward API](/posts/2026-12-04-kubernetes-downwordapi/).)*

---

## Exposing Pod & Node Information (`fieldRef` Env Vars)

Use `valueFrom.fieldRef` inside `env` to inject Pod identity, scheduling placement, and IP addresses into your container at startup:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-info-demo
  labels:
    app: web
    version: v1
  annotations:
    owner: platform-team
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "env | grep -E '^(POD_|NODE_|HOST_|SERVICE_)' && sleep 3600"]
      env:
        # Pod name
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name

        # Pod namespace
        - name: POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace

        # Unique Pod UUID
        - name: POD_UID
          valueFrom:
            fieldRef:
              fieldPath: metadata.uid

        # Pod IPv4/IPv6 address (env-only field)
        - name: POD_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP

        # Worker Node name & IP (env-only fields)
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName

        - name: HOST_IP
          valueFrom:
            fieldRef:
              fieldPath: status.hostIP

        # Pod ServiceAccount name (env-only field)
        - name: SERVICE_ACCOUNT
          valueFrom:
            fieldRef:
              fieldPath: spec.serviceAccountName
```

Verify the injected environment variables in logs:

```bash
kubectl apply -f pod-info-demo.yaml
kubectl logs pod-info-demo
```

---

## Exposing Container CPU & Memory Limits (`resourceFieldRef`)

Use `valueFrom.resourceFieldRef` so runtimes (Go `GOMEMLIMIT`, Node.js `--max-old-space-size`, JVM heaps, or worker-thread pools) size themselves accurately to container `cgroup` limits instead of reading the entire host node's RAM and CPU count:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-aware
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "env | grep -E '_(LIMIT|REQUEST)=' && sleep 3600"]
      resources:
        requests:
          memory: "256Mi"
          cpu: "250m"
        limits:
          memory: "512Mi"
          cpu: "500m"
      env:
        # Memory limit in mebibytes (outputs "512" instead of raw bytes)
        - name: MEMORY_LIMIT
          valueFrom:
            resourceFieldRef:
              containerName: app
              resource: limits.memory
              divisor: 1Mi

        # CPU limit in millicores (outputs "500"; default divisor "1" rounds 500m up to "1"!)
        - name: CPU_LIMIT
          valueFrom:
            resourceFieldRef:
              containerName: app
              resource: limits.cpu
              divisor: 1m

        # Memory request in mebibytes (outputs "256")
        - name: MEMORY_REQUEST
          valueFrom:
            resourceFieldRef:
              containerName: app
              resource: requests.memory
              divisor: 1Mi

        # CPU request in millicores (outputs "250")
        - name: CPU_REQUEST
          valueFrom:
            resourceFieldRef:
              containerName: app
              resource: requests.cpu
              divisor: 1m
```

> **Tip:** Always set `divisor: 1m` for fractional CPU values (`250m`, `500m`)—leaving `divisor` at its default (`1` whole core) rounds any sub-core value up to `1`.

---

## Reading Individual Labels and Annotations (`fieldRef` Env Vars)

Environment variables can extract a **single** label or annotation key using `metadata.labels['<key>']` or `metadata.annotations['<key>']` (if the key does not exist on the Pod, Kubernetes sets an empty string `""`):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: labeled-pod
  labels:
    app: web
    environment: production
  annotations:
    config-version: "2.1"
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo App=$APP_LABEL Env=$DEPLOY_ENV Ver=$CONFIG_VERSION && sleep 3600"]
      env:
        # Single label lookup
        - name: APP_LABEL
          valueFrom:
            fieldRef:
              fieldPath: metadata.labels['app']

        - name: DEPLOY_ENV
          valueFrom:
            fieldRef:
              fieldPath: metadata.labels['environment']

        # Single annotation lookup
        - name: CONFIG_VERSION
          valueFrom:
            fieldRef:
              fieldPath: metadata.annotations['config-version']
```

*(Note: Environment variables are frozen when the container starts. If you update a label or annotation with `kubectl label` / `kubectl annotate` later, use a `downwardAPI` volume below to receive live updates.)*

---

## Mounting Labels, Annotations & Limits as Files (`downwardAPI` Volume)

When you want to expose **all** labels and annotations at once—or want files that `kubelet` updates dynamically while the Pod is running—mount a **`downwardAPI` volume**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: downward-volume
  labels:
    app: web
    version: v2
    component: frontend
  annotations:
    description: "Frontend web application"
    owner: platform-team
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      resources:
        requests:
          cpu: "250m"
          memory: "256Mi"
        limits:
          cpu: "500m"
          memory: "512Mi"
      volumeMounts:
        - name: podinfo
          mountPath: /etc/podinfo
          readOnly: true
  volumes:
    - name: podinfo
      downwardAPI:
        defaultMode: 0444
        items:
          # Writes all Pod labels as key="value" lines to /etc/podinfo/labels
          - path: "labels"
            fieldRef:
              fieldPath: metadata.labels

          # Writes all Pod annotations as key="value" lines to /etc/podinfo/annotations
          - path: "annotations"
            fieldRef:
              fieldPath: metadata.annotations

          # Pod name & namespace files
          - path: "name"
            fieldRef:
              fieldPath: metadata.name

          - path: "namespace"
            fieldRef:
              fieldPath: metadata.namespace

          # Container CPU & memory limits (containerName is mandatory in Pod-level volumes!)
          - path: "cpu_limit"
            resourceFieldRef:
              containerName: app
              resource: limits.cpu
              divisor: 1m

          - path: "mem_limit"
            resourceFieldRef:
              containerName: app
              resource: limits.memory
              divisor: 1Mi
```

Inspect the mounted files inside `/etc/podinfo`:

```bash
kubectl apply -f downward-volume.yaml
kubectl exec downward-volume -- cat /etc/podinfo/labels
kubectl exec downward-volume -- cat /etc/podinfo/annotations
```

```text
app="web"
component="frontend"
version="v2"

description="Frontend web application"
owner="platform-team"
```

---

## Sharing Main Container Limits With a Sidecar Container

Because `resourceFieldRef.containerName` can reference *any* container in the same Pod, a monitoring or log-shipping sidecar can inspect the **main application container's** CPU and memory limits directly:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-metadata-demo
spec:
  containers:
    - name: app
      image: nginx:1.27-alpine
      resources:
        limits:
          cpu: "1000m"
          memory: "512Mi"

    - name: metrics-sidecar
      image: busybox:1.36
      command: ["sh", "-c", "echo Watching $POD_NAME (app limit: ${APP_MEM_LIMIT_MIB}Mi) && sleep 3600"]
      env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        # Sidecar reads the "app" container's memory limit!
        - name: APP_MEM_LIMIT_MIB
          valueFrom:
            resourceFieldRef:
              containerName: app
              resource: limits.memory
              divisor: 1Mi
```

---

## Quick Reminders

- **Env-Only vs. Volume-Only Fields:** `status.podIP`, `status.hostIP`, `spec.nodeName`, and `spec.serviceAccountName` work **only** in `env`, whereas dumping full `metadata.labels` and `metadata.annotations` maps works **only** in `downwardAPI` volumes.
- **Avoid `subPath` When You Need Live Updates:** Mounting a `downwardAPI` file via `volumeMounts[].subPath` freezes the initial file and prevents `kubelet`'s live symlink updates from appearing inside the container.
- **Always Specify `containerName` in Volumes:** While optional inside `containers[].env`, `containerName` is required on every `resourceFieldRef` inside Pod-level `volumes`.
