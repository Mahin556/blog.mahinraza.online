---
title: "Kubernetes ResourceQuota Guide: Namespace Compute, Storage, Object, and Scoped Quotas"
description: "Complete production guide to Kubernetes ResourceQuota—covering compute, per-StorageClass storage, object-count, and GPU quotas, QoS and PriorityClass scopes, rolling-update surge sizing, and Prometheus alerting."
date: 2026-12-05
category: "Kubernetes & Containers"
tags:
  - Kubernetes
  - ResourceQuota
  - LimitRange
  - Resource Management
  - Multi-Tenancy
  - CKA
  - Containers
  - DevOps
draft: false
---

In a multi-tenant Kubernetes cluster shared across engineering teams, staging environments, and CI/CD runners, per-container limits alone cannot protect cluster capacity. Even when every Pod obeys a [LimitRange](/posts/2026-11-26-kubernetes-limit-range/), a misconfigured HorizontalPodAutoscaler, a runaway `CronJob` loop, or a developer provisioning twenty `LoadBalancer` Services can still exhaust worker node CPU/RAM, saturate `etcd` object storage, or rack up unexpected cloud bills.

A Kubernetes **`ResourceQuota`** enforces **hard aggregate ceilings across an entire Namespace**. Whenever a new Pod, `PersistentVolumeClaim`, `Service`, or API object would push cumulative Namespace consumption past its `spec.hard` budget, `kube-apiserver` rejects the admission request immediately with `403 Forbidden`—isolating noisy neighbors before they impact other tenants.

```mermaid
flowchart LR
  Req["Incoming Create / Update (Pod · PVC · Service)"] --> LR["1. LimitRanger (Inject default requests & limits)"]
  LR --> RQ["2. ResourceQuota Admission (used + delta <= spec.hard?)"]
  RQ -->|Within Budget| Etcd["Persisted to etcd"]
  RQ -->|Exceeds Quota| Deny["403 Forbidden (Exceeded Quota)"]
  Etcd --> Ctrl["ResourceQuotaController (kube-controller-manager syncs status.used)"]
  Ctrl -.-> RQ
```

---

## How `ResourceQuota` Works Under the Hood

Kubernetes implements `ResourceQuota` through two cooperating control-plane components:

1. **`ResourceQuota` Admission Controller (`kube-apiserver`):** Intercepts incoming creation and resource-modifying update requests synchronously. It evaluates whether `status.used + requested_delta <= spec.hard` across **all** matching `ResourceQuota` objects in the Namespace (if multiple quotas constrain the same resource, **the most restrictive ceiling wins**).
2. **`ResourceQuotaController` (`kube-controller-manager`):** Continuously watches Pods, PVCs, Services, and generic API objects across Namespaces and updates each `ResourceQuota` object's `status.used` ledger so usage stays accurate as Pods terminate or scale down.

> **Key Behavior:** Like `LimitRange`, `ResourceQuota` is enforced **strictly at admission time**. Lowering an existing `ResourceQuota` below current `status.used` will **never evict or kill** already-running Pods—it simply blocks new Pod creations until usage drops back below the new `hard` threshold.

---

## `ResourceQuota` vs. `LimitRange`

| Dimension | `ResourceQuota` | `LimitRange` |
| :--- | :--- | :--- |
| **Scope** | **Cumulative Namespace total** across all objects | **Single object** (`Container`, `Pod`, or `PVC`) |
| **Admission Phase** | **Validating only** | **Mutating + Validating** |
| **Protects Against** | Replica sprawl, runaway autoscalers, cloud `LoadBalancer` / `etcd` exhaustion | Oversized single Pods, `BestEffort` containers, tiny/giant individual PVCs |
| **Mandatory Explicit Specs?** | **Yes** — rejects Pods missing CPU/memory specs when compute quotas exist | **Resolves this automatically** by injecting `default` & `defaultRequest` |

---

## Compute Resource Quotas (CPU, Memory, Ephemeral Storage & GPUs)

Compute quotas cap the summed resource requests and limits of all **non-terminal Pods** in a Namespace (Pods that have completed with `Succeeded` or `Failed` phases stop counting against compute quotas):

| Resource Key | Shorthand Alias | What It Caps Across the Namespace |
| :--- | :--- | :--- |
| **`requests.cpu`** | `cpu` | Sum of `resources.requests.cpu` across all active containers |
| **`limits.cpu`** | — | Sum of `resources.limits.cpu` across all active containers |
| **`requests.memory`** | `memory` | Sum of `resources.requests.memory` across all active containers |
| **`limits.memory`** | — | Sum of `resources.limits.memory` across all active containers |
| **`requests.ephemeral-storage`** | — | Sum of node root-disk ephemeral storage requests |
| **`limits.ephemeral-storage`** | — | Sum of node root-disk ephemeral storage limits |
| **`hugepages-<size>`** | — | Total `hugepages-2Mi` or `hugepages-1Gi` requests |
| **`requests.<extended-resource>`** | — | Extended hardware devices such as `requests.nvidia.com/gpu` *(extended resources only use `requests.` in quotas)* |

### Declarative Compute & GPU Quota Example

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-budget
  namespace: ml-inference
spec:
  hard:
    requests.cpu: "16"
    limits.cpu: "32"
    requests.memory: "32Gi"
    limits.memory: "64Gi"
    requests.ephemeral-storage: "40Gi"
    limits.ephemeral-storage: "80Gi"
    requests.nvidia.com/gpu: "4"
```

> **The Missing-Requests Admission Rule:** Once `requests.cpu` or `limits.memory` is present in a `ResourceQuota`, **every container** (including `initContainers` and injected service-mesh sidecars) **must** specify that resource field, or `kube-apiserver` rejects the Pod (`must specify limits.memory`). Always deploy a companion [LimitRange](/posts/2026-11-26-kubernetes-limit-range/) with `default` and `defaultRequest` so developers and third-party sidecars don't fail admission!

---

## Storage Resource Quotas (Global & Per-`StorageClass`)

Storage quotas control both total `PersistentVolumeClaim` capacity and total claim counts—either globally across the Namespace or **granularly per `StorageClass`** (for example, allowing `2Ti` of standard `gp3` SSD storage while capping expensive high-IOPS `io2` NVMe volumes at `200Gi`):

| Quota Key Syntax | Description |
| :--- | :--- |
| **`requests.storage`** | Total storage capacity requested across **all** PVCs in the Namespace |
| **`persistentvolumeclaims`** | Total number of `PersistentVolumeClaim` objects in the Namespace |
| **`<sc-name>.storageclass.storage.k8s.io/requests.storage`** | Total storage requested by PVCs using `<sc-name>` |
| **`<sc-name>.storageclass.storage.k8s.io/persistentvolumeclaims`** | Maximum number of PVCs allowed on `<sc-name>` |

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: tiered-storage-quota
  namespace: analytics
spec:
  hard:
    # Overall Namespace storage ceiling
    requests.storage: "2Ti"
    persistentvolumeclaims: "25"

    # Standard gp3 SSD tier
    gp3.storageclass.storage.k8s.io/requests.storage: "1800Gi"
    gp3.storageclass.storage.k8s.io/persistentvolumeclaims: "20"

    # High-cost provisioned-IOPS io2 tier (strictly capped—or set to "0" to forbid completely!)
    io2.storageclass.storage.k8s.io/requests.storage: "200Gi"
    io2.storageclass.storage.k8s.io/persistentvolumeclaims: "2"
```

> **Blocking a `StorageClass` Per Tenant:** Setting `io2.storageclass.storage.k8s.io/persistentvolumeclaims: "0"` cleanly blocks a non-production Namespace from provisioning premium storage classes without needing external policy webhooks!

---

## Object Count Quotas (`etcd` & Cloud Cost Protection)

Object count quotas protect `etcd` from object sprawl (such as thousands of retained `Job` or `Secret` releases created by Helm/CI) and prevent accidental creation of billable cloud load balancers (`Service` of `type: LoadBalancer`):

| Shorthand / Generic Key | What It Counts |
| :--- | :--- |
| **`pods`** | Non-terminal `Pod` objects in the Namespace |
| **`services`** | All `Service` objects regardless of type |
| **`services.loadbalancers`** | Only `Service` objects with `spec.type: LoadBalancer` *(prevents cloud NLB/ALB bill shock)* |
| **`services.nodeports`** | Only `Service` objects with `spec.type: NodePort` (or `LoadBalancer` allocating NodePorts) |
| **`secrets`** / **`configmaps`** | Total `Secret` or `ConfigMap` objects |
| **`resourcequotas`** | Total `ResourceQuota` objects |
| **`count/<resource>.<group>`** | **Any standard or CRD API resource** (e.g., `count/deployments.apps`, `count/statefulsets.apps`, `count/jobs.batch`, `count/cronjobs.batch`, `count/ingresses.networking.k8s.io`) |

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: object-count-guardrails
  namespace: staging
spec:
  hard:
    pods: "60"
    services: "20"
    services.loadbalancers: "1"      # Allow only 1 shared Ingress/Gateway LoadBalancer!
    services.nodeports: "0"          # Forbid direct host NodePort exposure in staging
    secrets: "100"
    configmaps: "100"
    count/deployments.apps: "25"
    count/statefulsets.apps: "5"
    count/jobs.batch: "30"
    count/cronjobs.batch: "10"
    count/ingresses.networking.k8s.io: "15"
```

---

## Scoped Quotas & `PriorityClass` Filtering

By default, a `ResourceQuota` applies to every matching object in the Namespace. Adding **`scopes`** or **`scopeSelector`** lets you split a Namespace's budget by Pod lifecycle, QoS class, or `PriorityClass`:

### Built-In Quota Scopes

| Scope Name | Matches Pods Where... | Supported Quota Keys |
| :--- | :--- | :--- |
| **`Terminating`** | `spec.activeDeadlineSeconds >= 0` (time-bounded `Job` / `CronJob` Pods) | Compute + `pods` |
| **`NotTerminating`** | `spec.activeDeadlineSeconds` is unset (long-running `Deployment` / `StatefulSet` Pods) | Compute + `pods` |
| **`BestEffort`** | Pod has **`BestEffort`** QoS class (zero CPU/memory requests & limits) | **`pods` only** |
| **`NotBestEffort`** | Pod has **`Burstable`** or **`Guaranteed`** QoS class | Compute + `pods` |
| **`CrossNamespacePodAffinity`** | Pod uses cross-namespace `podAffinity` / `podAntiAffinity` topology terms | Compute + `pods` |

### Pattern A: Separating `NotBestEffort` Services from `BestEffort` Scratch Jobs

If you intentionally allow a small number of `BestEffort` debug or CI helper Pods **without** forcing resource specs on them, scope your compute quota to `NotBestEffort` and cap `BestEffort` by Pod count:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: guaranteed-and-burstable-compute
  namespace: dev-sandbox
spec:
  hard:
    requests.cpu: "8"
    limits.cpu: "16"
    requests.memory: "16Gi"
    limits.memory: "32Gi"
    pods: "30"
  scopes:
    - NotBestEffort
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: best-effort-pod-cap
  namespace: dev-sandbox
spec:
  hard:
    pods: "5"
  scopes:
    - BestEffort
```

*(Note: Do **not** configure a `Container` `LimitRange` with `default`/`defaultRequest` in this specific pattern, or `LimitRanger` will mutate every Pod into `Burstable`/`Guaranteed` before `BestEffort` scope matching runs.)*

### Pattern B: Partitioning Quota by `PriorityClass` (`scopeSelector`)

Prevent batch workloads from starving Tier-1 APIs inside the same Namespace by binding separate quotas to each `PriorityClass` via `scopeSelector` (`In`, `NotIn`, `Exists`, `DoesNotExist`):

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: critical-tier-quota
  namespace: payments
spec:
  hard:
    requests.cpu: "20"
    requests.memory: "40Gi"
    pods: "40"
  scopeSelector:
    matchExpressions:
      - scopeName: PriorityClass
        operator: In
        values: ["production-critical"]
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: background-workers-quota
  namespace: payments
spec:
  hard:
    requests.cpu: "4"
    requests.memory: "8Gi"
    pods: "10"
  scopeSelector:
    matchExpressions:
      - scopeName: PriorityClass
        operator: In
        values: ["batch-low"]
```

---

## Sizing Quotas for `RollingUpdate` Surge Headroom

One of the most frequent production incidents with `ResourceQuota` happens during routine `Deployment` rollouts:

1. A team runs a `4`-replica `Deployment` where each Pod requests `1` CPU and `2Gi` memory (`4` CPU, `8Gi` used).
2. Their Namespace `ResourceQuota` is sized tightly at `requests.cpu: "4"` and `requests.memory: "8Gi"`.
3. By default, Kubernetes `RollingUpdate` sets `maxSurge: 25%`—meaning `Deployment` tries to create a **5th surge Pod** (`5` CPU total) *before* terminating an old Pod.
4. `ResourceQuota` blocks the 5th Pod (`exceeded quota: requests.cpu`), stalling every deployment rollout indefinitely!

**Rule of Thumb:** Always budget **at least `25%` extra headroom** above steady-state replica usage in `ResourceQuota` (both compute and `pods` count)—or configure `maxSurge: 0` with `maxUnavailable: 1` on non-critical workloads when running near Namespace capacity.

---

## Imperative CLI, Inspection & Prometheus Alerting

### Imperative Creation & Live Inspection (`kubectl`)

On CKA exams or quick cluster administration tasks, use `kubectl create quota`:

```bash
# 1. Create a ResourceQuota imperatively (supports --scopes as well)
kubectl create quota team-alpha-quota \
  --hard=cpu=8,memory=16Gi,limits.cpu=16,limits.memory=32Gi,pods=25,services.loadbalancers=1 \
  -n team-alpha

# 2. Preview YAML without applying
kubectl create quota team-alpha-quota \
  --hard=requests.cpu=4,requests.memory=8Gi,pods=10 \
  --scopes=NotTerminating \
  --dry-run=client -o yaml

# 3. View real-time Used vs. Hard quota utilization
kubectl get resourcequota -n team-alpha
kubectl describe resourcequota team-alpha-quota -n team-alpha
```

Sample `kubectl describe resourcequota` output:

```text
Name:                   team-alpha-quota
Namespace:              team-alpha
Resource                Used    Hard
--------                ----    ----
cpu                     3500m   8
limits.cpu              7       16
limits.memory           14Gi    32Gi
memory                  7Gi     16Gi
pods                    12      25
services.loadbalancers  1       1
```

### Troubleshooting Silent `Deployment` / `StatefulSet` Rejections

Just like `LimitRange`, `ResourceQuota` blocks **Pod creation**, not `Deployment` YAML updates—so `kubectl apply -f deployment.yaml` returns `configured` even when the Namespace is out of quota! Inspect `ReplicaSet` events immediately when new Pods fail to spawn:

```bash
kubectl get events -n team-alpha --field-selector reason=FailedCreate --sort-by=.lastTimestamp
```

### Proactive Saturation Alerts with `kube-state-metrics` (PromQL)

Don't wait for a production deployment or HPA scale-out to fail at `100%` quota. Alert teams at **`85%` quota utilization** using `kube_resourcequota` exposed by `kube-state-metrics`:

```promql
# Namespaces exceeding 85% of any hard ResourceQuota limit for 10+ minutes
(
  kube_resourcequota{type="used"}
  / ignoring(type)
  (kube_resourcequota{type="hard"} > 0)
) * 100 > 85
```

---

## Common Pitfalls & Production Gotchas

1. **Forgetting a Companion `LimitRange`:** Enabling compute quotas (`requests.cpu`, `limits.memory`, etc.) without a `LimitRange` breaks Helm charts, `kubectl run` debug Pods, and operator-created Job Pods that omit explicit resource blocks.
2. **Completed `Job` Pods Still Consume `pods` Count Until Cleaned Up? Verify Phase Rules:** Terminated Pods (`Succeeded` / `Failed`) release **compute** (`cpu`/`memory`) and standard **`pods`** quota, **but** retained `Job` objects still consume `count/jobs.batch`! Always set `ttlSecondsAfterFinished` on `Job` specs and `successfulJobsHistoryLimit` / `failedJobsHistoryLimit` on `CronJob` specs.
3. **Sidecar Injection Inflates Pod Totals:** Service meshes (Istio `istio-proxy`, Linkerd) and log/secret agents inject sidecar containers via mutating webhooks. Ensure your `ResourceQuota` accounts for sidecar CPU/memory overhead across every Pod replica.
4. **Cluster Overcommit Still Requires Capacity Planning:** `ResourceQuota` validates Namespace math against `etcd`, **not** physical node free space. If five Namespaces each hold a `32` CPU quota on a `64`-CPU cluster, all five quotas are valid—and Pods will wait in `Pending` (`Insufficient cpu`) if all teams burst simultaneously without Cluster Autoscaler / Karpenter capacity.
5. **Multiple Overlapping Quotas Apply the Strictest Limit:** If two `ResourceQuota` objects in the same Namespace both match a Pod, the Pod must satisfy **every** matching quota simultaneously.

---

## Quick Reference Cheat Sheet

| Goal | `ResourceQuota` Configuration / Command |
| :--- | :--- |
| Cap total CPU & RAM | `requests.cpu`, `limits.cpu`, `requests.memory`, `limits.memory` |
| Cap NVIDIA GPUs | `requests.nvidia.com/gpu: "2"` |
| Forbid Cloud LoadBalancers | `services.loadbalancers: "0"` |
| Forbid a premium `StorageClass` | `<sc>.storageclass.storage.k8s.io/persistentvolumeclaims: "0"` |
| Cap any API / CRD object count | `count/<resource-plural>.<api-group>: "<max>"` |
| Separate Job vs. Service budgets | `scopes: ["Terminating"]` vs. `scopes: ["NotTerminating"]` |
| Quick CKA imperative creation | `kubectl create quota <name> --hard=cpu=4,memory=8Gi,pods=10 -n <ns>` |

---

## Key Takeaways

1. **Cap aggregate blast radius per Namespace:** `ResourceQuota` enforces hard Namespace ceilings across compute, `StorageClass` tiers, GPUs, and `etcd`/cloud object counts.
2. **Pair every compute `ResourceQuota` with a `LimitRange`:** `LimitRange` injects container defaults and enforces per-Pod bounds, while `ResourceQuota` enforces the cumulative Namespace budget.
3. **Leave `25%+` surge headroom:** Account for `RollingUpdate` `maxSurge` Pods and injected service-mesh sidecars so routine deployments never deadlock at `100%` quota.
4. **Block expensive cloud primitives explicitly:** Use `services.loadbalancers` and `<sc>.storageclass.storage.k8s.io/*` keys to prevent accidental cloud NLB and high-IOPS volume sprawl.
5. **Monitor `kube_resourcequota` proactively:** Alert before `status.used / status.hard` hits `85%` so platform and app teams adjust budgets before HPA scale-outs fail.

---

## References & Further Reading

1. **[Kubernetes Resource Quotas Concept Guide](https://kubernetes.io/docs/concepts/policy/resource-quotas/)** — Official specification for compute, storage, object count, and scoped `ResourceQuota` enforcement.
2. **[Configure Memory and CPU Quotas for a Namespace](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/quota-memory-cpu-namespace/)** — Step-by-step upstream task walkthrough.
3. **[Configure Pod Quota for a Namespace](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/quota-pod-namespace/)** — Official guide to object-count quotas.
3. **[Configure Quotas for API Objects](https://kubernetes.io/docs/tasks/administer-cluster/quota-api-object/)**
4. **[Kubernetes LimitRange Guide](/posts/2026-11-26-kubernetes-limit-range/)** — Companion deep dive into `LimitRanger` default injection, per-object min/max bounds, and overcommit ratios.
5. **[Kubernetes ResourceQuota Scopes by Example](/posts/2026-11-27-kubernetes-resource-quota-scopes/)** — Step-by-step `kubectl` labs covering `PriorityClass`, `BestEffort`, `NotBestEffort`, `Terminating`, and `NotTerminating` quota scopes.
