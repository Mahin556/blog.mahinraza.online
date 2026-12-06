---
title: "Enabling Encryption at Rest for Kubernetes Secrets in etcd"
description: "Step-by-step guide to encrypting Kubernetes Secrets in etcd using EncryptionConfiguration, kube-apiserver static Pod flags, and etcdctl verification."
date: 2026-12-06
category: "Kubernetes & Containers"
tags:
  - Kubernetes
  - Secrets
  - Security
  - etcd
  - DevOps
draft: false
---

By default, Kubernetes stores `Secret` objects in **`etcd`** as unencrypted, Base64-encoded records. Anyone who gains direct access to `etcd` member disks or stolen `etcd` backup snapshots can trivially decode every credential in the cluster.

Enabling **Encryption at Rest** configures `kube-apiserver` to encrypt sensitive API resources *before* writing them to `etcd`—ensuring snapshots and raw `etcd` storage only contain ciphertext.

---

## Hands-On Walkthrough (`kubeadm` Control Plane)

### Generate a 256-Bit Key and Create `EncryptionConfiguration`

Generate a random 32-byte (256-bit) Base64-encoded AES key on the control-plane node:

```bash
head -c 32 /dev/urandom | base64
```

Save `/etc/kubernetes/enc/encryption-config.yaml` with `chmod 600` permissions, placing your generated key under `aescbc`:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <PASTE_32_BYTE_BASE64_KEY>
      - identity: {}
```

> **Provider Order Matters:** Kubernetes always uses the **first provider** (`aescbc`) to encrypt every new write, and falls back through remaining providers (`identity`, meaning plaintext) only when *reading* older unencrypted objects in `etcd`. Never place `identity: {}` first, or new `Secret`s will still be written in plain text.

---

### Wire `EncryptionConfiguration` into `kube-apiserver`

Because `kube-apiserver` runs inside a container as a static Pod, you must both pass `--encryption-provider-config` **and** mount `/etc/kubernetes/enc` into the container inside `/etc/kubernetes/manifests/kube-apiserver.yaml`:

```yaml
spec:
  containers:
    - name: kube-apiserver
      command:
        - kube-apiserver
        - --encryption-provider-config=/etc/kubernetes/enc/encryption-config.yaml
        # ... existing flags ...
      volumeMounts:
        - name: enc-config
          mountPath: /etc/kubernetes/enc
          readOnly: true
        # ... existing volumeMounts ...
  volumes:
    - name: enc-config
      hostPath:
        path: /etc/kubernetes/enc
        type: DirectoryOrCreate
    # ... existing volumes ...
```

Saving the manifest triggers `kubelet` to restart the `kube-apiserver` static Pod automatically.

---

### Verify Ciphertext in `etcd` and Re-Encrypt Existing Secrets

Create a test `Secret` and read its raw `etcd` entry directly using `etcdctl`:

```bash
kubectl create secret generic test-secret --from-literal=username=admin

ETCDCTL_API=3 etcdctl get /registry/secrets/default/test-secret \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key | hexdump -C
```

Encrypted entries begin with the `k8s:enc:aescbc:v1:key1:` prefix followed by unreadable binary ciphertext instead of plain `admin` strings.

Finally, rewrite all pre-existing `Secret`s in the cluster so they are encrypted under `key1` as well:

```bash
kubectl get secrets --all-namespaces -o json | kubectl replace -f -
```

---

## Supported Encryption Providers

| Provider | How It Works | Production Notes |
| :--- | :--- | :--- |
| **`kms` (`v2`)** | Envelope encryption backed by AWS KMS, GCP KMS, Azure Key Vault, or Vault | **Strongest**—master key stays outside control-plane nodes |
| **`aescbc`** | AES-CBC with PKCS#7 padding (`32-byte` key) | Strong local encryption; widely used for self-managed clusters |
| **`secretbox`** | XSalsa20 + Poly1305 (`32-byte` key) | Strong, fast authenticated local encryption |
| **`aesgcm`** | AES-GCM authenticated encryption | Requires frequent automated key rotation (200k write limit per key) |
| **`identity`** | Plaintext (no encryption) | Read fallback only during migration—never place first |

---

## Key Takeaways

- **Mount the config directory into `kube-apiserver`:** Passing `--encryption-provider-config` without a matching `volumeMount` will crash-loop the API server static Pod.
- **Re-encrypt existing objects:** Enabling `EncryptionConfiguration` only encrypts *future* writes until you run `kubectl get secrets -A -o json | kubectl replace -f -`.
- **Protect the encryption key:** On multi-control-plane clusters, copy the exact same `encryption-config.yaml` (`0600` root-only) to every control-plane node—or use the `kms` v2 provider so keys never live on node disks.
