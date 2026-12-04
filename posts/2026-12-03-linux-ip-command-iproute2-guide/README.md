---
title: "Linux ip Command (iproute2) Guide: Interfaces, Addresses, Routing, ARP, Bridges, and Namespaces"
description: "Complete practical guide to the Linux ip command (iproute2)—covering link management, IPv4/IPv6 CIDR addresses, static and policy routing, ip route get path tracing, ARP neighbor states, virtual bridges, veth namespaces, JSON scripting, and live Netlink monitoring."
date: 2026-12-03
category: "Platform & Systems Engineering"
tags:
  - Linux
  - Networking
  - iproute2
  - SysAdmin
  - Routing
  - Containers
  - Troubleshooting
  - DevOps
draft: false
---

On every modern Linux server, cloud VM, and Kubernetes worker node, the **`ip`** command from the **`iproute2`** suite is the unified Swiss Army knife for inspecting and programming the kernel network stack. Whether you are assigning a secondary virtual IP, tracing why packets leave out the wrong NIC, debugging unanswered ARP requests, or wiring container `veth` pairs and Linux bridges, `ip` talks directly to the kernel over **Netlink (`RTNETLINK`) sockets**.

This guide walks through how `ip` works from Layer 2 up to policy routing and container namespaces—complete with real command outputs, JSON automation patterns, troubleshooting flags, and persistence across reboots.

---

## Why `iproute2` Replaced Legacy `net-tools` (`ifconfig`, `route`, `arp`)

The 1990s `net-tools` utilities (`ifconfig`, `route`, `arp`, `netstat`) read `/proc/net/*` text files and issued legacy `ioctl()` syscalls. As the Linux network stack evolved to support multiple CIDR addresses per interface, policy-based routing tables, VXLAN/Geneve overlays, and network namespaces, `net-tools` stopped keeping pace—for instance, secondary addresses added with `ip addr add` are often **completely invisible** in `ifconfig` unless given clunky `eth0:0` alias labels!

Most minimal Ubuntu, Debian, RHEL, and container base images no longer ship `net-tools` by default. Use this mapping when retiring legacy commands:

| Networking Task | Deprecated `net-tools` Command | Modern `iproute2` Replacement |
| :--- | :--- | :--- |
| **List interfaces & IPs** | `ifconfig -a` | `ip addr` *(or compact `ip -br -c addr`)* |
| **Enable / disable NIC** | `ifconfig eth0 up` / `down` | `ip link set dev eth0 up` / `down` |
| **Interface RX/TX counters** | `ifconfig eth0` / `netstat -i` | `ip -s link show dev eth0` |
| **View routing table** | `route -n` / `netstat -rn` | `ip route` |
| **View ARP / neighbor table** | `arp -an` | `ip neigh` |
| **Manage Layer-2 bridges** | `brctl show` | `ip link show type bridge` / `bridge link` |
| **Manage IP tunnels** | `iptunnel` | `ip tunnel` / `ip link add ... type vxlan` |
| **Inspect TCP/UDP sockets** | `netstat -tulpn` | `ss -tulpn` *(bundled with `iproute2`)* |

---

## 1. Command Syntax, Global Flags & JSON Scripting

Every `ip` invocation follows a consistent `OBJECT` + `COMMAND` grammar:

```bash
ip [ OPTIONS ] OBJECT { COMMAND | help }
```

### Interactive Abbreviations vs. Scripts

`ip` supports unambiguous prefix matching on both objects and verbs in interactive shells—so `ip address show`, `ip addr sh`, and `ip a` all execute the exact same query:

- `ip l` → `ip link` *(Layer-2 network devices)*
- `ip a` → `ip address` *(Layer-3 IPv4/IPv6 addresses)*
- `ip r` → `ip route` *(Kernel routing table entries)*
- `ip ru` → `ip rule` *(Routing policy database rules)*
- `ip n` → `ip neigh` *(ARP and IPv6 NDISC neighbor cache)*
- `ip netns` → *(Linux network namespaces)*

> **Scripting Best Practice:** Use shorthand (`ip -br -c a`, `ip r`) at the interactive prompt to save keystrokes, but always spell out full subcommands (`ip -json address show dev eth0`) inside shell scripts, Ansible tasks, and runbooks for clarity.

### Essential Global Formatting Flags

| Flag | Long Form | What It Does |
| :--- | :--- | :--- |
| **`-br`** | `-brief` | Prints a clean, single-line tabular summary per interface—far easier to scan than default multi-line output |
| **`-c`** | `-color` | Highlights interface states (`UP` green, `DOWN` red) and IP families for instant visual triage |
| **`-4` / `-6`** | `-family inet` / `inet6` | Restricts output or mutations strictly to IPv4 or IPv6 |
| **`-s`** | `-stats` | Includes RX/TX byte and packet counters; pass twice (**`-s -s`**) for detailed CRC/carrier/dropped error breakdowns |
| **`-d`** | `-details` | Exposes driver kind, VLAN IDs, bridge STP parameters, VXLAN VNIs, and `veth` peer metadata |
| **`-j`** | `-json` | Emits structured JSON output *(combine with **`-p`** for pretty-printed JSON)* |
| **`-n <name>`** | `-netns <name>` | Runs the `ip` command directly inside a target network namespace (shorthand for `ip netns exec <name> ip ...`) |

### Fast Visual Triage vs. Machine-Safe JSON (`jq`)

Compare verbose default output against `-br` for humans and `-j` for scripts:

```bash
# Clean 3-column overview of every interface, state, and assigned IPs
ip -br -c addr
```

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.2.15/24 fe80::a00:27ff:fe4e:66a1/64
docker0          DOWN           172.17.0.1/16
```

Never scrape `ip addr` text output with brittle `grep` / `awk` / `cut` pipelines in automation—use native `-j` JSON output with `jq` so formatting changes never break your scripts:

```bash
# Reliably extract the primary IPv4 address of enp0s3
ip -4 -j addr show dev enp0s3 | jq -r '.[0].addr_info[0].local'
```

```text
10.0.2.15
```

---

## 2. Managing Network Interfaces (`ip link` — Layer 2)

`ip link` inspects and modifies physical NICs, loopback devices, VLANs, bridges, bonds, and virtual interfaces at **Layer 2 (Data Link Layer)**.

### Inspecting Link State and Flags

```bash
ip link show dev enp0s3
```

```text
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 08:00:27:4e:66:a1 brd ff:ff:ff:ff:ff:ff
```

Understanding the key fields on that first line saves hours of blind troubleshooting:

- **`UP` (inside `<...>`):** The interface is **administratively enabled** in software (`ip link set ... up`).
- **`LOWER_UP` (inside `<...>`):** Physical Layer-1 link/carrier is detected (virtual cable plugged in, switch port active). If you see `<NO-CARRIER,BROADCAST,MULTICAST,UP> ... state DOWN`, Linux enabled the NIC in software, **but the physical cable, hypervisor link, or `veth` peer is unplugged/down**!
- **`mtu 1500`:** Maximum Layer-3 payload size in bytes before IP fragmentation (`9000` on AWS/cloud jumbo-frame VPCs; `1450` on VXLAN overlay interfaces).
- **`qdisc fq_codel`:** Active egress traffic-control queuing discipline (`noop` means the interface has never been brought up or has no transmit queue).

### Bringing Interfaces Up/Down and Tuning Link Attributes

```bash
# Bring an interface online or offline
sudo ip link set dev enp0s8 up
sudo ip link set dev enp0s8 down

# Adjust MTU (e.g., 1450 for overlay networks or 9000 for jumbo frames)
sudo ip link set dev enp0s8 mtu 1450

# Change MAC address (interface should be down on most hardware drivers)
sudo ip link set dev enp0s8 down
sudo ip link set dev enp0s8 address 02:42:ac:11:00:10
sudo ip link set dev enp0s8 up

# Rename a lab or virtual interface (must be DOWN while renaming)
sudo ip link set dev veth0 down
sudo ip link set dev veth0 name pod-eth0
sudo ip link set dev pod-eth0 up
```

> **Remote SSH Warning:** Never run `ip link set dev <primary-nic> down` over an active SSH session without a scheduled fallback timer, or you will immediately sever your own session!

### Checking Packet Drops, Errors, and Collisions (`-s -s`)

When throughput tanks or TCP retransmissions spike, check hardware/driver RX and TX counters before blaming the application:

```bash
ip -s -s link show dev enp0s3
```

```text
    RX:  bytes packets errors dropped  missed   mcast
     948210442  712490      0       0       0    1402
    RX errors: length    crc   frame    fifo overrun
                    0      0       0       0       0
    TX:  bytes packets errors dropped carrier collsns
     184029110  398120      0       0       0       0
```

- Rising **`RX errors` (`crc` / `frame`)** point to a bad physical patch cable, optic transceiver, or duplex mismatch.
- Rising **`RX dropped` / `missed`** with zero CRC errors usually indicate ring-buffer exhaustion (`ethtool -g`), softirq CPU saturation, or VLAN tags the host isn't configured to accept.

---

## 3. Managing IPv4 & IPv6 Addresses (`ip addr` — Layer 3)

`ip addr` attaches, inspects, and removes Layer-3 IPv4 (`inet`) and IPv6 (`inet6`) addresses on interfaces.

### Filtering Address Listings

```bash
# Show all IPv4 and IPv6 addresses across all interfaces
ip addr show

# Show ONLY interfaces that are currently UP
ip addr show up

# Show only IPv4 addresses belonging to a specific CIDR supernet
ip -4 addr show to 10.0.0.0/8
```

### Adding, Deleting, and Flushing CIDR Addresses

Linux supports assigning **multiple primary and secondary IP addresses** from the same or different subnets directly onto one interface:

```bash
# Assign a /24 IPv4 address (and auto-compute broadcast address with brd +)
sudo ip addr add 192.168.56.20/24 brd + dev enp0s8

# Add a floating /32 Virtual IP (VIP) on the same interface
sudo ip addr add 192.168.56.100/32 dev enp0s8

# Add an IPv6 /64 address
sudo ip -6 addr add 2001:db8:100::20/64 dev enp0s8

# Remove a single IP address cleanly (always include the /prefix!)
sudo ip addr del 192.168.56.100/32 dev enp0s8
```

> **Always Include the CIDR Prefix (`/24`), Not Bare IPs:** Running `sudo ip addr add 192.168.56.20 dev enp0s8` without `/24` silently assigns a **`/32` host mask**! Because no `/24` connected subnet route is created, the host won't know `192.168.56.1` is on the local link.
>
> **Caution with `ip addr flush`:** `sudo ip -4 addr flush dev enp0s8` wipes *every* IPv4 address on `enp0s8` instantly—reserve `flush` for lab teardown or isolated secondary interfaces.

### Reading Address Scopes and Lifetimes

```text
    inet 10.0.2.15/24 metric 100 brd 10.0.2.255 scope global dynamic enp0s3
       valid_lft 84219sec preferred_lft 84219sec
    inet6 fe80::a00:27ff:fe4e:66a1/64 scope link
       valid_lft forever preferred_lft forever
```

- **`scope global`:** Routable anywhere across networks.
- **`scope link`:** Valid only on the directly attached Layer-2 segment (e.g., `fe80::/10` IPv6 link-local or `169.254.0.0/16` APIPA).
- **`scope host`:** Valid only inside this machine (`127.0.0.1/8`, `::1/128`).
- **`dynamic` + `valid_lft`:** Leased via DHCP/SLAAC; static addresses show `valid_lft forever`.

---

## 4. Inspecting & Programming Kernel Routing (`ip route`)

Whenever Linux sends or forwards an IP packet, it consults the kernel routing table using **longest-prefix match** (a `/28` route always beats a `/16` route, which always beats `default` `0.0.0.0/0`).

### Reading `ip route show`

```bash
ip route show
```

```text
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
```

- **`default via 10.0.2.2 dev enp0s3`:** Gateway of last resort when no more-specific subnet matches.
- **`proto kernel scope link`:** Automatically inserted by the kernel the moment `enp0s3` came `UP` with `10.0.2.15/24`—destinations in `10.0.2.0/24` are resolved directly via ARP on `enp0s3` without a gateway router.
- **`src 10.0.2.15`:** Default source IP stamped on locally originated packets taking this route if the application didn't `bind()` a specific IP.
- **`metric 100`:** Tie-breaker when two routes share the **exact same prefix length** (lower metric wins; longest prefix *always* wins before metric is checked!).

### Adding, Replacing, and Null-Routing Subnets

```bash
# Route a remote internal subnet via a local next-hop router
sudo ip route add 10.20.0.0/16 via 10.0.2.1 dev enp0s3

# Set or update the default gateway idempotently
sudo ip route replace default via 10.0.2.1 dev enp0s3

# Delete a static route
sudo ip route del 10.20.0.0/16 via 10.0.2.1

# Silently drop traffic destined for an abusive or bogon CIDR in-kernel (null route)
sudo ip route add blackhole 198.51.100.0/24
```

> **Tip — Prefer `ip route replace` Over `ip route add` in Automation:** `ip route add` exits with `RTNETLINK answers: File exists` if the route is already present, breaking idempotent scripts. `ip route replace` creates the route if missing and atomically updates it if it already exists!

### Tracing Exact Forwarding Paths with `ip route get`

On multi-NIC VMs, VPN gateways, or Kubernetes nodes with dozens of CNI routes, guessing which route wins by eyeballing `ip route show` is error-prone. **`ip route get <ip>`** queries the kernel's live FIB lookup engine directly:

```bash
# Ask the kernel how it will reach 8.8.8.8 from this host
ip route get 8.8.8.8
```

```text
8.8.8.8 via 10.0.2.2 dev enp0s3 src 10.0.2.15 uid 1000
    cache
```

You can even simulate **forwarded packets** entering a specific interface (`iif`) from a specific source IP (`from`) to debug firewall/routing asymmetry or container traffic:

```bash
ip route get 10.244.2.15 from 10.244.1.10 iif cni0
```

---

## 5. Policy-Based Routing (`ip rule` & Multiple Tables)

Standard IP routing decides the next hop based solely on the **destination IP**. That breaks on multi-homed servers—for example, when `eth0` (`10.0.1.10`) has the default gateway, and a client connects to `eth1` (`10.0.2.10`). Reply packets follow the `main` default route out `eth0`, triggering asymmetric routing drops on stateful firewalls or strict Reverse Path Filtering (`rp_filter`).

Linux solves this with the **Routing Policy Database (`ip rule`)** and up to 252+ independent routing tables:

```bash
# View active policy evaluation order (lower priority number runs first)
ip rule list
```

```text
0:      from all lookup local
32766:  from all lookup main
32767:  from all lookup default
```

### Example: Source-Based Routing for a Secondary NIC (`eth1`)

Force all traffic originating from `10.0.2.10` (`eth1`) to use its own dedicated gateway (`10.0.2.1`) in custom table `200`:

```bash
# 1. Populate custom routing table 200 with eth1's local subnet and gateway
sudo ip route replace 10.0.2.0/24 dev eth1 src 10.0.2.10 table 200
sudo ip route replace default via 10.0.2.1 dev eth1 table 200

# 2. Add a policy rule directing packets sourced from 10.0.2.10 into table 200
sudo ip rule add from 10.0.2.10/32 lookup 200 priority 1000

# 3. Verify with ip route get!
ip route get 1.1.1.1 from 10.0.2.10
```

*(You can optionally map human-readable names like `200 mgmt` inside `/etc/iproute2/rt_tables` or `/usr/share/iproute2/rt_tables`.)*

---

## 6. ARP & IPv6 Neighbor Cache (`ip neigh`)

When a destination IP sits on a local subnet (or after `ip route` picks a next-hop gateway IP), Linux uses **ARP** (IPv4) or **Neighbor Discovery / NDISC** (IPv6) to resolve that Layer-3 IP into a Layer-2 Ethernet MAC address.

```bash
ip neigh show
```

```text
10.0.2.2 dev enp0s3 lladdr 52:54:00:12:35:02 REACHABLE
10.0.2.3 dev enp0s3 lladdr 52:54:00:12:35:03 STALE
10.0.2.99 dev enp0s3 INCOMPLETE
```

### Decoding Kernel Neighbor (`NUD`) States

Every `ip neigh` entry ends with a **Neighbor Unreachability Detection** state that immediately tells you whether Layer-2 reachability is healthy:

| State | Meaning & Troubleshooting Action |
| :--- | :--- |
| **`REACHABLE`** | Neighbor responded recently (typically within ~30s); Layer-2 path is confirmed healthy. |
| **`STALE`** | Cached MAC hasn't been verified recently because no traffic was sent. **Completely normal—not an error!** Linux will re-verify lazily on the next outbound packet. |
| **`DELAY` / `PROBE`** | Linux is actively sending unicast ARP/NDISC probes to confirm a `STALE` entry is still alive. |
| **`INCOMPLETE` / `FAILED`** | Linux broadcast ARP requests, **and nobody answered**. Check whether the target host is down, on the wrong VLAN/subnet mask, or blocked by switch port isolation. |
| **`PERMANENT`** | Static administrator-configured MAC mapping that never expires. |

### Managing Neighbor Entries

```bash
# Flush stale/cached ARP entries on an interface (e.g., after failover VIP MAC move)
sudo ip neigh flush dev enp0s3

# Delete a single neighbor cache entry
sudo ip neigh del 10.0.2.50 dev enp0s3

# Add a static permanent ARP entry
sudo ip neigh replace 10.0.2.50 lladdr 08:00:27:aa:bb:cc nud permanent dev enp0s3
```

---

## 7. Virtual Bridges, VLANs, `veth` Pairs & Network Namespaces

Modern container runtimes (`containerd`, Docker, LXD) and Kubernetes CNI plugins construct virtual networks using the exact same `ip link` and `ip netns` primitives available in your shell. (For managed system-container bridges, see [LXD Bridge Networking (`lxdbr0`)](/posts/2026-11-22-lxd-bridge-networking-guide/).)

### Creating an 802.1Q VLAN Sub-Interface

```bash
# Tag traffic for VLAN 100 on parent trunk interface enp0s8
sudo ip link add link enp0s8 name enp0s8.100 type vlan id 100
sudo ip addr add 10.100.0.10/24 dev enp0s8.100
sudo ip link set dev enp0s8.100 up

# Inspect VLAN ID and protocol details with -d
ip -d link show dev enp0s8.100
```

### Wiring a Container Namespace to a Linux Bridge (`br0` + `veth`)

```bash
# 1. Create an in-kernel Layer-2 virtual switch (bridge)
sudo ip link add name br0 type bridge
sudo ip addr add 172.20.0.1/24 dev br0
sudo ip link set dev br0 up

# 2. Create an isolated network namespace and a virtual Ethernet (veth) patch cable
sudo ip netns add app-ns
sudo ip link add veth-host type veth peer name veth-ns

# 3. Plug one end into the host bridge and move the peer end into app-ns
sudo ip link set dev veth-host master br0
sudo ip link set dev veth-host up
sudo ip link set dev veth-ns netns app-ns

# 4. Configure loopback, IP, and default route inside app-ns using -n shorthand
sudo ip -n app-ns link set dev lo up
sudo ip -n app-ns addr add 172.20.0.10/24 dev veth-ns
sudo ip -n app-ns link set dev veth-ns up
sudo ip -n app-ns route add default via 172.20.0.1

# 5. Verify connectivity from the isolated namespace to the host bridge gateway
sudo ip netns exec app-ns ping -c 2 172.20.0.1

# 6. Clean up lab objects
sudo ip netns del app-ns
sudo ip link del br0
```

---

## 8. Live Kernel Event Monitoring & Atomic Batching

Two underused `iproute2` features shine during live incident debugging and high-scale provisioning:

### Real-Time Netlink Event Stream (`ip monitor`)

Instead of running `watch -n 1 ip route` and missing sub-second route flaps, subscribe directly to the kernel's Netlink multicast event bus:

```bash
# Stream all link, address, route, and neighbor changes with timestamps
ip -ts monitor all

# Watch ONLY routing and link changes (ideal when debugging VPN, BGP, or DHCP flaps)
ip -ts monitor link route
```

### Fast Atomic Provisioning (`ip -batch`)

When configuring hundreds of routes, blackholes, or `veth` ports, spawning 500 separate `ip` processes adds noticeable shell overhead. `ip -batch` executes an entire file of subcommands inside a single `ip` process (add `-force` to continue past non-fatal errors):

```bash
cat <<'EOF' > /tmp/routes.batch
route replace 10.30.1.0/24 via 10.0.2.1 dev enp0s3
route replace 10.30.2.0/24 via 10.0.2.1 dev enp0s3
route replace blackhole 198.51.100.0/24
EOF

sudo ip -batch /tmp/routes.batch
```

---

## 9. Runtime Changes vs. Making Configuration Persistent

Every `ip` command modifies **live kernel memory only**—if the machine reboots or your network manager restarts the interface, manual `ip addr` / `ip route` changes are wiped clean.

> **Safe Remote Testing Pattern:** Ephemeral changes are a safety net when editing firewall or routing rules over SSH! Before applying a risky route change remotely, schedule an automatic rollback in 2 minutes (e.g., `nohup bash -c 'sleep 120 && reboot' >/dev/null 2>&1 &`), test connectivity, kill the sleep job once verified, and *then* commit the change to disk.

Once verified with `ip`, persist your network settings in your distribution's declarative manager:

| Distribution | Default Network Stack | Persistent Config Location & Apply Command |
| :--- | :--- | :--- |
| **Ubuntu Server (20.04–24.04+)** | **Netplan** *(renders to `systemd-networkd` or `NetworkManager`)* | `/etc/netplan/*.yaml` → `sudo netplan try` / `sudo netplan apply` |
| **RHEL / Rocky / AlmaLinux 8 & 9** | **NetworkManager** | `/etc/NetworkManager/system-connections/*.nmconnection` → `sudo nmcli con mod ... && sudo nmcli con up ...` |
| **Debian / Minimal Cloud VMs** | **`ifupdown`** or **`systemd-networkd`** | `/etc/network/interfaces` (`sudo systemctl restart networking`) or `/etc/systemd/network/*.network` (`sudo networkctl reload`) |

---

## Quick-Reference Cheat Sheet

| Common Operational Goal | Command |
| :--- | :--- |
| **Compact colorized IP & link overview** | `ip -br -c addr` |
| **Extract interface IPv4 in scripts** | `ip -4 -j addr show dev eth0 \| jq -r '.[0].addr_info[0].local'` |
| **Check RX/TX drops & CRC errors** | `ip -s -s link show dev eth0` |
| **Bring interface UP / DOWN** | `sudo ip link set dev eth0 up` *(or `down`)* |
| **Add / remove CIDR IPv4 address** | `sudo ip addr add 10.0.0.50/24 dev eth0` *(or `del`)* |
| **Add / update static route safely** | `sudo ip route replace 10.20.0.0/16 via 10.0.0.1 dev eth0` |
| **Trace exact kernel forwarding path** | `ip route get 8.8.8.8` |
| **Inspect ARP / NDISC MAC states** | `ip neigh show` |
| **Watch live route & link flaps** | `ip -ts monitor link route` |
| **Run `ip` inside a container netns** | `sudo ip -n <netns-name> addr show` |

---

## Key Takeaways

- **`ip` (`iproute2`)** communicates directly with the Linux kernel via Netlink sockets, supporting secondary CIDR addresses, policy routing, VXLANs, bridges, and namespaces that legacy `ifconfig` and `route` cannot see.
- Use **`ip -br -c addr`** and **`ip -s -s link`** for rapid human troubleshooting, and **`ip -j ... | jq`** for rock-solid shell automation.
- Distinguish administrative **`UP`** from physical carrier **`LOWER_UP`**, always include the **`/prefix`** when adding IPs, and use **`ip route get <ip>`** rather than guesswork to verify which interface and source IP the kernel selects.
- Remember that `ip` commands mutate **in-memory kernel state only**—test live with `ip`, then persist proven changes in Netplan, NetworkManager (`nmcli`), or `systemd-networkd`.
