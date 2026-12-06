---
title: "Pulling Private Container Images in Kubernetes Using imagePullSecrets"
description: "Hands-on guide to creating docker-registry Secrets and attaching imagePullSecrets to Pods, Deployments, and ServiceAccounts in Kubernetes."
date: 2026-12-06
category: "Kubernetes & Containers"
tags:
  - Kubernetes
  - Secrets
  - Containers
  - Security
  - DevOps
draft: false
---

When a Pod references an image hosted in a private container registry (such as GitHub Container Registry, Harbor, or a private Docker Hub repository) without credentials, `kubelet` fails with **`ErrImagePull`** / **`ImagePullBackOff`**.

Kubernetes **`imagePullSecrets`** pass a `kubernetes.io/dockerconfigjson` `Secret` to `kubelet` at image pull time—either explicitly on individual Pod specs or automatically via a namespace `ServiceAccount`.

---

## Create the Registry Secret

Create a `docker-registry` `Secret` in the **same namespace** where your Pods will run using a read-only registry token or robot account password:

```bash
kubectl create secret docker-registry regcred \
  --docker-server='ghcr.io' \
  --docker-username='my-org-bot' \
  --docker-password='ghp_read_packages_token' \
  --docker-email='ops@example.com'
```

Or import an existing `~/.docker/config.json` file directly:

```bash
kubectl create secret generic regcred \
  --from-file=.dockerconfigjson="$HOME/.docker/config.json" \
  --type=kubernetes.io/dockerconfigjson
```

---

## Attach `imagePullSecrets` to a Pod or Deployment

Reference `regcred` under `spec.imagePullSecrets` on a standalone `Pod` (or under `spec.template.spec.imagePullSecrets` inside a `Deployment`):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-api
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: api
      image: ghcr.io/my-org/private-api:1.2.0
      ports:
        - name: http
          containerPort: 8080
          protocol: TCP
```

---

## Attach `imagePullSecrets` to a ServiceAccount (Automatic Injection)

Instead of repeating `imagePullSecrets` in every `Pod` and `Deployment` manifest, attach `regcred` to the `ServiceAccount` your workloads use (such as `default` or a dedicated app `ServiceAccount`):

```bash
kubectl patch serviceaccount default \
  -p '{"imagePullSecrets": [{"name": "regcred"}]}'
```

Or manage it declaratively in YAML:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: api-sa
imagePullSecrets:
  - name: regcred
```

Every **newly created** Pod using that `ServiceAccount` automatically receives `imagePullSecrets: [{name: regcred}]` at admission time (existing running Pods are unaffected until recreated).

---

## Key Takeaways & Troubleshooting

- **Secrets are namespace-scoped:** `regcred` must exist in the exact namespace where the Pod runs—cross-namespace `imagePullSecrets` references are not supported.
- **Use least-privilege registry tokens:** Generate pull-only robot tokens or scoped Personal Access Tokens (`read:packages`) rather than human account passwords.
- **Verify `ImagePullBackOff` causes:** Run `kubectl describe pod <pod-name>` to distinguish missing/expired `regcred` credentials (`401 Unauthorized`) from wrong registry hostnames or missing image tags (`manifest unknown`).
