---
title: "Managing Sensitive Configuration with Kubernetes Secrets"
description: "Practical guide to creating, inspecting, mounting, and hardening Kubernetes Secrets across volumes, environment variables, and private image registries."
date: 2026-12-06
category: "Kubernetes & Containers"
tags:
  - Kubernetes
  - Secrets
  - Security
  - Containers
  - DevOps
draft: false
---

A Kubernetes **`Secret`** is a native API object (`1 MiB` max) designed to decouple confidential data—database passwords, API keys, TLS certificates, SSH keys, and container registry credentials—from application source code and container images.

Kubernetes manages two broad categories of `Secret`s:
- **User-Created Secrets:** Custom credentials you provision for databases, TLS endpoints, external APIs, or private registries.
- **System / Built-In Secrets:** Credentials managed automatically by Kubernetes controllers (such as ServiceAccount token secrets when requested).

> **Base64 Is Not Encryption:** By default, Kubernetes stores `Secret` values as Base64-encoded strings in `etcd` without encryption. For production workloads, enable **Encryption at Rest** on `kube-apiserver`, restrict `get`/`list`/`watch` RBAC permissions on `secrets`, and consider external secret managers (such as HashiCorp Vault, AWS Secrets Manager, or External Secrets Operator) instead of committing raw `Secret` YAML to Git.

---

## Creating Secrets

### Imperative `kubectl` Commands

Wrap passwords containing shell-special characters (`$`, `!`, `*`, `=`) in **single quotes**, or load them directly via `--from-file` to avoid shell expansion:

```bash
# From literal key-value pairs
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password='S!B*d$zDsb='

# From files or an entire directory (filename becomes the key unless aliased)
kubectl create secret generic ssh-secret \
  --from-file=ssh-privatekey=~/.ssh/id_rsa \
  --from-file=ssh-publickey=~/.ssh/id_rsa.pub

kubectl create secret generic mysecret --from-file=./secrets/

# From a file
echo -n 'my-user' > username.txt
echo -n 'my-password' > password.txt
kubectl create secret generic mysecret \
    --from-file=./username.txt \
    --from-file=./password.txt

kubectl create secret generic tls-secret \
  --from-file=tls.crt=./mycert.crt \
  --from-file=tls.key=./mykey.key

# From a .env file
kubectl create secret generic app-env-secret --from-env-file=.env

# View decoded value:
kubectl get secret mysecret -o jsonpath='{.data.username}' | base64 --decode
```

### Declarative YAML (`data` vs. `stringData`)

Use `data` for Base64-encoded values (`echo -n 'admin' | base64`—always pass `-n` to omit trailing newlines) or `stringData` for write-only plain text that Kubernetes encodes automatically on creation:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4=          # echo -n 'admin' | base64
stringData:
  password: "change-me-prod"  # Encoded into .data automatically by the API server
```

---

## Encoding and Decoding a data(base64-encoded format)**

```bash
# Encode
echo "test@123" | base64

# Decode
echo "dHJhaW53aXRoc2h1YmhhbQ==" | base64 --decode
```

---

## Inspecting, Updating, and Deleting Secrets

`kubectl describe` hides raw secret values to prevent accidental terminal exposure:

```bash
# List Secrets and filter by type
kubectl get secrets
kubectl get secrets --field-selector type=Opaque

# Inspect metadata and key byte sizes without revealing values
kubectl describe secret db-secret

# Decode a single key safely
kubectl get secret db-secret -o jsonpath='{.data.username}' | base64 --decode

# Declaratively update an existing Secret in place
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password='new-R0tated-Pass!' \
  --dry-run=client -o yaml | kubectl apply -f -

# Edit or delete
kubectl edit secret db-secret
kubectl delete secret db-secret
```

---

## Consuming Secrets in Pods

If a Pod references a **non-optional** `Secret` that does not exist yet, `kubelet` blocks container startup, logs a warning event, and retries periodically until the `Secret` is created.

### Mount as a Read-Only Volume (Recommended)

Kubernetes backs `Secret` volumes with in-memory **`tmpfs`** storage so decrypted files never touch worker node disks, and `kubelet` refreshes mounted files automatically (except `subPath` mounts) when the `Secret` changes.

In multi-container Pods, mount the volume **only into the specific container that needs it** to enforce least privilege:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  containers:
    - name: frontend
      image: nginx:1.27-alpine
      # Frontend has zero access to signing-secret
    - name: signer
      image: busybox:1.36
      command: ["sh", "-c", "ls -la /etc/signing && sleep 3600"]
      volumeMounts:
        - name: signing-volume
          mountPath: /etc/signing
          readOnly: true
  volumes:
    - name: signing-volume
      secret:
        secretName: db-secret
```

### Inject as Environment Variables (`secretKeyRef` & `envFrom`)

Use `secretKeyRef` to expose individual keys—avoid `envFrom` unless a container genuinely needs every key in the `Secret`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-secret-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo User: $DB_USERNAME && sleep 3600"]
      env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: username
        # Optional: allow Pod startup even if this Secret/key is absent
        - name: OPTIONAL_API_KEY
          valueFrom:
            secretKeyRef:
              name: external-api-secret
              key: api-key
              optional: true
```
```bash
kubectl exec -it env-secret-demo -- env | grep DB_
# Output:
# DB_USERNAME=admin
# DB_PASSWORD=secretpass

kubectl  describe pod env-secret-demo
# Environment:
# DB_USERNAME:       <set to the key 'username' in secret 'db-secret'>           Optional: false
# OPTIONAL_API_KEY:  <set to the key 'api-key' in secret 'external-api-secret'>  Optional: true
```


> **Why Prefer Volumes Over Environment Variables?** Environment variables can leak into crash dumps, debug endpoints, or child process environments, and **never update live**—Pods consuming `Secret`s via `env` or `envFrom` must restart (`kubectl rollout restart deploy/<name>` or a Pod template checksum annotation) to pick up rotated values.

### Pull Private Images with `imagePullSecrets`

Create a `kubernetes.io/dockerconfigjson` `Secret` and reference it under `spec.imagePullSecrets`:

```bash
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=myuser \
  --docker-password='my-registry-token' \
  --docker-email=ops@example.com
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-app
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: app
      image: myprivateregistry/app:1.0.0
```

---

## Locking Secrets with `immutable: true`

Setting `immutable: true` blocks accidental in-place edits and stops `kubelet` from watching the API server for updates on that `Secret`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret-v1
type: Opaque
data:
  username: YWRtaW4=
immutable: true
```

To rotate an immutable `Secret`, create a new versioned object (`db-secret-v2`) and roll your `Deployment` spec forward.

---

## Production Checklist

- **Enable `etcd` Encryption at Rest** and tighten RBAC (`get`, `list`, `watch`) on `secrets`.
- **Prefer `readOnly: true` volume mounts** scoped only to the container that requires the credential.
- **Pass `-n` when Base64-encoding** (`echo -n '...' | base64`) so hidden trailing newlines don't break authentication.
- **Set `immutable: true` + versioned names** (or automate rotation via External Secrets Operator / Reloader).
