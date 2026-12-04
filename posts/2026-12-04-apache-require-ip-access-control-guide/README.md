---
title: "Apache IP Access Control with Require ip: Allowlists, Blocklists, Auth Rules, and Reverse Proxies"
description: "Practical guide to restricting Apache 2.4+ access by IPv4, IPv6, and CIDR subnets using mod_authz_host—covering Require ip allowlists, Require not blocklists, RequireAll and RequireAny authentication logic, mod_remoteip behind reverse proxies, and migrating from Apache 2.2."
date: 2026-12-04
category: "Security & Networking"
tags:
  - Apache
  - Security
  - Networking
  - Linux
  - Web Server
  - Access Control
  - Reverse Proxy
  - DevOps
draft: false
---

This guide covers everything you need to lock down Apache in production: building IP allowlists and blocklists, choosing safely between `<Directory>` and `<Location>`, combining IP rules with password authentication (`<RequireAll>` and `<RequireAny>`), preserving real client IPs behind load balancers or CDNs with **`mod_remoteip`**, serving custom `403 Forbidden` responses without double-error loops, and migrating cleanly from Apache 2.2.

---

## Prerequisites & Module Verification

IP-based access control relies on two core modules that ship enabled by default on Ubuntu, Debian, RHEL, Rocky Linux, and AlmaLinux:

- **`mod_authz_core`** — Provides the `Require` directive and boolean authorization containers (`<RequireAny>`, `<RequireAll>`, `<RequireNone>`).
- **`mod_authz_host`** — Provides the `ip`, `host`, and `local` authorization providers.

Verify both modules are active and note the service/path conventions for your distribution:

```bash
# Debian / Ubuntu
sudo apache2ctl -M | grep -E "authz_(core|host)"

# RHEL / Rocky Linux / AlmaLinux
sudo httpd -M | grep -E "authz_(core|host)"
```

```text
 authz_core_module (shared)
 authz_host_module (shared)
```

| Distribution Family | Main VirtualHost Config Path | Syntax Check | Zero-Downtime Reload |
| :--- | :--- | :--- | :--- |
| **Debian / Ubuntu** | `/etc/apache2/sites-available/*.conf` | `sudo apache2ctl configtest` | `sudo systemctl reload apache2` |
| **RHEL / Rocky / AlmaLinux** | `/etc/httpd/conf.d/*.conf` | `sudo httpd -t` | `sudo systemctl reload httpd` |

---

## Supported `Require` IP & Address Formats

`mod_authz_host` accepts single host addresses, CIDR prefixes, netmask pairs, IPv6 ranges, and a built-in loopback shorthand:

| Match Type | Example Directive | What It Matches |
| :--- | :--- | :--- |
| **Single IPv4** | `Require ip 203.0.113.10` | Exact IPv4 host `203.0.113.10/32` |
| **IPv4 CIDR Subnet** | `Require ip 192.168.1.0/24` | `192.168.1.0` through `192.168.1.255` |
| **IPv4 Netmask** | `Require ip 192.168.1.0/255.255.255.0` | Equivalent to `/24` *(prefer CIDR for readability)* |
| **Multiple Ranges Inline** | `Require ip 10.0.0.5 192.168.1.0/24` | Either `10.0.0.5` **or** `192.168.1.0/24` |
| **Single IPv6 / CIDR** | `Require ip 2001:db8::10 2001:db8:100::/48` | Exact IPv6 host or `/48` IPv6 prefix |
| **Local Machine Only** | `Require local` | `127.0.0.0/8`, `::1`, or requests originating from the server's own IP |

> **Prefer `Require ip` Over `Require host`:** While `mod_authz_host` also supports domain matching (`Require host corp.example.com`), Apache must perform a **forward + reverse DNS lookup** on every uncached request to prevent PTR spoofing. Always use `Require ip` in latency-sensitive production paths.

---

## Basic IP Allowlist (Restricting an Entire VirtualHost)

To lock down an entire VirtualHost—such as an internal admin portal or staging site—list your allowed IPs and subnets inside `<Directory>` or `<Location />`:

```conf
# /etc/apache2/sites-available/admin.conf

<VirtualHost *:80>
    ServerName admin.example.com
    DocumentRoot /var/www/admin

    <Directory /var/www/admin>
        # Corporate LAN subnet
        Require ip 192.168.1.0/24

        # Dedicated admin workstation
        Require ip 10.0.0.5

        # WireGuard / OpenVPN exit node (IPv4 + IPv6)
        Require ip 203.0.113.10 2001:db8:85a3::10
    </Directory>
</VirtualHost>
```

### How Default Evaluation Works (`OR` Logic + Default Deny)

1. **Implicit `<RequireAny>`:** When you place multiple `Require ip` lines inside a directory or location block without an outer container, Apache evaluates them with **`OR` logic**—the first matching rule grants access.
2. **Automatic Default Deny:** Unlike legacy Apache 2.2, you do **not** write `Deny from all` first. As soon as you specify one or more positive `Require ip` rules, every non-matching client is automatically rejected with **`403 Forbidden`**.

---

## Restricting Specific Directories vs. URL Paths

Most production sites serve public pages alongside restricted subpaths (such as `/admin`, `/server-status`, or partner webhook endpoints):

```conf
<VirtualHost *:80>
    ServerName example.com
    DocumentRoot /var/www/html

    # 1. Public access to the main site
    <Directory /var/www/html>
        Require all granted
    </Directory>

    # 2. Restrict filesystem-backed /admin directory to private RFC 1918 networks
    <Directory /var/www/html/admin>
        Require ip 10.0.0.0/8
        Require ip 192.168.0.0/16
    </Directory>

    # 3. Restrict partner webhook URI (e.g., reverse-proxied or FastCGI route)
    <Location /api/keys>
        Require ip 203.0.113.0/24
    </Location>

    # 4. Restrict Apache metrics exclusively to local monitoring agents
    <Location /server-status>
        SetHandler server-status
        Require local
    </Location>
</VirtualHost>
```

### `<Directory>` vs. `<Location>`: Which Should You Use?

Choosing the wrong scoping block is one of the most common Apache security mistakes:

| Directive Block | Matches Against | Best Used For |
| :--- | :--- | :--- |
| **`<Directory /path/on/disk>`** | **Filesystem path** after symlink/alias resolution | Static files, PHP directories, uploaded assets—protects files even if multiple URLs (`Alias`) point to the same folder |
| **`<Location /url/path>`** | **Request URI** (never touches disk) | Reverse-proxied apps (`ProxyPass`), WSGI/FastCGI endpoints, built-in handlers (`server-status`, `server-info`) |

> **Critical Merge-Order Gotcha:** Apache evaluates `<Directory>` blocks **before** `<Location>` blocks, and later matches override earlier ones! Never put `<Location /> Require all granted </Location>` in a VirtualHost where you also restrict `/var/www/html/admin` via `<Directory>`—the `<Location />` rule runs last and silently re-opens `/admin` to the entire internet. Put your baseline `Require all granted` inside `<Directory /var/www/html>` instead.

### Using `Require ip` Inside `.htaccess`

Whenever you have root access, place `Require` rules inside your `<VirtualHost>` configuration for better performance and centralized auditing. If you are on shared hosting or need per-folder overrides via `/var/www/html/admin/.htaccess`, ensure the parent `<Directory>` allows **`AuthConfig`** overrides (in Apache 2.4, `Require` belongs to `AuthConfig`, not `Limit`):

```conf
# Inside VirtualHost config:
<Directory /var/www/html/admin>
    AllowOverride AuthConfig
</Directory>
```

```conf
# Inside /var/www/html/admin/.htaccess:
Require ip 192.168.1.0/24 203.0.113.10
```

---

## Combining IP Restrictions and Password Authentication

Because `mod_authz_host` plugs into the exact same authorization pipeline as HTTP Basic/Digest authentication, OIDC, and LDAP, you can combine network identity and user credentials cleanly using **`<RequireAll>`** and **`<RequireAny>`**.

First, create a password file **outside** `DocumentRoot` (install `apache2-utils` on Debian/Ubuntu or `httpd-tools` on RHEL):

```bash
sudo htpasswd -c /etc/apache2/.htpasswd opsadmin
sudo chown root:www-data /etc/apache2/.htpasswd
sudo chmod 0640 /etc/apache2/.htpasswd
```

### Pattern A: Require Both Allowed IP AND Password (`<RequireAll>`)

Use `<RequireAll>` (`AND` logic) for high-sensitivity endpoints where a user must connect from a corporate VPN subnet **and** authenticate with valid credentials:

```conf
<Directory /var/www/html/secure>
    AuthType Basic
    AuthName "Restricted Operations Console"
    AuthUserFile /etc/apache2/.htpasswd

    # Visitor MUST satisfy EVERY rule inside <RequireAll>
    <RequireAll>
        Require ip 10.0.0.0/8 203.0.113.10
        Require valid-user
    </RequireAll>
</Directory>
```

### Pattern B: Trusted Network Bypass OR Password Prompt (`<RequireAny>`)

Use `<RequireAny>` (`OR` logic—replacing Apache 2.2's `Satisfy Any`) so engineers on the office LAN/VPN enter seamlessly without a password prompt, while external visitors must log in:

```conf
<Directory /var/www/html/protected>
    AuthType Basic
    AuthName "Staging Preview"
    AuthUserFile /etc/apache2/.htpasswd

    # Visitor is allowed if EITHER IP matches OR credentials succeed
    <RequireAny>
        Require ip 192.168.1.0/24
        Require valid-user
    </RequireAny>
</Directory>
```

---

## Blocking Specific IPs and Subnets (`Require not ip`)

When a public site needs to stay open to everyone *except* abusive crawlers or a known bad subnet, wrap `Require all granted` and `Require not ip` inside **`<RequireAll>`**:

```conf
<Directory /var/www/html>
    # Allow everyone EXCEPT explicitly blocked IPs and subnets
    <RequireAll>
        Require all granted

        # Block abusive scraper CIDR
        Require not ip 198.51.100.0/24

        # Block individual offending hosts
        Require not ip 203.0.113.99 2001:db8:bad::1
    </RequireAll>
</Directory>
```

### Why `<RequireAll>` Is Mandatory for `Require not`

Negated directives (`Require not ...`) can only **veto** access—they can never grant access on their own. If you drop `Require not ip 203.0.113.99` directly into `<Directory>` without `<RequireAll>`, Apache places it inside the default `<RequireAny>` container and fails configuration checks with:

```text
AH01629: Authz core: negative Require directive has no effect in <RequireAny>
```

Always pair `Require not ip` with a positive baseline (`Require all granted` or a broader subnet like `Require ip 10.0.0.0/8` when carving out a single excluded host from an internal range) inside `<RequireAll>`.

> **When to Block at the Firewall Instead:** Apache evaluates `Require not ip` at Layer 7 *after* completing the TCP 3-way handshake and TLS negotiation. For high-volume volumetric scans or DDoS floods, drop packets earlier at Layer 3/4 with `nftables` / `ufw` or your upstream CDN WAF.

---

## Working Behind Reverse Proxies, Load Balancers & CDNs (`mod_remoteip`)

If Apache sits behind **NGINX**, **HAProxy**, an **AWS Application Load Balancer (ALB)**, a **GCP Load Balancer**, or **Cloudflare**, every incoming TCP connection originates from the proxy's IP address—not the end user's browser. Without **`mod_remoteip`**:

- `Require ip 203.0.113.10` **blocks legitimate admins** because Apache sees the load balancer's private IP (e.g., `10.0.1.15`).
- Worse, allowlisting the proxy subnet (`Require ip 10.0.1.0/24`) **grants access to the entire internet** routed through that load balancer!

### Step 1: Enable `mod_remoteip` and Trust Only Your Proxies

Enable the module on Debian/Ubuntu (`mod_remoteip` is typically compiled in by default on RHEL/Rocky):

```bash
sudo a2enmod remoteip
```

Create `/etc/apache2/conf-available/remoteip.conf` (and enable it with `sudo a2enconf remoteip`):

```conf
# Header injected by your reverse proxy / load balancer
# (Use CF-Connecting-IP when directly behind Cloudflare)
RemoteIPHeader X-Forwarded-For

# ONLY trust X-Forwarded-For when the TCP connection comes from YOUR proxy IPs!
RemoteIPInternalProxy 127.0.0.1 ::1
RemoteIPInternalProxy 10.0.1.0/24
```

- **`RemoteIPInternalProxy`:** Trusts internal load balancers (HAProxy, NGINX, AWS/GCP VPC proxies) to report *any* client IP—including internal RFC 1918 client addresses.
- **`RemoteIPTrustedProxy`:** Use this for external CDNs (like Cloudflare IP ranges); it honors public client IPs in the header while refusing to let an external proxy claim a private `10.x` / `192.168.x` intranet IP.

> **Security Warning — Never Omit `RemoteIPInternalProxy` / `RemoteIPTrustedProxy`:** Only trusted proxy peers can rewrite Apache's perceived client IP. Never trust arbitrary upstream hops, or an attacker could send `curl -H "X-Forwarded-For: 10.0.0.5"` to spoof your allowlist.

### Step 2: Log the Resolved Client IP (`%a` Instead of `%h`)

Once `mod_remoteip` is active, `Require ip` automatically evaluates the real client IP—but Apache's default `combined` `LogFormat` still logs `%h` (the proxy's TCP socket IP) unless you switch `%h` to **`%a`**:

```conf
LogFormat "%a %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
```

---

## Returning Custom `403 Forbidden` Error Responses

For APIs or internal tools, a clear text or JSON `403` message is much easier to diagnose than Apache's default HTML page:

```conf
<VirtualHost *:80>
    ServerName restricted.example.com
    DocumentRoot /var/www/restricted

    ErrorDocument 403 "Access restricted to authorized networks only."

    <Directory /var/www/restricted>
        Require ip 192.168.0.0/16
    </Directory>
</VirtualHost>
```

### Avoiding the Custom HTML `ErrorDocument` Double-403 Trap

If you point `ErrorDocument 403` at a styled HTML file inside the same restricted VirtualHost (for example, `ErrorDocument 403 /errors/403.html`), blocked visitors will also be denied access to `/errors/403.html`—producing Apache's infamous *"Additionally, a 403 Forbidden error was encountered while trying to use an ErrorDocument"* message.

Explicitly exempt the error asset path so denied clients can render it:

```conf
<VirtualHost *:80>
    ServerName admin.example.com
    DocumentRoot /var/www/admin

    ErrorDocument 403 /errors/403.html

    <Directory /var/www/admin>
        Require ip 10.0.0.0/8
    </Directory>

    # Allow blocked visitors to load the 403 page itself
    <Location /errors/403.html>
        Require all granted
    </Location>
</VirtualHost>
```

---

## Migrating from Legacy Apache 2.2 Syntax

In Apache 2.2, access rules relied on `Order`, `Allow`, `Deny`, and `Satisfy`. While Apache 2.4 provides `mod_access_compat` as a temporary bridge, **mixing old `Allow`/`Deny` directives and modern `Require` directives in the same VirtualHost causes confusing precedence bugs** where legacy rules can override new ones.

Translate all legacy blocks using this mapping and disable `access_compat` once finished (`sudo a2dismod access_compat`):

| Access Goal | Legacy Apache 2.2 *(Deprecated)* | Modern Apache 2.4+ *(Recommended)* |
| :--- | :--- | :--- |
| **Allow all traffic** | `Order allow,deny` + `Allow from all` | `Require all granted` |
| **Deny all traffic** | `Order deny,allow` + `Deny from all` | `Require all denied` |
| **Allowlist a subnet only** | `Order deny,allow` + `Deny from all` + `Allow from 192.168.1.0/24` | `Require ip 192.168.1.0/24` |
| **Allow all except one IP** | `Order allow,deny` + `Allow from all` + `Deny from 203.0.113.99` | `Require all granted` + `Require not ip 203.0.113.99` *(inside `<RequireAll>`)* |
| **IP OR Password** | `Satisfy Any` *(with `Allow` + `Require valid-user`)* | Wrap rules inside `<RequireAny> ... </RequireAny>` |
| **IP AND Password** | `Satisfy All` *(with `Allow` + `Require valid-user`)* | Wrap rules inside `<RequireAll> ... </RequireAll>` |

```diff
- Order deny,allow
- Deny from all
- Allow from 192.168.1.0/24
+ Require ip 192.168.1.0/24
```

---

## Validating, Reloading & Troubleshooting

Always validate your configuration syntax before reloading Apache so a typo never takes down active worker processes:

```bash
# 1. Validate configuration syntax (must print "Syntax OK")
sudo apache2ctl configtest

# 2. Gracefully reload Apache without dropping active connections
sudo systemctl reload apache2
```

### Testing Allowed and Blocked Requests

```bash
# Test from an allowed IPv4 client (expect HTTP/1.1 200 OK)
curl -i -4 http://admin.example.com/

# Test binding a secondary local IP that is NOT allowlisted (expect HTTP/1.1 403 Forbidden)
curl -i --interface 198.51.100.100 http://admin.example.com/

# Test mod_remoteip logic locally from 127.0.0.1 (trusted proxy)
curl -i -H "X-Forwarded-For: 203.0.113.10" -H "Host: admin.example.com" http://127.0.0.1/
curl -i -H "X-Forwarded-For: 198.51.100.99" -H "Host: admin.example.com" http://127.0.0.1/
```

### Inspecting Authorization Failures in `error.log`

When `mod_authz_core` rejects a client, Apache logs error code **`AH01630`**:

```bash
# Debian / Ubuntu
sudo tail -f /var/log/apache2/error.log | grep "AH01630"

# RHEL / Rocky / AlmaLinux
sudo tail -f /var/log/httpd/error_log | grep "AH01630"
```

```text
[Thu Dec 03 15:20:14.418201 2026] [authz_core:error] [pid 14820] [client 198.51.100.99:51422] AH01630: client denied by server configuration: /var/www/admin/
```

If nested `<RequireAll>` and `<RequireAny>` containers behave unexpectedly, temporarily crank up `authz_core` trace logging inside that `<VirtualHost>` to watch Apache evaluate every rule line by line (remember to revert to `LogLevel warn` afterward):

```conf
LogLevel warn authz_core:trace3
```

---

## Key Takeaways

- **`Require ip`** in Apache 2.4+ (`mod_authz_host`) cleanly replaces legacy `Order` / `Allow` / `Deny` rules for IPv4, IPv6, and CIDR subnets, denying unlisted clients automatically.
- Multiple `Require ip` directives default to **`OR` logic** (`<RequireAny>`). Use **`<RequireAll>`** whenever combining IP checks with `Require valid-user` (`AND` logic) or negating addresses with **`Require not ip`**.
- Protect disk-backed folders with **`<Directory>`**, virtual/proxied routes with **`<Location>`**, and never place a broad `<Location /> Require all granted` block in a VirtualHost that restricts subdirectories via `<Directory>`.
- Behind any load balancer, reverse proxy, or CDN, configure **`mod_remoteip`** with explicit `RemoteIPInternalProxy` / `RemoteIPTrustedProxy` ranges and switch `LogFormat` from `%h` to `%a` so `Require ip` and access logs evaluate the real client address.
