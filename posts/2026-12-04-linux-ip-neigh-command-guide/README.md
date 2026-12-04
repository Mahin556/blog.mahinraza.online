---
title: "Linux ip neigh Command Guide: ARP, IPv6 NDISC, NUD States, Proxy NDP, and Table Overflow Tuning"
description: "Comprehensive practical guide to the Linux ip neigh (ip neighbour) command—covering IPv4 ARP and IPv6 NDISC caches, the kernel NUD state machine (REACHABLE, STALE, DELAY, PROBE, INCOMPLETE, FAILED), timers (-s), static MACs, Proxy ARP/NDP, MAC conflict detection, and gc_thresh neighbor table tuning."
date: 2026-12-04
category: "Platform & Systems Engineering"
tags:
  - Linux
  - Networking
  - iproute2
  - ARP
  - IPv6
  - SysAdmin
  - Troubleshooting
  - DevOps
draft: false
---

Once [`ip rule`](/posts/2026-12-04-linux-ip-rule-command-guide/) and [`ip route`](/posts/2026-12-04-linux-ip-route-command-guide/) pick an outgoing interface and a Layer-3 next-hop IP address, Linux still cannot put an Ethernet frame onto the wire ([`ip link`](/posts/2026-12-04-linux-ip-link-command-guide/)) until it knows the **48-bit destination MAC address** of that next hop.

In the [Linux `iproute2` suite](/posts/2026-12-03-linux-ip-command-iproute2-guide/), **`ip neigh`** (short for **`ip neighbour`**) manages the kernel's unified **Neighbor Table**—handling both **IPv4 ARP** (Address Resolution Protocol) and **IPv6 NDP / NDISC** (Neighbor Discovery Protocol over ICMPv6). Unlike the deprecated `arp -an` utility (which was completely blind to IPv6, VXLAN FDB hints, and kernel reachability states), `ip neigh` exposes live Neighbor Unreachability Detection (`NUD`) states, confirmation timers, Proxy ARP/NDP entries, and real-time MAC-change events.

---

## Complete `ip neigh` Subcommand Reference

```bash
ip [ -4 | -6 ] [ -s ] [ -br ] [ -c ] [ -j ] [ -n NETNS ] neigh { COMMAND | help }
```

| Subcommand | Syntax | Behavior & When to Use It |
| :--- | :--- | :--- |
| **`show` / `list`** | `ip neigh show [dev IF] [to PREFIX] [nud STATE] [proxy]` | Lists cached ARP and IPv6 NDISC entries (add **`-s`** for age/confirmation timers and probe counts) |
| **`get`** | `ip neigh get IP dev IF [proxy]` | Queries a single kernel neighbor entry directly by IP and interface |
| **`add`** | `sudo ip neigh add IP lladdr MAC dev IF [nud STATE]` | Inserts a new neighbor entry (or `proxy` entry); **fails with `File exists`** if `IP` is already cached in any state |
| **`change`** | `sudo ip neigh change IP lladdr MAC dev IF [...]` | Updates an existing neighbor entry; fails if missing |
| **`replace`** | `sudo ip neigh replace IP lladdr MAC dev IF [nud STATE]` | **Idempotent create-or-overwrite:** updates an existing `STALE`/`INCOMPLETE` entry or creates a new one |
| **`del` / `delete`** | `sudo ip neigh del IP dev IF [proxy]` | Invalidates a neighbor entry (or removes a `permanent` / `proxy` entry) |
| **`flush`** | `sudo ip neigh flush [dev IF] [to PREFIX] [nud STATE]` | Purges dynamic neighbor entries matching the filter *(skips `permanent` and `noarp` entries by default)* |

*(Tip: Pass `-n <name>` to inspect neighbor caches inside containers or network namespaces—see the [Linux `ip netns` Command Guide](/posts/2026-12-03-linux-ip-netns-command-guide/).)*

---

## Dissecting `ip -s neigh show` Output

Run `ip -s neigh show` (`-s` reveals internal kernel timers, reference counts, and retry counters):

```bash
ip -s neigh show
```

```text
10.0.2.2 dev eth0 lladdr 52:54:00:12:35:02 ref 1 used 4/2/4 probes 0 REACHABLE
10.0.2.15 dev eth0 lladdr 08:00:27:9a:11:c4 used 412/398/398 probes 0 STALE
10.0.2.99 dev eth0 used 2/0/2 probes 3 INCOMPLETE
10.244.2.0 dev flannel.1 lladdr 6a:1c:90:02:11:04 extern_learn PERMANENT
fe80::5054:ff:fe12:3502 dev eth0 lladdr 52:54:00:12:35:02 ref 1 used 12/12/10 probes 0 router REACHABLE
```

### Field-by-Field Breakdown

| Token | Example | Technical Meaning |
| :--- | :--- | :--- |
| **Neighbor IP** | `10.0.2.2` / `fe80::...` | Layer-3 IPv4 or IPv6 address on the local link (either a LAN peer or next-hop router) |
| **`dev <ifname>`** | `dev eth0` | Local interface through which this neighbor is reached |
| **`lladdr <MAC>`** | `lladdr 52:54:00:12:35:02` | Resolved Layer-2 Link-Layer (MAC) address *(absent when state is `INCOMPLETE` or `FAILED`!)* |
| **`ref <N>`** | `ref 1` | Kernel reference count (number of active cached route exceptions / sockets holding this neighbor) |
| **`used X/Y/Z`** | `used 4/2/4` | Seconds elapsed since: **`X` = last packet sent** / **`Y` = reachability last confirmed** / **`Z` = entry last updated** |
| **`probes <N>`** | `probes 3` | Count of unanswered ARP/NDISC solicitation packets sent during current `INCOMPLETE` or `PROBE` cycle |
| **`router`** | `router` | IPv6 neighbor advertised itself with the Router flag (`R=1`) in ICMPv6 Neighbor/Router Advertisements |
| **`extern_learn`** | `extern_learn` | Programmed externally by a control-plane daemon (e.g., Kubernetes Flannel/Cilium VXLAN CNI or FRR EVPN) so kernel garbage collection never deletes it |
| **`offload`** | `offload` | Entry is offloaded into hardware switch ASIC silicon (`switchdev` / SmartNIC) |

> **How TCP Saves ARP Broadcasts (`used X/Y/Z`):** Linux implements RFC 4861 **upper-layer reachability confirmation**. Whenever an active TCP socket receives valid incoming `ACK` data making forward progress (`MSG_CONFIRM`), TCP notifies the neighbor subsystem directly—resetting the **`Y` (`confirmed`)** timer and keeping the gateway **`REACHABLE`** continuously without broadcasting new ARP requests every 30 seconds!

---

## The Kernel `NUD` State Machine Explained

Every `ip neigh` line ends with an uppercase **Neighbor Unreachability Detection (`NUD`)** state. Understanding how entries move through these states turns `ip neigh` into an instant Layer-2 diagnostic radar:

| NUD State | Is Traffic Flowing? | Exact Kernel Meaning & Transition Trigger |
| :--- | :--- | :--- |
| **`REACHABLE`** | **Yes** | Positive confirmation received within `base_reachable_time_ms` (randomized ~`15s–45s`, default base `30s`). Frames transmit immediately with zero ARP overhead. |
| **`STALE`** | **Idle (Healthy!)** | `base_reachable_time_ms` expired with no recent confirmation. **100% normal when idle—NOT an error!** Cached MAC stays ready for instant use. |
| **`DELAY`** | **Yes (Verifying)** | A new outbound packet just used a **`STALE`** MAC immediately (zero latency penalty!) and started a short ~`5s` (`delay_first_probe_time`) window waiting to see if TCP `ACK` confirms the peer passively. |
| **`PROBE`** | **Yes (Unicast Re-probing)** | No passive TCP `ACK` arrived during `DELAY`, so Linux is sending **unicast** ARP/NS packets directly to the cached MAC (`ucast_probes=3`, `1s` apart) to verify the peer didn't change MAC or go offline. |
| **`INCOMPLETE`** | **No (Waiting on Wire)** | First packet queued (`unres_qlen`), broadcast/multicast ARP/NS sent (`mcast_probes=3`), waiting for first reply. |
| **`FAILED`** | **No (Dead / Blocked!)** | All `mcast_probes` or `ucast_probes` went unanswered! Queued packets are dropped and Linux returns ICMP `Host Unreachable` (`No route to host`). |
| **`PERMANENT`** | **Yes (Static)** | Administratively pinned MAC (`ip neigh replace ... nud permanent`); kernel never probes or expires it. |
| **`NOARP`** | **Yes (L3 Point-to-Point)** | Interface needs no L2 resolution (`lo` loopback or pure L3 `wg0` / `tun0` links). |

### How to Diagnose `INCOMPLETE` and `FAILED` Immediately

Whenever `ping` or `curl` returns `Destination Host Unreachable` (or hangs 3 seconds then prints `No route to host`), check `ip neigh show nud incomplete` and `ip neigh show nud failed`:

- **Gateway IP (`10.0.2.1`) is `INCOMPLETE` / `FAILED`:** Your NIC is on the wrong VLAN, your subnet mask ([`ip address`](/posts/2026-12-04-linux-ip-address-command-guide/)) is wrong, or hypervisor/cloud security settings block L2 traffic.
- **Public Internet IP (`8.8.8.8`) shows up directly in `ip neigh` as `FAILED`!** Classic misconfiguration: someone added a route like `ip route add default dev eth0` *without* `via <gateway-ip>`, tricking Linux into sending local ARP requests for every IP on the internet!

---

## Filtering, Flushing, Static Pinning & VIP Failovers

### Fast Filtering Commands

```bash
# Compact colorized view of IP, interface, MAC, and NUD state
ip -br -c neigh show

# Show ONLY broken/unanswered neighbor lookups across all interfaces!
ip neigh show nud failed
ip neigh show nud incomplete

# Show ONLY currently active verified peers on eth0
ip neigh show dev eth0 nud reachable

# Inspect IPv6 neighbors vs. IPv4 ARP cache separately
ip -4 neigh show
ip -6 neigh show
```

### Safe Flushing & Deleting Entries

```bash
# Clear ONLY dead FAILED entries cluttering the table after a subnet scan
sudo ip neigh flush nud failed

# Flush all dynamic ARP/NDISC entries on eth0 (note: "permanent" entries are preserved!)
sudo ip neigh flush dev eth0

# Flush cached MAC for a single failover Virtual IP (VIP)
sudo ip neigh flush to 10.0.2.100/32 dev eth0
```

> **Subtle Difference Between `del` and `flush`:** Running `sudo ip neigh del 10.0.2.15 dev eth0` on a live dynamic entry doesn't erase the row from `ip neigh show` right away—it marks the entry **`FAILED`** until kernel garbage collection sweeps it! Use `sudo ip neigh flush to 10.0.2.15/32 dev eth0` when you want dynamic entries purged immediately, and use `sudo ip neigh del ...` specifically when removing **`PERMANENT`** or **`proxy`** entries (which `flush` intentionally skips!).

### Pinning Static `PERMANENT` Neighbor Entries

On high-security gateways, air-gapped industrial subnets, or custom VXLAN bridges where ARP spoofing must be impossible, pin static MAC mappings with `nud permanent`:

```bash
# Idempotently pin 10.0.2.1 to an exact hardware MAC address
sudo ip neigh replace 10.0.2.1 lladdr 52:54:00:12:35:02 nud permanent dev eth0

# Remove a permanent entry later (flush skips permanent entries; use del!)
sudo ip neigh del 10.0.2.1 dev eth0
```

### Announcing HA VIP Failovers to Peer Caches (Gratuitous ARP)

When moving a floating VIP (`10.0.2.100`) from Server A to Server B manually (outside VRRP/Keepalived), neighboring switches and Linux hosts will keep sending frames to Server A's `STALE`/`REACHABLE` MAC for up to 30–60 seconds unless Server B broadcasts an unsolicited **Gratuitous ARP** update:

```bash
# Broadcast 3 unsolicited Gratuitous ARP replies updating peers' neighbor caches immediately
sudo arping -U -c 3 -I eth0 10.0.2.100
```

*(Note: By default on Linux, `net.ipv4.conf.all.arp_accept=0` updates **existing** `ip neigh` entries when receiving a Gratuitous ARP, without letting random hosts flood brand-new unused entries into your cache!)*

---

## Proxy ARP & IPv6 NDP Proxying (`ip neigh add proxy`)

**The Cloud `/64` Problem:** Many dedicated server and VPS providers (Hetzner, OVH, Vultr, DigitalOcean) assign your VM an IPv6 `/64` block **on-link** rather than routing it *via* your VM's link-local IP. When the upstream datacenter router wants to deliver a packet to `2001:db8:100::50` (running inside a Docker container, LXC container, KVM guest, or WireGuard peer behind your host), the datacenter router sends an **ICMPv6 Neighbor Solicitation** on `eth0` asking: *"Who has `2001:db8:100::50`?"*

Because `2001:db8:100::50` lives on `br0` or `wg0` rather than `eth0`, your host stays silent—and inbound IPv6 to your container fails completely!

**The Fix (`ip neigh add proxy`):** Tell your host kernel to answer Neighbor Solicitations (IPv6 Proxy NDP) or ARP requests (IPv4 Proxy ARP) on `eth0` on behalf of that downstream container IP:

```bash
# 1. Enable IPv6 forwarding and NDP proxying on the external WAN interface
sudo sysctl -w net.ipv6.conf.all.forwarding=1
sudo sysctl -w net.ipv6.conf.eth0.proxy_ndp=1

# 2. Register the container/guest IPv6 address in eth0's proxy neighbor table
sudo ip -6 neigh add proxy 2001:db8:100::50 dev eth0

# 3. Ensure your host has a local/bridge/tunnel route to deliver the packet inward!
sudo ip -6 route replace 2001:db8:100::50/128 dev br0

# Verify active proxy ARP / NDP registrations (hidden from normal "ip neigh show"!)
ip -6 neigh show proxy
```

```text
2001:db8:100::50 dev eth0 proxy
```

*(The exact same pattern works for `/32` public IPv4 addresses routed into KVM/container guests using `net.ipv4.conf.eth0.proxy_arp_pvlan=1` or `proxy_arp=1` and `sudo ip -4 neigh add proxy <PUBLIC_IP> dev eth0`!)*

---

## Fixing `neighbor table overflow!` at Scale (`gc_thresh` Tuning)

On standard Linux distributions, the default ARP and IPv6 neighbor cache garbage-collection ceilings were sized decades ago for small `/24` LANs:

```bash
sysctl net.ipv4.neigh.default.gc_thresh1 \
       net.ipv4.neigh.default.gc_thresh2 \
       net.ipv4.neigh.default.gc_thresh3
```

```text
net.ipv4.neigh.default.gc_thresh1 = 128
net.ipv4.neigh.default.gc_thresh2 = 512
net.ipv4.neigh.default.gc_thresh3 = 1024
```

- **`gc_thresh1` (`128`):** Below 128 entries, the garbage collector doesn't bother running at all.
- **`gc_thresh2` (`512`):** Soft ceiling; entries older than 5 seconds are aggressively pruned.
- **`gc_thresh3` (`1024`):** **Hard ceiling!** The instant a Kubernetes worker node, LXD/KVM hypervisor, BGP router, or host on a flat `/16` VLAN exceeds **1,024** cached neighbors (`ip neigh show | wc -l`), the kernel refuses to allocate new ARP/NDISC entries, drops packets to new peers, and prints:

```text
kernel: neighbor: arp_cache: neighbor table overflow!
```

### Production Sysctl Fix (`/etc/sysctl.d/90-neigh-cache.conf`)

Raise all three IPv4 and IPv6 thresholds proportionally (keeping `gc_thresh1 : gc_thresh2 : gc_thresh3` at roughly `1 : 2 : 4`):

```ini
# /etc/sysctl.d/90-neigh-cache.conf — Sized for large K8s nodes, hypervisors, & /16 subnets
net.ipv4.neigh.default.gc_thresh1 = 2048
net.ipv4.neigh.default.gc_thresh2 = 4096
net.ipv4.neigh.default.gc_thresh3 = 8192

net.ipv6.neigh.default.gc_thresh1 = 2048
net.ipv6.neigh.default.gc_thresh2 = 4096
net.ipv6.neigh.default.gc_thresh3 = 8192
```

Apply immediately without rebooting:

```bash
sudo sysctl --system
```

---

## Live MAC-Conflict Detection & JSON Monitoring

### Catching Duplicate IP Conflicts or ARP Spoofing Live (`ip monitor neigh`)

If a VM randomly drops 50% of its pings on a LAN, another host or misconfigured DHCP static lease may be fighting over the same IP address! Stream real-time Netlink neighbor events with timestamps:

```bash
ip -ts monitor neigh dev eth0
```

If you see the same IP rapidly alternating between two different `lladdr` MAC addresses every few seconds, you have just caught a live **duplicate IP / ARP spoofing conflict** red-handed—plug the rogue MAC prefix (first 3 bytes, OUI) into your switch MAC table (`bridge fdb show` or switch CLI) to locate the offending machine!

### Automated Health Checks With JSON Output (`-j` + `jq`)

Count neighbor entries by NUD state in monitoring scripts or Prometheus textfile collectors without brittle regex parsing:

```bash
# Summarize total neighbor entries grouped by NUD state across the host
ip -j neigh show | jq 'group_by(.state[0]) | map({ state: .[0].state[0], count: length })'
```

```json
[
  { "state": "FAILED", "count": 1 },
  { "state": "PERMANENT", "count": 2 },
  { "state": "REACHABLE", "count": 14 },
  { "state": "STALE", "count": 38 }
]
```

---

## Common `ip neigh` Troubleshooting Reference

| Symptom / Observation | Root Cause | Fix |
| :--- | :--- | :--- |
| Almost every entry in `ip neigh` says **`STALE`** | **Not a bug!** Idle entries move from `REACHABLE` → `STALE` after ~30s with zero packet loss. | No action needed—sending 1 ping transitions `STALE` → `DELAY` → `REACHABLE`. |
| Local subnet peer stays stuck in **`INCOMPLETE`** → **`FAILED`** | Peer is powered off, on a different VLAN, has a mismatched CIDR mask, or drops ICMPv6 Multicast NS (`ip6tables` bug!). | Verify `tcpdump -ni <dev> arp or icmp6` sees requests leaving and check if IPv6 firewall allows ICMPv6 Types `135`/`136`! |
| `RTNETLINK answers: File exists` on `ip neigh add` | Dynamic `STALE` or `FAILED` entry already exists for that IP. | Always use **`sudo ip neigh replace ...`** instead of `add`. |
| `dmesg` logs `neighbor: arp_cache: neighbor table overflow!` | Active L2 peers exceeded `gc_thresh3` (`1024` default). | Raise `net.ipv4.neigh.default.gc_thresh1/2/3` and `net.ipv6.neigh.default.gc_thresh1/2/3` in `/etc/sysctl.d/`. |
| Container IPv6 inside `/64` reaches local host, **cannot reach internet** | Upstream cloud router expects `/64` on-link via Layer-2 NDP on `eth0`. | Enable `net.ipv6.conf.eth0.proxy_ndp=1` and add `sudo ip -6 neigh add proxy <CONTAINER_IPV6> dev eth0`. |

---

## Key Takeaways

- **`ip neigh`** unifies IPv4 **ARP** and IPv6 **NDISC** neighbor management, bridging Layer-3 routing decisions ([`ip route`](/posts/2026-12-04-linux-ip-route-command-guide/)) to Layer-2 Ethernet transmission ([`ip link`](/posts/2026-12-04-linux-ip-link-command-guide/)).
- Know your **`NUD` states**: **`REACHABLE`** and **`STALE`** are healthy; **`DELAY`** and **`PROBE`** mean Linux is re-verifying a cached MAC; **`INCOMPLETE`** and **`FAILED`** prove unanswered Layer-2 ARP/NDISC requests on the wire.
- Use **`ip neigh replace ... nud permanent`** for static MAC entries, **`ip neigh add proxy`** (with `proxy_ndp=1` / `proxy_arp=1`) to bridge on-link cloud IPs into containers/tunnels, and **`ip -ts monitor neigh`** to catch duplicate-IP MAC conflicts instantly.
- On Kubernetes nodes, virtualization hosts, and `/16` subnets, raise **`gc_thresh1/2/3`** above Linux's 1,024-entry default before `neighbor table overflow!` drops production traffic.
