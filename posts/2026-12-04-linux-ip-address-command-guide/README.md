---
title: "Linux ip address Command Guide: CIDR IPs, VIPs, Scopes, Lifetimes, IPv6 DAD, and Source Selection"
description: "In-depth practical guide to the Linux ip address (ip addr) command—covering primary vs. secondary IPs, floating /32 VIPs, preferred_lft 0 deprecation, point-to-point peer addressing, noprefixroute, IPv6 DAD states (tentative/dadfailed), safe targeted flushing, JSON jq parsing, and persistent configuration."
date: 2026-12-04
category: "Platform & Systems Engineering"
tags:
  - Linux
  - Networking
  - iproute2
  - IPv6
  - SysAdmin
  - High Availability
  - Troubleshooting
  - DevOps
draft: false
---

Assigning an IP address on Linux does much more than stamp a number onto a network card: a single **`ip address add`** call triggers kernel Duplicate Address Detection (DAD), populates the `local` routing table (`255`) with `/32` host delivery and broadcast entries, injects a connected `scope link` subnet route into the `main` routing table (`254`), and updates RFC 6724 outbound source-address selection rules.

Part of the [Linux `iproute2` suite](/posts/2026-12-03-linux-ip-command-iproute2-guide/) alongside [`ip link`](/posts/2026-12-04-linux-ip-link-command-guide/), [`ip route`](/posts/2026-12-04-linux-ip-route-command-guide/), and [`ip netns`](/posts/2026-12-03-linux-ip-netns-command-guide/), **`ip address`** (commonly abbreviated **`ip addr`** or **`ip a`**) manages every IPv4 (`inet`) and IPv6 (`inet6`) protocol address on the system. This guide covers every subcommand, flag, lifetime state, VIP pattern, and edge case in detail.

---

## Complete `ip address` Subcommand Reference

```bash
ip [ -4 | -6 ] [ -br ] [ -c ] [ -j ] [ -n NETNS ] address { COMMAND | help }
```

| Subcommand | Syntax | Behavior & When to Use It |
| :--- | :--- | :--- |
| **`show` / `list`** | `ip addr show [dev IF] [FILTER]` | Displays IPv4/IPv6 addresses, prefixes, scopes, flags, and lifetimes matching optional filters |
| **`add`** | `sudo ip addr add CIDR dev IF [...]` | Attaches a new address; **fails with `File exists`** if that exact address/prefix is already present on `IF` |
| **`change`** | `sudo ip addr change CIDR dev IF [...]` | Modifies flags or lifetimes (`valid_lft`, `preferred_lft`) on an existing address |
| **`replace`** | `sudo ip addr replace CIDR dev IF [...]` | **Idempotent add-or-update:** assigns the address if missing or refreshes its lifetimes/flags in place |
| **`del` / `delete`** | `sudo ip addr del CIDR dev IF` | Removes a single address (and cleans up its kernel-generated local/connected routes) |
| **`flush`** | `sudo ip addr flush FILTER` | Bulk-removes all addresses matching `FILTER` (such as `dev eth1`, `secondary`, or `to 10.50.0.0/16`) |
| **`save`** | `ip addr save > addrs.bin` | Exports raw binary Netlink address records to `stdout` for point-in-time backups |
| **`showdump`** | `ip addr showdump < addrs.bin` | Decodes a binary `ip addr save` file into human-readable text for inspection |
| **`restore`** | `sudo ip addr restore < addrs.bin` | Replays binary Netlink records from `ip addr save` back into the kernel |

---

## Dissecting Every Field & Flag in `ip address show`

Inspecting a production interface with `ip addr show dev eth0` reveals a dense block of kernel metadata:

```bash
ip addr show dev eth0
```

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:4e:66:a1 brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 metric 100 brd 10.0.2.255 scope global dynamic noprefixroute eth0
       valid_lft 82410sec preferred_lft 82410sec
    inet 10.0.2.100/24 brd 10.0.2.255 scope global secondary eth0:vip
       valid_lft forever preferred_lft forever
    inet6 2001:db8:100::15/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 2591980sec preferred_lft 604780sec
    inet6 fe80::a00:27ff:fe4e:66a1/64 scope link
       valid_lft forever preferred_lft forever
```

*(Note: Line 1 and `link/ether` are Layer-2 attributes owned by [`ip link`](/posts/2026-12-04-linux-ip-link-command-guide/); every `inet` and `inet6` stanza below belongs to `ip address`.)*

### Address Scopes (`scope`)

| Scope | Meaning & Routing Behavior |
| :--- | :--- |
| **`global`** | Universally valid packets sourced from this IP may be routed across any network or gateway. |
| **`link`** | Valid **only on the directly attached Layer-2 segment** (`fe80::/10` IPv6 link-local, `169.254.0.0/16` IPv4 link-local); routers never forward packets sourced from or destined to `scope link`. |
| **`host`** | Valid **only inside this machine** (`127.0.0.1/8`, `::1/128`, or local VIPs isolated from the wire); packets with `scope host` can never leave the box. |

### Kernel Address Flags & Lifetimes

| Flag / Attribute | Technical Meaning |
| :--- | :--- |
| **`dynamic`** vs. *(permanent)* | `dynamic` means leased with a finite countdown (`valid_lft`) via DHCP or IPv6 SLAAC; static addresses omit `dynamic` and display `valid_lft forever`. |
| **`secondary`** | Additional IPv4 address sharing the **same subnet prefix** as an earlier primary address on the same NIC. |
| **`noprefixroute`** | Suppresses the kernel's automatic `proto kernel scope link` subnet route in `ip route`, letting NetworkManager or your script manage route metrics explicitly. |
| **`eth0:vip`** *(trailing label)* | Optional backwards-compatible alias label so legacy `ifconfig` tools can see secondary IPs. |
| **`valid_lft`** | Total remaining seconds this IP may send or receive packets before the kernel deletes it automatically. |
| **`preferred_lft`** | Remaining seconds this IP is eligible to be chosen as the **source IP for *new* outbound sockets**. When `preferred_lft` hits `0sec`, the address enters **`deprecated`** state! |
| **`deprecated`** | Existing connections and inbound packets continue working (`valid_lft > 0`), **but new outbound connections will NOT pick this IP as their source address**. |
| **`tentative` / `dadfailed`** | Kernel is running Duplicate Address Detection (`tentative`), or halted the address after another host on the LAN claimed the same IP (`dadfailed`). |
| **`mngtmpaddr` / `temporary`** | IPv6 Privacy Extensions (RFC 4941): `mngtmpaddr` marks the template SLAAC address used by the kernel to rotate short-lived `temporary` outbound addresses. |

---

## Adding, Updating, and Deleting Addresses

### Standard IPv4 & IPv6 CIDR Assignment

Always include the **`/prefix`** length and **`brd +`** (which tells `ip` to calculate the exact subnet broadcast address from the CIDR mask automatically):

```bash
# Assign a static IPv4 /24 address with auto-computed broadcast (192.168.56.255)
sudo ip addr replace 192.168.56.20/24 brd + dev enp0s8

# Assign a static IPv6 /64 address
sudo ip -6 addr replace 2001:db8:56::20/64 dev enp0s8

# Remove a specific address (specify the exact CIDR prefix!)
sudo ip addr del 192.168.56.20/24 dev enp0s8
```

> **The Missing `/Prefix` Trap:** Running `sudo ip addr add 192.168.56.20 dev enp0s8` without `/24` does **not** guess a Class C `/24` mask like old `ifconfig` did. It assigns **`192.168.56.20/32`**! Because a `/32` has no local subnet, the kernel installs zero `192.168.56.0/24` link route and your gateway becomes unreachable.

### Point-to-Point (`peer`) Addressing Without Wasting a Subnet

On point-to-point links, `veth` pairs, WireGuard/OpenVPN tunnels, or `/32` cloud VMs, two completely unrelated IPv4 addresses can communicate directly over a link without allocating a `/30` or `/24` subnet by specifying **`peer`**:

```bash
# Local IP is 10.200.0.2; far end of the cable is 192.168.99.1/32!
# Kernel automatically installs: "192.168.99.1 dev veth0 proto kernel scope link src 10.200.0.2"
sudo ip addr add 10.200.0.2 peer 192.168.99.1/32 dev veth0
```

### Suppressing Auto-Generated Routes (`noprefixroute`) & Setting `metric`

Normally, adding `10.50.1.10/24` on an `UP` interface immediately creates `10.50.1.0/24 dev eth1 proto kernel scope link` with `metric 0`—which could hijack traffic away from an existing VPN route for `10.50.1.0/24`! Control or suppress that automatic route right on the `ip addr` command:

```bash
# Option A: Assign a higher metric (e.g., 500) to the auto-generated connected subnet route
sudo ip addr replace 10.50.1.10/24 brd + dev eth1 metric 500

# Option B: Do NOT create any subnet route in main table at all (only local /32 delivery!)
sudo ip addr replace 10.50.1.10/24 brd + dev eth1 noprefixroute
```

### Optional Legacy Labels (`label`)

If legacy monitoring agents on your host still parse `ifconfig` output, attach a colon-separated `label` (total length of `dev:suffix` must stay ≤ 15 characters):

```bash
sudo ip addr replace 10.0.2.100/32 dev eth0 label eth0:appvip
```

---

## 3. Primary vs. Secondary IPs, Floating VIPs & Zero-Downtime Deprecation

When a server holds multiple IPv4 addresses on one NIC—for Keepalived/VRRP high availability, multi-SSL virtual hosts, or rolling IP migrations—how you configure prefixes and lifetimes directly controls **outbound source IP selection** and **failover safety**.

### Rule 1: Add Floating Service VIPs as `/32`, Not `/24`

Suppose `eth0`'s main IP is `10.0.2.15/24` and Keepalived floats VIP `10.0.2.100` onto this node:

- If you add **`10.0.2.100/24`**, it shares `10.0.2.0/24` and becomes a `secondary` address in that subnet.
- If you add **`10.0.2.100/32`**, it sits in its own `/32` prefix—deleting or renumbering `10.0.2.15/24` will never touch it, and it doesn't create duplicate `/24` broadcast entries!

### Rule 2: Verify `promote_secondaries` Before Deleting a Primary IP

Historically on Linux, deleting a subnet's **primary** `/24` address silently **deleted every `secondary` `/24` address in that same subnet** at the exact same moment! While most modern distributions set `promote_secondaries=1` (which promotes the oldest secondary IP to become the new primary), always verify before removing a primary address on a live box:

```bash
sysctl net.ipv4.conf.all.promote_secondaries net.ipv4.conf.eth0.promote_secondaries
```

```text
net.ipv4.conf.all.promote_secondaries = 1
net.ipv4.conf.eth0.promote_secondaries = 1
```

### Rule 3: Prevent Outbound Source-IP Hijacking With `preferred_lft 0`

When you attach an extra IP or floating VIP (especially on IPv6, or a `/32` VIP on IPv4), outbound connections (`curl`, database clients, health probes, monitoring shippers) might unexpectedly start picking the **new VIP** as their source IP—breaking upstream IP allowlists!

Setting **`preferred_lft 0`** marks the VIP **`deprecated`** immediately (works on **both IPv4 and IPv6**!):
- **Inbound connections** to the VIP work 100% normally (`valid_lft forever`).
- **Existing TCP sockets** already bound to the IP stay alive without reset.
- **New outbound connections** never auto-select it as their source IP unless an application explicitly calls `bind()` on it!

```bash
# Add a floating VIP that accepts inbound traffic (and explicit bind)
# WITHOUT ever hijacking default outbound source IP selection!
sudo ip addr replace 10.0.2.100/32 dev eth0 preferred_lft 0

# Inspect the "deprecated" flag in ip addr show:
ip -4 addr show dev eth0 to 10.0.2.100/32
```

```text
    inet 10.0.2.100/32 scope global deprecated eth0
       valid_lft forever preferred_lft 0sec
```

This exact same `preferred_lft 0` technique lets you **drain an old IP address gracefully** during a zero-downtime server renumbering: attach the new IP with `preferred_lft forever`, run `sudo ip addr change <OLD_IP>/24 dev eth0 preferred_lft 0` so all new outbound sockets switch to the new IP, wait for existing connections to finish (`ss -tn src <OLD_IP>`), and then run `ip addr del`.

---

## 4. IPv6 Duplicate Address Detection (`DAD`) & Startup Race Conditions

Whenever you bring up an interface with an IPv6 address (`sudo ip -6 addr add 2001:db8::10/64 dev eth0`), the kernel does **not** make that address bindable at microsecond zero. Instead:

1. The address enters **`tentative`** state for ~1–2 seconds while Linux multicasts Neighbor Solicitation probes to ensure no other machine on the link already owns `2001:db8::10`.
2. During those 1–2 seconds of `tentative`, any service (`nginx`, `haproxy`, `postgres`, `sshd`) configured to `bind([2001:db8::10]:443)` at boot **fails immediately with `Cannot assign requested address` (`EADDRNOTAVAIL`)**!
3. If an address collision *is* detected on the LAN, the address locks into **`dadfailed`** and refuses traffic permanently.

```bash
# Check if any IPv6 addresses on the host are stuck in tentative or dadfailed!
ip -6 addr show tentative
ip -6 addr show dadfailed
```

### How to Prevent Boot-Time IPv6 `bind()` Failures

Choose whichever fits your environment best:
- **Recommended for Services:** Enable `net.ipv6.ip_nonlocal_bind=1` (or `IP_FREEBIND` socket option in `systemd` / `nginx`) so daemons can bind the socket while DAD finishes in the background.
- **Point-to-Point / Isolated Container Links Only:** Append **`nodad`** when assigning the IPv6 address in trusted isolated namespaces (`sudo ip -6 addr add fd00::2/64 dev veth0 nodad`) so it becomes active instantaneously with zero DAD delay!

---

## 5. Precision Filtering, Safe `flush`, JSON (`jq`) & Snapshots

### Powerful Built-In `ip addr show` Filters

```bash
# Compact colorized view of all interfaces and IPs
ip -br -c addr show

# Show ONLY globally routable IPv4 addresses on UP interfaces (hides lo, fe80::, and DOWN bridges)
ip -4 addr show up scope global

# Find which interface owns an IP inside 172.16.0.0/12
ip addr show to 172.16.0.0/12

# Show only DHCP/SLAAC dynamic leases vs. static permanent addresses
ip addr show dynamic
ip addr show permanent
```

### Safe Targeted `ip addr flush` Recipes

Running bare `sudo ip addr flush` (with no filter!) wipes **every IP on every interface including `lo` and your SSH NIC**. Always scope `flush` tightly and test your exact filter with `ip addr show <FILTER>` **first**:

```bash
# 1. Dry-run your filter safely with "show" first!
ip -4 addr show dev eth0 secondary

# 2. Wipe ONLY secondary IPv4 addresses on eth0 — primary SSH IP stays untouched!
sudo ip -4 addr flush dev eth0 secondary

# 3. Wipe ONLY addresses matching a specific test subnet or label
sudo ip addr flush dev eth0 to 192.168.200.0/24
sudo ip addr flush dev eth0 label "eth0:vip*"
```

### Clean JSON Extraction for Automation (`-j` + `jq`)

```bash
# Build a clean JSON map of { "interface": ["ip/prefix", ...] } for all UP global interfaces
ip -j addr show up scope global | jq 'map({ (.ifname): [.addr_info[].local] }) | add'
```

```json
{
  "eth0": [
    "10.0.2.15",
    "2001:db8:100::15"
  ]
}
```

### Binary Snapshots (`save`, `showdump`, `restore`)

```bash
# Snapshot all current IPv4/IPv6 addresses to a binary Netlink file
ip addr save > /tmp/addrs.backup

# Inspect what is inside the binary dump in human-readable form
ip addr showdump < /tmp/addrs.backup

# Restore missing addresses from the snapshot
sudo ip addr restore < /tmp/addrs.backup
```

---

## 6. Linux's Weak Host Model (`arp_ignore`) & Reboot Persistence

### Why Linux Answers ARP for Another NIC's IP (`Weak Host Model`)

In Linux, IPv4 addresses belong to the **host as a whole**, not exclusively to the physical port where you ran `ip addr add`. If `eth0` (`10.0.1.10/24`) and `eth1` (`10.0.2.10/24`) plug into the same flat switch or VLAN, `eth0` will happily reply to ARP requests asking for `10.0.2.10`!

On multi-NIC servers, firewalls, or Direct Server Return (DSR) load balancers with `lo`/`dummy` VIPs, prevent cross-interface ARP leaks with two sysctls:

```bash
# 1 = Reply to ARP requests ONLY if the target IP is configured on that exact incoming interface
sudo sysctl -w net.ipv4.conf.all.arp_ignore=1

# 2 = Always use the best local IP assigned to the outgoing interface in ARP requests
sudo sysctl -w net.ipv4.conf.all.arp_announce=2
```

### Persisting Multiple Addresses & VIPs Across Reboots

Runtime `ip addr` changes live in RAM only. Persist static addresses and secondary IPs in your OS network manager:

#### Ubuntu Server (`Netplan` — `/etc/netplan/01-netcfg.yaml`)

```yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses:
        - 10.0.2.15/24
        - 10.0.2.100/32:
            lifetime: 0
            label: "eth0:vip"
        - 2001:db8:100::15/64
      routes:
        - to: default
          via: 10.0.2.1
```

*(Notice `lifetime: 0` in Netplan—that configures `preferred_lft 0` / `deprecated` persistently so `10.0.2.100/32` never hijacks outbound connections after a reboot!)*

#### RHEL / Rocky / AlmaLinux (`NetworkManager` — `nmcli`)

```bash
# Set primary IP and append (+ipv4.addresses) an extra /32 VIP
sudo nmcli con mod "System eth0" ipv4.method manual ipv4.addresses "10.0.2.15/24" ipv4.gateway "10.0.2.1"
sudo nmcli con mod "System eth0" +ipv4.addresses "10.0.2.100/32"
sudo nmcli con up "System eth0"
```

---

## 7. Common `ip address` Errors & Troubleshooting

| Error / Symptom | Root Cause | Fix |
| :--- | :--- | :--- |
| Added IP (`ip addr add 10.0.2.20 dev eth0`), **cannot ping local gateway `10.0.2.1`** | Omitted `/24` prefix (defaults to `/32`), or `eth0` itself is still administratively `DOWN`! | Delete the `/32`, run `sudo ip addr add 10.0.2.20/24 brd + dev eth0`, and verify `sudo ip link set dev eth0 up`. |
| `RTNETLINK answers: File exists` | Address + prefix is already assigned on that interface. | Use **`sudo ip addr replace ...`** in scripts instead of `add`. |
| Outbound traffic suddenly uses a newly added secondary VIP, breaking firewall allowlists | New `/32` or IPv6 address won source-address selection. | Mark the VIP deprecated with **`sudo ip addr replace <VIP>/32 dev eth0 preferred_lft 0`** (or set `src <PRIMARY_IP>` on your default route). |
| Service fails at boot with `bind: Cannot assign requested address` on static IPv6 | IPv6 address is still in 1–2s **`tentative`** DAD state when the daemon starts. | Enable `net.ipv6.ip_nonlocal_bind=1` (or `FreeBind=yes` in the `systemd` unit). |
| Secondary `/24` IPs vanished right when primary `/24` IP was deleted | `promote_secondaries` sysctl was set to `0`. | Enable `net.ipv4.conf.all.promote_secondaries=1` and assign floating VIPs as `/32` prefixes. |

---

## Key Takeaways

- Always pass an explicit **`/prefix`** and **`brd +`** with **`ip addr replace`**—omitting `/24` silently assigns an isolated `/32` host address with no subnet route.
- Configure floating HA VIPs as **`/32`** addresses with **`preferred_lft 0`** (`deprecated`) so they accept inbound connections without hijacking outbound source IPs or suffering primary/secondary subnet coupling.
- Use **`peer`** for `/32` point-to-point links, **`noprefixroute`** when managing connected routes manually, and check **`ip -6 addr show tentative`** / **`dadfailed`** whenever troubleshooting IPv6 socket bind errors.
- Always dry-run filters with `ip addr show <FILTER>` before running **`ip addr flush <FILTER>`**, parse **`ip -j addr`** with `jq` in scripts, and commit permanent addresses in Netplan or `nmcli`.
