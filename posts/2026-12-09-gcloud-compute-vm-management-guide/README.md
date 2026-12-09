---
title: "Complete gcloud Compute Engine VM Guide: Create, SSH, Resize, Disks, Snapshots, and Networking"
description: "Master Google Cloud's gcloud compute CLI to manage every aspect of Compute Engine VMs—covering standard and Spot VM creation, IAP SSH tunneling, SCP file transfer, live vs. offline updates, disk resizing, snapshots, custom images, static IPs, and serial console debugging."
date: 2026-12-09
category: "Cloud & Storage"
tags:
  - Google Cloud Platform
  - GCP
  - Compute Engine
  - gcloud
  - Linux
  - Virtualization
  - Cloud
  - DevOps
draft: false
---

Clicking through the Google Cloud Console wizard is great when exploring a new machine series, but real-world cloud engineering happens in the terminal provisioning reproducible hosts, tunneling into private VMs without public IPs, resizing disks under live production load, taking pre-upgrade snapshots, and scripting clean lab teardowns.

Every single operation available on a **Google Cloud Compute Engine** virtual machine is exposed under **`gcloud compute`**. In this end-to-end reference guide, we cover every stage of the VM lifecycle from initial project/zone setup and hardened VM creation to **Identity-Aware Proxy (IAP) SSH**, **live vs. offline mutations**, **zero-downtime disk expansion**, **snapshots & golden images**, **static IPs & firewall tags**, and **serial port troubleshooting**.

> **Scaling Beyond Single VMs:** Once you are ready to turn a single VM blueprint into an autohealing, multi-zone fleet behind a global load balancer, pair this guide with [Deploying High-Availability Web Apps on GCP with Managed Instance Groups, Autoscaling, and Load Balancing](https://blog.mahinraza.online/posts/2026-11-30-gcp-mig-autoscaling-load-balancer-guide/).

![Managing Compute Engine VMs End-to-End With gcloud compute](./gcloud-compute-vm-lifecycle.svg)

---

## Quick Start: Production-Hardened VM in One Command

Before diving into individual subsystems, here is a complete, production-style `gcloud` snippet that creates a dedicated least-privilege Service Account and launches an Ubuntu 24.04 LTS VM with an SSD-backed `pd-balanced` boot disk, custom labels, network tags, Shielded VM integrity, and an automated bootstrap script:

```bash
export PROJECT_ID="your-gcp-project-id"
export REGION="asia-south1"
export ZONE="asia-south1-a"

gcloud config set project "$PROJECT_ID"
gcloud config set compute/region "$REGION"
gcloud config set compute/zone "$ZONE"

# 1. Create a dedicated Service Account (avoid the default Compute Engine SA!)
gcloud iam service-accounts create app-vm-sa \
  --display-name="App VM Service Account"

# 2. Launch the Compute Engine VM
gcloud compute instances create app-server-01 \
  --zone="$ZONE" \
  --machine-type="e2-standard-2" \
  --image-family="ubuntu-2404-lts-amd64" \
  --image-project="ubuntu-os-cloud" \
  --boot-disk-size="30GB" \
  --boot-disk-type="pd-balanced" \
  --service-account="app-vm-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
  --scopes="https://www.googleapis.com/auth/cloud-platform" \
  --tags="http-server,ssh-iap" \
  --labels="env=prod,team=platform" \
  --shielded-secure-boot \
  --metadata=startup-script='#!/bin/bash
    apt-get update -y && apt-get install -y nginx
    systemctl enable --now nginx'
```

---

## 1. Environment Defaults & Resource Discovery

Setting default `compute/region` and `compute/zone` properties in `gcloud config` saves you from typing `--zone` on every single command and discovery commands let you check available CPU shapes, disk types, and OS image families before provisioning:

```bash
# View active account, project, region, and zone defaults
gcloud config list

# List available regions and zones (filter to a specific geography)
gcloud compute zones list --filter="name:asia-south1*"

# List machine types in your zone (e.g., 2 to 4 vCPUs)
gcloud compute machine-types list \
  --zones="$ZONE" \
  --filter="guestCpus>=2 AND guestCpus<=4" \
  --format="table(name, guestCpus, memoryMb)"

# Discover official OS image families (Debian, Ubuntu, Rocky Linux, Container-Optimized OS)
gcloud compute images list \
  --project="debian-cloud" \
  --no-standard-images
gcloud compute images list \
  --filter="family ~ 'ubuntu-2404|debian-12|rocky-linux-9'" \
  --format="table(project, family, name)"
```

> **Always Use `--image-family` Instead of Hardcoded Image Timestamps:** Passing `--image-family="debian-12" --image-project="debian-cloud"` automatically resolves to the latest security-patched Debian 12 image without breaking scripts when older point images are deprecated.

---

## 2. Creating VMs (`instances create`) — Common Real-World Patterns

### 2.1 Custom vCPU & Memory Sizing
Don't pay for an `n2-standard-8` (`32 GB` RAM) if your workload needs `4 vCPUs` and `24 GB` RAM provision a custom shape directly:

```bash
gcloud compute instances create custom-worker-01 \
  --custom-vm-type="e2" \
  --custom-cpu=4 \
  --custom-memory="24GB" \
  --image-family="debian-12" \
  --image-project="debian-cloud"
```

### 2.2 Private-Only VM (Zero External IP)
In hardened production VPCs, launch VMs with `--no-address` so they have **no public IPv4 address** (pair with **Cloud NAT** for outbound OS updates and **IAP Tunneling** for SSH):

```bash
gcloud compute instances create private-db-01 \
  --machine-type="e2-medium" \
  --subnet="default" \
  --no-address \
  --image-family="debian-12" \
  --image-project="debian-cloud"
```

### 2.3 Cost-Optimized Spot VMs (60–91% Discount)
For stateless CI runners, batch workers, and dev labs, **Spot VMs** (the modern replacement for legacy `--preemptible` VMs) have no 24-hour max runtime limit and cut compute costs dramatically:

```bash
gcloud compute instances create spot-ci-runner \
  --machine-type="e2-standard-4" \
  --provisioning-model="SPOT" \
  --instance-termination-action="STOP" \
  --maintenance-policy="TERMINATE" \
  --image-family="debian-12" \
  --image-project="debian-cloud"
```

### 2.4 Startup Scripts From Local Files
When your bootstrap script grows beyond a few lines, store it in Git (`init.sh`) and pass `--metadata-from-file`:

```bash
gcloud compute instances create web-node-01 \
  --machine-type="e2-micro" \
  --image-family="debian-12" \
  --image-project="debian-cloud" \
  --metadata-from-file=startup-script=./init.sh
```

---

## 3. Listing, Filtering & Inspecting VMs

Combine `--filter` and `--format` to query inventory, extract IP addresses in shell scripts, or audit running workloads:

```bash
# List all VMs across all zones in the project
gcloud compute instances list

# Filter only RUNNING VMs carrying label env=prod, custom table columns
gcloud compute instances list \
  --filter="status=RUNNING AND labels.env=prod" \
  --format="table(name, zone.basename(), machineType.basename(), networkInterfaces[0].networkIP:label=INTERNAL_IP, networkInterfaces[0].accessConfigs[0].natIP:label=EXTERNAL_IP)"

# Extract ONLY the internal IP of a single VM for bash scripts
INTERNAL_IP=$(gcloud compute instances describe app-server-01 \
  --zone="$ZONE" \
  --format="get(networkInterfaces[0].networkIP)")
echo "$INTERNAL_IP"
```

---

## 4. VM Power States & Lifecycle Operations (Billing Impact!)

Understanding the difference between `stop`, `suspend`, `reset`, and `delete` prevents surprise bills and accidental IP changes:

| Command | Resulting State | vCPU & RAM Billed? | Disk Billed? | Guest RAM Preserved? | Ephemeral External IP Kept? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`stop`** | `TERMINATED` | **No (`$0`)** | Yes | No (clean OS shutdown) | **No** (released; new IP on `start`) |
| **`start`** | `RUNNING` | **Yes** | Yes | Fresh boot | Assigns new ephemeral IP *(static IP stays)* |
| **`suspend`** | `SUSPENDED` | **No** *(small suspend-state storage fee)* | Yes | **Yes!** (hibernates RAM to disk; max 60 days) | **No** (released unless static IP) |
| **`resume`** | `RUNNING` | **Yes** | Yes | Restores exact live processes | Assigns new ephemeral IP *(static IP stays)* |
| **`reset`** | `RUNNING` | **Yes** | Yes | No (hard power-cycle; skips clean shutdown!) | **Yes** (keeps ephemeral IP) |
| **`delete`** | Deleted | **No (`$0`)** | **Boot disk deleted** *(by default)* | Destroyed | Released |

```bash
# Graceful ACPI shutdown -> TERMINATED ($0 compute charges while stopped!)
gcloud compute instances stop app-server-01

# Boot a stopped VM
gcloud compute instances start app-server-01

# Hibernate live guest memory state to disk and resume later
gcloud compute instances suspend app-server-01
gcloud compute instances resume app-server-01

# Hard reset (equivalent to pressing physical reset button—use only if hung!)
gcloud compute instances reset app-server-01

# Enable deletion protection so accidental `delete` calls fail
gcloud compute instances update app-server-01 --deletion-protection

# Remove deletion protection and delete the VM (add --keep-disks=boot to preserve boot disk)
gcloud compute instances update app-server-01 --no-deletion-protection
gcloud compute instances delete app-server-01 --quiet
```

---

## 5. SSH, IAP Tunneling, Port Forwarding & File Transfer (`scp`)

`gcloud compute ssh` automatically generates an SSH keypair (`~/.ssh/google_compute_engine`), pushes your public key to instance/project metadata (or **OS Login**), and connects in one step:

```bash
# 1. Interactive SSH session (uses external IP if present)
gcloud compute ssh app-server-01

# 2. SSH into a PRIVATE VM (--no-address) securely via Identity-Aware Proxy (IAP)!
#    (Requires firewall rule allowing TCP :22 from IAP range 35.235.240.0/20)
gcloud compute ssh private-db-01 --tunnel-through-iap

# 3. Execute a non-interactive remote command and return output locally
gcloud compute ssh app-server-01 --command="uptime && df -h /"

# 4. Local SSH Port Forwarding (forward local localhost:8080 -> remote VM port 80 over IAP)
gcloud compute ssh private-db-01 \
  --tunnel-through-iap \
  -- -N -L 8080:localhost:80

# 5. Copy files and directories to/from a VM with gcloud compute scp
gcloud compute scp ./config.yaml app-server-01:~/config.yaml
gcloud compute scp --recurse ./dist app-server-01:/var/www/html/ --tunnel-through-iap
gcloud compute scp app-server-01:/var/log/syslog ./syslog.bak
```

---

## 6. Day-2 Changes: Live (`RUNNING`) vs. Offline (`TERMINATED`)

Just like local hypervisors, Compute Engine separates changes that apply **live with zero downtime** from virtual hardware changes that require **stopping the VM first**:

### 6.1 Live Updates (Works While `RUNNING`)

```bash
# Add, update, or remove billing/organization Labels
gcloud compute instances update app-server-01 \
  --update-labels="env=production,cost-center=core" \
  --remove-labels="team"

# Add or remove Firewall Network Tags on the fly
gcloud compute instances add-tags app-server-01 --tags="https-server,monitoring"
gcloud compute instances remove-tags app-server-01 --tags="http-server"

# Update custom instance Metadata (e.g., enable OS Login or update startup script)
gcloud compute instances add-metadata app-server-01 \
  --metadata="enable-oslogin=TRUE"
```

### 6.2 Offline Updates (Must `stop` VM First!)
Changing **vCPU/RAM (`set-machine-type`)** or swapping the attached **Service Account / OAuth Scopes (`set-service-account`)** requires the VM to be in the `TERMINATED` state:

```bash
# 1. Stop the VM
gcloud compute instances stop app-server-01

# 2. Vertically scale machine type (e.g., e2-standard-2 -> e2-standard-4)
gcloud compute instances set-machine-type app-server-01 \
  --machine-type="e2-standard-4"

# 3. Swap attached Service Account or scopes
gcloud compute instances set-service-account app-server-01 \
  --service-account="new-app-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
  --scopes="cloud-platform"

# 4. Boot back up
gcloud compute instances start app-server-01
```

---

## 7. Disks, Zero-Downtime Resizing, Snapshots & Golden Images

### 7.1 Create, Attach & Mount an Extra Persistent Disk (Live!)

```bash
# 1. Create a 100 GB SSD-backed balanced persistent disk in the same zone
gcloud compute disks create app-data-disk \
  --size="100GB" \
  --type="pd-balanced" \
  --zone="$ZONE"

# 2. Hot-attach the disk to the running VM with a predictable device-name
gcloud compute instances attach-disk app-server-01 \
  --disk="app-data-disk" \
  --device-name="data-disk"
```

Inside the VM (`gcloud compute ssh app-server-01`), format and mount using Google's stable `/dev/disk/by-id/google-<device-name>` symlink:

```bash
sudo mkfs.ext4 -m 0 -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/disk/by-id/google-data-disk
sudo mkdir -p /mnt/disks/data
sudo mount -o discard,defaults /dev/disk/by-id/google-data-disk /mnt/disks/data
```

### 7.2 Zero-Downtime Disk Expansion (`disks resize`)
Persistent Disks can be **grown online while the VM is running** *(note: disks can never be shrunk—only increased)*:

```bash
# Expand the boot or data disk from 100 GB -> 200 GB with zero VM downtime!
gcloud compute disks resize app-data-disk --size="200GB" --zone="$ZONE" --quiet

# Expand an ext4 filesystem live inside the running VM
gcloud compute ssh app-server-01 --command="sudo resize2fs /dev/disk/by-id/google-data-disk"
```
*(Boot disks with modern Ubuntu/Debian guest agents automatically run `growpart` + `resize2fs` on reboot—or you can run `sudo growpart /dev/sda 1 && sudo resize2fs /dev/sda1` immediately without rebooting!)*

### 7.3 Snapshots, Custom OS Images & Machine Images

```bash
# 1. Take an incremental, point-in-time Snapshot of a live disk
gcloud compute snapshots create app-data-snap-$(date +%Y%m%d) \
  --source-disk="app-data-disk" \
  --source-disk-zone="$ZONE" \
  --storage-location="$REGION"

# 2. Restore a brand-new disk from a Snapshot
gcloud compute disks create app-data-restored \
  --source-snapshot="app-data-snap-20261208" \
  --zone="$ZONE"

# 3. Bake a reusable Custom OS Image (stop VM first for clean root filesystem!)
gcloud compute instances stop app-server-01
gcloud compute images create golden-nginx-v1 \
  --source-disk="app-server-01" \
  --source-disk-zone="$ZONE" \
  --family="golden-nginx"

# 4. Or capture a full Machine Image (backs up boot disk + ALL extra disks + VM metadata/tags!)
gcloud compute machine-images create app-server-full-backup \
  --source-instance="app-server-01" \
  --source-instance-zone="$ZONE"
```

---

## 8. Networking: Static External IPs & Firewall Rules

### 8.1 Swap Ephemeral IP for a Reserved Static IP (or Remove External IP)

```bash
# 1. Reserve a regional static external IPv4 address
gcloud compute addresses create app-static-ip --region="$REGION"
STATIC_IP=$(gcloud compute addresses describe app-static-ip \
  --region="$REGION" --format="get(address)")

# 2. Inspect current access config name (usually "external-nat")
gcloud compute instances describe app-server-01 \
  --format="yaml(networkInterfaces[0].accessConfigs)"

# 3. Remove the ephemeral external IP (leave it deleted if you want a private-only VM!)
gcloud compute instances delete-access-config app-server-01 \
  --access-config-name="external-nat"

# 4. Attach the reserved static IP
gcloud compute instances add-access-config app-server-01 \
  --access-config-name="external-nat" \
  --address="$STATIC_IP"
```

### 8.2 Open Firewall Ports Safely (IAP SSH & HTTP)

```bash
# Allow IAP SSH tunneling (TCP :22 ONLY from Google's IAP proxy CIDR, not 0.0.0.0/0!)
gcloud compute firewall-rules create fw-allow-ssh-iap \
  --network="default" \
  --direction="INGRESS" \
  --action="ALLOW" \
  --rules="tcp:22" \
  --source-ranges="35.235.240.0/20" \
  --target-tags="ssh-iap"

# Allow HTTP :80 to VMs tagged http-server
gcloud compute firewall-rules create fw-allow-http \
  --network="default" \
  --direction="INGRESS" \
  --action="ALLOW" \
  --rules="tcp:80" \
  --source-ranges="0.0.0.0/0" \
  --target-tags="http-server"
```

---

## 9. Troubleshooting Unreachable VMs From the CLI

When a bad `/etc/fstab` edit, broken `sshd_config`, or failed startup script locks you out of SSH, you don't have to guess what happened:

```bash
# 1. Read live Linux kernel, systemd, and startup-script logs from Serial Port 1!
gcloud compute instances get-serial-port-output app-server-01 --port=1 | tail -n 80

# 2. Run automated SSH connectivity & IAM/firewall diagnostics
gcloud compute ssh app-server-01 --troubleshoot

# 3. Temporarily enable interactive serial console rescue (if allowed by Org Policy)
gcloud compute instances add-metadata app-server-01 \
  --metadata="serial-port-enable=TRUE"
gcloud compute connect-to-serial-port app-server-01
```

---

## Quick `gcloud compute` Cheat Sheet Summary

| Task | Command |
| :--- | :--- |
| **Create VM** | `gcloud compute instances create <vm> --machine-type=e2-medium` |
| **List running VMs** | `gcloud compute instances list --filter="status=RUNNING"` |
| **Stop / Start VM** | `gcloud compute instances stop <vm>` / `start <vm>` |
| **SSH via IAP (No Public IP)** | `gcloud compute ssh <vm> --tunnel-through-iap` |
| **Copy files (`scp`)** | `gcloud compute scp --recurse ./dir <vm>:~/dir` |
| **Resize CPU/RAM *(stopped)*** | `gcloud compute instances set-machine-type <vm> --machine-type=e2-standard-4` |
| **Grow disk *(live)*** | `gcloud compute disks resize <disk> --size=200GB` |
| **Snapshot disk** | `gcloud compute snapshots create <snap> --source-disk=<disk>` |
| **Read boot logs** | `gcloud compute instances get-serial-port-output <vm>` |
| **Delete VM** | `gcloud compute instances delete <vm> --quiet` |
