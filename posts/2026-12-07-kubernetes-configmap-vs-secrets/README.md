---
title: "Kubernetes ConfigMaps vs. Secrets: Key Differences and When to Use Each"
description: "Clear comparison of Kubernetes ConfigMaps and Secrets across encoding, etcd encryption, tmpfs volume mounts, RBAC isolation, and Pod configuration."
date: 2026-12-07
category: "Kubernetes & Containers"
tags:
  - Kubernetes
  - ConfigMap
  - Secrets
  - Security
  - Containers
  - DevOps
draft: false
---

Kubernetes **`ConfigMap`** and **`Secret`** objects look similar on the surface: both are namespace-scoped key-value resources capped at **`1 MiB`** that inject settings into Pods as environment variables or mounted files.

Separating them is critical for cluster security. Keeping plain configuration in `ConfigMap`s and credentials in `Secret`s lets you grant developers broad read visibility into runtime settings while restricting RBAC access, enabling `etcd` encryption at rest, and keeping decrypted credentials off worker node disks via in-memory `tmpfs` mounts.

---

## ConfigMap vs. Secret Comparison

| Feature | Kubernetes `ConfigMap` | Kubernetes `Secret` |
| :--- | :--- | :--- |
| **Intended Data** | Non-sensitive settings (URLs, ports, log levels, config files) | Confidential material (passwords, API tokens, SSH/TLS private keys) |
| **YAML Encoding** | Plain UTF-8 text in `data` (or Base64 in `binaryData`) | Base64-encoded in `data` (or write-only plain text in `stringData`) |
| **`etcd` Storage** | Stored unencrypted in `etcd` | Stored in `etcd`; supports **Encryption at Rest** (`EncryptionConfiguration`) |
| **Node Volume Backing** | Written to standard node disk storage | Mounted via **`tmpfs` (in-memory RAM)**—never written to node disk |
| **Access & Node Scope** | Controlled via RBAC (`configmaps`) | Controlled via RBAC (`secrets`) + Node authorizer (a node can only fetch `Secret`s for Pods scheduled on it) |
| **Built-In Types** | Untyped key-value object | Typed schemas (`Opaque`, `kubernetes.io/tls`, `kubernetes.io/dockerconfigjson`, etc.) |
| **Size Limit & Locking** | `1 MiB` max; supports `immutable: true` | `1 MiB` max; supports `immutable: true` |

> **Important:** Base64 encoding in a `Secret` is **not** encryption (`echo "..." | base64 -d` decodes it instantly). Production clusters should enable Kubernetes **Encryption at Rest** for `secrets` in `etcd` and pair `Secret`s with strict RBAC or an external secret manager (such as External Secrets Operator or CSI Secret Store).

---

## Using Both Together in a Pod

Real workloads almost always pair both objects—pulling non-sensitive connection parameters from a `ConfigMap` and credentials from a `Secret`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: db-config
data:
  DB_HOST: "postgres.prod.svc.cluster.local"
  DB_PORT: "5432"
---
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
stringData:
  DB_PASSWORD: "change-me-in-prod"
---
apiVersion: v1
kind: Pod
metadata:
  name: api-demo
spec:
  containers:
    - name: api
      image: busybox:1.36
      command: ["sh", "-c", "echo Connecting to $DB_HOST:$DB_PORT && sleep 3600"]
      envFrom:
        - configMapRef:
            name: db-config
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: DB_PASSWORD
```

---

## Quick Decision Rules

- **Use a `ConfigMap`** when the value is safe to commit in plain text to Git and display in `kubectl describe`—such as feature flags, hostnames, port numbers, or `nginx.conf`.
- **Use a `Secret`** whenever leaking the value grants access or compromises trust—such as database passwords, OAuth client secrets, webhook signing keys, registry pull tokens, or TLS private keys (`tls.key`).
- **Never commit raw `Secret` YAML to Git:** Commit `ConfigMap` manifests directly, and manage `Secret`s via External Secrets Operator, Sealed Secrets, or SOPS.
