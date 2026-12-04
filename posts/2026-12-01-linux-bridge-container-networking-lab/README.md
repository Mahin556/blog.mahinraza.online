---
title: "Building Container Networking From Scratch with a Linux Bridge (br0): How docker0 and cni0 Work"
description: "Step-by-step Linux lab building single-host container networking from scratch using ip netns, veth pairs, a kernel bridge (br0), default gateways, outbound NAT, and fixing the classic .0/24 bridge IP pitfall."
date: 2026-12-01
category: "Kubernetes & Containers"
tags:
  - Linux
  - Bridge Networking
  - Containers
  - Docker
  - Kubernetes
  - CNI
  - Networking
  - DevOps
draft: false
---

Whenever you install Docker on Linux, an interface named **`docker0`** (`172.17.0.1/16`) appears on your host. When you deploy Flannel or the standard CNI `bridge` plugin on Kubernetes, **`cni0`** appears. When you initialize LXD, **`lxdbr0`** appears.

All three are instances of the exact same Linux kernel feature: a **software Ethernet bridge (`type bridge`)**. In this hands-on lab, we reproduce single-node container networking completely from scratch—creating two container namespaces (`NS1` and `NS2`), plugging their `veth` cables into `br0`, setting up gateway routing and outbound NAT, and highlighting a subtle bridge IP mistake that trips up almost everyone building this lab for the first time.

> **Related Articles:** 
- [Linux Network Namespaces and veth Pairs: How Container and Kubernetes Pod Isolation Really Works](/posts/2026-12-01-linux-network-namespaces-and-veth-pairs-explained/)

---

## Single-Host Container Bridge Architecture

Instead of wiring containers directly to each other, every container gets **one** `veth` pair: one end lives inside the container namespace (`veth11`, `veth21`), and the host-side peer (`veth10`, `veth20`) plugs into `br0` as a switch port (`master br0`):

```mermaid
flowchart TB
  subgraph Host["Ubuntu Node (Root Network Namespace)"]
    subgraph NS1["Namespace NS1 (Container 1)"]
      Lo1["lo · 127.0.0.1"]
      V11["veth11 · 172.16.0.2/24 (gw: 172.16.0.1)"]
    end

    subgraph NS2["Namespace NS2 (Container 2)"]
      Lo2["lo · 127.0.0.1"]
      V21["veth21 · 172.16.0.3/24 (gw: 172.16.0.1)"]
    end

    V10["veth10 (master br0)"]
    V20["veth20 (master br0)"]
    BR0["Linux Bridge: br0 · Gateway IP: 172.16.0.1/24"]
    Fwd["Kernel IP Forwarding (ip_forward=1) + iptables MASQUERADE"]
    NIC["Host NIC · enp0s3 / enp0s8 (External / LAN)"]

    V11 <-->|"veth pair 1"| V10
    V21 <-->|"veth pair 2"| V20
    V10 --- BR0
    V20 --- BR0
    BR0 <--> Fwd <--> NIC
  end
```

Notice the **dual role** `br0` plays inside the Linux kernel:
1. **Pure Layer-2 Switch for East-West Container Traffic:** When `NS1` (`172.16.0.2`) sends packets to `NS2` (`172.16.0.3`), frames enter `veth10`, `br0` checks its MAC table, and forwards them straight out `veth20` at Layer 2.
2. **Layer-3 Default Gateway for North-South Traffic:** Assigning host IP **`172.16.0.1/24`** to `br0` itself gives the host kernel a virtual router leg inside `172.16.0.0/24`—so containers set `172.16.0.1` as their default gateway to reach the host, other nodes, or the internet!

---

## Step-by-Step Lab: Building `br0` Container Networking

Run these steps on any Ubuntu 22.04/24.04 VM or bare-metal Linux lab host.

### Step 1: Define Topology Variables

```bash
NS1="NS1"
NS2="NS2"

BRIDGE_SUBNET="172.16.0.0/24"
BRIDGE_IP="172.16.0.1"

NS1_IP="172.16.0.2"
NS2_IP="172.16.0.3"
```

### Step 2: Create Container Namespaces & `veth` Pairs

```bash
# 1. Create two isolated network namespaces
sudo ip netns add "$NS1"
sudo ip netns add "$NS2"
ip netns show

# 2. Create two veth patch cables
sudo ip link add veth10 type veth peer name veth11
sudo ip link add veth20 type veth peer name veth21
ip link show

# 3. Move one end of each cable into its respective namespace
sudo ip link set veth11 netns "$NS1"
sudo ip link set veth21 netns "$NS2"
```

### Step 3: Configure Container IPs and Bring Up Namespace Interfaces

```bash
# Assign /24 container IPs inside each namespace
sudo ip netns exec "$NS1" ip addr add "${NS1_IP}/24" dev veth11
sudo ip netns exec "$NS2" ip addr add "${NS2_IP}/24" dev veth21

# Bring up loopback and veth interfaces inside each namespace
sudo ip netns exec "$NS1" ip link set lo up
sudo ip netns exec "$NS2" ip link set lo up
sudo ip netns exec "$NS1" ip link set dev veth11 up
sudo ip netns exec "$NS2" ip link set dev veth21 up
sudo ip netns exec "$NS1" ip link show
sudo ip netns exec "$NS2" ip link show
```

### Step 4: Create `br0`, Attach Host-Side `veth` Ports, and Assign Gateway IP

```bash
# 1. Create the Linux software bridge
sudo ip link add br0 type bridge
ip link show

# 2. Plug host-side veth ends into br0 (just like switch ports!)
sudo ip link set veth10 master br0
sudo ip link set veth20 master br0

# 3. Assign the gateway host IP (172.16.0.1/24) to br0
sudo ip addr add "${BRIDGE_IP}/24" dev br0

# 4. Bring up br0 AND both host-side veth ports
sudo ip link set dev br0 up
sudo ip link set dev veth10 up
sudo ip link set dev veth20 up
```

> **Watch Out for the Classic `172.16.0.0/24` Bridge IP Bug!**
> A very common copy-paste mistake in lab scripts is running:
> ```bash
> # WRONG: Assigns the subnet NETWORK address (.0), not a usable gateway IP (.1)!
> sudo ip addr add $BRIDGE_SUBNET dev br0   # Evaluates to 172.16.0.0/24!
> ```
> Surprisingly, `ip addr add 172.16.0.0/24 dev br0` succeeds **without printing an error** on Linux! Same-bridge `NS1 ↔ NS2` pings will even appear to work (because Layer-2 switching ignores `br0`'s IP), **but** `br0` will not own `172.16.0.1`, so `ping 172.16.0.1` and every cross-subnet/tunnel route from `NS1` will silently fail!
>
> Always verify `ip -4 addr show dev br0` shows **`inet 172.16.0.1/24`** (`.1`, not `.0`). If you accidentally added `.0/24`, fix it immediately with:
> ```bash
> sudo ip addr del 172.16.0.0/24 dev br0
> sudo ip addr add 172.16.0.1/24 dev br0
> ```

### Step 5: Add Default Gateway Routes Inside Each Namespace

Right now `NS1` and `NS2` can already ping each other (`172.16.0.2 ↔ 172.16.0.3`) and `br0` (`172.16.0.1`), because all three sit inside `172.16.0.0/24`. However, if `NS1` tries to reach your host's main NIC IP (e.g., `192.168.56.11`) or another node (`172.16.1.2`), `NS1` returns `Network is unreachable` because it has no **default gateway**.

Point both namespaces' default route at `br0` (`172.16.0.1`):

```bash
sudo ip netns exec "$NS1" ip route add default via "$BRIDGE_IP" dev veth11
sudo ip netns exec "$NS2" ip route add default via "$BRIDGE_IP" dev veth21

# Verify routing table inside NS1
sudo ip netns exec "$NS1" ip route
```

```bash
default via 172.16.0.1 dev veth11 #Send traffic to destinations outside the local network through gateway 172.16.0.1 using veth11.
172.16.0.0/24 dev veth11 proto kernel scope link src 172.16.0.2 #The 172.16.0.0/24 network is directly reachable through veth11, using 172.16.0.2 as the source IP.
```

---

## Step 6: Verify Bridge Switching & Inspect Kernel MAC Tables

Run pings across the local bridge and watch `br0` populate its Layer-2 MAC Forwarding Database:

```bash
# Container 1 -> Bridge Gateway
sudo ip netns exec "$NS1" ping -W 1 -c 2 172.16.0.1

# Container 1 -> Container 2
sudo ip netns exec "$NS1" ping -W 1 -c 2 172.16.0.3

# Inspect attached bridge ports and learned MAC addresses
bridge link show br0
bridge fdb show br br0
```

---

## Optional Step 7: Give Containers Outbound Internet Access (SNAT)

Want `sudo ip netns exec NS1 curl https://example.com` or `ping 8.8.8.8` to reach the external internet just like Docker's `docker0`? Two host settings are required:

1. **Enable IPv4 Packet Forwarding** so the host kernel routes packets between `br0` and your outbound WAN NIC (for example, `enp0s3` or `eth0`).
2. **Add an `iptables` `MASQUERADE` (SNAT) Rule** so private `172.16.0.0/24` source IPs are rewritten to your host's outbound IP when leaving `br0`:

```bash
# Detect your host's default outbound interface automatically
WAN_IF=$(ip route show default | awk '/default/ {print $5; exit}')

# 1. Enable kernel L3 IP forwarding
sudo sysctl -w net.ipv4.ip_forward=1

# 2. Masquerade outbound container traffic NOT staying on br0
sudo iptables -t nat -A POSTROUTING -s 172.16.0.0/24 ! -o br0 -j MASQUERADE

# 3. Ensure FORWARD chain permits traffic in and out of br0 (crucial if Docker is installed!)
sudo iptables -I FORWARD -i br0 -j ACCEPT
sudo iptables -I FORWARD -o br0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

# Test external internet reachability from inside NS1!
sudo ip netns exec "$NS1" ping -c 2 8.8.8.8
```

*(Note: If you also want DNS hostname resolution like `curl https://mahinraza.online` inside `NS1`, create `/etc/netns/NS1/resolv.conf` containing `nameserver 8.8.8.8`—`ip netns exec` automatically bind-mounts `/etc/netns/<name>/resolv.conf` over `/etc/resolv.conf`!)*

---

## How Your Manual Lab Maps to Docker (`docker0`) & Kubernetes (`cni0`)

Everything you just typed by hand is **identical** to what container engines automate in milliseconds:

| Manual Lab Component | Docker Default Bridge | Kubernetes CNI `bridge` / Flannel |
| :--- | :--- | :--- |
| `ip netns add NS1` | Container `netns` created by `runc` | Pod `pause` sandbox `netns` |
| `br0` (`172.16.0.1/24`) | `docker0` (`172.17.0.1/16`) | `cni0` / `cbr0` (`node.spec.podCIDR` `.1/24`) |
| `veth10` ↔ `veth11` | `vethXXXX` (host) ↔ `eth0` (container) | `vethXXXX` (host) ↔ `eth0` (Pod) |
| `ip route add default via 172.16.0.1` | Configured by `libnetwork` | Configured by `/opt/cni/bin/bridge` (`isGateway: true`) |
| `iptables ... -j MASQUERADE` | Docker `POSTROUTING` rule | CNI `ipMasq: true` / `ip-masq-agent` (only for **non-cluster** CIDRs!) |

---

## Clean Up Single-Host Lab (Optional)

If you want to reset before running the multi-node Vagrant lab in Part 6:

```bash
sudo ip netns delete NS1
sudo ip netns delete NS2
sudo ip link delete br0
```

---

## Key Takeaways

- A **Linux bridge (`br0`)** acts simultaneously as a **Layer-2 virtual switch** between local container `veth` ports and a **Layer-3 default gateway** (`172.16.0.1/24`) into the host's routing engine.
- Never assign a `.0/24` subnet network ID to `br0`—always assign a usable host gateway IP (`.1/24`) and verify both `br0` and every host-side `veth*` port are `UP`.
- Pairing `net.ipv4.ip_forward=1` with an `iptables MASQUERADE` rule gives isolated namespaces full outbound internet access, replicating `docker0` from first principles.
