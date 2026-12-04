---
title: "Linux ip netns Command Guide: Network Namespaces, Container Debugging, DNS Overrides, and Routing"
description: "In-depth practical guide to the Linux ip netns command—covering every subcommand (add, attach, exec, pids, identify, list-id, monitor), /var/run/netns bind mounts, per-namespace /etc/netns DNS overrides, NAT routing, WireGuard isolation, and debugging distroless Docker and Kubernetes Pods."
date: 2026-12-03
category: "Platform & Systems Engineering"
tags:
  - Linux
  - Networking
  - iproute2
  - Network Namespaces
  - Containers
  - Kubernetes
  - Troubleshooting
  - DevOps
draft: false
---

Every Docker container, Kubernetes Pod, LXC system container, and isolated VPN sandbox on Linux relies on **kernel network namespaces (`CLONE_NEWNET`)** to run an independent network stack on top of a single shared kernel. While container runtimes create namespaces behind the scenes via C system calls, **`ip netns`** (part of the [Linux `iproute2` suite](/posts/2026-12-03-linux-ip-command-iproute2-guide/)) gives engineers full command-line control to create, persist, inspect, wire, and debug network namespaces directly from a host shell.

This guide covers how `ip netns` works under the hood, walks through **every `ip netns` subcommand and flag**, demonstrates per-namespace DNS configuration, builds an internet-connected namespace lab with NAT, and shows how to attach to live distroless Docker/Kubernetes containers that don't even ship a shell or `tcpdump`.

---

## How `ip netns` Works Under the Hood

In the Linux kernel, a network namespace normally lives only as long as **at least one process** remains attached to it—the moment the last process exits, the kernel garbage-collects its interfaces, routing tables, and `iptables`/`nftables` rules.

`ip netns` makes network namespaces **persistent even with zero running processes** using a VFS bind-mount trick:

1. Running `sudo ip netns add blue` creates an empty file at **`/var/run/netns/blue`** (usually a `tmpfs` mount on `/run/netns/blue`).
2. `ip` forks a helper thread that calls `unshare(CLONE_NEWNET)` to enter a brand-new network namespace, then **bind-mounts `/proc/self/ns/net` onto `/var/run/netns/blue`**.
3. Even after `ip` exits immediately, that active bind mount holds a kernel reference open—preserving the namespace's interfaces, IP addresses, routes, neighbor tables, and firewall rules until `ip netns delete blue` unmounts it or the host reboots!

### What Each Network Namespace Isolates

| Isolated Per Namespace | Shared With the Host Kernel |
| :--- | :--- |
| Network interfaces (`lo`, `veth*`, `eth*`, `tun*`, `wg*`) | Kernel version, TCP congestion modules, and loaded drivers |
| IPv4 & IPv6 addresses, ARP / NDISC neighbor caches | Host clock, PID tree, users/UIDs, and root filesystem *(unless separately namespaced)* |
| Routing tables (`ip route`) and policy rules (`ip rule`) | `/etc/resolv.conf` and `/etc/hosts` *(unless overridden via `/etc/netns/<name>/`)* |
| `iptables`, `nftables`, `conntrack`, and `ebtables` state | Hardware NICs *(stay in root namespace unless explicitly moved)* |
| TCP, UDP, and UNIX abstract-socket port spaces (`:80`, `:443`) | File-backed UNIX domain sockets (`/run/*.sock`) visible on shared filesystem |
| Per-namespace `net.*` sysctls (`ip_forward`, `rp_filter`, socket buffers) | Non-network kernel sysctls (`vm.*`, `fs.*`, `kernel.*`) |

---

## Complete `ip netns` Subcommand Reference

```bash
ip [ OPTIONS ] netns { COMMAND | help }
```

| Subcommand | Syntax | Purpose |
| :--- | :--- | :--- |
| **`add`** | `sudo ip netns add NAME` | Creates a new persistent network namespace bind-mounted at `/var/run/netns/NAME` |
| **`attach`** | `sudo ip netns attach NAME PID` | Bind-mounts an existing process's namespace (`/proc/PID/ns/net`) to `/var/run/netns/NAME` |
| **`list` / `show`** | `ip netns list` | Lists all named namespaces under `/var/run/netns/` alongside any assigned Netlink `nsid` |
| **`exec`** | `sudo ip netns exec NAME CMD ...` | Runs an arbitrary binary inside `NAME` with private `/sys` and `/etc/netns/NAME/*` mounts |
| **`ip -n`** | `sudo ip -n NAME OBJECT CMD` | Fast built-in flag to run `ip` subcommands (`addr`, `link`, `route`) inside `NAME` without spawning a shell |
| **`-all exec`** | `sudo ip -all netns exec CMD ...` | Executes `CMD` sequentially across **every** named namespace in `/var/run/netns/` |
| **`pids`** | `sudo ip netns pids NAME` | Prints host PIDs of all processes currently attached to `NAME` |
| **`identify`** | `sudo ip netns identify [PID]` | Prints the `/var/run/netns/` name owning `PID` (defaults to current shell if `PID` omitted) |
| **`set`** | `sudo ip netns set NAME {auto \| ID}` | Assigns a numeric Netlink peer namespace ID (`nsid`) for cross-namespace link tracking |
| **`list-id`** | `ip netns list-id` | Displays kernel Netlink `nsid` mappings visible from the current namespace |
| **`monitor`** | `ip netns monitor` | Streams live `add`, `delete`, and `nsid` events as namespaces are created or destroyed |
| **`delete`** | `sudo ip netns delete [NAME]` | Unmounts and deletes `/var/run/netns/NAME` (combine with `-all` to remove all named namespaces) |

---

## Creating, Listing, and Deleting Namespaces

### Create and Inspect a Fresh Namespace

```bash
sudo ip netns add app-ns
sudo ip netns add db-ns

# List registered namespaces under /var/run/netns
ip netns list
ls -li /var/run/netns/
```

```text
db-ns
app-ns
total 0
1048 -r--r--r-- 1 root root 0 Dec  3 18:05 app-ns
1049 -r--r--r-- 1 root root 0 Dec  3 18:05 db-ns
```

Notice those `0`-byte files with `r--r--r--` permissions and distinct kernel `nsfs` inode numbers (`1048`, `1049`). Confirm they are `nsfs` bind mounts via `findmnt`:

```bash
findmnt /var/run/netns/app-ns
```

```text
TARGET                 SOURCE             FSTYPE OPTIONS
/run/netns/app-ns      nsfs[net:[4026532492]] nsfs   rw
```

### The Loopback (`lo`) Gotcha in Every New Namespace

A newly created network namespace contains **only** a loopback interface (`lo`), and the kernel initializes it in **`state DOWN`**. Until you bring `lo` up, even `127.0.0.1` connections inside that namespace fail immediately with `Network is unreachable`!

```bash
# Always bring lo UP right after creating a namespace
sudo ip -n app-ns link set dev lo up
sudo ip -n app-ns -br addr show
```

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
```

### Deleting Namespaces Safely

```bash
# Delete a single namespace
sudo ip netns delete db-ns

# Delete ALL named namespaces on a lab machine at once
sudo ip -all netns delete
```

What happens when `ip netns delete` runs?
1. If **no processes** remain inside the namespace, the kernel tears it down immediately: virtual interfaces (`veth`, `bridge`, `tun`) exclusively inside it are destroyed, while any **physical hardware NICs** that were moved into it are automatically returned to the host's root namespace (`PID 1`) in `DOWN` state!
2. If **processes are still running** inside it, `/var/run/netns/<name>` disappears from `ip netns list`, *but the underlying kernel namespace stays alive* until every attached process exits (check `sudo ip netns pids <name>` **before** deleting!).

---

## Executing Commands: `ip netns exec` vs. `ip -n` vs. `-all`

There are two ways to run operations inside a namespace, and knowing the difference matters for both performance and debugging:

### Fast Path for `ip` Subcommands: `ip -n <NAME>`

When you only need to inspect or configure interfaces, addresses, routes, or ARP caches, pass `-n <NAME>` directly to `ip`:

```bash
sudo ip -n app-ns addr show
sudo ip -n app-ns route show
```

`ip -n` simply switches its own process Netlink socket via `setns()` without creating mount namespaces or spawning child processes—making it dramatically faster inside setup scripts.

### Full Environment Path for Any Binary: `ip netns exec <NAME>`

Use `ip netns exec` whenever running **non-`ip` programs** (`curl`, `ping`, `ss`, `tcpdump`, `python3`, `iptables`, `bash`):

```bash
# Run a single diagnostic command inside app-ns
sudo ip netns exec app-ns ss -tulpn

# Drop into an interactive root shell inside app-ns
sudo ip netns exec app-ns bash

# Drop root privileges to run an application as an unprivileged user inside app-ns
sudo ip netns exec app-ns sudo -u www-data python3 -m http.server 8080
```

Under the hood, `ip netns exec <NAME>` performs **three extra setup steps** before `execvp()` that raw `nsenter -n` does not:
1. Calls `setns()` to enter `/var/run/netns/<NAME>`.
2. Calls `unshare(CLONE_NEWNS)` to create a **private mount namespace** (`MS_SLAVE | MS_REC`) so mounts inside the command never leak out to the host.
3. Unmounts and **remounts `/sys` (`sysfs`)** so tools scanning `/sys/class/net` see `app-ns`'s interfaces instead of host NICs, and **bind-mounts files from `/etc/netns/<NAME>/` over `/etc/`**!

### Auditing All Namespaces at Once (`ip -all netns exec`)

When managing dozens of namespaces on a host, `-all` loops over every entry in `/var/run/netns/` and prints the namespace name as a header before each output:

```bash
sudo ip -all netns exec ip -br -4 addr show
```

```text
netns: app-ns
lo               UNKNOWN        127.0.0.1/8
veth-app@if6     UP             10.200.1.2/24

netns: vpn-ns
lo               UNKNOWN        127.0.0.1/8
wg0              UNKNOWN        10.66.66.2/32
```

---

## Per-Namespace DNS & `/etc` Overrides (`/etc/netns/<NAME>/`)

Because a network namespace only virtualizes the *network* stack—not the root filesystem—processes inside `app-ns` read the host's `/etc/resolv.conf` by default.

On modern Ubuntu (20.04–24.04+) and Fedora hosts running **`systemd-resolved`**, `/etc/resolv.conf` points to **`nameserver 127.0.0.53`**. Inside `app-ns`, `127.0.0.53` points to `app-ns`'s own isolated loopback interface—where `systemd-resolved` is **not** listening—causing every `curl` or `dig` command to fail with `Temporary failure in name resolution`!

`ip netns exec` has built-in support for **`/etc/netns/<NAME>/`**: any file placed in `/etc/netns/<NAME>/<filename>` is automatically bind-mounted over `/etc/<filename>` for commands launched via `ip netns exec <NAME>`!

```bash
# Create per-namespace DNS and /etc/hosts overrides for app-ns
sudo mkdir -p /etc/netns/app-ns

cat <<'EOF' | sudo tee /etc/netns/app-ns/resolv.conf
nameserver 1.1.1.1
nameserver 8.8.8.8
options timeout:2 attempts:2
EOF

cat <<'EOF' | sudo tee /etc/netns/app-ns/hosts
127.0.0.1   localhost
10.200.1.1  host-gateway.internal
EOF
```

Verify the bind mount works cleanly without touching the host's own `/etc/resolv.conf`:

```bash
sudo ip netns exec app-ns cat /etc/resolv.conf
```

---

## Tracking Processes & Peer IDs (`pids`, `identify`, `list-id`)

### Finding Which Processes Live Inside a Namespace (`pids` & `identify`)

If a namespace refuses to clean up or you want to verify which namespace owns a background worker:

```bash
# Launch a background listener inside app-ns
sudo ip netns exec app-ns python3 -m http.server 9000 >/dev/null 2>&1 &

# List every host PID currently running inside app-ns
sudo ip netns pids app-ns
```

```text
28419
```

```bash
# Given any host PID, ask ip netns which named namespace it belongs to
sudo ip netns identify 28419
```

```text
app-ns
```

*(If `ip netns identify <PID>` prints an empty line, that PID is either in the host's root namespace or in an unnamed container namespace not yet registered under `/var/run/netns/`.)*

### Understanding `(id: N)` and `link-netnsid` (`set` & `list-id`)

As soon as you connect a `veth` pair between the host and `app-ns`, `ip netns list` displays `(id: 0)` next to `app-ns`, and `ip link show` on the host displays `link-netns app-ns` (or `link-netnsid 0`):

```bash
ip netns list
ip netns list-id
```

```text
app-ns (id: 0)
nsid 0 (iproute2 netns name: app-ns)
```

The kernel assigns this numeric **Netlink Namespace ID (`nsid`)** so Netlink messages can identify *which* peer namespace owns the far end of a `veth`, `vxlan`, or `ipip` tunnel without leaking filesystem paths into kernel memory. You can also assign deterministic IDs manually with `sudo ip netns set app-ns 10`.

---

## Moving Interfaces Between Namespaces (Including WireGuard Isolation)

### Moving Virtual and Physical NICs Into and Out of Namespaces

Move any movable Layer-2/Layer-3 interface into a namespace with `ip link set dev <ifname> netns <NAME>`:

```bash
# Move veth-app into app-ns
sudo ip link set dev veth-app netns app-ns

# Move an interface BACK out of app-ns to the host's root namespace (PID 1!)
sudo ip -n app-ns link set dev veth-app netns 1
```

> **Important State Reset Rule:** Whenever an interface crosses a namespace boundary, the kernel **strips all of its IPv4/IPv6 addresses, flushes its associated routes, and sets the interface `DOWN`**. Always assign IPs and bring the link `UP` *after* moving it into the target namespace!
>
> *(Note for Wi-Fi adapters: Linux `cfg80211` wireless interfaces like `wlan0` cannot be moved with `ip link set`—move their underlying radio phy instead with `sudo iw phy phy0 set netns name app-ns`.)*

### Production Pattern: Zero-Leak WireGuard Namespace (`wg0`)

One of the cleanest features in Linux networking is WireGuard's namespace-aware UDP socket: if you **create `wg0` in the host's root namespace** and then **move `wg0` into `vpn-ns`**, `wg0` *remembers* the root namespace for its encrypted outer UDP transport packets while exposing only the decrypted tunnel interface inside `vpn-ns`!

```bash
sudo ip netns add vpn-ns
sudo ip -n vpn-ns link set dev lo up

# 1. Create wg0 in the ROOT namespace so encrypted UDP packets egress via host eth0
sudo ip link add dev wg0 type wireguard
sudo wg setconf wg0 /etc/wireguard/wg0.conf

# 2. Move wg0 into vpn-ns — it is now the ONLY non-loopback NIC inside vpn-ns!
sudo ip link set dev wg0 netns vpn-ns
sudo ip -n vpn-ns addr add 10.66.66.2/32 dev wg0
sudo ip -n vpn-ns link set dev wg0 up
sudo ip -n vpn-ns route add default dev wg0
```

Any process started with `sudo ip netns exec vpn-ns <cmd>` physically **cannot leak unencrypted packets** onto your LAN or ISP—even if WireGuard stops handshaking—because `vpn-ns` has no `eth0` interface at all!

---

## Creating a Connected Pair of Namespaces

To simulate communication between two hosts, create two namespaces connected by a virtual Ethernet pair (veth). A veth pair is always created in pairs - traffic sent into one end comes out the other.

```bash
# Create two namespaces
sudo ip netns add ns1
sudo ip netns add ns2

# Create a veth pair
sudo ip link add veth1 type veth peer name veth2

# Move each end into its respective namespace
sudo ip link set veth1 netns ns1
sudo ip link set veth2 netns ns2

# Assign IP addresses inside each namespace
sudo ip netns exec ns1 ip addr add 10.0.0.1/24 dev veth1
sudo ip netns exec ns2 ip addr add 10.0.0.2/24 dev veth2

# Bring up the interfaces in both namespaces
sudo ip netns exec ns1 ip link set veth1 up
sudo ip netns exec ns2 ip link set veth2 up

# Bring up loopback in both
sudo ip netns exec ns1 ip link set lo up
sudo ip netns exec ns2 ip link set lo up

# Ping from ns1 to ns2
sudo ip netns exec ns1 ping 10.0.0.2

# Ping from ns2 to ns1
sudo ip netns exec ns2 ping 10.0.0.1
```

---

## Hands-On Lab: Isolated Namespace With Internet Access (veth + NAT)

Let's wire a complete namespace (`app-ns`) to the host via a `veth` patch cable, enable IPv4 forwarding and outbound SNAT (`MASQUERADE`), and verify external HTTPS + DNS connectivity. (If you need multiple namespaces talking on the same virtual switch, combine this with a Linux bridge as shown in the [Linux `ip` Command Guide](/posts/2026-12-03-linux-ip-command-iproute2-guide/) or [LXD Bridge Networking (`lxdbr0`)](/posts/2026-11-22-lxd-bridge-networking-guide/).)

### Step 1: Create the Namespace, DNS Config, and `veth` Pair

```bash
# Replace eth0 with your host's primary outbound interface (check: ip route get 1.1.1.1)
WAN_IF="eth0"

sudo ip netns add app-ns

# Configure DNS in namespace
# ip netns exec automatically bind-mounts /etc/netns/<name>/ files over /etc/,
# so create the per-namespace resolv.conf on the host (don't write to /etc/resolv.conf
# from inside the namespace - that would overwrite the host's file).
sudo mkdir -p /etc/netns/app-ns
printf "nameserver 1.1.1.1\nnameserver 8.8.8.8\n" | sudo tee /etc/netns/app-ns/resolv.conf >/dev/null

# Create linked veth pair and move veth-app into app-ns
sudo ip link add veth-host type veth peer name veth-app
sudo ip link set dev veth-app netns app-ns

# Configure host end (10.200.1.1/24)
sudo ip addr add 10.200.1.1/24 dev veth-host
sudo ip link set dev veth-host up

# Configure namespace end (10.200.1.2/24) + loopback + default gateway
sudo ip -n app-ns link set dev lo up
sudo ip -n app-ns addr add 10.200.1.2/24 dev veth-app
sudo ip -n app-ns link set dev veth-app up

# Add default route in namespace pointing to host
sudo ip -n app-ns route add default via 10.200.1.1
```

### Step 2: Enable Kernel IP Forwarding and Outbound NAT

At this stage, `sudo ip netns exec app-ns ping -c 2 10.200.1.1` succeeds, **but** `ping 1.1.1.1` fails because the host hasn't enabled routing/NAT for `10.200.1.0/24`:

```bash
# 1. Enable IPv4 packet forwarding in the host kernel
sudo sysctl -w net.ipv4.ip_forward=1

# 2. Masquerade outbound packets leaving WAN_IF from 10.200.1.0/24
# Add NAT rule so namespace traffic goes out through host's internet connection
# Replace eth0 with your actual internet-connected interface
sudo iptables -t nat -A POSTROUTING -s 10.200.1.0/24 -o "$WAN_IF" -j MASQUERADE

# 3. Explicitly permit forwarding (critical on hosts where Docker sets FORWARD policy to DROP!)
sudo iptables -I FORWARD 1 -i veth-host -o "$WAN_IF" -j ACCEPT
sudo iptables -I FORWARD 1 -i "$WAN_IF" -o veth-host -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

### Step 3: Verify Connectivity and Packet Capture Inside `app-ns`

```bash
# Test ICMP, DNS resolution, and HTTPS from inside app-ns
sudo ip netns exec app-ns ping -c 2 1.1.1.1
sudo ip netns exec app-ns curl -fsSL https://ifconfig.me && echo

# Run tcpdump scoped strictly to app-ns traffic without host noise!
sudo ip netns exec app-ns tcpdump -ni veth-app -c 4 icmp
```

### Step 4: Clean Up Lab Resources

```bash
sudo iptables -t nat -D POSTROUTING -s 10.200.1.0/24 -o "$WAN_IF" -j MASQUERADE
sudo iptables -D FORWARD -i veth-host -o "$WAN_IF" -j ACCEPT
sudo iptables -D FORWARD -i "$WAN_IF" -o veth-host -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

# Deleting app-ns automatically destroys both veth-app AND veth-host!
sudo ip netns delete app-ns
sudo rm -rf /etc/netns/app-ns
```

---

## Building a Three-Node Topology

```bash
# Create three namespaces
sudo ip netns add host-a
sudo ip netns add host-b
sudo ip netns add host-c

# Create a bridge on the host to connect them
sudo ip link add br0 type bridge
sudo ip link set br0 up
sudo ip addr add 10.1.0.1/24 dev br0

# Create veth pairs for each namespace
sudo ip link add veth-a type veth peer name veth-a-br
sudo ip link add veth-b type veth peer name veth-b-br
sudo ip link add veth-c type veth peer name veth-c-br

# Move namespace ends into their namespaces
sudo ip link set veth-a netns host-a
sudo ip link set veth-b netns host-b
sudo ip link set veth-c netns host-c

# Add bridge ends to the bridge
sudo ip link set veth-a-br master br0
sudo ip link set veth-b-br master br0
sudo ip link set veth-c-br master br0

# Bring up bridge-side interfaces
sudo ip link set veth-a-br up
sudo ip link set veth-b-br up
sudo ip link set veth-c-br up

# Configure each namespace
for ns in host-a host-b host-c; do
  sudo ip netns exec $ns ip link set lo up
done

sudo ip netns exec host-a ip addr add 10.1.0.10/24 dev veth-a
sudo ip netns exec host-a ip link set veth-a up
sudo ip netns exec host-a ip route add default via 10.1.0.1

sudo ip netns exec host-b ip addr add 10.1.0.20/24 dev veth-b
sudo ip netns exec host-b ip link set veth-b up
sudo ip netns exec host-b ip route add default via 10.1.0.1

sudo ip netns exec host-c ip addr add 10.1.0.30/24 dev veth-c
sudo ip netns exec host-c ip link set veth-c up
sudo ip netns exec host-c ip route add default via 10.1.0.1
```

---

## Running Services in Namespaces

```bash
# Start a web server in ns1
sudo ip netns exec ns1 python3 -m http.server 8080 &

# Access it from ns2
sudo ip netns exec ns2 curl http://10.0.0.1:8080/

# Run iperf3 bandwidth test between namespaces
# Server in ns1
sudo ip netns exec ns1 iperf3 -s &

# Client in ns2
sudo ip netns exec ns2 iperf3 -c 10.0.0.1
```

---

## Monitoring Namespace Traffic

```bash
# Capture traffic on a namespace interface
sudo ip netns exec ns1 tcpdump -i veth1 -n

# Capture on the host-side of the veth pair
sudo tcpdump -i veth-host -n

# Show routing table inside namespace
sudo ip netns exec ns1 ip route

# Show ARP table inside namespace
sudo ip netns exec ns1 ip neigh
```

---

## Persisting Namespaces

To recreate namespaces at boot, add your setup commands to a systemd service or a network script. A simple approach:

```bash
# Create a setup script
cat > /usr/local/bin/setup-netns.sh << 'EOF'
#!/bin/bash
ip netns add testns
ip link add veth-test type veth peer name veth-testns
ip link set veth-testns netns testns
ip addr add 10.200.0.1/24 dev veth-test
ip link set veth-test up
ip netns exec testns ip addr add 10.200.0.2/24 dev veth-testns
ip netns exec testns ip link set veth-testns up
ip netns exec testns ip link set lo up
EOF

chmod +x /usr/local/bin/setup-netns.sh
```
Then create a systemd unit to run it at boot. Network namespaces are lightweight, isolated, and require no virtualization overhead - making them excellent for network testing without spinning up VMs.

---

## Debugging Live Docker & Kubernetes Containers (`ip netns attach`)

If you run `ip netns list` on a Docker host or Kubernetes node, **you often won't see Docker containers listed at all**! Why?
- **Docker** bind-mounts container network namespaces under `/var/run/docker/netns/<id>` instead of `/var/run/netns/`.
- **Kubernetes (`containerd` / `CRI-O`)** creates CNI namespaces under `/var/run/netns/cni-*` (or tracks them by sandbox `pause` PID), with cryptic UUID names that don't tell you which Pod is which.

Even worse, modern production containers use **distroless, scratch, or hardened minimal images** that don't contain `ip`, `ss`, `curl`, `dig`, or `tcpdump`—so `docker exec` / `kubectl exec` fails with `executable file not found`!

### The Clean Solution: `ip netns attach <NAME> <PID>`

Older tutorials suggested creating manual symlinks (`ln -s /proc/$PID/ns/net /var/run/netns/...`), which leave broken dangling symlinks behind whenever a container restarts. Modern `iproute2` provides **`ip netns attach`**, which creates a proper VFS bind mount from a live container PID so you can run **any host troubleshooting binary** inside the container's network stack!

```bash
# Option A: Get the host PID of a running Docker container
TARGET_PID=$(sudo docker inspect -f '{{.State.Pid}}' my-container)

# Option B: Get the sandbox PID of a Kubernetes Pod on a worker node via crictl
POD_ID=$(sudo crictl pods --name payments-api -q | head -n 1)
TARGET_PID=$(sudo crictl inspectp "$POD_ID" | jq -r '.info.pid')

# Attach that container's network namespace to a friendly name!
sudo ip netns attach debug-pod "$TARGET_PID"
```

Now run your **host's** full networking toolkit directly inside the distroless Pod's network namespace—zero packages installed inside the container:

```bash
# Inspect Pod interfaces, routes, listening sockets, and live packets using host binaries!
sudo ip -n debug-pod -br addr
sudo ip -n debug-pod route
sudo ip netns exec debug-pod ss -tulpn
sudo ip netns exec debug-pod tcpdump -ni eth0 port 8080 -c 10

# Detach cleanly when finished (ONLY removes the debug-pod bind mount; the Pod keeps running untouched!)
sudo ip netns delete debug-pod
```

> **`ip netns exec` vs. `nsenter -t $PID -n`:** Both enter the container's network namespace using host binaries! `nsenter -t "$TARGET_PID" -n tcpdump -ni eth0` is great for quick one-liners without creating `/var/run/netns/` entries, whereas `ip netns attach` lets you use `ip -n debug-pod ...`, `-all`, `/etc/netns/` overrides, and persistent inspection even if that specific child process restarts inside the Pod.

---

## Common Pitfalls & Troubleshooting Reference

| Symptom / Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `connect: Network is unreachable` dialing `127.0.0.1` | `lo` starts `DOWN` inside every freshly created namespace. | `sudo ip -n <name> link set dev lo up` |
| `ping 8.8.8.8` works, but `curl https://...` fails DNS on Ubuntu | Host `/etc/resolv.conf` points to `127.0.0.53` (`systemd-resolved` in root netns). | Create `/etc/netns/<name>/resolv.conf` with upstream DNS (`1.1.1.1` / VPC DNS). |
| `ping <veth-host-ip>` works, outbound internet hangs | Either `net.ipv4.ip_forward=0`, missing `MASQUERADE`, or Docker set `iptables FORWARD` policy to `DROP`. | Enable `ip_forward=1`, add `MASQUERADE`, and insert explicit `FORWARD ACCEPT` rules for `veth-host`. |
| `Cannot remove namespace file "/var/run/netns/X": Device or resource busy` | Another mount namespace or stuck process still holds `/var/run/netns/X` busy. | Check `sudo ip netns pids X`, stop lingering processes, or lazy-unmount (`sudo umount -l /var/run/netns/X && sudo rm -f /var/run/netns/X`). |
| Changing `sysctl net.ipv4.*` on the host has no effect inside namespace | `net.*` sysctls are cloned at namespace creation time and isolated afterward. | Set the sysctl **inside** the namespace: `sudo ip netns exec <name> sysctl -w net.ipv4.tcp_keepalive_time=60`. |
| `ip netns` disappears after reboot | `/var/run/netns` lives on in-memory `tmpfs`. | Provision persistent custom namespaces via a `systemd` oneshot unit (`Type=oneshot`, `RemainAfterExit=yes`). |

---

## Key Takeaways

- **`ip netns add <name>`** persists kernel network namespaces without running processes by bind-mounting `/proc/self/ns/net` onto `/var/run/netns/<name>`.
- Always bring **`lo` UP** immediately inside new namespaces, and configure **`/etc/netns/<name>/resolv.conf`** on hosts running `systemd-resolved` (`127.0.0.53`) so DNS works inside `ip netns exec`.
- Prefer **`ip -n <name>`** for fast `ip` queries in scripts, **`ip netns exec <name>`** for general commands (`curl`, `ss`, `tcpdump`, `sysctl`), and **`ip netns pids`** / **`identify`** to trace running processes.
- Use **`ip netns attach <name> <PID>`** to inspect routes, sockets, and live packets inside minimal/distroless Docker and Kubernetes containers using your host's tools—then detach safely with `ip netns delete <name>`.
