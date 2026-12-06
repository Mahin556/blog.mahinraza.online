---
title: "Kubernetes ConfigMaps Guide: Creating, Injecting, and Mounting Configuration"
description: "Hands-on guide to creating Kubernetes ConfigMaps from literals, files, and YAML manifests, injecting environment variables, and mounting live-updating volumes."
date: 2026-12-06
category: "Kubernetes & Containers"
tags:
  - Kubernetes
  - ConfigMap
  - Containers
  - DevOps
draft: false
---

A Kubernetes **`ConfigMap`** is a native API object used to store **non-confidential configuration data** (`1 MiB` max) as UTF-8 key-value strings or multi-line files. Decoupling environment-specific settings—database hostnames, upstream URLs, feature flags, and `nginx.conf` files—from container images lets you promote the exact same image across `dev`, `staging`, and `prod` without rebuilding.

> **Plain-Text Notice:** `ConfigMap` objects are stored unencrypted in `etcd`. Always store passwords, API keys, and private certificates in a Kubernetes **`Secret`** instead.

---

## Creating ConfigMaps

### Imperative `kubectl` Commands

```bash
# From literal key-value pairs
kubectl create configmap mysql-config \
  --from-literal=MYSQL_HOST=mysql.dev.local \
  --from-literal=MYSQL_PORT=3306

# From files or an entire directory (filename becomes the key unless aliased)
kubectl create configmap app-files \
  --from-file=db.conf \
  --from-file=custom_key=prod/app.conf

# From a .env file (key=value per line)
kubectl create configmap app-env --from-env-file=.env

# Generate YAML or update an existing ConfigMap idempotently
kubectl create configmap mysql-config \
  --from-literal=MYSQL_HOST=mysql.prod.local \
  --dry-run=client -o yaml | kubectl apply -f -
```

### Declarative YAML (Key-Value & Multi-Line Files)

Use standard YAML strings for individual settings and the literal block scalar (`|`) to embed complete config files:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-cm
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  nginx.conf: |
    server {
      listen 80;
      location / {
        return 200 "OK\n";
      }
    }
```

---

## Injecting ConfigMaps as Environment Variables

Load specific keys with `valueFrom.configMapKeyRef`, or import every key in a `ConfigMap` at once using `envFrom.configMapRef`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql-app
  template:
    metadata:
      labels:
        app: mysql-app
    spec:
      containers:
        - name: app
          image: nginx:1.27-alpine
          # Load all keys from mysql-config as env vars
          envFrom:
            - configMapRef:
                name: mysql-config
          # Or map a single key to a custom env var name
          env:
            - name: CURRENT_ENV
              valueFrom:
                configMapKeyRef:
                  name: frontend-cm
                  key: APP_ENV
```

Environment variables are evaluated only at container startup—updating the `ConfigMap` will **not** update running container env vars until the Pod restarts.

---

## Mounting ConfigMaps as Volumes

### Dedicated Directory Mount (With Optional `items` Projection)

Mounting a `ConfigMap` at a dedicated path writes each key (or the subset listed under `items`) as a read-only file:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-volume-demo
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpine
      volumeMounts:
        - name: nginx-conf
          mountPath: /etc/nginx/demo
          readOnly: true
  volumes:
    - name: nginx-conf
      configMap:
        name: frontend-cm
        items:
          - key: nginx.conf
            path: nginx.conf
```

### Single-File Injection with `subPath`

Mounting a `ConfigMap` directly onto an existing directory like `/usr/share/nginx/html` masks every pre-existing file inside it. Use `subPath` when you want to replace or inject a single file without hiding sibling files:

```yaml
          volumeMounts:
            - name: html-volume
              mountPath: /usr/share/nginx/html/index.html
              subPath: index.html
```

---

## How Live Volume Updates Work (`..data` Symlink Swap)

When a `ConfigMap` is mounted as a directory volume (without `subPath`), `kubelet` stores files inside a timestamped directory on the worker node and exposes them through an atomic `..data` symlink:

```text
/var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~configmap/frontend-cm/
├── ..2026_11_25_15_30_12.12345/
│   └── nginx.conf
├── ..data -> ..2026_11_25_15_30_12.12345
└── nginx.conf -> ..data/nginx.conf
```

When you update `frontend-cm`, `kubelet` detects the change during its periodic sync loop, writes a new timestamped directory, and atomically flips the `..data` symlink—updating `/etc/nginx/demo/nginx.conf` inside the running container without restarting the Pod (though the process itself, such as `nginx -s reload`, still needs to reload the file).

> **`subPath` Caveat:** Volumes mounted with `subPath` bind-mount the target file directly rather than following `..data`, so **`subPath` mounts never receive live `ConfigMap` updates** until the Pod is recreated.

---

## Key Takeaways

- **Keep objects under `1 MiB`:** Split large configs or mount external storage volumes rather than bloating `etcd`.
- **Choose the right injection mode:** Use `env`/`envFrom` for 12-factor environment flags and directory `volumeMounts` for structured config files.
- **Account for reload behavior:** Directory mounts sync automatically via `kubelet`'s `..data` symlink swap; `env` vars and `subPath` mounts require a Pod rollout to pick up changes.
