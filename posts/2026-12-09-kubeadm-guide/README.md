---
title: "Complete kubeadm Command Reference Guide: Every Subcommand, Phase, and Flag Explained"
description: "Comprehensive CLI reference and practical guide to every Kubernetes kubeadm command—covering init, join, token, upgrade, certs, config, kubeconfig, reset, modular phases, and CKA workflows."
date: 2026-12-09
category: "Kubernetes & Containers"
tags:
  - Kubernetes
  - kubeadm
  - CLI
  - Cheat Sheet
  - Cluster Management
  - CKA
  - Containers
  - DevOps
draft: false
---

**`kubeadm`** is Kubernetes' official cluster lifecycle CLI designed to bootstrap, join, upgrade, and tear down conformant clusters following upstream best practices. It automates control-plane deployment (`kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, and stacked `etcd` static Pods), PKI certificate generation, bootstrap token authentication, and `CoreDNS` / `kube-proxy` add-ons.

By design, `kubeadm` focuses strictly on **Kubernetes cluster bootstrapping**, leaving underlying machine provisioning, container runtime installation (`containerd` / `CRI-O`), and CNI networking plugins (Calico, Cilium, Flannel) modular and under your control.

> **Deep-Dive Companion Guides:** For full step-by-step production runbooks on specific Day-2 operations, pair this command reference with [Upgrading a Kubernetes Cluster with kubeadm](/posts/2026-11-26-kubernetes-kubeadm-cluster-upgrade/), [Kubernetes kubeadm Certificate Management](/posts/2026-11-26-kubernetes-kubeadm-certs-management/), and [Building a Multi-Node Kubernetes Cluster Using LXC/LXD Containers](/posts/2026-11-24-kubernetes-cluster-using-lxc-containers/).

---

## `kubeadm` Command Lifecycle Map

```mermaid
flowchart LR
  Config["kubeadm config (Validate YAML · Pre-pull Images)"] --> Init["kubeadm init (Bootstrap Control Plane)"]
  Init --> Token["kubeadm token (Mint Join Tokens)"]
  Token --> Join["kubeadm join (Add Workers & HA Masters)"]
  Join --> Day2["Day-2 Operations"]
  Day2 --> Upgrade["kubeadm upgrade (plan · diff · apply · node)"]
  Day2 --> Certs["kubeadm certs (check-expiration · renew)"]
  Day2 --> Kubeconfig["kubeadm kubeconfig (Mint Client Configs)"]
  Day2 --> Reset["kubeadm reset (Clean Node Teardown)"]
```

### Complete Top-Level `kubeadm` Command Summary

| Command | Runs On | Primary Purpose |
| :--- | :--- | :--- |
| **`kubeadm init`** | First Control Plane | Initialize a brand-new Kubernetes control-plane node |
| **`kubeadm join`** | Workers & Additional Control Planes | Join a machine to an existing cluster via bootstrap token |
| **`kubeadm upgrade`** | Control Planes & Workers | Plan, diff, and apply minor or patch version upgrades |
| **`kubeadm token`** | Control Plane / Admin | Create, list, generate, and delete `kubeadm join` bootstrap tokens |
| **`kubeadm certs`** | Control Planes | Check expiration, renew PKI TLS certificates, or generate CSRs |
| **`kubeadm config`** | Any Node | Print default configs, migrate/validate schemas, and pre-pull images |
| **`kubeadm kubeconfig`** | Control Plane (needs `ca.key`) | Generate client `kubeconfig` files signed by the Cluster CA |
| **`kubeadm reset`** | Any Node | Revert all host state created by `kubeadm init` or `kubeadm join` |
| **`kubeadm version`** | Any Node | Print the `kubeadm` client binary version and Go build metadata |
| **`kubeadm completion`** | Any Node | Output shell tab-completion scripts (`bash`, `zsh`, `fish`, `powershell`) |

---

## 1. `kubeadm init` — Bootstrap the First Control-Plane Node

`kubeadm init` executes a sequence of preflight checks, generates `/etc/kubernetes/pki` certificates and kubeconfigs, writes static Pod manifests into `/etc/kubernetes/manifests/`, starts `kubelet`, uploads cluster configuration, and installs `CoreDNS` and `kube-proxy`.

### Essential `kubeadm init` Flags

| Flag | Description |
| :--- | :--- |
| `--apiserver-advertise-address <ip>` | Local IP address `kube-apiserver` listens and advertises on |
| `--control-plane-endpoint <dns-or-ip:port>` | Shared DNS name or Load Balancer VIP for multi-node HA control planes |
| `--apiserver-cert-extra-sans <list>` | Extra comma-separated IPs or DNS names added to `apiserver.crt` |
| `--pod-network-cidr <cidr>` | Pod IP range required by your CNI (e.g., `192.168.0.0/16` for Calico, `10.244.0.0/16` for Flannel) |
| `--service-cidr <cidr>` | ClusterIP Service range (defaults to `10.96.0.0/12`) |
| `--kubernetes-version <ver>` | Exact Kubernetes control-plane version to deploy (e.g., `v1.32.2`) |
| `--cri-socket <unix-path>` | Explicit CRI socket (e.g., `unix:///run/containerd/containerd.sock`) when multiple runtimes exist |
| `--upload-certs` | Encrypts and uploads control-plane PKI certs to `kubeadm-certs` Secret for 2 hours so HA masters can join |
| `--config <file.yaml>` | Path to declarative `InitConfiguration` / `ClusterConfiguration` YAML *(cannot mix with most CLI flags)* |
| `--dry-run` | Simulates `init` and prints generated manifests/certs to `/etc/kubernetes/tmp` without applying changes |
| `--skip-phases <phases>` | Skips specific phases (e.g., `--skip-phases=addon/kube-proxy` when running Cilium in kube-proxy-less mode) |
| `--ignore-preflight-errors <list>` | Bypasses specified preflight warnings/errors (e.g., `NumCPU,Mem` on tiny lab VMs) |

### Practical `kubeadm init` Examples

```bash
# 1. Standard single-control-plane cluster (Calico Pod CIDR)
sudo kubeadm init \
  --apiserver-advertise-address=192.168.56.11 \
  --pod-network-cidr=192.168.0.0/16 \
  --kubernetes-version=v1.32.2

# 2. High-Availability (HA) control plane behind a Load Balancer VIP (192.168.56.10:6443)
sudo kubeadm init \
  --control-plane-endpoint="k8s-api.lab.local:6443" \
  --upload-certs \
  --pod-network-cidr=192.168.0.0/16

# 3. Cilium eBPF cluster without kube-proxy, driven by declarative config file
sudo kubeadm init --config=kubeadm-config.yaml --skip-phases=addon/kube-proxy

# 4. Preview everything kubeadm init would generate without modifying the host
sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --dry-run
```

### `kubeadm init phase` — Running Individual Setup Steps Modularly

You can invoke any step of `kubeadm init` standalone during troubleshooting, custom PKI workflows, or certificate regeneration:

| Phase Subcommand | What It Executes |
| :--- | :--- |
| `kubeadm init phase preflight` | Runs root, swap, kernel module, port, and CRI socket checks only |
| `kubeadm init phase certs <all\|apiserver\|etcd-...>` | Generates CA and leaf TLS certificates inside `/etc/kubernetes/pki` |
| `kubeadm init phase kubeconfig <all\|admin\|kubelet\|...>` | Generates `/etc/kubernetes/*.conf` kubeconfig files |
| `kubeadm init phase etcd local` | Writes `/etc/kubernetes/manifests/etcd.yaml` static Pod manifest |
| `kubeadm init phase control-plane <all\|apiserver\|...>` | Writes `kube-apiserver`, `controller-manager`, and `scheduler` manifests |
| `kubeadm init phase kubelet-start` | Writes `/var/lib/kubelet/config.yaml`, `/var/lib/kubelet/kubeadm-flags.env`, and starts `kubelet` |
| `kubeadm init phase upload-config <all\|kubeadm\|kubelet>` | Uploads `ClusterConfiguration` and `KubeletConfiguration` ConfigMaps to `kube-system` |
| `kubeadm init phase upload-certs --upload-certs` | Re-uploads control-plane PKI certs (for 2h) so a new HA control-plane node can join |
| `kubeadm init phase mark-control-plane` | Applies `node-role.kubernetes.io/control-plane` label and taint |
| `kubeadm init phase bootstrap-token` | Configures RBAC and `cluster-info` ConfigMap for `kubeadm join` |
| `kubeadm init phase addon <all\|coredns\|kube-proxy>` | Installs or repairs `CoreDNS` or `kube-proxy` |
| `kubeadm init phase show-join-command` | Prints the `kubeadm join` command info |

---

## 2. `kubeadm join` — Add Worker or HA Control-Plane Nodes

`kubeadm join` connects a new node to the control plane, verifies the Cluster CA fingerprint (`--discovery-token-ca-cert-hash`), configures `kubelet` TLS bootstrap, and joins the cluster as either a worker or a secondary control-plane node.

### Essential `kubeadm join` Flags

| Flag | Description |
| :--- | :--- |
| `--token <id.secret>` | Bootstrap token used to authenticate temporarily during join |
| `--discovery-token-ca-cert-hash sha256:<hex>` | Verifies the root Cluster CA public key hash to prevent MITM attacks |
| `--discovery-token-unsafe-skip-ca-verification` | Skips CA hash validation *(lab-only—never use on untrusted networks)* |
| `--discovery-file <path-or-https-url>` | File-based discovery via an explicit kubeconfig file instead of a token |
| `--control-plane` | Joins the node as an **additional HA control-plane** instance instead of a worker |
| `--certificate-key <hex>` | Decryption key (printed by `--upload-certs`) used to download HA control-plane PKI certs |
| `--node-name <name>` | Overrides the node hostname registered in Kubernetes |
| `--cri-socket <unix-path>` | Specifies CRI runtime socket path explicitly |

### Practical `kubeadm join` Examples

```bash
# 1. Join a worker node
sudo kubeadm join 192.168.56.10:6443 \
  --token 9vr73a.a8uxyaju799qwdjv \
  --discovery-token-ca-cert-hash sha256:7c2e69131a36ae2a042a339b33381c6d0d43887e2de83720eff5359e26aec866

# 2. Join an additional HA control-plane node (requires --control-plane and --certificate-key)
sudo kubeadm join k8s-api.lab.local:6443 \
  --token 9vr73a.a8uxyaju799qwdjv \
  --discovery-token-ca-cert-hash sha256:7c2e69131a36ae2a042a339b33381c6d0d43887e2de83720eff5359e26aec866 \
  --control-plane \
  --certificate-key f8902e114ef118304e561c3ecd4d0b543adc226b7a07f675f56564185ffe0c07

# 3. Run individual join phases modularly (preflight, control-plane-prepare, kubelet-start, control-plane-join)
sudo kubeadm join phase preflight --config=join-config.yaml
```

> **Lost Your CA Cert Hash or `--certificate-key`?** Run these on an existing control-plane node to regenerate both in seconds:
> ```bash
> # Recompute --discovery-token-ca-cert-hash:
> openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt \
>   | openssl rsa -pubin -outform der 2>/dev/null \
>   | openssl dgst -sha256 -hex | sed 's/^.* /sha256:/'
>
> # Generate a fresh --certificate-key and re-upload HA control-plane certs (valid 2 hours):
> sudo kubeadm init phase upload-certs --upload-certs
> ```

---

## 3. `kubeadm token` — Manage Bootstrap Join Tokens

Bootstrap tokens stored in `kube-system` expire after **24 hours** by default. Whenever you scale out workers days or months after cluster creation, mint a new token with `kubeadm token`:

| Subcommand | Description |
| :--- | :--- |
| `kubeadm token create` | Creates a new bootstrap token on the API server |
| `kubeadm token create --print-join-command` | Creates a 24h token **and outputs the complete `kubeadm join` command** ready to copy-paste |
| `kubeadm token list` | Lists active bootstrap tokens and their remaining TTLs in `kube-system` |
| `kubeadm token delete <token-id>` | Immediately revokes and deletes one or more bootstrap tokens |
| `kubeadm token generate` | Prints a random `[a-z0-9]{6}.[a-z0-9]{16}` token locally without touching the cluster |

```bash
# Fastest way to add a worker node later: create a token & print the full join command
sudo kubeadm token create --print-join-command

# Create a short-lived 30-minute token with a description for automated autoscaling scripts
sudo kubeadm token create --ttl 30m --description "Spot worker scale-out token"

# List active tokens and delete an unused token
sudo kubeadm token list
sudo kubeadm token delete 9vr73a
```

---

## 4. `kubeadm upgrade` — Upgrade Control Planes and Workers

`kubeadm upgrade` handles minor (`v1.31 → v1.32`) and patch (`v1.32.1 → v1.32.2`) cluster upgrades after upgrading the `kubeadm` package on the node.

| Subcommand | Runs On | Description |
| :--- | :--- | :--- |
| `kubeadm upgrade plan [version]` | Primary Control Plane | Checks cluster upgradability, lists available versions, and previews component upgrades |
| `kubeadm upgrade diff <version>` | Control Plane | Shows exact unified `diff` changes to static Pod manifests before applying |
| `kubeadm upgrade apply <version>` | **First Control Plane Only** | Upgrades the primary control plane, renews local certs, and updates `CoreDNS` & `kube-proxy` |
| `kubeadm upgrade node` | **Secondary Control Planes & Workers** | Upgrades static Pods (on HA masters) and refreshes local `kubelet` config |
| `kubeadm upgrade node phase <phase>` | Secondary Control Planes & Workers | Runs `preflight`, `control-plane`, `kubeconfig`, `kubelet-config`, or `addon` individually |

```bash
# 1. Inspect available versions and preview manifest diffs on primary control plane
sudo kubeadm upgrade plan
sudo kubeadm upgrade diff v1.32.2

# 2. Upgrade the primary control-plane node (skip cert renewal only if using external CA)
sudo kubeadm upgrade apply v1.32.2

# 3. Upgrade any additional HA control-plane node OR worker node
sudo kubeadm upgrade node
```

---

## 5. `kubeadm certs` — Inspect, Renew, and Manage PKI Certificates

`kubeadm certs` inspects and rotates the 1-year leaf certificates inside `/etc/kubernetes/pki` and embedded client certificates inside `/etc/kubernetes/*.conf`.

| Subcommand | Description |
| :--- | :--- |
| `kubeadm certs check-expiration` | Displays expiration dates and remaining residual time for all certs and CAs |
| `kubeadm certs renew all` | Renews **all** local leaf certificates and embedded kubeconfig client certs for 1 year |
| `kubeadm certs renew <single-target>` | Renews one specific cert (`apiserver`, `apiserver-kubelet-client`, `apiserver-etcd-client`, `etcd-server`, `etcd-peer`, `etcd-healthcheck-client`, `front-proxy-client`, `admin.conf`, `super-admin.conf`, `controller-manager.conf`, `scheduler.conf`) |
| `kubeadm certs certificate-key` | Generates a random 32-byte hex key for `InitConfiguration.certificateKey` (`--upload-certs`) |
| `kubeadm certs generate-csr` | Generates private keys and `.csr` Certificate Signing Requests for offline External CA signing |

```bash
# Check how many days remain on every control-plane cert and CA
sudo kubeadm certs check-expiration

# Renew only the API server serving certificate, or renew everything on the node
sudo kubeadm certs renew apiserver
sudo kubeadm certs renew all

# Generate CSRs in /tmp/k8s-csrs when using a Corporate / Vault External CA
sudo kubeadm certs generate-csr --cert-dir=/tmp/k8s-csrs --kubeconfig-dir=/tmp/k8s-csrs
```

*(Remember: Always restart control-plane static Pods and copy `/etc/kubernetes/admin.conf` to `~/.kube/config` after running `kubeadm certs renew`!)*

---

## 6. `kubeadm config` — Declarative YAML Schemas & Image Pre-Pulling

For production automation (Terraform, Ansible, GitOps), pass `--config=kubeadm-config.yaml` instead of long CLI flag strings. `kubeadm config` generates starter templates, validates YAML schemas, migrates deprecated config versions, and pre-pulls control-plane container images.

| Subcommand | Description |
| :--- | :--- |
| `kubeadm config print init-defaults` | Prints a complete default `InitConfiguration` + `ClusterConfiguration` YAML |
| `kubeadm config print join-defaults` | Prints a default `JoinConfiguration` YAML |
| `kubeadm config print reset-defaults` | Prints a default `ResetConfiguration` YAML |
| `kubeadm config print upgrade-defaults` | Prints a default `UpgradeConfiguration` YAML |
| `kubeadm config validate --config <file>` | Validates syntax, types, and unknown fields in a `kubeadm` YAML file |
| `kubeadm config migrate --old-config <old> --new-config <new>` | Converts older API versions (e.g., `v1beta3`) to the current `v1beta4` schema |
| `kubeadm config images list` | Lists exact `registry.k8s.io` container images and tags required for a version |
| `kubeadm config images pull` | Pre-pulls all control-plane static Pod and `CoreDNS`/`pause` images onto the node |

```bash
# 1. Generate a starter kubeadm-config.yaml including KubeletConfiguration & KubeProxyConfiguration
kubeadm config print init-defaults \
  --component-configs KubeProxyConfiguration,KubeletConfiguration > kubeadm-config.yaml

# 2. Validate your customized YAML file before running kubeadm init
kubeadm config validate --config=kubeadm-config.yaml

# 3. Migrate a legacy v1beta3 config file to the latest kubeadm API version
kubeadm config migrate --old-config=old-v1beta3.yaml --new-config=migrated-v1beta4.yaml

# 4. List and pre-pull images (or point to an internal Harbor/ECR mirror via --image-repository)
kubeadm config images list --kubernetes-version=v1.32.2
sudo kubeadm config images pull --kubernetes-version=v1.32.2
sudo kubeadm config images pull --image-repository=harbor.internal.local/k8s
```

---

## 7. `kubeadm kubeconfig` — Generate Custom Client `kubeconfig` Files

`kubeadm kubeconfig user` signs a client X.509 certificate using the local `/etc/kubernetes/pki/ca.{crt,key}` and outputs a ready-to-use `kubeconfig` file to `stdout`—handy for service integrations, emergency node `kubelet.conf` recovery, or short-lived RBAC user credentials:

```bash
# Mint a 24-hour kubeconfig for user "ci-deployer" in RBAC group "devs"
sudo kubeadm kubeconfig user \
  --client-name="ci-deployer" \
  --org="devs" \
  --validity-period=24h > ci-deployer.kubeconfig

# Bind the group or user via RBAC so it has permissions:
kubectl create rolebinding ci-deployer-edit \
  --clusterrole=edit \
  --group=devs \
  --namespace=staging
```

---

## 8. `kubeadm reset` — Cleanly Tear Down a Node

When decommissioning a worker node or wiping a lab cluster to start fresh, `kubeadm reset` stops `kubelet`, removes control-plane/workload containers from CRI, unmounts `/var/lib/kubelet` volumes, removes the local `etcd` member from an HA cluster, and deletes `/etc/kubernetes/` and `/var/lib/etcd`.

*(Always run `kubectl drain <node> --delete-emptydir-data --force --ignore-daemonsets` and `kubectl delete node <node>` from an active control plane **before** resetting a node leaving a live cluster.)*

| Command / Flag | Description |
| :--- | :--- |
| `sudo kubeadm reset` | Interactive node teardown (prompts `[y/N]` confirmation) |
| `sudo kubeadm reset -f` | Non-interactive forced teardown for scripts (`--force`) |
| `--cri-socket <unix-path>` | Explicitly targets `containerd` or `cri-o` socket during cleanup |
| `--cleanup-tmp-dir` | Also wipes `/etc/kubernetes/tmp` directory |
| `kubeadm reset phase <phase>` | Runs `preflight`, `update-cluster-status`, `remove-etcd-member`, or `cleanup-node` individually |

### Complete Clean-Slate Teardown Snippet

`kubeadm reset` intentionally leaves CNI network configs, `iptables`/`nftables` rules, and `$HOME/.kube/config` untouched, clean those up right afterward so re-running `kubeadm init` starts from a spotless state:

```bash
# 1. Tear down kubeadm state non-interactively
sudo kubeadm reset -f --cleanup-tmp-dir

# 2. Remove leftover CNI plugin configs, CNI interfaces, and local kubeconfig
sudo rm -rf /etc/cni/net.d /var/lib/cni "$HOME/.kube"
sudo ip link delete cni0 2>/dev/null || true
sudo ip link delete flannel.1 2>/dev/null || true

# 3. Restart containerd and kubelet cleanly
sudo systemctl restart containerd
```

---

## 9. `kubeadm version`, `completion`, and Global Debugging Flags

### Version Inspection & Shell Autocompletion

```bash
# Print terse version (e.g., v1.32.2) or structured JSON/YAML build details
kubeadm version -o short
kubeadm version -o yaml

# Enable Bash tab-completion permanently (critical speed boost on CKA exams!)
kubeadm completion bash | sudo tee /etc/bash_completion.d/kubeadm >/dev/null
source /etc/bash_completion.d/kubeadm
```

### Verbose Logging (`-v`) When Troubleshooting Hangs

Every `kubeadm` command accepts Kubernetes `klog` verbosity flags (`-v=0` through `-v=9`). Whenever `kubeadm init`, `join`, or `upgrade` appears stuck waiting on `kubelet` or CRI:

- **`-v=2`:** Steady-state progress info
- **`-v=5`:** Detailed step execution, CRI calls, and preflight check diagnostics (**recommended first stop**)
- **`-v=8` / `-v=9`:** Full HTTP request/response payloads and headers to `kube-apiserver`

```bash
# Debug a failing join or init with detailed CRI and kubelet diagnostics
sudo kubeadm join 192.168.56.11:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash> -v=5
```
