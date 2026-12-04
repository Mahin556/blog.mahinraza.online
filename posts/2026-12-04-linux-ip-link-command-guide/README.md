---
title: "Linux ip link Command Guide: Layer-2 Interfaces, Flags, MTU, Bridges, VLANs, MACVLAN, and VXLAN"
description: "Complete practical guide to the Linux ip link command—covering link flags (UP vs. LOWER_UP), RFC 2863 states, MTU/MAC/alias/altname tuning, link groups, creating virtual interfaces (dummy, veth, bridge, vlan, bond, macvlan, ipvlan, vxlan), RX/TX drop diagnostics, and persistent configuration."
date: 2026-12-04
category: "Platform & Systems Engineering"
tags:
  - Linux
  - Networking
  - iproute2
  - SysAdmin
  - VLAN
  - Containers
  - Troubleshooting
  - DevOps
draft: false
---

Before a Linux server can assign IP addresses (`ip addr`) or forward packets (`ip route`), the kernel needs **network devices (`struct net_device`)** operating at Layer 1 and Layer 2. In the [Linux `iproute2` suite](/posts/2026-12-03-linux-ip-command-iproute2-guide/), **`ip link`** is the dedicated tool for inspecting, tuning, grouping, and creating both physical hardware NICs (`enp3s0`, `ens5`) and software-defined virtual devices (`bridge`, `veth`, `vlan`, `bond`, `macvlan`, `ipvlan`, `vxlan`, `dummy`).

This guide breaks down every `ip link` subcommand, decodes link flags and `UNKNOWN`/`NO-CARRIER` states, demonstrates overcoming Linux's 15-character interface name limit with `altname`, provides copy-paste setups for every major Linux virtual device type, and shows how to pinpoint Layer-2 packet drops in production.

---

## Complete `ip link` Subcommand Reference

```bash
ip [ -s ] [ -d ] [ -j ] [ -br ] [ -n NETNS ] link { COMMAND | help }
```

| Subcommand | Syntax | Purpose |
| :--- | :--- | :--- |
| **`show` / `list`** | `ip link show [dev NAME] [up] [type KIND] [master DEV]` | Displays Layer-2 device attributes, MACs, flags, MTU, and optional driver details (`-d`) or counters (`-s`) |
| **`set`** | `sudo ip link set dev NAME { up \| down \| mtu N \| ... }` | Modifies operational settings (state, MTU, MAC, bridge master, namespace, group, promiscuous mode) |
| **`add`** | `sudo ip link add [link PHYS] name NAME type KIND [...]` | Instantiates a new virtual network interface (`bridge`, `veth`, `vlan`, `bond`, `vxlan`, `dummy`, etc.) |
| **`delete` / `del`** | `sudo ip link del dev NAME` *(or `group ID`)* | Destroys a virtual interface (hardware PCIe NICs cannot be deleted and return `Operation not supported`) |
| **`property`** | `sudo ip link property { add \| del } dev NAME altname ALT` | Attaches or removes descriptive `altname` aliases longer than Linux's 15-char `IFNAMSIZ` limit (`Linux 5.5+`) |
| **`xstats`** | `ip link xstats type KIND [dev NAME]` | Queries extended per-driver Layer-2 statistics (such as bridge STP/IGMP snooping or VLAN counters) |
| **`afstats`** | `ip link afstats [dev NAME]` | Displays address-family specific link statistics (e.g., MPLS stats) |
| **`help`** | `ip link add type KIND help` | Prints the exact supported kernel parameters for any virtual driver (e.g., `ip link add type vxlan help`) |

> **Built-In Driver Documentation Trick:** Never guess the flags for a complex virtual driver! Run `ip link add type bridge help`, `ip link add type bond help`, or `ip link add type vxlan help` to print every parameter supported by your installed `iproute2` binary.

---

## Dissecting Every Field in `ip link show`

Run `ip -d link show` (`-d` adds driver/virtual-device details) on a host running containers or VLANs:

```bash
ip -d link show dev veth8a3f1c
```

```text
7: veth8a3f1c@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master cni0 state UP mode DEFAULT group default qlen 1000
    link/ether ae:41:90:f2:11:08 brd ff:ff:ff:ff:ff:ff link-netns cni-4d2e9a promiscuity 1 minmtu 68 maxmtu 65535
    veth
    bridge_slave state forwarding priority 32 cost 2 hairpin off guard off root_block off fastleave off learning on flood on
    altname pod-payments-7f9d-eth0
```

Here is what every element in that output tells you:

1. **Interface Index (`7:`) & Peer Index (`@if2`):** Every interface in a namespace gets a unique integer `ifindex`. The **`@if2`** suffix means this interface is linked to interface `#2`—either a parent trunk NIC (on VLAN/MACVLAN sub-interfaces) or the far end of a `veth` cable (`eth0` at `ifindex 2` inside `link-netns cni-4d2e9a`).
2. **Device Flags (`<BROADCAST,MULTICAST,UP,LOWER_UP>`):** Kernel capability and link-status bitmask (detailed below).
3. **`mtu 1500` (`minmtu 68 maxmtu 65535`):** Maximum Layer-3 packet size accepted without fragmentation, plus the driver's supported MTU bounds!
4. **`qdisc noqueue`:** Active egress traffic-control scheduler:
   - `fq_codel` / `mq`: Hardware NICs with fair queuing / multi-queue rings.
   - `noqueue`: Pure virtual software devices (`veth`, `bridge`, `lo`, `dummy`) that transmit frames immediately without buffering.
   - `noop`: Interface has never been brought `UP` since creation.
5. **`master cni0`:** This port is enslaved to Layer-2 Linux bridge `cni0` (or a `bond0` / `vrf` master).
6. **`state UP`:** RFC 2863 operational state (distinct from the `<UP>` flag!).
7. **`promiscuity 1`:** Reference count of listeners requiring all Layer-2 frames (`>0` whenever attached to a Linux bridge or while `tcpdump` is capturing without `-p`!).

### Decoding `<FLAGS>` vs. Operational `state`

New sysadmins are frequently tripped up by `state UNKNOWN` on loopback/WireGuard interfaces or `<NO-CARRIER,...,UP> state DOWN` on Ethernet ports:

| Flag / State | Meaning & How to Interpret It |
| :--- | :--- |
| **`UP`** *(inside `<...>`)* | **Administrative state:** You (or NetworkManager) told Linux to enable the interface (`ip link set ... up`). |
| **`LOWER_UP`** *(inside `<...>`)* | **Physical Layer-1 carrier:** Electrical/optical link beat is active (or the peer end of a `veth` cable is also `UP`). |
| **`NO-CARRIER`** *(inside `<...>`)* | Software enabled `<UP>`, **but Layer-1 link is dead**—unplugged Ethernet cable, downed switch port, or the container end of a `veth` pair is still `DOWN`! |
| **`PROMISC` / `NOARP`** | Interface accepts frames for any destination MAC (`PROMISC`) or skips ARP resolution (`NOARP` on L3 tunnels like `wg0` / `tun0`). |
| **`state UP` / `state DOWN`** | Interface is ready to pass packets (`UP`) or unable to pass packets (`DOWN`). |
| **`state UNKNOWN`** | **Normal—NOT broken!** Displayed on `lo`, `dummy0`, and `wg0` because virtual loopback/crypto drivers don't emulate a physical Ethernet cable sensor. As long as `<UP,LOWER_UP>` is shown, the interface is 100% healthy. |
| **`state LOWERLAYERDOWN`** | A stacked virtual interface (`eth0.100` VLAN) is `UP`, but its underlying parent NIC (`eth0`) is `DOWN`. |

### Fast Filtering on Hosts With Dozens of Interfaces

```bash
# Compact colorized Layer-2 overview (interface, state, MAC, flags)
ip -br -c link show

# Show ONLY interfaces that are administratively UP
ip link show up

# Show ONLY interfaces of a specific virtual driver type (bridge, veth, vlan, vxlan, bond)
ip link show type bridge
ip link show type veth

# Show ONLY ports plugged into a specific Linux bridge (e.g., br0 or docker0)
ip -br link show master br0
```

---

## Modifying Interface Attributes (`ip link set`)

### Bringing Links Up/Down, Setting MTU, MAC, and SNMP Aliases

```bash
# Enable or disable an interface administratively
sudo ip link set dev enp0s8 up
sudo ip link set dev enp0s8 down

# Tune MTU (e.g., 9000 for storage/VPC jumbo frames, or 1450 for VXLAN overlays)
sudo ip link set dev enp0s8 mtu 9000

# Attach a human-readable description (shows in "ip link show" and SNMP ifAlias without renaming!)
sudo ip link set dev enp0s8 alias "Storage-VLAN-Trunk-10GbE"

# Change hardware/virtual MAC address (bring hardware NICs down briefly while changing MAC)
sudo ip link set dev enp0s8 down
sudo ip link set dev enp0s8 address 02:00:10:20:30:40
sudo ip link set dev enp0s8 up

# Rename an interface (interface MUST be DOWN during rename)
sudo ip link set dev enp0s8 down
sudo ip link set dev enp0s8 name storage0
sudo ip link set dev storage0 up

# Toggle promiscuous mode (e.g., for IDS/Zeek/Suricata span ports) or bump TX queue length
sudo ip link set dev storage0 promisc on txqueuelen 5000
```

### Bypassing the 15-Character Interface Name Limit (`ip link property` / `altname`)

In the Linux kernel ABI, classic interface names are fixed at **`IFNAMSIZ = 16` bytes** (`15` printable characters + null terminator). Trying to name an interface `wan-uplink-nyc-isp1` fails with:

```text
Error: argument "wan-uplink-nyc-isp1" is wrong: "name" not a valid ifname
```

On **Linux 5.5+**, `ip link property` attaches **`altname` (Alternative Names)** up to **127 characters** long without taking the interface down and without breaking legacy tools! Once added, you can pass the `altname` directly anywhere `ip`, `ss`, `nftables`, or `tcpdump` expects an interface name:

```bash
# Attach a descriptive altname while enp0s8 stays live and UP!
sudo ip link property add dev enp0s8 altname wan-uplink-nyc-isp1

# Use the altname directly in ip addr, ip route, or tcpdump!
ip -br addr show dev wan-uplink-nyc-isp1

# Remove an altname later if needed
sudo ip link property del dev enp0s8 altname wan-uplink-nyc-isp1
```

### Bulk Operations With Interface Groups (`group`)

Every network device belongs to a numeric group (`default` = `0`). By assigning related interfaces (such as all tenant VLANs or lab `veth` devices) to a custom group (optionally named in `/etc/iproute2/group`), you can inspect, update MTU, toggle state, or delete all of them in a single atomic command:

```bash
# Assign three VLAN interfaces to group 42
sudo ip link set dev eth0.101 group 42
sudo ip link set dev eth0.102 group 42
sudo ip link set dev eth0.103 group 42

# Inspect, adjust MTU, or delete ALL interfaces in group 42 at once!
ip -br link show group 42
sudo ip link set group 42 mtu 1450
sudo ip link delete group 42
```

---

## Creating Virtual Network Interfaces (`ip link add`)

Linux's virtual network drivers turn any standard server into a switch, VLAN router, LACP bond, container host, or VXLAN tunnel endpoint. Compare the primary virtual device types before building them:

| Virtual `type` | OSI Layer | Primary Real-World Use Case |
| :--- | :--- | :--- |
| **`dummy`** | L2/L3 Loopback | Always-up virtual NIC for binding local `/32` VIPs, BGP loopbacks, or Kubernetes `NodeLocal DNSCache` |
| **`veth`** | L2 Patch Cable | Paired virtual Ethernet cable connecting container/Pod network namespaces to host bridges |
| **`bridge`** | L2 Virtual Switch | Multi-port software Ethernet switch (`br0`, `docker0`, `cni0`, `lxdbr0`) with optional VLAN filtering & STP |
| **`vlan`** | L2 802.1Q Tag | Carves tagged VLAN sub-interfaces (`eth0.100`) off a physical trunk NIC or bond |
| **`bond`** | L2 Aggregation | Combines multiple physical NICs for LACP (`802.3ad`) bandwidth or `active-backup` switch redundancy |
| **`macvlan`** | L2 Multi-MAC | Gives containers/VMs their own unique MAC & LAN IP directly on a physical parent NIC |
| **`ipvlan`** | L2/L3 Shared-MAC | Gives containers distinct LAN IPs while **sharing the parent NIC's MAC** *(ideal for cloud VPCs & Wi-Fi)* |
| **`vxlan`** | L2-over-UDP | Encapsulates Ethernet frames inside UDP `:4789` packets across L3 underlay networks |

### `dummy`: Always-Up Service VIP Interface

Unlike `lo`, you can create multiple independent `dummy` interfaces, toggle them up/down to withdraw routes via BGP/OSPF health checks, and keep host `/32` service VIPs cleanly separated from physical NIC carrier flaps:

```bash
sudo ip link add name dummy-vip0 type dummy
sudo ip addr add 10.255.0.10/32 dev dummy-vip0
sudo ip link set dev dummy-vip0 up
```

### `bridge` + `veth`: Virtual Switch and Container Patch Cables

Create an in-kernel Layer-2 switch (`br0`) and plug a virtual Ethernet (`veth`) pair into it (see the [Linux `ip netns` Command Guide](/posts/2026-12-03-linux-ip-netns-command-guide/) and [LXD Bridge Networking (`lxdbr0`)](/posts/2026-11-22-lxd-bridge-networking-guide/) for full namespace workflows):

```bash
# Create a VLAN-aware Linux bridge with Spanning Tree (STP) disabled for local container ports
sudo ip link add name br0 type bridge stp_state 0 vlan_filtering 1
sudo ip link set dev br0 up

# Create a linked veth cable pair
sudo ip link add name veth-host type veth peer name veth-guest

# Plug veth-host into br0 (and use "nomaster" anytime to unplug a port from a bridge!)
sudo ip link set dev veth-host master br0
sudo ip link set dev veth-host up

# Detach a port from a bridge without deleting the interface:
# sudo ip link set dev veth-host nomaster
```

### `vlan`: 802.1Q Tagged Sub-Interfaces

```bash
# Create VLAN 200 sub-interface attached to parent trunk enp0s8
sudo ip link add link enp0s8 name enp0s8.200 type vlan id 200
sudo ip link set dev enp0s8.200 up

# Verify parent link and 802.1Q tag details
ip -d link show dev enp0s8.200
```

### `bond`: LACP (`802.3ad`) or `active-backup` Link Aggregation

> **Slave State Rule:** Physical member NICs (`enp3s0`, `enp4s0`) **must be `DOWN` and have their IP addresses flushed** before enslaving them to a `bond` master! Assign IP addresses and VLANs onto `bond0`, never onto the individual slave NICs.

```bash
# Create an 802.3ad LACP bond with 100ms MII carrier polling and L3+L4 hash distribution
sudo ip link add name bond0 type bond mode 802.3ad miimon 100 xmit_hash_policy layer3+4

# Bring slave NICs down, attach them to bond0, then bring bond0 up
sudo ip link set dev enp3s0 down
sudo ip link set dev enp4s0 down
sudo ip link set dev enp3s0 master bond0
sudo ip link set dev enp4s0 master bond0
sudo ip link set dev bond0 up

# Inspect active bond mode, MII status, and slave LACP state
ip -d link show dev bond0
cat /proc/net/bonding/bond0
```

### `macvlan` vs. `ipvlan`: Direct Underlay Container Networking

When NAT overhead is undesirable and containers need first-class IPs on your physical LAN:

- **`macvlan mode bridge`:** Generates a **distinct MAC address** per sub-interface. Works great on bare-metal switches, *except* hypervisor vSwitches with MAC-spoofing filters, public cloud VPCs, and `802.11` Wi-Fi APs will drop unknown source MACs!
- **`ipvlan mode l2` (or `l3`):** Multiplexes multiple IPs over the **parent NIC's single hardware MAC address**—making it cloud-VPC and Wi-Fi friendly!

```bash
# MACVLAN sub-interface (distinct MAC)
sudo ip link add link enp0s8 name macvlan0 type macvlan mode bridge
sudo ip link set dev macvlan0 up

# IPVLAN L2 sub-interface (shares enp0s8's MAC address!)
sudo ip link add link enp0s8 name ipvlan0 type ipvlan mode l2
sudo ip link set dev ipvlan0 up
```

*(Gotcha: By kernel security design, a host **cannot** communicate directly with its own `macvlan`/`ipvlan` child interfaces over the physical parent NIC—only external hosts and sibling `macvlan` interfaces can! If host-to-container access is required, add one extra host-side `macvlan-shim` interface on the same parent NIC.)*

### `vxlan`: Point-to-Point or Multicast Overlay Tunnel

Encapsulate Layer-2 Ethernet frames inside UDP packets (IANA standard port `4789`, 50-byte outer header overhead → set inner MTU to `1450` on a `1500`-MTU underlay):

```bash
# Point-to-point VXLAN (VNI 100) between local node 192.168.56.11 and remote peer 192.168.56.12
sudo ip link add name vxlan100 type vxlan \
    id 100 \
    local 192.168.56.11 \
    remote 192.168.56.12 \
    dstport 4789 \
    dev enp0s8

sudo ip link set dev vxlan100 mtu 1450 up
```

---

## Diagnosing Layer-2 Packet Drops & Errors (`ip -s -s link`)

Before blaming firewalls or application timeouts for intermittent packet loss, inspect kernel NIC counters with double `-s -s` (or parse `-s -j` JSON in monitoring scripts):

```bash
ip -s -s link show dev enp0s3
```

```text
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 08:00:27:4e:66:a1 brd ff:ff:ff:ff:ff:ff
    RX:  bytes packets errors dropped  missed   mcast
    4819204412 3910422      0     142       0   18420
    RX errors: length    crc   frame    fifo overrun
                    0      0       0       0       0
    TX:  bytes packets errors dropped carrier collsns
    1294018220 1842910      0       0       0       0
    TX errors: aborted   fifo  window heartbt transns
                     0      0       0       0       2
```

### Counter Triage Guide

| Counter | What Incrementing Numbers Indicate | Next Step |
| :--- | :--- | :--- |
| **`RX crc` / `frame` / `length`** | Corrupted Layer-1/2 Ethernet frames arriving on the wire (bad Cat6 patch cord, dirty fiber SFP, EMI, or MTU mismatch). | Swap cable/transceiver; check `ethtool -S <dev>` and switch port counters. |
| **`RX fifo` / `overrun` / `missed`** | NIC hardware ring buffer overflowed before the CPU drained softirqs. | Increase RX ring size (`sudo ethtool -G <dev> rx 4096`) and verify RSS multi-queue IRQ balance. |
| **`RX dropped`** *(with `0` errors)* | Kernel intentionally discarded valid frames—often unknown 802.1Q VLAN tags, IPv6 frames when disabled, or full socket/backlog queues (`net.core.netdev_max_backlog`). | Capture unexpected L2 frames (`sudo tcpdump -ni <dev> -e -p`) and check `sysctl net.core.netdev_max_backlog`. |
| **`TX carrier` / `collsns`** | Link-beat loss during transmission (`carrier`) or half-duplex mismatch (`collsns`). | Verify `ethtool <dev>` shows `Duplex: Full` and check `ip -ts monitor link` for link flaps! |

---

## Persisting `ip link` Changes Across Reboots

Changes applied via `ip link` live exclusively in kernel memory and reset on reboot. Once tested, persist hardware link tuning or virtual devices using `systemd.link`, Netplan, or NetworkManager:

### Hardware Naming, `AltName` & MTU via `systemd.link` *(Distro-Agnostic)*

Match a physical NIC by permanent MAC address in `/etc/systemd/network/10-storage.link` (applied early during boot by `udev`):

```ini
[Match]
PermanentMACAddress=08:00:27:4e:66:a1

[Link]
Name=storage0
AlternativeName=san-trunk-10gbe-primary
MTUBytes=9000
TransmitQueueLength=5000
```

### Virtual Bridges & VLANs in Ubuntu (`Netplan` — `/etc/netplan/01-netcfg.yaml`)

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      mtu: 9000
  vlans:
    enp0s8.200:
      id: 200
      link: enp0s8
      mtu: 9000
  bridges:
    br0:
      interfaces: [enp0s8.200]
      addresses: [10.200.0.10/24]
      parameters:
        stp: false
```

### Virtual Bridges & VLANs in RHEL / Rocky / AlmaLinux (`nmcli`)

```bash
sudo nmcli con add type bridge con-name br0 ifname br0 bridge.stp no ipv4.method manual ipv4.addresses 10.200.0.10/24
sudo nmcli con add type vlan con-name enp0s8.200 ifname enp0s8.200 dev enp0s8 id 200 master br0
sudo nmcli con up br0
sudo nmcli con up enp0s8.200
```

---

## Common `ip link` Errors & Troubleshooting

| Error / Symptom | Root Cause | Fix |
| :--- | :--- | :--- |
| `RTNETLINK answers: Device or resource busy` when renaming or enslaving a NIC | Interface is still `UP` (for `name` or `bond` slave) or already attached to another master. | Run `sudo ip link set dev <if> down` (and `nomaster` if bridged) before renaming or bonding. |
| `RTNETLINK answers: Operation not supported` on `ip link add` or `del` | Either trying to `delete` a physical PCIe NIC, or the virtual kernel module (`8021q`, `bonding`, `vxlan`, `dummy`) isn't loaded. | Load the module (`sudo modprobe 8021q` / `vxlan` / `bonding`) or verify container `CAP_NET_ADMIN` privileges. |
| `Error: argument "..." is wrong: "name" not a valid ifname` | Interface name exceeds 15 characters (`IFNAMSIZ`), contains whitespace, or includes `/`. | Keep primary `name` ≤ 15 chars and attach a long alias with `sudo ip link property add dev <if> altname <long-name>`. |
| Interface shows `<NO-CARRIER,BROADCAST,MULTICAST,UP> ... state DOWN` | Admin state is `UP`, **but Layer-1 peer is down** (unplugged cable or peer `veth` inside container netns hasn't been set `up` yet!). | Check physical cable/switch port, or bring the peer `veth` interface `up` inside its target namespace (`sudo ip -n <ns> link set <peer> up`). |
| `RTNETLINK answers: Numerical result out of range` setting `mtu` | Requested MTU exceeds the NIC driver's `maxmtu` (check `ip -d link show dev <if>`) or parent trunk NIC has a smaller MTU than its child VLAN! | Raise the parent physical NIC's MTU *first* before raising child VLAN or bridge MTUs. |

---

## Key Takeaways

- **`ip link`** manages every physical and virtual `net_device` at Layer 1/Layer 2—always check both administrative **`<UP>`** and physical carrier **`<LOWER_UP>`** (`NO-CARRIER` means the far end is unplugged or `DOWN`, whereas `state UNKNOWN` on `lo`/`dummy`/`wg0` is completely normal).
- Use **`ip -d link show`** to inspect `ifindex`/`@if<N>` peers, VLAN IDs, VXLAN VNIs, and `minmtu`/`maxmtu`, and run **`ip link add type <kind> help`** to list supported parameters for any virtual driver.
- Keep primary interface names within 15 characters and use **`ip link property add ... altname`** (`Linux 5.5+`) or **`alias`** for rich, self-documenting interface labels.
- Master Linux's built-in virtual devices—**`dummy`** for `/32` VIPs, **`bridge` + `veth`** for containers, **`vlan`** and **`bond`** for trunks, **`ipvlan`** for single-MAC cloud VPC workloads, and **`vxlan`** for Layer-2 overlays—then inspect **`ip -s -s link`** to separate physical CRC faults from ring-buffer drops.
