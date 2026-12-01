---
title: "Deploying High-Availability Web Apps on GCP with Managed Instance Groups, Autoscaling, and Load Balancing"
description: "A hands-on guide (with both Google Cloud Console UI and gcloud CLI steps) to deploying an auto-scaling web tier on GCP using Instance Templates, Regional Managed Instance Groups (MIGs), HTTP Health Checks, and a Global External Application Load Balancer."
date: 2026-11-30
category: "Cloud & Storage"
tags:
  - Google Cloud Platform
  - GCP
  - Compute Engine
  - Load Balancer
  - Autoscaling
  - High Availability
  - Cloud
  - DevOps
  - Instance Template
  - Managed Instance Group (MIG)
draft: false
---

Running a production web application on a single Compute Engine virtual machine leaves you with a single point of failure: if traffic spikes, if `nginx` crashes, or if an entire availability zone experiences maintenance, users hit downtime.

On **Google Cloud Platform (GCP)**, the standard pattern for stateless high-availability workloads combines three building blocks:

1. **Instance Template:** An immutable VM blueprint defining the machine type, OS image, network tags, and startup bootstrap script.
2. **Regional Managed Instance Group (MIG):** Spreads identical VMs across multiple zones, replaces unhealthy instances automatically (**autohealing**), and adds or removes VMs dynamically based on load (**autoscaling**).
3. **Global External Application Load Balancer (`EXTERNAL_MANAGED`):** Exposes a single Anycast public IP address at Google's global edge and routes healthy HTTP/HTTPS requests to the closest regional MIG backends.

In this hands-on guide, you can follow along using **either the Google Cloud Console (web UI) or the `gcloud` CLI**—both paths configure the exact same resources—and then verify multi-zone traffic routing, live CPU autoscaling, and self-healing from both your browser and terminal.

```mermaid
flowchart LR
  Clients["Browser & Shell Clients"] -->|"HTTP :80 (Global Anycast IP)"| FR["Global Forwarding Rule"]
  FR --> Proxy["Target HTTP Proxy"]
  Proxy --> URLMap["URL Map"]
  URLMap --> BS["Backend Service + Health Check (/healthz)"]

  subgraph Region["Regional MIG: web-mig (us-central1 · Min 2 / Max 6 VMs)"]
    VM1["Zone A: web-mig-xxxx (nginx)"]
    VM2["Zone B: web-mig-yyyy (nginx)"]
    VM3["Zone C: web-mig-zzzz (scale-out)"]
  end

  BS -->|"GFE / Probers (35.191.0.0/16, 130.211.0.0/22)"| Region
  Template["Instance Template (web-template-v1)"] -.->|"Immutable Blueprint"| Region
  Autoscaler["Autoscaler (Target 60% CPU)"] -.->|"Scale Out / Scale In"| Region
```

| Component | GCP Resource Name | Purpose |
| :--- | :--- | :--- |
| **Instance Template** | `web-template-v1` | Immutable Debian 12 blueprint (`e2-micro` + `nginx` startup script) |
| **Firewall Rule** | `fw-allow-health-check` | Allows Google Front Ends (GFEs) & health probers to reach TCP `:80` |
| **HTTP Health Check** | `http-basic-check` | Probes `/healthz` on port `80` for LB routing and MIG autohealing |
| **Regional MIG** | `web-mig` | Distributes `2–6` VMs across `us-central1` zones with 60% CPU autoscaling |
| **Application Load Balancer** | `web-http-forwarding-rule` | Envoy-based Global External HTTP Load Balancer (`EXTERNAL_MANAGED`) |

---

## Prerequisites & Environment Setup

Before creating resources, make sure you have:

- A **Google Cloud account** with active billing (all resources in this lab fit comfortably inside GCP Free Trial credits).
- A **GCP Project** created with the **Compute Engine API** enabled.
- IAM permissions on the project: `Compute Instance Admin (v1)`, `Compute Network Admin`, and `Compute Load Balancer Admin` (or `Editor` / `Owner` in a sandbox project).
- *(Optional for CLI path)* Either **Google Cloud Shell** (click the **`>_` Activate Cloud Shell** icon in the top-right bar of the Console) or the **[Google Cloud SDK (`gcloud` CLI)](https://cloud.google.com/sdk/docs/install)** installed locally.

#### Via Google Cloud Console

1. Open the **[Google Cloud Console](https://console.cloud.google.com/)**, click the **Project selector** dropdown in the top navigation bar, and select an existing project (or click **New Project** to create one).
2. In the left navigation menu (**`☰`**), go to **APIs & Services → Library**, search for **Compute Engine API**, and click **Enable** (or simply navigate to **Compute Engine → VM instances**, which enables it automatically—this takes ~1 minute on a brand-new project).

#### Via `gcloud` CLI

Export your project variables and enable the Compute Engine API:

```bash
export PROJECT_ID="your-gcp-project-id"
export REGION="us-central1"
export NETWORK="default"

gcloud config set project "$PROJECT_ID"
gcloud services enable compute.googleapis.com
```

---

## Step 1: Create the Instance Template, Firewall Rule, and Health Check

An **Instance Template** cannot be edited once created. This immutability is intentional: whenever you want to ship a new OS image or startup configuration later, you create `web-template-v2` and perform a zero-downtime rolling update across your MIG.

### 1.1 Prepare the VM Startup Script

When each VM boots inside the MIG, the startup script below installs `nginx` and `stress-ng` (which we will use later to trigger autoscaling), queries the **Compute Engine Metadata Server** (`metadata.google.internal`) for the VM's instance name, zone, and internal IP, and exposes three endpoints:

- **`/`** — A styled HTML status card for browser testing.
- **`/whoami`** — A single-line plain-text summary ideal for `curl` loops in the terminal.
- **`/healthz`** — A lightweight `200 OK` endpoint probed by Google Cloud health checks.

```bash
#!/usr/bin/env bash
set -euo pipefail

export DEBIAN_FRONTEND=noninteractive
apt-get update -y
apt-get install -y nginx stress-ng curl

INSTANCE_NAME=$(curl -s -H "Metadata-Flavor: Google" \
  http://metadata.google.internal/computeMetadata/v1/instance/name)
RAW_ZONE=$(curl -s -H "Metadata-Flavor: Google" \
  http://metadata.google.internal/computeMetadata/v1/instance/zone)
ZONE="${RAW_ZONE##*/}"
INTERNAL_IP=$(hostname -I | awk '{print $1}')

cat <<HTML > /var/www/html/index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>GCP MIG Backend — ${INSTANCE_NAME}</title>
  <style>
    body { font-family: system-ui, sans-serif; background: #0f172a; color: #f8fafc; display: grid; place-items: center; min-height: 90vh; margin: 0; }
    .card { background: #1e293b; border: 1px solid #334155; border-radius: 12px; padding: 2rem 2.5rem; max-width: 480px; box-shadow: 0 10px 25px rgba(0,0,0,.35); }
    h1 { margin-top: 0; font-size: 1.35rem; color: #2dd4bf; }
    .row { margin: .65rem 0; font-family: monospace; font-size: .95rem; }
    .label { color: #94a3b8; }
  </style>
</head>
<body>
  <div class="card">
    <h1>Served by GCP Managed Instance Group</h1>
    <div class="row"><span class="label">Instance:</span> ${INSTANCE_NAME}</div>
    <div class="row"><span class="label">Zone:</span>     ${ZONE}</div>
    <div class="row"><span class="label">IP:</span>       ${INTERNAL_IP}</div>
  </div>
</body>
</html>
HTML

cat << CONF > /etc/nginx/sites-available/default
server {
    listen 80 default_server;
    root /var/www/html;
    index index.html;

    location = /whoami {
        default_type text/plain;
        return 200 "instance=${INSTANCE_NAME} zone=${ZONE} internal_ip=${INTERNAL_IP}\n";
    }

    location = /healthz {
        access_log off;
        default_type text/plain;
        return 200 "ok\n";
    }
}
CONF

systemctl enable nginx
systemctl restart nginx
```

*(If you are using the `gcloud` CLI, save the block above to a local file named **`startup.sh`**.)*

### 1.2 Create the Instance Template

#### Via Google Cloud Console

1. Navigate to **Compute Engine → Instance templates** and click **Create instance template**.
2. Configure the core settings:
   - **Name:** `web-template-v1`
   - **Location:** Select **Regional** and choose **`us-central1` (Iowa)** *(or keep **Global** if you plan to reuse the template across regions)*.
   - **Machine configuration:** Series **`E2`**, Preset **`e2-micro`** (`2 shared vCPU`, `1 GB memory`).
   - **Boot disk:** Verify **Debian GNU/Linux 12 (bookworm)** is selected (click **Change** if another OS is shown).
3. Expand **Advanced options** at the bottom:
   - Expand **Networking**:
     - **Network tags:** Type **`allow-health-check`** and press `Enter`. *(Do **not** check the default "Allow HTTP traffic" box—that opens `0.0.0.0/0` to the entire internet; we will lock port `80` strictly to Google's load balancer proxies next.)*
     - Under **Network interfaces**, keep `default` network with an `Ephemeral` external IPv4 address so `apt-get` can reach Debian mirrors out of the box.
   - Expand **Management**:
     - Under **Automation → Startup script**, paste the entire `#!/usr/bin/env bash ...` startup script from **Step 1.1**.
4. Click **Create**.

#### Via `gcloud` CLI

Assuming you saved the script from Step 1.1 as `startup.sh`:

```bash
gcloud compute instance-templates create web-template-v1 \
  --machine-type=e2-micro \
  --network="$NETWORK" \
  --region="$REGION" \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --tags=allow-health-check \
  --metadata-from-file=startup-script=startup.sh
```

> **Production Hardening Tip (`--no-address` + Cloud NAT):** In hardened production VPCs, set **External IPv4 address** to **`None`** (`--no-address` in `gcloud`) so backend VMs have **zero public IPs**, and attach **Cloud Router + Cloud NAT** to the subnet for outbound package pulls—or pre-bake `nginx` into a golden custom image with Packer.

### 1.3 Create the GFE Firewall Rule & HTTP Health Check

External Application Load Balancers on GCP do not forward raw client packets directly from random internet IPs to your VMs. Instead, **Google Front End (GFE)** proxies terminate client connections and connect to your backends from two dedicated Google-owned CIDR blocks: **`130.211.0.0/22`** and **`35.191.0.0/16`**. GCP's centralized health check probers originate from these exact same ranges.

> **Watch Out:** Forgetting this firewall rule is the **#1 cause of `502 Server Error` (`UNHEALTHY` backends)** when setting up a GCP Load Balancer.

#### Via Google Cloud Console

**1. Create the Firewall Rule:**
1. Navigate to **VPC network → Firewall** and click **Create firewall rule**.
2. Fill in the rule settings:
   - **Name:** `fw-allow-health-check`
   - **Network:** `default`
   - **Direction of traffic:** `Ingress`
   - **Action on match:** `Allow`
   - **Targets:** `Specified target tags`
   - **Target tags:** `allow-health-check`
   - **Source filter:** `IPv4 ranges`
   - **Source IPv4 ranges:** `130.211.0.0/22, 35.191.0.0/16`
   - **Protocols and ports:** Select **Specified protocols and ports**, check **TCP**, and enter **`80`**.
3. Click **Create**.

**2. Create the HTTP Health Check:**
1. Navigate to **Compute Engine → Health checks** and click **Create health check**.
2. Fill in the probe parameters:
   - **Name:** `http-basic-check`
   - **Scope:** `Global`
   - **Protocol:** `HTTP`
   - **Port:** `80`
   - **Request path:** `/healthz`
   - **Health criteria:** Check interval = `10` seconds, Timeout = `5` seconds, Healthy threshold = `2` consecutive successes, Unhealthy threshold = `3` consecutive failures.
3. Click **Create**.

#### Via `gcloud` CLI

```bash
# 1. Allow GFE proxies and centralized health check probers to reach TCP :80
gcloud compute firewall-rules create fw-allow-health-check \
  --network="$NETWORK" \
  --action=allow \
  --direction=ingress \
  --source-ranges=130.211.0.0/22,35.191.0.0/16 \
  --target-tags=allow-health-check \
  --rules=tcp:80

# 2. Create a global HTTP health check probing /healthz on port 80
gcloud compute health-checks create http http-basic-check \
  --port=80 \
  --request-path=/healthz \
  --check-interval=10s \
  --timeout=5s \
  --healthy-threshold=2 \
  --unhealthy-threshold=3
```

---

## Step 2: Create the Managed Instance Group (MIG) & Configure Autoscaling

GCP offers two flavors of Managed Instance Groups:

- **Zonal MIG (`Single zone`):** Keeps all VMs in a single zone. Simpler for zone-pinned stateful dependencies, but vulnerable if that zone has an outage.
- **Regional MIG (`Multiple zones`):** Automatically spreads VMs evenly across **three zones** in the region (for example, `us-central1-a`, `us-central1-b`, and `us-central1-c`) and shifts capacity to surviving zones during an outage. Always prefer **Regional MIGs** for stateless web tiers.

Let's create `web-mig` with `2–6` instances, **autohealing** (`120s` initial delay so `apt-get` has time to finish on first boot without boot-looping), a **named port** (`http:80`) for our Load Balancer, and **60% CPU autoscaling** with scale-in protection.

#### Via Google Cloud Console

1. Navigate to **Compute Engine → Instance groups** and click **Create instance group**.
2. Keep **New managed instance group (stateless)** selected in the left pane and configure:
   - **Name:** `web-mig`
   - **Instance template:** Select `web-template-v1`.
   - **Location:** Select **Multiple zones** and choose Region **`us-central1`** (leave all 3 default zones selected, with **Target distribution shape = Even**).
3. Under **Autoscaling**:
   - **Autoscaling mode:** `On: add and remove instances to the group`
   - **Minimum number of instances:** `2`
   - **Maximum number of instances:** `6`
   - **Autoscaling signals:** Click the default signal (or **Add signal**), choose **CPU utilization**, set **Target CPU utilization** to **`60`** (`%`), and click **Done**.
   - **Initialization period** *(Cool-down period)*: Set to **`90`** seconds (ignores noisy boot-time CPU spikes).
   - **Scale-in controls:** Check **Enable scale-in controls**, set **Maximum allowed reduction** to **`1` instances** within a trailing **`5` minutes** (`300` seconds) window.
4. Under **Autohealing**:
   - **Health check:** Select **`http-basic-check (HTTP)`**.
   - **Initial delay:** Enter **`120`** seconds.
5. Expand **Advanced creation options** *(or **Instance lifecycle / Port mapping**)* → **Port name mapping** → click **Add port**:
   - **Port name:** `http`
   - **Port number:** `80`
   *(Tip: If you don't set the named port here, the Load Balancer wizard in Step 3 will also automatically add `http:80` when you attach `web-mig`.)*
6. Click **Create** and wait ~1–2 minutes until the green checkmark appears next to `web-mig`.

#### Via `gcloud` CLI

```bash
# 1. Create the Regional MIG with autohealing (120s boot grace period)
gcloud compute instance-groups managed create web-mig \
  --template=web-template-v1 \
  --size=2 \
  --region="$REGION" \
  --health-check=http-basic-check \
  --initial-delay=120

# 2. Register named port http:80 for Backend Service routing
gcloud compute instance-groups managed set-named-ports web-mig \
  --named-ports=http:80 \
  --region="$REGION"

# 3. Configure CPU-based autoscaling (2 min, 6 max, 60% target CPU, 90s cool-down)
gcloud compute instance-groups managed set-autoscaling web-mig \
  --region="$REGION" \
  --min-num-replicas=2 \
  --max-num-replicas=6 \
  --target-cpu-utilization=0.60 \
  --cool-down-period=90

# 4. Add scale-in control (remove at most 1 VM per 5-minute window)
gcloud compute instance-groups managed update-autoscaling web-mig \
  --region="$REGION" \
  --scale-in-control max-scaled-in-replicas=1,time-window=300
```

Verify that both initial VMs are `RUNNING` and `HEALTHY` across separate zones (in Console under **Compute Engine → Instance groups → `web-mig`**, or via CLI):

```bash
gcloud compute instance-groups managed list-instances web-mig --region="$REGION"
```

```text
NAME          ZONE           STATUS   HEALTH_STATE  ACTION  INSTANCE_TEMPLATE  VERSION_NAME  LAST_ERROR
web-mig-9k2p  us-central1-b  RUNNING  HEALTHY       NONE    web-template-v1                  
web-mig-x7m4  us-central1-c  RUNNING  HEALTHY       NONE    web-template-v1                  
```

---

## Step 3: Create the Global External Application Load Balancer

Unlike single-resource load balancers in some clouds, GCP splits its Envoy-based **Global External Application Load Balancer (`EXTERNAL_MANAGED`)** into five modular layers so a single Anycast IP can route different hostnames or URL paths (`/api/*`, `/static/*`) to completely different regional MIGs or Cloud Storage buckets:

1. **Global Static IP (`addresses`):** Public IPv4 Anycast entry point.
2. **Backend Service (`backend-services`):** Tracks backend MIG capacity, session affinity, Cloud CDN/Cloud Armor policies, and health checks.
3. **URL Map (`url-maps`):** Layer-7 host and path routing table (`/*` → `web-backend-service`).
4. **Target HTTP(S) Proxy (`target-http-proxies`):** Terminates client HTTP (or TLS with `target-https-proxies` + SSL certs) and consults the URL Map.
5. **Global Forwarding Rule (`forwarding-rules`):** Binds the public Anycast IP + port `80` to the Target Proxy.

In the **Google Cloud Console**, a single Load Balancer wizard creates all five components together; in the **`gcloud` CLI**, you create each layer explicitly.

#### Via Google Cloud Console

1. Navigate to **Network Services → Load balancing** and click **Create load balancer**.
2. Choose the load balancer type:
   - **Type of load balancer:** Select **Application Load Balancer (HTTP/HTTPS)** → click **Next**.
   - **Public facing or internal:** Select **Public facing (external)** → click **Next**.
   - **Global or single region deployment:** Select **Best for global workloads** *(Global external Application Load Balancer)* → click **Next**.
   - **Load balancer generation:** Keep **Global external Application Load Balancer** *(modern `EXTERNAL_MANAGED`, not Classic)* → click **Configure**.
3. Set **Load Balancer name** (this becomes the URL Map name): **`web-url-map`**.
4. Configure **Frontend configuration** (left tab):
   - **Name:** `web-http-forwarding-rule`
   - **Protocol:** `HTTP`
   - **IP version:** `IPv4`
   - **IP address:** Click the dropdown → **Create IP address** → Name it **`web-lb-ipv4`** → click **Reserve**.
   - **Port:** `80`
   - Click **Done**.
5. Configure **Backend configuration** (left tab):
   - Click the **Backend services & backend buckets** dropdown → **Create a backend service**.
   - **Name:** `web-backend-service`
   - **Backend type:** `Instance group`
   - **Protocol:** `HTTP`
   - **Named port:** `http`
   - Under **Backends → New backend**:
     - **Instance group:** Select **`web-mig (us-central1)`**.
     - **Port numbers:** Enter **`80`**.
     - **Balancing mode:** `Utilization`
     - **Maximum backend utilization:** `80` (`%`)
     - **Capacity:** `100` (`%`)
     - Click **Done** on the backend card.
   - **Cloud CDN:** **Uncheck** *Enable Cloud CDN* (keeping CDN off ensures every refresh hits a live VM so you can see zone round-robin clearly!).
   - **Health check:** Select **`http-basic-check (HTTP)`**.
   - *(Optional)* Under **Cloud Armor backend security policy**, select **`None`** for this lab (the Console sometimes pre-selects a default edge policy).
   - Click **Create** to save the backend service, then click **OK**.
6. Check **Routing rules** (left tab):
   - Keep **Simple host and path rule** selected—`All unmatched (default)` already points `*` hosts and `/*` paths to `web-backend-service`.
7. Click **Review and finalize**, verify Frontend + Backend + Routing summary, and click **Create**.

#### Via `gcloud` CLI

```bash
# 1. Reserve a static Global Anycast IPv4 address
gcloud compute addresses create web-lb-ipv4 \
  --ip-version=IPV4 \
  --global

export LB_IP=$(gcloud compute addresses describe web-lb-ipv4 \
  --global \
  --format="get(address)")
echo "Load Balancer Public IP: $LB_IP"

# 2. Create the global Backend Service (EXTERNAL_MANAGED) & attach web-mig
gcloud compute backend-services create web-backend-service \
  --load-balancing-scheme=EXTERNAL_MANAGED \
  --protocol=HTTP \
  --port-name=http \
  --health-checks=http-basic-check \
  --global

gcloud compute backend-services add-backend web-backend-service \
  --instance-group=web-mig \
  --instance-group-region="$REGION" \
  --balancing-mode=UTILIZATION \
  --max-utilization=0.80 \
  --capacity-scaler=1.0 \
  --global

# 3. Create the URL Map, Target HTTP Proxy, and Port 80 Global Forwarding Rule
gcloud compute url-maps create web-url-map \
  --default-service=web-backend-service \
  --global

gcloud compute target-http-proxies create web-http-proxy \
  --url-map=web-url-map \
  --global

gcloud compute forwarding-rules create web-http-forwarding-rule \
  --load-balancing-scheme=EXTERNAL_MANAGED \
  --network-tier=PREMIUM \
  --address=web-lb-ipv4 \
  --target-http-proxy=web-http-proxy \
  --global \
  --ports=80
```

> **Upgrading to HTTPS in Production:** Once you point a DNS `A` record (such as `app.example.com`) at your static IP, add a second HTTPS `:443` Frontend in the Load Balancer editor (or `target-https-proxies` in `gcloud`) using a free auto-renewing **Google-managed SSL certificate**!

### Wait for Backend Health & Edge Propagation

A brand-new Global Forwarding Rule typically takes **2 to 5 minutes** to propagate across Google's edge points of presence (PoPs) and finish initial health check probes:

- **In Console:** Go to **Network Services → Load balancing**, click **`web-url-map`**, copy the **Frontend IP:Port** address, and wait until **Backends → Healthy** shows **`2 of 2`** with a green checkmark.
- **In `gcloud` CLI:** Poll until every instance reports `healthState: HEALTHY`:
  ```bash
  gcloud compute backend-services get-health web-backend-service --global
  ```

---

## Step 4: Test Load Balancing, Autoscaling, and Autohealing

With `2 of 2` backends healthy, let's verify traffic distribution, dynamic scale-out, and self-healing.

### Test from Browser

1. Grab your Load Balancer IPv4 address from **Network Services → Load balancing → `web-url-map`** (or `echo "http://$LB_IP"` in your shell).
2. Open `http://<LB_IP>` in your browser. You will see the dark status card displaying the **Instance Name** (e.g., `web-mig-9k2p`), **Zone** (e.g., `us-central1-b`), and **Internal IP** of the VM that handled your request.
3. Perform several hard refreshes (**`Ctrl + Shift + R`** on Windows/Linux or **`Cmd + Shift + R`** on macOS) to bypass browser caching—watch the **Instance** and **Zone** fields alternate seamlessly across `us-central1` zones!
4. **Inspect Live Traffic Flow in Console:** Open **Network Services → Load balancing → `web-url-map` → Monitoring** tab to watch real-time client locations flowing through Google Front Ends into your regional `us-central1` MIG backends.

### Test from Shell

*(If you created the Load Balancer in the Console, export `LB_IP="<YOUR_FRONTEND_IP>"` in your terminal or Cloud Shell first.)*

#### 1. Verify Round-Robin Multi-Zone Distribution

Send 10 sequential requests to the `/whoami` endpoint:

```bash
export LB_IP="<YOUR_FRONTEND_IP>"
for i in {1..10}; do
  curl -s "http://${LB_IP}/whoami"
done
```

Sample output showing requests balanced cleanly across zones:

```text
instance=web-mig-9k2p zone=us-central1-b internal_ip=10.128.0.4
instance=web-mig-x7m4 zone=us-central1-c internal_ip=10.128.0.5
instance=web-mig-9k2p zone=us-central1-b internal_ip=10.128.0.4
instance=web-mig-x7m4 zone=us-central1-c internal_ip=10.128.0.5
...
```

#### 2. Trigger Live CPU Autoscaling

Let's push CPU utilization past our **60%** threshold and watch `web-mig` scale out automatically:

- **Option A — Trigger from Console Browser SSH:**
  1. Go to **Compute Engine → VM instances** and click the **SSH** button next to each `web-mig-*` VM to open a browser terminal.
  2. Run a 4-minute CPU load on the VM:
     ```bash
     stress-ng --cpu 2 --timeout 240s
     ```
  3. Open **Compute Engine → Instance groups → `web-mig`** (check both the **Overview / Instances** list and the **Monitoring** tab) to watch new VMs spin up automatically across `us-central1-a`, `us-central1-b`, and `us-central1-c`!

- **Option B — Trigger from `gcloud` CLI:**
  ```bash
  # Start a 240-second background CPU stress test across all current VMs in web-mig
  gcloud compute instance-groups managed list-instances web-mig \
    --region="$REGION" \
    --format="csv[no-heading](name,zone)" | while IFS=, read -r NAME ZONE; do
      echo "Starting CPU load on $NAME ($ZONE)..."
      gcloud compute ssh "$NAME" --zone="$ZONE" \
        --command="nohup stress-ng --cpu 2 --timeout 240s >/dev/null 2>&1 &"
  done

  # Watch web-mig scale out from 2 up toward 6 instances in real time
  watch -n 15 "gcloud compute instance-groups managed list-instances web-mig --region=$REGION"
  ```

Within **60–90 seconds**, average CPU crosses `60%` and new VMs transition from `CREATING` → `RUNNING`. Re-run the `curl` loop against `http://${LB_IP}/whoami` (or hard-refresh your browser) to see the newly provisioned VMs immediately join the Load Balancer rotation once `/healthz` passes!

After the 240-second `stress-ng` timer finishes, CPU drops back near `0%`, and our scale-in control gracefully removes at most `1` VM every 5 minutes until `web-mig` settles back at `2` instances.

#### 3. Verify Autohealing (Simulated Crash)

Want to see self-healing in action? Stop `nginx` on one VM (either via the Console **SSH** button or `gcloud compute ssh`) so `/healthz` starts failing:

```bash
sudo systemctl stop nginx
```

Within ~30 seconds (`3` failed checks × `10s` interval):

1. The Load Balancer stops routing traffic to the unhealthy VM (zero failed `curl` requests).
2. In **Compute Engine → Instance groups → `web-mig`**, that VM's **Current action** switches to **`Recreating`** (`RECREATING` in CLI), tearing down the broken VM and booting a fresh, healthy replacement from `web-template-v1`.

---

## Quick Troubleshooting Checklist

| Symptom | Root Cause | How to Fix |
| :--- | :--- | :--- |
| **`502 Server Error`** (`0 of 2 Healthy`) | Firewall blocks Google health probers, or `nginx` failed to install | Verify `fw-allow-health-check` allows `130.211.0.0/22, 35.191.0.0/16` to target tag `allow-health-check` on `tcp:80`, and inspect boot logs under **Compute Engine → VM instances → `<vm>` → Logs → Serial port 1**. |
| **`ERR_CONNECTION_REFUSED` right after Step 3** | GFE global forwarding rule hasn't finished edge propagation | Wait **3–5 minutes** after creating the Load Balancer and re-test `http://<LB_IP>`. |
| **VMs endlessly cycle `Running` → `Recreating`** | Autohealing initial delay is shorter than `startup.sh` runtime | Edit `web-mig` and raise **Autohealing → Initial delay** to `180`–`300` seconds (or bake `nginx` into a custom OS image). |
| **Browser keeps showing the exact same VM on refresh** | Browser HTTP keep-alive connection reuse or Cloud CDN enabled | Use hard refresh (`Ctrl+Shift+R`), test in a `curl` loop (which opens a fresh TCP connection per request), and confirm **Cloud CDN** is unchecked on `web-backend-service`. |

---

## Clean Up Resources

GCP enforces dependency ordering when deleting Load Balancer and MIG components (for example, you cannot delete an Instance Template while a MIG still references it, and unattached reserved static IPs incur small hourly charges if left behind).

#### Via Google Cloud Console

1. **Delete the Load Balancer & Backend Service:** Go to **Network Services → Load balancing**, check **`web-url-map`**, click **Delete**, check the boxes to also delete **`web-backend-service`** and **`http-basic-check`** *(Wait: keep `http-basic-check` unchecked for a moment if `web-mig` still uses it for autohealing, or delete `web-mig` right after!)*, and confirm **Delete**.
2. **Release the Global Static IP:** Go to **VPC network → IP addresses**, select **`web-lb-ipv4`**, and click **Release static address**.
3. **Delete the Regional MIG:** Go to **Compute Engine → Instance groups**, select **`web-mig`**, and click **Delete** (this terminates all managed VMs).
4. **Delete the Instance Template, Health Check & Firewall Rule:**
   - **Compute Engine → Instance templates** → delete **`web-template-v1`**.
   - **Compute Engine → Health checks** → delete **`http-basic-check`** (if not already deleted).
   - **VPC network → Firewall** → delete **`fw-allow-health-check`**.

#### Via `gcloud` CLI

```bash
# 1. Delete Load Balancer frontend & routing resources (top-down)
gcloud compute forwarding-rules delete web-http-forwarding-rule --global --quiet
gcloud compute target-http-proxies delete web-http-proxy --global --quiet
gcloud compute url-maps delete web-url-map --global --quiet
gcloud compute backend-services delete web-backend-service --global --quiet
gcloud compute addresses delete web-lb-ipv4 --global --quiet

# 2. Delete the Regional MIG, Instance Template, Health Check, and Firewall Rule
gcloud compute instance-groups managed delete web-mig --region="$REGION" --quiet
gcloud compute instance-templates delete web-template-v1 --quiet
gcloud compute health-checks delete http-basic-check --quiet
gcloud compute firewall-rules delete fw-allow-health-check --quiet

# 3. Remove local startup script (if created)
rm -f startup.sh
```

---

## Key Takeaways

1. **Instance Templates are immutable blueprints:** Package your OS image, tags, and startup script once; roll out updates safely by creating a new template version (`web-template-v2`) and triggering a MIG rolling update.
2. **Always prefer Regional MIGs (`Multiple zones`) for stateless web tiers:** A Regional MIG spreads capacity across three zones automatically and pairs health checks with an `Initial delay` to autoheal crashed VMs without boot-looping new ones.
3. **Never skip Google's GFE & Health Check CIDRs (`130.211.0.0/22`, `35.191.0.0/16`):** Locking ingress port `80` strictly to those two source ranges keeps VMs protected from direct internet access while keeping Load Balancer backends healthy.
4. **Combine CPU autoscaling with scale-in controls:** Scaling out fast handles traffic bursts, while gradual scale-in windows prevent premature capacity drops when traffic fluctuates.

---

## References & Further Reading

1. **[About Managed Instance Groups (MIGs) — Google Cloud Docs](https://cloud.google.com/compute/docs/instance-groups)** — Official architecture guide covering zonal vs. regional MIGs, autohealing, and rolling updates.
2. **[Autoscaling Groups of Instances — Google Cloud Docs](https://cloud.google.com/compute/docs/autoscaler)** — Reference for CPU, HTTP load balancing utilization, custom Cloud Monitoring metrics, and scale-in controls.
3. **[Set Up a Global External Application Load Balancer with VM Instance Group Backends](https://cloud.google.com/load-balancing/docs/https/ext-http-lb-simple)** — End-to-end Console and `gcloud` reference for `EXTERNAL_MANAGED` forwarding rules, target proxies, URL maps, and GFE firewall ranges.
