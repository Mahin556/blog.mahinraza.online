---
title: "Storing Non-UTF-8 Files in Kubernetes ConfigMaps Using binaryData"
description: "Learn how to store Base64-encoded binary files alongside plain-text keys in a Kubernetes ConfigMap using binaryData and mount them into Pods."
date: 2026-12-06
category: "Kubernetes & Containers"
tags:
  - Kubernetes
  - ConfigMap
  - Containers
  - DevOps
draft: false
---

Standard `ConfigMap` keys under `data` only accept valid **UTF-8 text strings**. When an application needs small non-text files—such as compiled Protobuf descriptors (`.pb`), DER-encoded public CA certificates, WebAssembly modules, or binary lookup tables—placing raw bytes under `data` fails validation.

Kubernetes solves this with the **`binaryData`** field, which stores **Base64-encoded** content inside the `ConfigMap` manifest and automatically decodes it back into raw binary files when mounted into a Pod volume.

> **Security Note:** Never store private keys (`tls.key`), passwords, or credentials in a `ConfigMap` (`data` or `binaryData`). Always use a Kubernetes `Secret` for confidential material.

---

## `data` vs. `binaryData` at a Glance

| Property | `data` | `binaryData` |
| :--- | :--- | :--- |
| **Encoding in YAML** | Plain UTF-8 text | Base64-encoded string |
| **Volume Mount Output** | Written as UTF-8 text file | Automatically decoded to raw binary file |
| **Usable in `env` / `envFrom`?** | Yes | No (volume mounts only) |
| **Key Uniqueness** | Must not overlap with `binaryData` keys | Must not overlap with `data` keys |

---

## Hands-On Walkthrough

### Create a ConfigMap with `binaryData`

You can either let `kubectl` Base64-encode a binary file automatically when it detects non-UTF-8 bytes:

```bash
kubectl create configmap binary-config --from-file=config.bin
```

Or declare `binaryData` directly in YAML using Base64-encoded values (`echo -n "Some binary config" | base64`):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: binary-config
binaryData:
  ca-bundle.der: MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A
  config.bin: U29tZSBiaW5hcnkgY29uZmlnCg==
```

---

### Combine `data` and `binaryData` in a Single Pod

A single `ConfigMap` can hold both `data` and `binaryData` as long as key names do not collide. Save the following manifest as `mixed-config-pod.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mixed-config
data:
  app_name: "my-app"
binaryData:
  config.bin: U29tZSBiaW5hcnkgY29uZmlnCg==
---
apiVersion: v1
kind: Pod
metadata:
  name: configmap-demo
spec:
  containers:
    - name: demo-container
      image: busybox:1.36
      command:
        - sh
        - -c
        - "ls -l /config && echo App: $APP_NAME && cat /config/config.bin"
      env:
        - name: APP_NAME
          valueFrom:
            configMapKeyRef:
              name: mixed-config
              key: app_name
      volumeMounts:
        - name: config-volume
          mountPath: /config
          readOnly: true
  volumes:
    - name: config-volume
      configMap:
        name: mixed-config
```

Apply the manifest and check the container output:

```bash
kubectl apply -f mixed-config-pod.yaml
kubectl logs configmap-demo
```

```text
total 0
lrwxrwxrwx    1 root     root            15 Nov 25 14:45 app_name -> ..data/app_name
lrwxrwxrwx    1 root     root            17 Nov 25 14:45 config.bin -> ..data/config.bin
App: my-app
Some binary config
```

When mounted at `/config`, `app_name` is written as plain text and `config.bin` is automatically Base64-decoded by `kubelet` before the container reads it.

---

## Key Constraints & Takeaways

- **No overlapping keys:** Every key across `data` and `binaryData` in the same `ConfigMap` must be unique, or the API server rejects the manifest.
- **`1 MiB` total size limit:** The combined size of `data` and `binaryData` in a single `ConfigMap` cannot exceed **`1 MiB`** (and Base64 encoding adds ~33% overhead in `etcd`). Mount an external storage volume or init-container download for larger artifacts.
- **Mount `binaryData` as volumes only:** Referencing missing or invalid `ConfigMap` keys in Pod `env` blocks can leave Pods stuck in `CreateContainerConfigError`.
- **Track changes in Git:** `ConfigMap` objects have no built-in revision history—version your manifests in Git alongside your workloads.
