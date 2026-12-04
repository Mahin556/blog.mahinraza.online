---
title: "Linux Network Namespaces and veth Pairs: How Container and Kubernetes Pod Isolation Really Works"
description: "Hands-on deep dive into Linux network namespaces (ip netns) and virtual Ethernet (veth) pairs—covering kernel stack isolation, the Kubernetes pause sandbox container, loopback gotchas, and wiring two namespaces from scratch."
date: 2026-12-01
category: "Kubernetes & Containers"
tags:
  - Linux
  - Networking
  - Containers
  - Kubernetes
  - Network Namespaces
  - veth
  - CNI
  - DevOps
draft: false
---

A "container" does not exist as a single object inside the Linux kernel. Instead, container runtimes (`containerd`, `CRI-O`, `Docker`) assemble containers out of kernel isolation primitives: **cgroups** cap CPU and memory, **mount/PID/UTS namespaces** isolate filesystems and process trees, and **network namespaces (`netns`)** isolate the network stack.

Paired with **virtual Ethernet (`veth`) interfaces**—virtual patch cables that cross namespace boundaries—network namespaces form the exact foundation of every Docker container and every Kubernetes Pod.

> **Related Articles:** 
- [Building Container Networking From Scratch with a Linux Bridge (br0): How docker0 and cni0 Work](/posts/2026-12-01-linux-bridge-container-networking-lab/)

---

## What a Linux Network Namespace (`CLONE_NEWNET`) Isolates

By default, every process on a freshly booted Linux machine runs inside the **root (default) network namespace**, sharing the host's physical NICs (`eth0`, `enp0s8`), routing table, and port space. When the kernel creates a new network namespace (`ip netns add` or the `clone(CLONE_NEWNET)` syscall), that namespace receives its own completely independent copy of:

1. **Network Devices / Interfaces:** Starts with **only** a down loopback device (`lo`)—host NICs like `enp0s8` are completely invisible inside it.
2. **IPv4 and IPv6 Protocol Stacks:** Independent ARP/neighbor caches, sysctl parameters (`net.ipv4.*`), and socket buffers.
3. **IP Routing Tables:** Its own `ip route` table—empty until interfaces and routes are added.
4. **Firewall & Conntrack Rules:** Dedicated `iptables`, `nftables`, and connection-tracking tables isolated from the host firewall.
5. **TCP & UDP Port Numbers (Sockets):** Ten containers on the same host can all bind `0.0.0.0:80` simultaneously without `Address already in use` errors because each listens inside its own network namespace!

---

## How Kubernetes Pods Share a Single Network Namespace (`pause`)

In Docker, every `docker run` container typically gets its own network namespace. **Kubernetes works differently:** the scheduling unit is a **Pod**, and all containers inside a Pod share **one network namespace**:

```mermaid
flowchart TB
  subgraph WorkerNode["Kubernetes Worker Node (Root Network Namespace)"]
    HostEth["Host NIC · enp0s8 (192.168.56.11)"]
    Bridge["CNI Bridge · cni0 / br0 (172.16.0.1)"]
    VethHost["veth10 (Host Peer)"]

    subgraph PodNetns["Shared Pod Network Namespace (Pod IP: 172.16.0.2)"]
      Pause["pause Sandbox Container (Holds netns open)"]
      App["App Container (Listens on :8080)"]
      Sidecar["Envoy / Log Sidecar (Listens on :15001 · dials 127.0.0.1:8080)"]
      VethPod["eth0 / veth11 (172.16.0.2/24)"]
      Lo["lo (127.0.0.1)"]
    end

    VethPod <-->|"Virtual Patch Cable (veth pair)"| VethHost
    VethHost --- Bridge
  end
```

Why does `crictl ps` on a worker node always show a tiny **`registry.k8s.io/pause`** container alongside your application container?
- When `kubelet` creates a Pod (`RunPodSandbox`), the runtime launches `pause` first—a ~300 KB binary whose sole job is executing `pause()` forever to keep `/var/run/netns/<pod-id>` alive.
- The **CNI plugin** attaches a `veth` cable and IP address to `pause`'s network namespace.
- Your `initContainers`, main `app` container, and sidecars join `pause`'s existing network namespace. Even if your `app` container crashes (`CrashLoopBackOff`) and restarts five times, **`pause` stays up, preserving the Pod's IP address and `veth` interface** across container restarts!

---

## Virtual Ethernet (`veth`) Pairs: Kernel Patch Cables

An isolated network namespace with zero external interfaces is an air-gapped island—it cannot send or receive a single packet outside itself. Linux connects namespaces using **`veth` (Virtual Ethernet) pairs**:

- `veth` devices are **always created in linked pairs** (for example, `veth10` ↔ `veth11`).
- Think of a `veth` pair as a **virtual Cat6 patch cable**: any Ethernet frame transmitted into `veth11` immediately pops out of `veth10`, and vice versa.
- Because the two ends of a `veth` pair can live in **different network namespaces**, placing `veth11` inside a container namespace and keeping `veth10` in the host namespace punches a clean Layer-2 pipe between them!
- **Lifecycle rule:** Neither end can exist alone—if you delete `veth10` on the host (`sudo ip link delete veth10`), the kernel automatically destroys `veth11` inside the namespace.

---

## Hands-On Lab: Wiring Two Namespaces Point-to-Point

Before introducing bridges in [Part 5](/posts/2026-12-01-linux-bridge-container-networking-lab/), let's build the simplest possible container network on any Linux VM: two isolated namespaces (`NS1` and `NS2`) connected directly back-to-back with a single `veth` cable:

```mermaid
flowchart LR
  subgraph Host["Ubuntu Host (Root Namespace)"]
    subgraph NS1Box["Namespace: NS1"]
      Lo1["lo (127.0.0.1)"]
      V1["veth-ns1 (10.200.0.1/24)"]
    end

    subgraph NS2Box["Namespace: NS2"]
      V2["veth-ns2 (10.200.0.2/24)"]
      Lo2["lo (127.0.0.1)"]
    end

    V1 <-->|"Direct veth Patch Cable"| V2
  end
```

### Step 1: Create Two Isolated Network Namespaces

```bash
sudo ip netns add NS1
sudo ip netns add NS2

# Verify bind-mounted namespace handles under /var/run/netns/
ip netns show
ls -l /var/run/netns/
```

Inspect `NS1`'s interfaces right after creation using `ip netns exec <name> <command>`:

```bash
sudo ip netns exec NS1 ip link show
```

```text
1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

Notice two critical details:
1. The host's `eth0`/`enp0s8` interface is nowhere to be seen.
2. Even the loopback device `lo` starts in **`state DOWN`**!

> **The `lo` Interface Gotcha:** If you forget to bring `lo` up inside a manually created namespace, even `ping 127.0.0.1` or an app health check dialing `localhost` inside that namespace will fail with `Network is unreachable`! Always bring `lo` up:

```bash
sudo ip netns exec NS1 ip link set lo up
sudo ip netns exec NS2 ip link set lo up
sudo ip netns exec NS1 ping -c 1 127.0.0.1
```

### Step 2: Create a `veth` Pair and Move Ends Into `NS1` and `NS2`

Create the `veth` pair in the root namespace first:

```bash
sudo ip link add veth-ns1 type veth peer name veth-ns2
ip link show type veth
```

```text
4: veth-ns2@veth-ns1: <BROADCAST,MULTICAST,M-DOWN> mtu 1500 qdisc noop state DOWN ...
5: veth-ns1@veth-ns2: <BROADCAST,MULTICAST,M-DOWN> mtu 1500 qdisc noop state DOWN ...
```

Notice the `@` notation (`veth-ns1@veth-ns2`): the kernel tracks each end's peer by interface index (`ifindex`). Now plug one end into `NS1` and the other into `NS2`:

```bash
sudo ip link set veth-ns1 netns NS1
sudo ip link set veth-ns2 netns NS2

# Both disappear from the host's root namespace!
ip link show type veth
```
```bash
# Verify each namespace sees its own end of the cable:
sudo ip netns exec NS1 ip link show
sudo ip netns exec NS2 ip link show

```

### Step 3: Assign IP Addresses and Bring Both Ends `UP`

Assign `/24` addresses from `10.200.0.0/24` and bring both ends online:

```bash
sudo ip netns exec NS1 ip addr add 10.200.0.1/24 dev veth-ns1
sudo ip netns exec NS2 ip addr add 10.200.0.2/24 dev veth-ns2

sudo ip netns exec NS1 ip link set dev veth-ns1 up
sudo ip netns exec NS2 ip link set dev veth-ns2 up
```

As soon as an interface with a `/24` CIDR comes `UP`, the Linux kernel automatically inserts a **connected link-scope route** (`10.200.0.0/24 dev veth-ns1 proto kernel scope link src 10.200.0.1`) into each namespace's routing table:

```bash
sudo ip netns exec NS1 ip route show
```

### Step 4: Test ICMP and HTTP Across Namespaces

```bash
# Test Layer-3 ICMP connectivity from NS1 -> NS2
sudo ip netns exec NS1 ping -c 2 10.200.0.2

# Start a one-line Python HTTP server on port 80 inside NS2
sudo ip netns exec NS2 python3 -m http.server 80 &
HTTP_PID=$!

# Fetch over HTTP from NS1 — while the host itself CANNOT reach 10.200.0.2!
sudo ip netns exec NS1 curl -I http://10.200.0.2:80

# Clean up the background HTTP server
sudo kill "$HTTP_PID"
```

### Bonus Trick: Finding Which Host `veth` Belongs to Which Container

On a real Kubernetes node with 40 Pods, the host has 40 `veth*` interfaces (`veth8a3f1c@if2`, `cali9b2d1e@if4`, etc.). How do you trace which host interface connects to a specific container? Compare `ifindex` numbers!

```bash
# Inside the container/namespace, check eth0's peer index (@if<N>)
sudo ip netns exec NS1 ip link show
# Example: 5: veth-ns1@if4 -> peer has index 4!
```

On the host, look up interface `#4` (`ip link show | grep "^4:"`)—that's your exact host-side cable end!

### Step 5: Clean Up Lab Resources

Deleting a network namespace automatically tears down virtual interfaces exclusively inside it:

```bash
sudo ip netns delete NS1
sudo ip netns delete NS2
ip netns show
```

---

## Why Direct `veth` Cables Alone Don't Scale

Connecting two namespaces directly with one `veth` pair worked great—but what happens when a Kubernetes node runs **50 Pods** that all need to talk to each other *and* to the host?
- Wiring full-mesh point-to-point `veth` pairs between `N` namespaces would require `N × (N - 1) / 2` cables (**1,225 `veth` pairs** and 49 interfaces per Pod for just 50 Pods!).
- Just like physical PCs in an office don't run 49 Ethernet cables to every coworker's desk, containers plug one end of their `veth` cable into a central **in-kernel Layer-2 virtual switch**: a **Linux Bridge (`br0`)**—which we build next in [Part 5](/posts/2026-12-01-linux-bridge-container-networking-lab/).

---

## Key Takeaways

- A **Linux network namespace (`ip netns`)** isolates devices, IP stacks, routing tables, firewall chains, and TCP/UDP ports inside the shared host kernel.
- Kubernetes creates **one shared network namespace per Pod** (anchored by the `pause` container), letting app and sidecar containers communicate over `localhost` while sharing a single Pod IP.
- A **`veth` pair** acts as a bidirectional virtual patch cable connecting an isolated namespace to another namespace or host bridge.
- Always bring `lo` up (`ip link set lo up`) inside custom network namespaces so `127.0.0.1` bindings work.

---

## Series Navigation

- **Series Hub:** [Kubernetes and Container Networking Guide](/posts/2026-12-01-kubernetes-and-container-networking-guide/)
- **Previous Part:** [Switches, Routers, NAT, and Virtual Networking Explained](/posts/2026-12-01-network-devices-switches-routers-nat-and-vm-virtual-networking/)
- **Next Part:** [Building Container Networking From Scratch with a Linux Bridge (`br0`): How `docker0` and `cni0` Work](/posts/2026-12-01-linux-bridge-container-networking-lab/)
