---
title: "Linux ip route Command Guide: Kernel FIB Lookup, Static Routes, Blackholes, ECMP, and Path Tracing"
description: "Comprehensive practical guide to the Linux ip route command—covering longest-prefix match vs. metrics, all route types (unicast, blackhole, unreachable, throw), onlink cloud gateways, ECMP multipath, per-route MTU/TCP tuning, ip route get simulations, multiple routing tables, and save/restore workflows."
date: 2026-12-04
category: "Platform & Systems Engineering"
tags:
  - Linux
  - Networking
  - iproute2
  - Routing
  - SysAdmin
  - Cloud
  - Troubleshooting
  - DevOps
draft: false
---

Every IP packet that originates from or passes through a Linux host whether bound for a local LAN peer, an AWS/GCP transit gateway, a WireGuard tunnel, or a Kubernetes Pod subnet is steered by the kernel's **Forwarding Information Base (FIB)**. The **`ip route`** command (part of the [Linux `iproute2` suite](/posts/2026-12-03-linux-ip-command-iproute2-guide/)) is the primary interface for querying, programming, simulating, and tuning those kernel routing tables over Netlink.

This guide goes deep into `ip route`: how the Linux kernel actually picks winning routes, every subcommand and route type (`blackhole`, `unreachable`, `prohibit`, `onlink`), source IP selection, Equal-Cost Multi-Path (`nexthop`) load balancing, per-route MTU/MSS overrides, advanced `ip route get` packet simulations, and safe remote backup/restore patterns.

---

## How the Linux Kernel Selects a Route (The 3-Step Order)

Misunderstanding why one route beats another is one of the most common causes of production outages on multi-NIC VMs and VPN gateways. Whenever Linux routes a packet, it evaluates three strict layers **in order**:

1. **Policy Rules (`ip rule`) Pick the Table:** The kernel walks the Routing Policy Database from priority `0` upward (`local` table `255` first, then custom policy tables, then `main` table `254` at priority `32766`).
2. **Longest-Prefix Match (LPM) Always Wins Inside a Table:** Within the selected table, the most specific subnet mask **unconditionally wins**—`/32` beats `/24`, `/24` beats `/16`, and `/16` beats `default` (`0.0.0.0/0`). **Metric is completely ignored when prefix lengths differ!** A `/24` route with `metric 5000` will *always* beat a `/16` route with `metric 10`.
3. **Metric (`preference`) Breaks Ties Only Between Identical Prefixes:** When two routes in the same table have the **exact same destination prefix** (for example, two `default` `0.0.0.0/0` routes across primary `eth0` and backup `eth1`), the route with the **lowest `metric`** wins.

---

## Complete `ip route` Subcommand Reference

```bash
ip [ -4 | -6 ] [ -j ] [ -n NETNS ] route { COMMAND | help }
```

| Subcommand | Syntax | Behavior & When to Use It |
| :--- | :--- | :--- |
| **`show` / `list`** | `ip route show [FILTER]` | Lists routes in the `main` table (or `table <name\|all>`) matching optional prefix/interface/protocol filters |
| **`get`** | `ip route get DEST [from SRC] [iif IF]` | Runs a live kernel FIB lookup and prints the exact winning interface, gateway, source IP, and MTU |
| **`add`** | `sudo ip route add PREFIX ...` | Inserts a new route; **fails with `File exists`** if an identical `PREFIX` + `metric` + `tos` already exists |
| **`change`** | `sudo ip route change PREFIX ...` | Modifies attributes of an existing route; **fails with `No such process`** if the route does not exist |
| **`replace`** | `sudo ip route replace PREFIX ...` | **Idempotent create-or-update:** adds the route if missing or atomically updates it in place *(best for scripts)* |
| **`append`** | `sudo ip route append PREFIX ...` | Appends an additional route entry alongside an existing identical prefix/metric |
| **`del` / `delete`** | `sudo ip route del PREFIX [...]` | Deletes the matching route from the table |
| **`flush`** | `sudo ip route flush FILTER` | Bulk-deletes all routes matching `FILTER` (e.g., `proto static` or `dev eth1`) |
| **`save`** | `ip route save > routes.bin` | Exports raw binary Netlink route records to `stdout` for exact point-in-time backups |
| **`restore`** | `sudo ip route restore < routes.bin` | Replays binary Netlink records saved by `ip route save` back into the kernel |

*(Tip: To run any `ip route` command inside a container or sandbox namespace, pass `-n <name>`—see the [Linux `ip netns` Command Guide](/posts/2026-12-03-linux-ip-netns-command-guide/) for full details.)*

---

## Decoding Every Field in `ip route show`

Run `ip route show` (or `ip -c r`) on a typical cloud or lab Linux server:

```bash
ip route show
```

```text
default via 10.0.2.2 dev eth0 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev eth0 proto kernel scope link src 10.0.2.15 metric 100
10.50.0.0/16 via 10.0.2.254 dev eth0 proto static metric 200
169.254.169.254 via 10.0.2.1 dev eth0 proto dhcp src 10.0.2.15 metric 100 onlink
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
```

Here is what every attribute on those lines actually tells the kernel:

| Field | Example | Technical Meaning |
| :--- | :--- | :--- |
| **Destination** | `default` or `10.50.0.0/16` | Target CIDR prefix (`default` is shorthand for `0.0.0.0/0` on IPv4 or `::/0` on IPv6) |
| **`via <gw>`** | `via 10.0.2.2` | Layer-3 IP of the next-hop router whose MAC address Linux will look up via ARP/NDISC |
| **`dev <ifname>`** | `dev eth0` | Outbound network interface used to transmit frames |
| **`proto <origin>`** | `proto kernel` / `dhcp` / `static` | **Who installed the route** (metadata tag—does *not* mean TCP/UDP!): `kernel` (auto-created when NIC came up), `dhcp`, `ra` (IPv6 Router Advertisement), `static` (admin/config), `bgp`/`bird`/`zebra` (routing daemons) |
| **`scope <level>`** | `scope link` / `global` / `host` | Distance to destination: `host` (this machine only), `link` (directly connected L2 segment—no `via` router), `global` (routable across hops; omitted when `via` is set) |
| **`src <ip>`** | `src 10.0.2.15` | Preferred local source IP for unbound sockets originating traffic along this route |
| **`metric <N>`** | `metric 100` | Administrative distance / tie-breaker (`0` if omitted on IPv4; `1024` default on IPv6) |
| **`onlink`** | `onlink` | Tells the kernel to ARP directly for the `via` gateway on `dev` even if the gateway IP falls outside `dev`'s configured subnet |
| **`linkdown`** | `linkdown` | Warning flag indicating `dev` currently has no carrier (`LOWER_UP` is missing) |

---

## Adding, Updating, and Deleting Static Routes

### Standard Gateway (`via`) vs. Interface/Tunnel (`dev`) Routes

Use **`via <gateway-ip>`** on broadcast Ethernet/VPC interfaces where multiple hosts share the L2 segment; use **`dev <interface>`** without `via` on Layer-3 point-to-point tunnels (`wg0`, `tun0`, `ppp0`):

```bash
# Route a remote VPC or corporate subnet through a local next-hop router
# Tagging manual routes with "proto static" makes auditing/flushing them easy later!
sudo ip route replace 10.50.0.0/16 via 10.0.2.254 dev eth0 proto static metric 100

# Route a subnet directly into a Layer-3 WireGuard or TUN interface (no gateway IP needed)
sudo ip route replace 10.66.0.0/16 dev wg0 proto static

# Set or switch the default gateway atomically without dropping packets
sudo ip route replace default via 10.0.2.1 dev eth0 proto static metric 100

# Add a secondary backup default gateway on eth1 (higher metric = standby)
sudo ip route replace default via 192.168.10.1 dev eth1 proto static metric 500
```

> **Always Prefer `replace` Over `add` in Scripts:** If you run `sudo ip route add 10.50.0.0/16 via 10.0.2.254` twice, the second run aborts with `RTNETLINK answers: File exists`. Using `ip route replace` updates the gateway/attributes cleanly if the prefix+metric already exists, or creates it if missing.

### Deleting Routes Cleanly (`del`)

When only one route exists for a CIDR prefix, deleting by prefix alone is enough. When **multiple routes share the same prefix** (such as primary and backup `default` routes with different metrics), specify the `via` or `metric` so you don't delete the wrong one!

```bash
# Delete a unique subnet route
sudo ip route del 10.50.0.0/16

# Safely delete ONLY the backup default route (metric 500) without touching primary!
sudo ip route del default via 192.168.10.1 dev eth1 metric 500
```

### Controlling Outbound Source IP (`src`) on Multi-IP Interfaces

Suppose `eth0` holds primary IP `10.0.2.15/24` and a secondary allowlisted VIP `10.0.2.100/32`, and a partner firewall at `203.0.113.50` only accepts connections sourced from `10.0.2.100`:

```bash
sudo ip route replace 203.0.113.50/32 via 10.0.2.2 dev eth0 src 10.0.2.100 proto static
```

Now every outbound `curl`, database client, or health check from this host to `203.0.113.50` automatically binds `10.0.2.100` without changing application configs!

---

## Cloud Gateways (`onlink`) & ECMP Multipath Load Balancing

### Fixing `Error: Nexthop has invalid gateway` with `onlink`

On bare-metal cloud providers (Hetzner, OVH, Scaleway), `/32` public IPv4 VMs, and certain Kubernetes CNI setups (Calico), a host may have IP **`203.0.113.45/32`** while its upstream router sits at **`10.255.255.1`**. Normally, Linux rejects `via 10.255.255.1` because no connected subnet route tells the kernel how to reach `10.255.255.1` first.

Adding **`onlink`** instructs the kernel: *"Trust me—`10.255.255.1` is physically reachable on Layer 2 out `eth0`; send an ARP request directly on `eth0`"*!

```bash
sudo ip route replace default via 10.255.255.1 dev eth0 onlink
```

### Equal-Cost Multi-Path (`nexthop`) Load Balancing

When a router or Linux host has two active upstream links (`eth0` via `10.0.1.1` and `eth1` via `10.0.2.1`), you can distribute outbound/forwarded flows across both simultaneously using **`nexthop`** clauses with relative **`weight`** ratios:

```bash
# Split default traffic 2:1 across two upstream gateways (ECMP)
sudo ip route replace default proto static \
    nexthop via 10.0.1.1 dev eth0 weight 2 \
    nexthop via 10.0.2.1 dev eth1 weight 1
```

> **Flow-Safe L4 Hashing (`fib_multipath_hash_policy`):** On modern kernels (`Linux 4.12+`), enable Layer-4 5-tuple multipath hashing (`src IP`, `dst IP`, `proto`, `src port`, `dst port`) so different TCP connections to the *same* destination IP balance across links while packets within a single TCP connection stay ordered on one path:
> ```bash
> sudo sysctl -w net.ipv4.fib_multipath_hash_policy=1
> ```

---

## Non-Forwarding Route Types (`blackhole`, `unreachable`, `prohibit`, `throw`)

By default, `ip route add` creates a `unicast` route. However, Linux supports specialized route types that drop or redirect packets directly inside the FIB—at **wire speed, before higher-layer sockets**—making them invaluable for DDoS mitigation, bogon filtering, and fail-fast service isolation:

| Route Type | Kernel Action | Client Experience | Best Use Case |
| :--- | :--- | :--- | :--- |
| **`unicast`** *(default)* | Forwards via gateway or local link | Normal delivery | Standard routing |
| **`blackhole`** | **Silently drops** packets; sends zero ICMP replies | Connection hangs until timeout | Dropping abusive scanner/DDoS subnets without wasting outbound bandwidth or CPU on ICMP errors |
| **`unreachable`** | Drops packet and returns ICMP `Host/Net Unreachable` (`Type 3, Code 0/1`) | Fails **instantly** (`No route to host` / `EHOSTUNREACH`) | Blocking deprecated internal RFC 1918 subnets so microservices fail fast in `<1ms` instead of hanging 60s on TCP `SYN` retries! |
| **`prohibit`** | Drops packet and returns ICMP `Communication Administratively Prohibited` (`Code 13`) | Fails instantly (`EACCES` / `Permission denied`) | Signaling intentional policy blocks to internal diagnostic tools |
| **`local`** | Delivers packet to a local socket on *this* host | Treated as local IP (even for an entire `/24` Anycast/TPROXY block!) | Kernel `local` table (`255`) + transparent L4 proxies (Envoy/HAProxy `IP_TRANSPARENT` Anycast VIPs) |
| **`throw`** | Aborts lookup in current policy table and continues walking `ip rule` | Seamless fallback to lower-priority routing tables | Carving exceptions out of custom policy-routing tables |

```bash
# Silently sinkhole an external scanner CIDR
sudo ip route replace blackhole 198.51.100.0/24 proto static

# Fail-fast RFC 1918 leak protection (prevent private subnets from leaking out default WAN!)
sudo ip route replace unreachable 10.0.0.0/8 metric 9000 proto static
sudo ip route replace unreachable 172.16.0.0/12 metric 9000 proto static
sudo ip route replace unreachable 192.168.0.0/16 metric 9000 proto static
```

Notice how clever those `unreachable ... metric 9000` null routes are: any specific connected or VPN `/24` route inside `10.0.0.0/8` automatically wins by **Longest-Prefix Match**, while traffic to an unallocated `10.99.x.x` typo fails immediately inside the host instead of leaking out your public ISP default gateway!

---

## Per-Route MTU, MSS & TCP Stack Tuning

Instead of lowering your NIC's hardware MTU globally—penalizing fast LAN traffic just because one remote IPSec/GRE/VXLAN tunnel drops `1500`-byte packets—`ip route` lets you pin **Path MTU, TCP Maximum Segment Size (`advmss`), congestion windows, and congestion algorithms per destination subnet**:

```bash
# Clamp MTU to 1400 and TCP MSS to 1360 ONLY when talking to remote VPN subnet 10.80.0.0/16
# ("mtu lock" prevents rogue ICMP PMTU updates from raising it above 1400)
sudo ip route replace 10.80.0.0/16 via 10.0.2.254 dev eth0 \
    mtu lock 1400 advmss 1360

# Tune initial TCP congestion/receive windows for a high-latency cross-region replication link
sudo ip route replace 10.90.0.0/16 via 10.0.2.254 dev eth0 \
    initcwnd 20 initrwnd 20 quickack 1
```

---

## Advanced Filtering & Live Path Simulation (`show` Filters & `get`)

### Precision Filtering on Large Routing Tables (`exact`, `match`, `root`)

On BGP speakers (FRR/BIRD) or large Kubernetes clusters with hundreds of routes, `grep` can mislead you because it filters text rather than CIDR containment. Use `ip route`'s native prefix operators instead:

```bash
# 1. EXACT match: show only routes whose prefix is literally 10.20.0.0/16
ip route show to exact 10.20.0.0/16

# 2. MATCH (supernets): show EVERY route that could cover 10.20.5.42 (from /32 down to default 0.0.0.0/0!)
ip route show to match 10.20.5.42

# 3. ROOT (subnets): show 10.20.0.0/16 AND every more-specific /24 or /32 carved inside it
ip route show to root 10.20.0.0/16

# 4. Show only manually configured static routes or routes on one interface
ip route show proto static
ip route show dev eth0
```

### Simulating Real Packet Lookups with `ip route get`

Never guess which route wins—ask the kernel directly with **`ip route get`**:

```bash
# 1. Local egress packet lookup
ip route get 203.0.113.50
```

```text
203.0.113.50 via 10.0.2.2 dev eth0 src 10.0.2.100 uid 1000
    cache
```

```bash
# 2. Simulate a FORWARDED packet arriving on interface br0 from container IP 172.20.0.10
ip route get 8.8.8.8 from 172.20.0.10 iif br0

# 3. Simulate a packet carrying an iptables/nftables fwmark (e.g., WireGuard / Istio TPROXY mark)
ip route get 8.8.8.8 mark 0xca6c

# 4. Simulate L4 ECMP hash selection for a specific TCP source/destination port pair
ip route get 93.184.216.34 ipproto tcp sport 51244 dport 443

# 5. Parse the lookup cleanly as JSON in scripts
ip -j -p route get 8.8.8.8
```

---

## Working With Multiple Routing Tables (`local`, `all`, Custom Tables)

Running `ip route show` only displays the **`main` table (ID `254`)**. Linux actually maintains multiple tables—most notably the **`local` table (ID `255`)**, which holds `/32` `local` delivery routes and subnet broadcast routes for every IP configured on your machine:

```bash
# Inspect local IP delivery & broadcast routes (priority 0 — runs BEFORE main!)
ip route show table local

# Dump routes across EVERY routing table on the system at once
ip route show table all
```

### Creating a Dedicated Routing Table for a Secondary Interface or VPN

1. Register a human-readable table name in `/etc/iproute2/rt_tables` (or `/etc/iproute2/rt_tables.d/vpn.conf` on newer distros):

```bash
sudo mkdir -p /etc/iproute2/rt_tables.d
echo "210 corp_vpn" | sudo tee /etc/iproute2/rt_tables.d/corp_vpn.conf
```

2. Populate the `corp_vpn` table and direct matching traffic into it via `ip rule`:

```bash
# Add routes into table corp_vpn without touching the host's main default route
sudo ip route replace default dev wg0 table corp_vpn

# Route only traffic sourced from 10.66.0.2 (or marked with fwmark 0x20) via corp_vpn
sudo ip rule add from 10.66.0.2/32 lookup corp_vpn priority 1000

# Inspect your custom table
ip route show table corp_vpn
```

---

## Point-in-Time Backup, Restore & Reboot Persistence

### Atomic Snapshots Before Maintenance (`save` & `restore`)

Before refactoring routes or flushing static entries on a live server, capture a binary Netlink backup of the `main` routing table so you can restore it in one command:

```bash
# Save all IPv4 routes in main table to a binary Netlink snapshot
ip -4 route save > /tmp/ipv4-routes.backup

# Flush ONLY static routes (NEVER run bare "ip route flush main" over SSH!)
sudo ip -4 route flush proto static

# Re-inject saved routes back into the kernel
sudo ip -4 route restore < /tmp/ipv4-routes.backup
```

### Persisting Static Routes Across Reboots

Like all `iproute2` commands, `ip route` modifies **live kernel RAM only**. Once `ip route get` confirms your route works as intended, commit it to your distribution's network configuration manager:

#### Ubuntu Server (`Netplan` — `/etc/netplan/01-netcfg.yaml`)

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      routes:
        - to: 10.50.0.0/16
          via: 10.0.2.254
          metric: 100
        - to: 198.51.100.0/24
          type: blackhole
```

Apply safely with automatic 120-second rollback protection if SSH drops:

```bash
sudo netplan try
```

#### RHEL / Rocky / AlmaLinux (`NetworkManager` — `nmcli`)

```bash
sudo nmcli connection modify "System eth0" +ipv4.routes "10.50.0.0/16 10.0.2.254 100"
sudo nmcli connection up "System eth0"
```

---

## Common `ip route` Errors & Troubleshooting

| Error / Symptom | Root Cause | Fix |
| :--- | :--- | :--- |
| `Error: Nexthop has invalid gateway.` | The `via` gateway IP is not inside any directly connected subnet on `dev` (or `dev` is currently `DOWN`). | Verify `ip -br addr` shows `dev` is `UP` on the gateway's subnet—or append **`onlink`** on `/32` cloud VMs. |
| `RTNETLINK answers: File exists` | Used `ip route add` when a route with the same prefix + metric already exists. | Use **`sudo ip route replace ...`** instead of `add`. |
| `RTNETLINK answers: Network is unreachable` | No interface has a connected route to reach the specified `via` gateway (and `dev` wasn't specified with `onlink`). | Bring the interface `UP` and assign its CIDR IP *before* adding routes through its gateway. |
| `ip route get` looks right on a Linux router, **but forwarded packets vanish** | Either IPv4 forwarding is disabled, or strict **Reverse Path Filtering (`rp_filter=1`)** drops asymmetric packets! | Check `sysctl net.ipv4.ip_forward` (`1`) and set `net.ipv4.conf.all.rp_filter=2` (loose mode) on asymmetric multi-NIC hosts. |
| Lowering `metric` on a `/16` route still loses to an existing `/24` route | Longest-Prefix Match (`/24` > `/16`) **always** runs before `metric`! | Carve matching `/24` (or `/25` + `/25`) prefixes, or segregate traffic via `ip rule` policy tables. |

---

## Key Takeaways

- The Linux kernel evaluates **`ip rule` table priority first**, **Longest-Prefix Match (`/32` → `/0`) second**, and **`metric` last** (purely as a tie-breaker between identical prefix lengths).
- Always prefer **`ip route replace`** over `add` in scripts and tag manual entries with **`proto static`** so you can audit (`ip route show proto static`) or flush them cleanly.
- Leverage **`blackhole`** to silently drop hostile traffic, **`unreachable`** (at high metric) to fail-fast leaked RFC 1918 traffic, **`onlink`** for `/32` cloud gateways, and per-route **`mtu lock` / `advmss`** for tunnel subnets.
- Stop guessing which route wins—run **`ip route get <dest> [from <src> iif <if>]`** to test the live kernel FIB, then persist proven routes in Netplan or `nmcli`.
