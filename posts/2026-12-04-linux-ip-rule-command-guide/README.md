---
title: "Linux ip rule Command Guide: Policy-Based Routing, Multi-WAN, fwmark, uidrange, and suppress_prefixlength"
description: "Complete practical guide to the Linux ip rule command and Routing Policy Database (RPDB)—covering priority evaluation, table fall-through, source/port/UID/fwmark selectors, WireGuard's suppress_prefixlength pattern, multi-NIC asymmetric routing fixes, TPROXY redirection, and persistent Netplan/nmcli setup."
date: 2026-12-04
category: "Platform & Systems Engineering"
tags:
  - Linux
  - Networking
  - iproute2
  - Routing
  - SysAdmin
  - VPN
  - Troubleshooting
  - DevOps
draft: false
---

Standard IP routing ([`ip route`](/posts/2026-12-04-linux-ip-route-command-guide/)) makes forwarding decisions using a single field in the packet header: the **destination IP address**. As soon as a Linux server has two NICs on different subnets, splits traffic across a VPN and a local LAN, runs a transparent proxy (Envoy, Istio, Cilium, HAProxy), or routes specific services through a dedicated egress gateway, destination-only routing falls short.

Linux solves this with the **Routing Policy Database (RPDB)**, controlled by the **`ip rule`** command from the [Linux `iproute2` suite](/posts/2026-12-03-linux-ip-command-iproute2-guide/). Instead of forcing every packet through one flat routing table, `ip rule` acts as a prioritized decision tree *in front of* the routing tables—inspecting source IPs, incoming interfaces, firewall marks (`fwmark`), Linux user IDs (`uidrange`), and TCP/UDP ports (`sport`/`dport`) to pick **which routing table** answers the lookup.

---

## How the Linux Routing Policy Database (`RPDB`) Works

Whenever the kernel needs to route an IPv4 or IPv6 packet, it walks the active `ip rule` list in ascending **`priority` (`pref`)** order from `0` to `4294967295`:

```bash
ip -4 rule list
```

```text
0:      from all lookup local
32766:  from all lookup main
32767:  from all lookup default
```

### The Three Built-In Default Rules

1. **Priority `0` (`lookup local`, Table ID `255`):** Highest-priority kernel table containing `/32` `local` delivery routes and broadcast entries for every IP configured on your interfaces ([`ip address`](/posts/2026-12-04-linux-ip-address-command-guide/)). Running at priority `0` guarantees traffic addressed to the host itself is delivered locally before any custom WAN rule can accidentally send it out to a router.
2. **Priority `32766` (`lookup main`, Table ID `254`):** The standard routing table displayed when you run `ip route show` without a `table` flag.
3. **Priority `32767` (`lookup default`, Table ID `253`):** Empty by default; reserved as a fallback safety net if no route matched in `main`.

### Two Crucial RPDB Behaviors Most Engineers Miss

1. **Automatic Table Fall-Through:** If a packet matches rule `1000: from 10.0.2.10 lookup 200`, and table `200` contains **no matching route** for that packet's destination, **Linux does NOT drop the packet!** Instead, it automatically steps down to the next rule (`32766: lookup main`). If you want table `200` to act as a strict closed jail that *never* falls through to `main`, place a low-priority `unreachable default` (or `blackhole default`) route at the bottom of table `200`!
2. **Separate IPv4 and IPv6 Rule Lists:** `ip -4 rule` and `ip -6 rule` are completely independent databases. Adding an IPv4 policy rule has zero effect on IPv6 packets—always configure `ip -6 rule` alongside `ip -4 rule` on dual-stack hosts!

---

## Complete `ip rule` Subcommand Reference

```bash
ip [ -4 | -6 ] [ -j ] [ -n NETNS ] rule { COMMAND | help }
```

| Subcommand | Syntax | Behavior & When to Use It |
| :--- | :--- | :--- |
| **`list` / `show`** | `ip rule show [SELECTOR]` | Prints active RPDB rules in priority order (optionally filtered or formatted as `-j` JSON) |
| **`add`** | `sudo ip rule add [not] SELECTORS ACTION [priority N]` | Inserts a new policy rule into the RPDB |
| **`del` / `delete`** | `sudo ip rule del [SELECTORS] [priority N]` | Removes the first rule matching the given priority and/or selectors |
| **`flush`** | `sudo ip rule flush` | Deletes **all** rules except priority `0` (`local`)—**including `32766 lookup main`!** *(Extreme SSH hazard)* |
| **`save`** | `ip rule save > rules.bin` | Dumps raw binary Netlink RPDB state to `stdout` for point-in-time backups |
| **`restore`** | `sudo ip rule restore < rules.bin` | Replays saved binary Netlink rules back into the kernel |

> **Always Pass an Explicit `priority N`:** If you omit `priority` when running `ip rule add`, Linux automatically assigns `(lowest existing non-zero priority - 1)`—for example, `32765`, then `32764`, then `32763`. Worse, `ip rule add` **allows duplicate rules** if you run a script twice! Always assign explicit priorities (like `100`, `200`, `1000`) and check before inserting so rule ordering stays 100% deterministic.

---

## Naming Custom Routing Tables (`rt_tables`)

You can pass raw numeric table IDs (`1` through `252`, or **any 32-bit integer up to `4294967295`** on modern kernels—for example, WireGuard uses table `51820`!) directly to `ip rule` and `ip route`. For operational clarity, map human-readable names inside **`/etc/iproute2/rt_tables.d/*.conf`** (or `/etc/iproute2/rt_tables` on older distros):

```bash
sudo mkdir -p /etc/iproute2/rt_tables.d
cat <<'EOF' | sudo tee /etc/iproute2/rt_tables.d/custom.conf
100 isp_secondary
200 corp_vpn
300 tproxy_local
EOF
```

Now `table isp_secondary` and `table 100` are completely interchangeable across both `ip rule` and `ip route`!

---

## Complete Selector, Modifier & Action Reference

Modern Linux kernels (`4.10+` and `4.17+`) turned `ip rule` into a full Layer-3, Layer-4, and socket-metadata classifier—eliminating clunky `iptables -t mangle -j MARK` workarounds for many workloads:

### Packet Selectors (Match Conditions)

| Selector | Example | What It Matches |
| :--- | :--- | :--- |
| **`from PREFIX`** | `from 10.0.2.0/24` *(or `from all`)* | Source IPv4/IPv6 address or subnet |
| **`to PREFIX`** | `to 192.168.50.0/24` | Destination IPv4/IPv6 address or subnet |
| **`not`** | `not from 10.0.0.0/8` / `not fwmark 0xca6c` | **Inverts** the match—fires when the selector does *not* match! |
| **`iif IFNAME`** | `iif eth1` *(or **`iif lo`**)* | Incoming interface for forwarded traffic. **Special rule:** `iif lo` matches **locally originated** traffic generated on this host! |
| **`oif IFNAME`** | `oif eth1` | Outgoing interface bound explicitly by a socket (`SO_BINDTODEVICE`, e.g., `curl --interface eth1`) |
| **`fwmark MARK[/MASK]`** | `fwmark 0x20` or `fwmark 0x10/0xf0` | Packet mark stamped by `nftables`, `iptables`, `eBPF`, or socket `SO_MARK` |
| **`uidrange START-END`** | `uidrange 1500-1500` *(Linux 4.10+)* | Outbound sockets owned by specific Linux UIDs or `systemd` service users |
| **`ipproto PROTO`** | `ipproto tcp` / `ipproto udp` *(Linux 4.17+)* | Transport-layer protocol name or number (`/etc/protocols`) |
| **`sport` / `dport`** | `dport 443` or `sport 10000-20000` *(Linux 4.17+)* | Source or destination TCP/UDP port (single port or range) |
| **`tos` / `dsfield`** | `tos 0x10` | IPv4 Type-of-Service / DSCP QoS header bits |
| **`l3mdev`** | `l3mdev` | Delegates lookup to the routing table bound to a VRF (`type vrf`) master interface |

### Rule Actions & Route Suppressors

| Action / Suppressor | Example | Effect |
| :--- | :--- | :--- |
| **`lookup TABLE`** *(or `table`)* | `lookup isp_secondary` | Consults the specified routing table |
| **`suppress_prefixlength N`** | `lookup main suppress_prefixlength 0` | Ignores any route in `TABLE` whose CIDR prefix length is **`<= N`** *(e.g., `0` ignores `default` `0.0.0.0/0` while keeping `/24` LAN routes!)* |
| **`suppress_ifgroup ID`** | `lookup main suppress_ifgroup 42` | Ignores routes in `TABLE` whose egress interface belongs to link group `ID` |
| **`unreachable` / `prohibit` / `blackhole`** | `from 198.51.100.0/24 blackhole` | Drops matching packets right inside the RPDB before consulting any routing table |
| **`goto PRIORITY`** | `goto 5000` | Skips intermediate rules and jumps straight to rule priority `5000` |

---

## Four Production Policy-Routing Recipes

### Recipe 1: Fixing Multi-NIC / Dual-WAN Asymmetric Routing

**The Problem:** A cloud VM or bare-metal server has `eth0` (`10.0.1.10/24`, default gateway `10.0.1.1`) and a secondary NIC `eth1` (`10.0.2.10/24`, gateway `10.0.2.1`). When an external client connects to `10.0.2.10` (`eth1`), Linux looks up the client's IP in `main`, sees `default via 10.0.1.1 dev eth0`, and sends the TCP `SYN-ACK` out **`eth0` instead of `eth1`**—where cloud security groups, stateful firewalls, or strict `rp_filter` immediately drop it!

**The Fix:** Ensure packets sourced from `10.0.2.10` (or bound to `eth1`) always use `eth1`'s own routing table:

```bash
# 1. Populate table isp_secondary (100) with eth1's subnet and gateway
sudo ip route replace 10.0.2.0/24 dev eth1 scope link src 10.0.2.10 table isp_secondary
sudo ip route replace default via 10.0.2.1 dev eth1 table isp_secondary

# 2. Steer all outbound replies sourced from 10.0.2.10 (or bound via oif eth1) into isp_secondary
sudo ip rule add from 10.0.2.10/32 lookup isp_secondary priority 1000
sudo ip rule add oif eth1 lookup isp_secondary priority 1001

# 3. Switch Reverse Path Filtering on eth1 from strict (1) to loose (2) if inbound traffic arrives on eth1
sudo sysctl -w net.ipv4.conf.eth1.rp_filter=2
```

### Recipe 2: Zero-Firewall Per-User / Per-Service VPN Routing (`uidrange`)

Want every background job, scraper, or `systemd` daemon running as Linux user `vpnworker` (UID `1500`) to egress strictly over a WireGuard tunnel (`wg0`), while SSH and all other users stay on the normal host WAN? Use **`uidrange`**—zero network namespaces or `iptables` rules required:

```bash
# Create dedicated service user with fixed UID 1500
sudo useradd --system --uid 1500 --no-create-home vpnworker

# Populate table corp_vpn (200) with wg0 as default route + unreachable fallback kill-switch!
sudo ip route replace default dev wg0 table corp_vpn
sudo ip route replace unreachable default metric 9999 table corp_vpn

# Route all sockets opened by UID 1500 via corp_vpn (except local LAN 10.0.1.0/24 if desired)
sudo ip rule add uidrange 1500-1500 lookup corp_vpn priority 500
```

Test it live:

```bash
# Normal user shows WAN IP; vpnworker shows WireGuard exit IP!
curl -fsSL https://ifconfig.me && echo
sudo -u vpnworker curl -fsSL https://ifconfig.me && echo
```

*(Notice `unreachable default metric 9999` inside `corp_vpn`: if `wg0` goes down, `vpnworker`'s traffic hits `unreachable` and fails closed instead of falling through to `main` and leaking onto the host WAN!)*

### Recipe 3: How WireGuard (`wg-quick`) Routes `0.0.0.0/0` Without Breaking Local SSH (`suppress_prefixlength 0`)

Have you ever wondered how `wg-quick` routes `AllowedIPs = 0.0.0.0/0` into WireGuard *without* overwriting your `main` default gateway, *without* creating an infinite loop for WireGuard's own encrypted UDP packets, and *without* cutting off your local LAN SSH session?

It uses an elegant **two-rule RPDB pattern** combining `not fwmark` and **`suppress_prefixlength 0`**:

```bash
# 1. Tell WireGuard to stamp mark 0xca6c on its OWN outer encrypted UDP packets
sudo wg set wg0 fwmark 0xca6c

# 2. Put the tunnel default route in table 51820
sudo ip route replace default dev wg0 table 51820

# 3. Rule at priority 32764: Check "main" FIRST for any specific route (/1 through /32, like local /24 LAN!),
#    IGNORING main's /0 default route ("suppress_prefixlength 0")!
sudo ip rule add lookup main suppress_prefixlength 0 priority 32764

# 4. Rule at priority 32765: Any packet NOT marked 0xca6c by WireGuard takes table 51820 (wg0)!
#    (WireGuard's own marked 0xca6c UDP packets skip 32765 and hit 32766 "main" WAN default gateway!)
sudo ip rule add not fwmark 0xca6c lookup 51820 priority 32765
```

Trace what happens to every packet:
- **Local LAN SSH (`10.0.1.50`):** Matches `/24` in `main` at priority `32764` (`24 > 0`) → stays on LAN!
- **App HTTPS (`1.1.1.1`, unmarked):** Skips `/0` at `32764` → matches `not fwmark 0xca6c` at `32765` → enters `wg0`!
- **Encrypted WireGuard UDP packet (`fwmark 0xca6c`):** Skips `32765` → hits `main` default gateway at `32766` → leaves physical `eth0` cleanly!

### Recipe 4: Layer-4 Port PBR (`dport`) & Transparent Proxy (`TPROXY`) Delivery

Route all locally originated outbound SMTP or HTTPS traffic (`iif lo` + `ipproto tcp dport 443`) via an inspection gateway (`10.0.1.250`) without touching `iptables`:

```bash
sudo ip route replace default via 10.0.1.250 dev eth0 table 150
sudo ip rule add iif lo ipproto tcp dport 443 lookup 150 priority 800
```

Or inspect how **Kubernetes Cilium / Istio / Envoy Transparent Proxies (`TPROXY`)** intercept arbitrary destination IPs locally without NAT: `iptables`/`nftables` stamps `fwmark 0x1` on intercepted packets, and `ip rule` delivers *every* marked destination IP to `lo` via a `local 0.0.0.0/0` route in table `tproxy_local` (`300`):

```bash
sudo ip route replace local 0.0.0.0/0 dev lo table tproxy_local
sudo ip rule add fwmark 0x1 lookup tproxy_local priority 100
```

---

## Simulating & Debugging `ip rule` With `ip route get`

Never test complex policy rules blindly in production—**`ip route get`** evaluates the **entire `ip rule` chain** when you pass matching packet attributes (`from`, `iif`, `oif`, `uid`, `mark`, `ipproto`, `sport`, `dport`):

```bash
# Verify which table & gateway wins for standard outbound traffic
ip route get 8.8.8.8

# Verify source-based multi-NIC rule (Recipe 1)
ip route get 8.8.8.8 from 10.0.2.10

# Verify UID-based rule for user 1500 (Recipe 2)
ip route get 8.8.8.8 uid 1500

# Verify WireGuard fwmark bypass vs. unmarked tunnel traffic (Recipe 3)
ip route get 8.8.8.8 mark 0xca6c
ip route get 8.8.8.8 mark 0x0

# Verify Layer-4 TCP port 443 locally originated rule (Recipe 4)
ip route get 93.184.216.34 ipproto tcp sport 52000 dport 443
```

Notice the `table <name>` field printed directly in `ip route get` output whenever a non-`main` table wins:

```text
8.8.8.8 dev wg0 table corp_vpn src 10.66.66.2 uid 1500
    cache
```

---

## Safe Backup (`save`/`restore`) & Reboot Persistence

### Snapshot Rules Before Editing (`save` & `restore`)

> **Danger — Never Run `sudo ip rule flush` Over SSH Without a Backup:** Unlike `ip route flush proto static`, `ip rule flush` deletes **`32766: from all lookup main`**! The instant `lookup main` vanishes, the host forgets how to reach every subnet and gateway, dropping SSH immediately.

If you ever need to reset rules cleanly, capture a binary backup first (or re-add `32766` atomically in the same command line):

```bash
# Backup current IPv4 RPDB rules
ip -4 rule save > /tmp/ipv4-rules.backup

# Restore saved rules if needed (note: restore appends; delete stray custom rules by priority)
sudo ip -4 rule del priority 1000
```

### Persisting `ip rule` Policies Across Reboots

#### Ubuntu Server (`Netplan` — `/etc/netplan/01-netcfg.yaml`)

Netplan supports declarative `routing-policy` blocks right alongside per-table `routes`:

```yaml
network:
  version: 2
  ethernets:
    eth1:
      addresses:
        - 10.0.2.10/24
      routes:
        - to: 10.0.2.0/24
          scope: link
          table: 100
        - to: default
          via: 10.0.2.1
          table: 100
      routing-policy:
        - from: 10.0.2.10/32
          table: 100
          priority: 1000
```

Test safely with automatic rollback protection via `sudo netplan try`.

#### RHEL / Rocky / AlmaLinux (`NetworkManager` — `nmcli`)

NetworkManager accepts exact `ip rule` syntax inside `ipv4.routing-rules` / `ipv6.routing-rules`:

```bash
sudo nmcli con mod "System eth1" \
    +ipv4.routes "10.0.2.0/24 0.0.0.0 table=100, 0.0.0.0/0 10.0.2.1 table=100" \
    +ipv4.routing-rules "priority 1000 from 10.0.2.10/32 table 100"

sudo nmcli con up "System eth1"
```

---

## Common `ip rule` Pitfalls & Troubleshooting

| Symptom / Issue | Root Cause | Fix |
| :--- | :--- | :--- |
| Custom `from <IP> lookup 100` rule matches, **but local LAN traffic (`10.0.2.x`) goes to the WAN gateway!** | Table `100` only has a `default` route—it is missing the connected `/24` `scope link` subnet route that `main` had! | Copy connected subnet routes into custom tables (`sudo ip route replace 10.0.2.0/24 dev eth1 scope link table 100`), or insert `lookup main suppress_prefixlength 0` above your custom rule. |
| VPN interface `wg0` went down, **and traffic silently leaked out `eth0`!** | When `wg0` went down, table `200`'s routes became inactive and Linux **fell through** to `32766: lookup main`! | Add a fail-closed backstop route at the bottom of table `200`: `sudo ip route replace unreachable default metric 9999 table 200`. |
| Duplicate identical rules pile up in `ip rule list` | Running `ip rule add ...` repeatedly in a non-idempotent script. | Delete by fixed priority before adding (`sudo ip rule del priority 1000 2>/dev/null \|\| true && sudo ip rule add ... priority 1000`). |
| `ip route get` confirms reply leaves `eth1`, **but inbound TCP handshake on `eth1` still times out** | Kernel strict Reverse Path Filtering (`rp_filter=1`) checks incoming `eth1` packets against `main` instead of policy tables! | Set loose mode (`net.ipv4.conf.all.rp_filter=2` and `net.ipv4.conf.eth1.rp_filter=2`). |
| Rule works on IPv4, **IPv6 still bypasses VPN/gateway** | `ip -4 rule` and `ip -6 rule` are separate databases. | Mirror your policy rules and tables with `ip -6 route ...` and `ip -6 rule ...`. |

---

## Key Takeaways

- **`ip rule`** sits in front of `ip route`, walking rules by ascending **`priority`** (`0: local` → custom rules → `32766: main` → `32767: default`) to select routing tables using source IP, `iif`/`oif`, `fwmark`, `uidrange`, or TCP/UDP ports.
- Remember **table fall-through**: if a custom table has no matching route, Linux falls through to `main` unless you terminate the custom table with a high-metric `unreachable default` or `blackhole default` route.
- Always copy local `scope link` subnet routes into custom NIC tables (or place **`lookup main suppress_prefixlength 0`** ahead of your tunnel rule like `wg-quick` does) so LAN peers aren't hairpinned to an upstream gateway.
- Always specify explicit **`priority`** numbers, verify every selector live with **`ip route get ... [from|uid|mark|dport]`**, loosen **`rp_filter=2`** on asymmetric multi-NIC servers, and persist rules in Netplan (`routing-policy`) or `nmcli` (`ipv4.routing-rules`).
