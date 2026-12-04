---
title: "Kubernetes LimitRange Guide: Default Requests, Resource Bounds, and Namespace Guardrails"
description: "Complete production guide to Kubernetes LimitRange—covering Container, Pod, and PersistentVolumeClaim constraints, LimitRanger admission internals, request/limit defaulting edge cases, QoS impact, and ResourceQuota pairing."
date: 2026-11-26
category: "Kubernetes & Containers"
tags:
  - Kubernetes
  - LimitRange
  - Resource Management
  - Multi-Tenancy
  - CKA
  - Containers
  - DevOps
draft: true
---

In a shared Kubernetes cluster, a single Deployment pushed without `resources.requests` or `resources.limits` creates immediate reliability risks. Containers without memory limits can leak RAM until the Linux kernel OOM-kills critical workloads on the worker node; containers with `0m` CPU requests look "free" to `kube-scheduler` and get bin-packed onto already saturated nodes; and a careless `PersistentVolumeClaim` requesting `50Ti` of block storage can blow past cloud budgets in seconds. Conversely, when platform teams enable a `ResourceQuota` on a Namespace, **every Pod that omits explicit CPU or memory specs is rejected outright** unless defaults are injected automatically.

A Kubernetes **`LimitRange`** solves both problems at the Namespace boundary. Enforced by the built-in **`LimitRanger` admission controller**, it automatically injects default `requests` and `limits` into containers that omit them while rejecting any `Container`, `Pod`, or `PersistentVolumeClaim` that violates minimum, maximum, or overcommit ratio guardrails.

```mermaid
flowchart LR
  Pod["Incoming Pod / PVC Manifest"] --> Mutate["1. LimitRanger Mutating Phase (Inject default & defaultRequest)"]
  Mutate --> Validate["2. LimitRanger Validating Phase (Check min · max · maxLimitRequestRatio)"]
  Validate -->|Compliant| Etcd["Persisted to etcd & Scheduled"]
  Validate -->|Out of Bounds| Reject["403 Forbidden (Admission Rejected)"]
```

---

## `LimitRange` vs. `ResourceQuota`

Platform engineers almost always deploy `LimitRange` and `ResourceQuota` **together**, because they govern two complementary dimensions of Namespace capacity:

| Dimension | `LimitRange` | `ResourceQuota` |
| :--- | :--- | :--- |
| **Enforcement Granularity** | **Individual object** (`Container`, `Pod`, or `PersistentVolumeClaim`) | **Aggregate Namespace total** across all Pods, PVCs, and objects |
| **Admission Role** | **Mutating + Validating** (injects defaults *and* enforces bounds) | **Validating only** (tracks cumulative usage and rejects excesses) |
| **Prevents** | Giant single Pods, tiny unschedulable specs, unbounded `BestEffort` containers, oversized PVCs | A team spawning 500 small compliant Pods that exhaust cluster capacity |
| **Injects Default Requests/Limits?** | **Yes** (`default` and `defaultRequest` on `type: Container`) | **No** — rejects Pods missing specs when compute quotas are active |

---

## Supported `LimitRange` Target Types & Constraints

A single `LimitRange` manifest can define rules in `spec.limits[]` across **three target `type` scopes** (`cpu`, `memory`, `ephemeral-storage`, and `storage`):

| Constraint Field | `Container` | `Pod` | `PersistentVolumeClaim` | Behavior |
| :--- | :---: | :---: | :---: | :--- |
| **`default`** | Yes | No | No | Default **`limits`** injected into containers that omit `resources.limits` |
| **`defaultRequest`** | Yes | No | No | Default **`requests`** injected into containers that omit both `requests` and `limits` |
| **`min`** | Yes | Yes | Yes | Minimum `requests` (and `limits`) allowed for the target resource |
| **`max`** | Yes | Yes | Yes | Maximum `limits` (and `requests`) allowed for the target resource |
| **`maxLimitRequestRatio`** | Yes | Yes | No | Maximum allowed overcommit ratio (`limit / request`) |

> **Scope Reminder:** `default` and `defaultRequest` only exist for `type: Container`. Kubernetes injects defaults at the individual container level, then validates the summed Pod totals against any `type: Pod` rules.

---

## How `LimitRanger` Defaults Work (The 4 Admission Scenarios)

Understanding the exact order in which `kube-apiserver` applies Pod schema defaults versus `LimitRanger` mutation prevents the most common `LimitRange` surprises.

Suppose a Namespace has the following `Container` `LimitRange`:
- `min`: `cpu: 50m`, `memory: 64Mi`
- `defaultRequest`: `cpu: 100m`, `memory: 128Mi`
- `default` (limit): `cpu: 500m`, `memory: 512Mi`
- `max`: `cpu: 2`, `memory: 2Gi`

Here is what happens under all four ways a developer might author a container spec:

| Developer Specifies | Resulting `requests` | Resulting `limits` | Why It Happens |
| :--- | :--- | :--- | :--- |
| **1. Neither `requests` nor `limits`** | `100m` CPU, `128Mi` Mem | `500m` CPU, `512Mi` Mem | `LimitRanger` injects both `defaultRequest` and `default`. *(If `defaultRequest` was omitted in the `LimitRange`, Kubernetes sets `defaultRequest = default`.)* |
| **2. Only `limits` (`256Mi`), no `requests`** | **`256Mi` Mem** *(NOT `128Mi`!)* | `256Mi` Mem | Kubernetes' built-in Pod API defaulting copies `requests = limits` **before** `LimitRanger` runs, bypassing `defaultRequest`. |
| **3. Only `requests` (`256Mi`), no `limits`** | `256Mi` Mem | **`512Mi` Mem** | Container keeps its explicit `256Mi` request and receives `LimitRanger`'s `default` (`512Mi`) limit. |
| **4. Only `requests` (`1Gi`), no `limits`** | — | — | **Rejected!** Even though `1Gi <= max (2Gi)`, `LimitRanger` injects `default` (`512Mi`) as the limit, and `request (1Gi) > limit (512Mi)` fails validation! |

> **Key Takeaway on Scenario #4:** Whenever a Namespace defines `default` limits, developers requesting more than `default` **must explicitly set both `requests` and `limits`** in their Pod manifest.

---

## Core Configuration Examples

### 1. Container Defaults & Min/Max Guardrails

This baseline `LimitRange` eliminates `BestEffort` Pods in the `backend` Namespace by assigning sensible `cpu`, `memory`, and `ephemeral-storage` defaults while capping individual containers:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: container-resource-guardrails
  namespace: backend
spec:
  limits:
    - type: Container
      default:          # Default limits when omitted
        cpu: "500m"
        memory: "512Mi"
        ephemeral-storage: "2Gi"
      defaultRequest:   # Default requests when omitted
        cpu: "100m"
        memory: "128Mi"
        ephemeral-storage: "256Mi"
      min:              # Floor per container
        cpu: "50m"
        memory: "64Mi"
      max:              # Ceiling per container
        cpu: "2"
        memory: "2Gi"
        ephemeral-storage: "10Gi"
```

Verify the compiled constraints with `kubectl describe`:

```bash
kubectl describe limitrange container-resource-guardrails -n backend
```

Expected output table:

```text
Name:       container-resource-guardrails
Namespace:  backend
Type        Resource           Min   Max   Default Request  Default Limit  Max Limit/Request Ratio
----        --------           ---   ---   ---------------  -------------  -----------------------
Container   cpu                50m   2     100m             500m           -
Container   ephemeral-storage  -     10Gi  256Mi            2Gi            -
Container   memory             64Mi  2Gi   128Mi            512Mi          -
```

---

### 2. Controlling Overcommit with `maxLimitRequestRatio`

Even with `min` and `max` bounds, a container requesting `50m` CPU with a `2000m` limit (`40x` overcommit ratio) or `64Mi` memory with a `2Gi` limit (`32x` ratio) lets `kube-scheduler` severely overpack worker nodes—leading to CPU throttling spikes and node-level OOM pressure when traffic surges.

Adding `maxLimitRequestRatio` caps `limit / request` per resource:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: overcommit-ratio-limits
  namespace: backend
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: "250m"
        memory: "256Mi"
      default:
        cpu: "500m"
        memory: "512Mi"
      maxLimitRequestRatio:
        cpu: "4"       # CPU limit can be at most 4x CPU request
        memory: "2"    # Memory limit can be at most 2x memory request (tighter to avoid node OOMs)
```

- A container with `requests.memory: 256Mi` and `limits.memory: 512Mi` (`512 / 256 = 2.0`) is **accepted**.
- A container with `requests.memory: 128Mi` and `limits.memory: 512Mi` (`512 / 128 = 4.0 > 2`) is **rejected**:
  ```text
  Error from server (Forbidden): error when creating "pod.yaml": pods "api" is forbidden:
  memory max limit to request ratio per Container is 2, but provided ratio is 4.000000
  ```

---

### 3. Multi-Container `Pod` Totals & `PersistentVolumeClaim` Bounds

A Pod running an application container plus three sidecars (service mesh proxy, log forwarder, metrics exporter) might pass per-container `max` checks individually while consuming excessive combined resources. Similarly, CSI storage drivers often fail on tiny volumes (`< 1Gi` on AWS EBS gp3) or risk runaway cloud spend on multi-terabyte claims.

Combine `Container`, `Pod`, and `PersistentVolumeClaim` rules inside **one consolidated `LimitRange`**:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: namespace-unified-limits
  namespace: production
spec:
  limits:
    # 1. Per-container defaults and bounds
    - type: Container
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      default:
        cpu: "500m"
        memory: "512Mi"
      min:
        cpu: "25m"
        memory: "32Mi"
      max:
        cpu: "2"
        memory: "4Gi"
      maxLimitRequestRatio:
        cpu: "4"
        memory: "2"

    # 2. Aggregate ceiling across ALL containers in a single Pod
    - type: Pod
      min:
        cpu: "50m"
        memory: "64Mi"
      max:
        cpu: "4"
        memory: "6Gi"

    # 3. Block storage size guardrails per PersistentVolumeClaim
    - type: PersistentVolumeClaim
      min:
        storage: "1Gi"     # Matches minimum volume size of cloud CSI drivers (e.g., AWS EBS)
      max:
        storage: "200Gi"   # Blocks accidental multi-TiB PVC provisioning
```

---

## Pairing `LimitRange` with `ResourceQuota` in Multi-Tenant Clusters

In production multi-tenant clusters, pair a **single `LimitRange`** with a **`ResourceQuota`** in every tenant Namespace automated via Helm, Kustomize, or Argo CD Namespace onboarding templates:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-payments
---
apiVersion: v1
kind: LimitRange
metadata:
  name: team-payments-limits
  namespace: team-payments
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      default:
        cpu: "500m"
        memory: "512Mi"
      min:
        cpu: "50m"
        memory: "64Mi"
      max:
        cpu: "4"
        memory: "8Gi"
    - type: PersistentVolumeClaim
      min:
        storage: "1Gi"
      max:
        storage: "100Gi"
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-payments-quota
  namespace: team-payments
spec:
  hard:
    requests.cpu: "16"
    limits.cpu: "32"
    requests.memory: "32Gi"
    limits.memory: "64Gi"
    requests.storage: "500Gi"
    persistentvolumeclaims: "10"
    pods: "50"
```

### How Quality of Service (QoS) Classes Are Affected

`LimitRange` directly shapes the **Pod QoS class** assigned to workloads that omit resource blocks:
- **`Guaranteed` QoS (Highest eviction protection):** Achieved automatically if you set `default` **equal** to `defaultRequest` for both `cpu` and `memory` (e.g., `250m` / `256Mi` for both)—ideal for latency-critical or database Namespaces where memory overcommit is undesirable.
- **`Burstable` QoS (Balanced node utilization):** Achieved when `default` is higher than `defaultRequest` (e.g., `100m` request / `500m` limit)—ideal for general stateless microservices and staging environments.
- **`BestEffort` QoS (Eliminated):** Because `LimitRanger` injects CPU and memory values into every container, accidental `BestEffort` Pods can no longer sneak into the Namespace.

---

## Hands-On Verification & Debugging Workflow

Test mutation and validation behavior live in any cluster using lightweight dry-run or test Pods:

```bash
# 1. Inspect all LimitRanges in a Namespace
kubectl get limitrange -n production
kubectl describe limitrange namespace-unified-limits -n production

# 2. Deploy a Pod with zero resource specs and inspect injected defaults + QoS class
kubectl run test-defaults --image=nginx:1.27-alpine -n production

kubectl get pod test-defaults -n production \
  -o jsonpath='{.status.qosClass}{"\n"}{.spec.containers[0].resources}{"\n"}'
# Output:
# Burstable
# {"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"100m","memory":"128Mi"}}

# 3. Inspect the limitrange annotation recorded by the LimitRanger mutating controller
kubectl get pod test-defaults -n production \
  -o jsonpath='{.metadata.annotations.kubernetes\.io/limit-ranger}{"\n"}'
# Output:
# LimitRanger plugin set: cpu, memory request for container test-defaults; cpu, memory limit for container test-defaults
```

> **Troubleshooting ReplicaSet / Deployment Rollout Failures:** When a `Deployment` violates a `LimitRange` (for example, `memory max limit per Container is 2Gi, but provided is 4Gi`), **`kubectl apply -f deployment.yaml` still succeeds with `200 OK`!** That is because `LimitRanger` evaluates **Pods**, not `Deployment` objects. Always check `kubectl describe replicaset -n <ns>` or `kubectl get events -n <ns> --sort-by=.lastTimestamp` for `FailedCreate` events whenever new replicas fail to appear!

---

## Common Pitfalls & Production Gotchas

1. **Changes Never Apply Retroactively to Running Pods:** Creating, editing, or deleting a `LimitRange` only affects **newly admitted** Pods (and in-place Pod vertical scaling updates). Existing running Pods keep their previously injected resources until a rollout (`kubectl rollout restart deployment/<name>`) recreates them.
2. **Multiple `LimitRange` Objects Cause Non-Deterministic Defaults:** While Kubernetes allows multiple `LimitRange` objects in the same Namespace (enforcing the strictest `min`/`max` union during validation), having two `LimitRange` objects define different `default` or `defaultRequest` values leads to unpredictable mutation depending on which object `LimitRanger` processes first. Keep **one `LimitRange` per Namespace**.
3. **`initContainers` Must Also Obey `Container` Limits:** Every `initContainer` in a Pod receives `default` / `defaultRequest` values and is validated against `type: Container` `min`, `max`, and `maxLimitRequestRatio` rules. Furthermore, a Pod's effective resource footprint checked against `type: Pod` is the **higher** of the highest single `initContainer` (or summed concurrent sidecar init containers) and the sum of regular `containers`.
4. **Node Allocatable Capacity Is Not Checked by `LimitRange`:** Setting `max.memory: 64Gi` inside a `LimitRange` will let `kube-apiserver` admit a `48Gi` Pod even if your worker nodes only have `16Gi` of RAM—leaving the Pod stuck in `Pending` (`Insufficient memory`) forever. Always align `LimitRange` `max` ceilings below your actual worker node **Allocatable** capacity (`kubectl describe node`).
5. **Exposing Injected Limits to Runtimes:** Languages like Java (`-XX:MaxRAMPercentage`), Go (`GOMEMLIMIT` via [Downward API](/posts/2026-11-25-kubernetes-downwordapi/)), and Node.js benefit automatically when `LimitRanger` injects cgroup memory limits rather than letting runtimes size heaps against total host RAM.

---

## Quick Reference Cheat Sheet

| Operational Goal | `LimitRange` / `kubectl` Snippet |
| :--- | :--- |
| Prevent `BestEffort` Pods | Set `default` + `defaultRequest` under `type: Container` |
| Force `Guaranteed` QoS by default | Set `default` == `defaultRequest` for both `cpu` and `memory` |
| Prevent extreme memory overcommit | Set `maxLimitRequestRatio: { memory: "2" }` |
| Block tiny/huge cloud PVCs | Set `min.storage: 1Gi` & `max.storage: 200Gi` under `type: PersistentVolumeClaim` |
| Check why a `Deployment` has `0` Pods | `kubectl get events -n <ns> --field-selector reason=FailedCreate` |
| See if `LimitRanger` mutated a Pod | Check annotation `kubernetes.io/limit-ranger` on the Pod |

---

## Key Takeaways

1. **Enforce per-object guardrails early:** `LimitRange` protects worker nodes and cloud storage budgets by bounding individual `Container`, `Pod`, and `PersistentVolumeClaim` specs at admission time.
2. **Watch the `requests`-only trap:** If a Namespace defines a `default` limit (e.g., `512Mi`), a Pod specifying `requests: 1Gi` without `limits` will fail admission because `1Gi > 512Mi`.
3. **Keep one `LimitRange` per Namespace:** Consolidate `Container`, `Pod`, and `PersistentVolumeClaim` entries into a single manifest to avoid conflicting default mutations.
4. **Always pair with `ResourceQuota`:** `LimitRange` bounds individual Pods and injects defaults so developer manifests stay concise, while `ResourceQuota` caps total Namespace consumption across all replicas.
5. **Check ReplicaSet `FailedCreate` events:** Admission rejections happen when `ReplicaSet` controllers create Pods, not when `Deployment` YAML is applied.

---

## References & Further Reading

1. **[Kubernetes Limit Ranges Concept Guide](https://kubernetes.io/docs/concepts/policy/limit-range/)** — Official architectural overview of `LimitRange`, `LimitRanger`, and container/Pod/PVC constraints.
2. **[Configure Default Memory Requests and Limits for a Namespace](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/memory-default-namespace/)** — Detailed walkthrough of all four request/limit defaulting scenarios.
3. **[Configure Default CPU Requests and Limits for a Namespace](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/cpu-default-namespace/)** — Detailed walkthrough of all four request/limit defaulting scenarios.
4. **[Configure Minimum and Maximum CPU Constraints for a Namespace](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace/)** — Official task guide for `min` and `max` enforcement.
5. **[Configure Minimum and Maximum Memory Constraints for a Namespace](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/memory-constraint-namespace/)** — Official task guide for `min` and `max` enforcement.
6. **[LimitRanger Admission Controller Reference](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#limitranger)** — Upstream documentation on mutating and validating admission behavior.
7. **[Kubernetes Downward API Guide](/posts/2026-11-25-kubernetes-downwordapi/)** — How to expose `LimitRange`-injected CPU and memory limits to application runtimes via `resourceFieldRef`.
