# 📬 Private Mail Server — Tor Hidden Service

> **Postfix + Dovecot + RainLoop** — a fully self-hosted, air-gapped private mail stack accessible exclusively via a Tor V3 Hidden Service.  
> No domain purchase. No port forwarding. No ISP restrictions. No clearnet exposure.

---

## Table of Contents

- [The Problem This Solves](#the-problem-this-solves)
- [Why Tor — Not Clearnet](#why-tor--not-clearnet)
- [Architecture Overview](#architecture-overview)
- [Component Stack](#component-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [1. System Preparation](#1-system-preparation)
  - [2. Install and Configure Postfix](#2-install-and-configure-postfix)
  - [3. Install and Configure Dovecot](#3-install-and-configure-dovecot)
  - [4. Configure Virtual Mailboxes and Aliases](#4-configure-virtual-mailboxes-and-aliases)
  - [5. Generate Self-Signed TLS Certificate](#5-generate-self-signed-tls-certificate)
  - [6. Install and Configure Nginx](#6-install-and-configure-nginx)
  - [7. Deploy RainLoop Webmail](#7-deploy-rainloop-webmail)
  - [8. Install ClamAV for Virus Scanning](#8-install-clamav-for-virus-scanning)
  - [9. Configure Fail2Ban](#9-configure-fail2ban)
  - [10. Configure Tor Hidden Service](#10-configure-tor-hidden-service)
  - [11. Start and Verify All Services](#11-start-and-verify-all-services)
- [Testing End-to-End Delivery](#testing-end-to-end-delivery)
- [Connecting with NeoMutt over Tor](#connecting-with-neomutt-over-tor)
- [Security Hardening Summary](#security-hardening-summary)
- [Maintenance](#maintenance)
- [Clearnet Alternative — Why We Didn't Use It](#clearnet-alternative--why-we-didnt-use-it)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## The Problem This Solves

Running a private mail server sounds straightforward — until you hit the real-world walls:

- **No public IP at home** — most residential ISPs assign dynamic IPs and block ports 25, 465, 587, and 993 outright.
- **Port forwarding not always possible** — some ISPs use CGNAT (Carrier-Grade NAT), meaning your router isn't even the first hop; you can't forward a port that doesn't reach you.
- **Domain registration costs money and leaks identity** — WHOIS records, DNS registrars, and email headers all expose your real-world identity if you're not careful.
- **VPS hosting adds cost and a third-party trust requirement** — you're renting infrastructure you don't control.

This project solves all of the above by routing the entire mail stack through a **Tor V3 Hidden Service**. No domain. No static IP. No port forwarding. No VPS required. The server runs on any machine — including a home Raspberry Pi behind a double-NAT ISP — and is reachable via a `.onion` address from anywhere in the world over Tor.

---

## Why Tor — Not Clearnet

### Clearnet approach (what most guides teach)

To run a public mail server on the clearnet, you need:

| Requirement | Why it's needed | Problem for home users |
|---|---|---|
| A registered domain (e.g. `mail.example.com`) | MX records, SPF, DKIM require a real domain | Costs money; WHOIS leaks identity |
| A static public IP | DNS A records must point somewhere stable | Residential ISPs typically assign dynamic IPs |
| Ports 25, 587, 993 open | SMTP and IMAP require these ports inbound | Most ISPs **block port 25** on residential lines to prevent spam abuse |
| Port forwarding on your router | Traffic must reach your machine | Impossible with CGNAT — your router is behind another NAT you don't control |
| Reverse DNS (PTR record) | Other mail servers reject connections without it | Only your ISP can set this — they usually won't for residential accounts |
| Valid TLS certificate | Required for STARTTLS and SMTPS | Let's Encrypt works, but requires a real domain and public HTTP challenge |
| VPS hosting (if not home) | Avoids all ISP restrictions | Monthly cost; you trust the VPS provider with your data |

Even if you clear every hurdle above, your outgoing mail will likely land in spam because your IP has no sending reputation.

### Tor approach (what this project does)

| Requirement | Tor solution |
|---|---|
| Domain | Not needed — `.onion` address is self-authenticating |
| Static public IP | Not needed — Tor hides your IP entirely |
| Open ports | Not needed — Tor creates an outbound circuit |
| Port forwarding | Not needed — hidden service handles ingress |
| PTR / reverse DNS | Not needed — no external DNS involved |
| TLS certificate | Self-signed OpenSSL cert works — traffic is already encrypted by Tor |
| Sending reputation | Internal-only delivery — no external SMTP needed |

**The trade-off:** This mail server is internal-only. It cannot send or receive email to/from Gmail, Outlook, or any clearnet address. It is designed as a **private, air-gapped communication environment** — ideal for a team, personal use, or any scenario where all participants use Tor and know the `.onion` address.

> This is not a limitation of the implementation — it is a deliberate architectural choice for maximum privacy and zero infrastructure cost.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│  Client side (any machine with Tor)                             │
│                                                                 │
│  NeoMutt / RainLoop / Thunderbird                               │
│  IMAP  → SOCKS5 :9050 → Tor circuit → <onion>:993              │
│  SMTP  → SOCKS5 :9050 → Tor circuit → <onion>:587              │
│  HTTPS → SOCKS5 :9050 → Tor circuit → <onion>:443              │
└───────────────────────────┬─────────────────────────────────────┘
                            │  (3-hop encrypted Tor circuit)
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  Tor Hidden Service  (server side)                              │
│  .onion :25  → 127.0.0.1:25   (SMTP internal)                  │
│  .onion :587 → 127.0.0.1:587  (SMTP submission)                │
│  .onion :993 → 127.0.0.1:993  (IMAPS)                          │
│  .onion :443 → 127.0.0.1:443  (HTTPS webmail via Nginx)        │
└───────────────┬────────────────────────────────────────────────-┘
                │
        ┌───────▼────────────────────────────────────────┐
        │  Nginx (127.0.0.1:443)                         │
        │  Self-signed TLS cert  ·  reverse proxy        │
        │  → RainLoop webmail (/var/www/rainloop)        │
        └───────────────────────────────────────────────-┘
                │
        ┌───────▼────────────────────────────────────────┐
        │  Postfix  (127.0.0.1:25 / :587)               │
        │  Virtual mailboxes  ·  aliases                 │
        │  Internal routing only  ·  ClamAV milter       │
        └───────────────────────────────────────────────-┘
                │
        ┌───────▼────────────────────────────────────────┐
        │  Dovecot  (127.0.0.1:993)                      │
        │  IMAPS  ·  virtual users  ·  Maildir           │
        │  SASL auth → Postfix                           │
        └───────────────────────────────────────────────-┘
                │
        ┌───────▼────────────────────────────────────────┐
        │  ClamAV  ·  Fail2Ban                           │
        │  On-arrival virus scan  ·  brute-force jail    │
        └───────────────────────────────────────────────-┘
```
## Architecture Diagram

### Network Overview
<p align="center">
  <img src="documents/mail_tor_network_overview.svg" alt="Mail Server Tor Network Overview">
</p>

### Server Internals
<p align="center">
  <img src="documents/mail_server_internals.svg" alt="Mail Server Internals">
</p>
---

## Component Stack

| Component | Role | Version |
|---|---|---|
| **Postfix** | MTA — sends and receives mail (internal) | 3.6+ |
| **Dovecot** | IMAP server — stores and serves mailboxes | 2.3+ |
| **RainLoop** | Web-based mail client | Latest |
| **Nginx** | HTTPS reverse proxy for RainLoop | 1.18+ |
| **OpenSSL** | Self-signed TLS certificate | 3.x |
| **ClamAV** | On-arrival antivirus milter | 1.0+ |
| **Fail2Ban** | Brute-force and login-abuse mitigation | 1.0+ |
| **Tor** | V3 Hidden Service transport | 0.4.7+ |
| **NeoMutt** | CLI mail client for direct IMAP/SMTP testing | 20220429+ |

---

## Prerequisites

- Ubuntu 22.04 LTS (or Debian 12)
- Any machine — home server, Raspberry Pi, or VPS
- Root or sudo access
- No open ports, no domain, no static IP required

---

## Installation

### 1. System Preparation

Update the system and install base packages:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget gnupg apt-transport-https \
    software-properties-common build-essential \
    openssl ca-certificates
```

Set the system hostname. This hostname is internal only — it does not need to be a real domain:

```bash
sudo hostnamectl set-hostname mail.internal
echo "127.0.0.1  mail.internal" | sudo tee -a /etc/hosts
```

---

### 2. Install and Configure Postfix

Install Postfix:

```bash
sudo apt install -y postfix
# When prompted:
#   Mail configuration type: Internet Site
#   System mail name:        mail.internal
```

Edit the main Postfix configuration:

```bash
sudo nano /etc/postfix/main.cf
```

Replace the contents with the following hardened internal-only configuration:

```ini
# ── Identity ──────────────────────────────────────────────────────────
myhostname = mail.internal
mydomain = internal
myorigin = $mydomain

# ── Listen on localhost only ──────────────────────────────────────────
inet_interfaces = loopback-only
inet_protocols = ipv4

# ── Local delivery disabled — virtual mailboxes only ─────────────────
mydestination =
local_transport = error:local delivery disabled

# ── Virtual mailbox configuration ────────────────────────────────────
virtual_mailbox_domains = internal
virtual_mailbox_base = /var/mail/vhosts
virtual_mailbox_maps = hash:/etc/postfix/vmailbox
virtual_alias_maps = hash:/etc/postfix/virtual
virtual_minimum_uid = 100
virtual_uid_maps = static:5000
virtual_gid_maps = static:5000

# ── SASL authentication (Dovecot) ────────────────────────────────────
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_recipient_restrictions =
    permit_sasl_authenticated,
    reject_unauth_destination

# ── TLS ──────────────────────────────────────────────────────────────
smtpd_tls_cert_file = /etc/ssl/mail/mail.crt
smtpd_tls_key_file  = /etc/ssl/mail/mail.key
smtpd_tls_security_level = may
smtp_tls_security_level = may

# ── ClamAV milter ────────────────────────────────────────────────────
smtpd_milters = unix:/var/spool/postfix/clamav/clamav.sock
non_smtpd_milters = $smtpd_milters
milter_default_action = accept

# ── Disable open relay ────────────────────────────────────────────────
smtpd_relay_restrictions = permit_mynetworks, permit_sasl_authenticated, reject_unauth_destination
mynetworks = 127.0.0.0/8
```

Edit the master process configuration to enable the submission port:

```bash
sudo nano /etc/postfix/master.cf
```

Uncomment or add the submission block:

```
submission inet n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_client_restrictions=permit_sasl_authenticated,reject
  -o milter_macro_daemon_name=ORIGINATING
```

---

### 3. Install and Configure Dovecot

Install Dovecot with IMAP and SASL support:

```bash
sudo apt install -y dovecot-core dovecot-imapd dovecot-lmtpd
```

**Configure listeners** — bind to localhost only:

```bash
sudo nano /etc/dovecot/dovecot.conf
```

```
protocols = imap lmtp
listen = 127.0.0.1
```

**Configure mail location** (Maildir format):

```bash
sudo nano /etc/dovecot/conf.d/10-mail.conf
```

```
mail_location = maildir:/var/mail/vhosts/%d/%n
mail_privileged_group = mail
```

**Configure authentication** — virtual users via passwd-file:

```bash
sudo nano /etc/dovecot/conf.d/10-auth.conf
```

```
disable_plaintext_auth = yes
auth_mechanisms = plain login

!include auth-passwdfile.conf.ext
```

Create the passwd-file authentication backend:

```bash
sudo nano /etc/dovecot/conf.d/auth-passwdfile.conf.ext
```

```
passdb {
  driver = passwd-file
  args = scheme=SHA512-CRYPT username_format=%u /etc/dovecot/users
}

userdb {
  driver = static
  args = uid=5000 gid=5000 home=/var/mail/vhosts/%d/%n
}
```

**Configure SASL socket** for Postfix:

```bash
sudo nano /etc/dovecot/conf.d/10-master.conf
```

Find the `service auth` block and configure it:

```
service auth {
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }
}
```

**Configure IMAPS** (TLS):

```bash
sudo nano /etc/dovecot/conf.d/10-ssl.conf
```

```
ssl = required
ssl_cert = </etc/ssl/mail/mail.crt
ssl_key  = </etc/ssl/mail/mail.key
ssl_min_protocol = TLSv1.2
ssl_cipher_list = ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384
```

---

### 4. Configure Virtual Mailboxes and Aliases

Create the virtual mailbox map:

```bash
sudo nano /etc/postfix/vmailbox
```

```
# Format: address@domain    domain/username/
alice@internal    internal/alice/
bob@internal      internal/bob/
admin@internal    internal/admin/
```

Create the alias map:

```bash
sudo nano /etc/postfix/virtual
```

```
# Aliases (redirect to real mailboxes)
postmaster@internal    admin@internal
abuse@internal         admin@internal
hostmaster@internal    admin@internal
```

Generate the Postfix hash databases:

```bash
sudo postmap /etc/postfix/vmailbox
sudo postmap /etc/postfix/virtual
```

Create the mailbox directories:

```bash
sudo groupadd -g 5000 vmail
sudo useradd -g vmail -u 5000 vmail -d /var/mail/vhosts -s /sbin/nologin

sudo mkdir -p /var/mail/vhosts/internal/{alice,bob,admin}
sudo chown -R vmail:vmail /var/mail/vhosts
sudo chmod -R 700 /var/mail/vhosts
```

Add mail users to Dovecot's passwd file:

```bash
# Generate SHA512-CRYPT password hash
doveadm pw -s SHA512-CRYPT -p 'your_password_here'

sudo nano /etc/dovecot/users
```

```
# Format: user@domain:{scheme}hash
alice@internal:{SHA512-CRYPT}$6$rounds=5000$...hash...
bob@internal:{SHA512-CRYPT}$6$rounds=5000$...hash...
admin@internal:{SHA512-CRYPT}$6$rounds=5000$...hash...
```

```bash
sudo chmod 640 /etc/dovecot/users
sudo chown root:dovecot /etc/dovecot/users
```

---

### 5. Generate Self-Signed TLS Certificate

Since there is no registered domain, a self-signed certificate is used. Traffic is already encrypted by Tor, so this certificate provides an additional TLS layer at the application level:

```bash
sudo mkdir -p /etc/ssl/mail
sudo openssl req -x509 -nodes -days 3650 -newkey rsa:4096 \
    -keyout /etc/ssl/mail/mail.key \
    -out /etc/ssl/mail/mail.crt \
    -subj "/C=XX/ST=Private/L=Private/O=PrivateMail/CN=mail.internal" \
    -addext "subjectAltName=DNS:mail.internal,DNS:localhost"

sudo chmod 640 /etc/ssl/mail/mail.key
sudo chmod 644 /etc/ssl/mail/mail.crt
sudo chown root:ssl-cert /etc/ssl/mail/mail.key
```

> **Why self-signed works here:** Normally, a self-signed certificate would trigger browser warnings and be rejected by mail clients. In this deployment, the certificate is only used over Tor — the `.onion` address itself provides cryptographic authentication of the server identity. Clients connecting via Tor are advised to explicitly trust this certificate once, similar to a first-use SSH host key verification.

---

### 6. Install and Configure Nginx

Install Nginx:

```bash
sudo apt install -y nginx
```

Create the RainLoop virtual host:

```bash
sudo nano /etc/nginx/sites-available/rainloop
```

```nginx
server {
    listen 127.0.0.1:443 ssl;
    server_name localhost;

    # TLS — self-signed cert (traffic protected by Tor)
    ssl_certificate     /etc/ssl/mail/mail.crt;
    ssl_certificate_key /etc/ssl/mail/mail.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers on;

    # Security headers
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer" always;
    add_header X-XSS-Protection "1; mode=block" always;
    server_tokens off;

    root /var/www/rainloop;
    index index.php index.html;

    # Block access to RainLoop data directory
    location ^~ /data {
        deny all;
        return 403;
    }

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\. {
        deny all;
    }

    client_max_body_size 25M;
    keepalive_timeout 60;
}
```

Enable the site:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/rainloop /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

Install PHP-FPM (required for RainLoop):

```bash
sudo apt install -y php8.1-fpm php8.1-curl php8.1-xml php8.1-json \
    php8.1-mbstring php8.1-iconv php8.1-zip
```

---

### 7. Deploy RainLoop Webmail

```bash
sudo mkdir -p /var/www/rainloop
cd /var/www/rainloop

# Download RainLoop Community Edition
sudo wget -qO rainloop.zip https://www.rainloop.net/repository/webmail/rainloop-community-latest.zip
sudo apt install -y unzip
sudo unzip rainloop.zip
sudo rm rainloop.zip

# Set ownership and permissions
sudo chown -R www-data:www-data /var/www/rainloop
sudo find /var/www/rainloop -type d -exec chmod 755 {} \;
sudo find /var/www/rainloop -type f -exec chmod 644 {} \;
sudo chmod 700 /var/www/rainloop/data
```

**Configure RainLoop for internal mail:**

Access the admin panel over Tor (after the hidden service is configured):

```
http://<your-onion-address>/?admin
Default credentials: admin / 12345  ← change immediately
```

In the admin panel, add a domain under **Domains → Add Domain**:

```
IMAP Host: 127.0.0.1    Port: 993    Secure: SSL/TLS
SMTP Host: 127.0.0.1    Port: 587    Secure: STARTTLS
Domain:    internal
```

---

### 8. Install ClamAV for Virus Scanning

Install ClamAV and the Postfix milter bridge:

```bash
sudo apt install -y clamav clamav-daemon clamav-milter
```

Configure the ClamAV milter socket so Postfix can reach it:

```bash
sudo nano /etc/clamav/clamav-milter.conf
```

Key settings to verify or set:

```
MilterSocket /var/spool/postfix/clamav/clamav.sock
MilterSocketGroup postfix
MilterSocketMode 660
OnInfected Reject
OnError Accept
AddHeader Replace
LogSyslog yes
```

Create the socket directory with correct permissions:

```bash
sudo mkdir -p /var/spool/postfix/clamav
sudo chown clamav:postfix /var/spool/postfix/clamav
sudo chmod 750 /var/spool/postfix/clamav
```

Update virus signatures:

```bash
sudo systemctl stop clamav-freshclam
sudo freshclam
sudo systemctl start clamav-freshclam
sudo systemctl enable --now clamav-daemon
sudo systemctl enable --now clamav-milter
```

> ClamAV scans every inbound message before it reaches the mailbox. Infected messages are rejected at the SMTP level with a 550 response, never stored.

---

### 9. Configure Fail2Ban

Install Fail2Ban:

```bash
sudo apt install -y fail2ban
```

Create a local jail configuration for Postfix and Dovecot:

```bash
sudo nano /etc/fail2ban/jail.local
```

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
backend  = systemd

# Ban IPs that show malicious signs in the auth log
[postfix-auth]
enabled  = true
port     = smtp,465,587
filter   = postfix[mode=auth]
logpath  = /var/log/mail.log
maxretry = 3
bantime  = 24h

[dovecot]
enabled  = true
port     = imap,imaps,pop3,pop3s
filter   = dovecot
logpath  = /var/log/mail.log
maxretry = 5
bantime  = 1h

[postfix]
enabled  = true
port     = smtp,465,587
filter   = postfix
logpath  = /var/log/mail.log
maxretry = 10
```

Enable and start Fail2Ban:

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status
```

> Because the server is behind Tor, most brute-force attempts arrive via localhost-proxied connections. Fail2Ban still catches repeated failed SASL authentication events and can block those source circuits at the application level via Postfix access tables if needed.

---

### 10. Configure Tor Hidden Service

Install Tor:

```bash
sudo wget -qO /usr/share/keyrings/tor-archive-keyring.gpg \
    https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc

echo "deb [signed-by=/usr/share/keyrings/tor-archive-keyring.gpg] \
    https://deb.torproject.org/torproject.org $(lsb_release -cs) main" | \
    sudo tee /etc/apt/sources.list.d/tor.list

sudo apt update && sudo apt install -y tor deb.torproject.org-keyring
```

Configure the hidden service by editing `/etc/tor/torrc`:

```bash
sudo nano /etc/tor/torrc
```

Add the following block:

```
# Private Mail Server Hidden Service
HiddenServiceDir /var/lib/tor/mail_hidden_service/
HiddenServiceVersion 3

# SMTP (internal routing)
HiddenServicePort 25  127.0.0.1:25
# SMTP submission
HiddenServicePort 587 127.0.0.1:587
# IMAPS
HiddenServicePort 993 127.0.0.1:993
# HTTPS webmail (Nginx → RainLoop)
HiddenServicePort 443 127.0.0.1:443
```

Set permissions and restart Tor:

```bash
sudo systemctl restart tor
sudo chmod 700 /var/lib/tor/mail_hidden_service/
sudo chown -R debian-tor:debian-tor /var/lib/tor/mail_hidden_service/

# Retrieve your .onion address
sudo cat /var/lib/tor/mail_hidden_service/hostname
```

> Save this `.onion` address. It is the only address used to access the mail server — in all client configurations, RainLoop setup, and NeoMutt profiles.

---

### 11. Start and Verify All Services

```bash
# Enable and start everything
sudo systemctl enable --now postfix
sudo systemctl enable --now dovecot
sudo systemctl enable --now nginx
sudo systemctl enable --now php8.1-fpm
sudo systemctl enable --now clamav-daemon
sudo systemctl enable --now clamav-milter
sudo systemctl enable --now fail2ban
sudo systemctl enable --now tor

# Check all services are active
for svc in postfix dovecot nginx php8.1-fpm clamav-daemon clamav-milter fail2ban tor; do
    printf "%-20s %s\n" "$svc" "$(systemctl is-active $svc)"
done
```

---

## Testing End-to-End Delivery

Test internal routing by sending a message directly via Postfix with `sendmail`:

```bash
# Send a test message from alice to bob
echo "Subject: Test delivery
From: alice@internal
To: bob@internal

This is an internal test message over Tor." | \
sudo sendmail -f alice@internal bob@internal
```

Check delivery in the mailbox:

```bash
sudo ls -la /var/mail/vhosts/internal/bob/new/
```

Check the mail log for the full delivery trace:

```bash
sudo tail -50 /var/log/mail.log
```

A successful delivery log looks like:

```
postfix/smtpd[xxxx]: connect from localhost[127.0.0.1]
postfix/cleanup[xxxx]: message-id=<...>
postfix/qmgr[xxxx]: from=<alice@internal>, size=..., nrcpt=1
postfix/virtual[xxxx]: to=<bob@internal>, relay=virtual, status=sent
```

---

## Connecting with NeoMutt over Tor

Install NeoMutt:

```bash
sudo apt install -y neomutt
```

Create a NeoMutt configuration profile (`~/.config/neomutt/neomuttrc`):

```
# ── Server (accessed over Tor) ────────────────────────────────────────
set imap_user     = "alice@internal"
set imap_pass     = "your_password"
set smtp_url      = "smtps://alice@internal@<your-onion-address>:587/"
set smtp_pass     = "your_password"

set folder        = "imaps://<your-onion-address>:993/"
set spoolfile     = "+INBOX"
set record        = "+Sent"
set postponed     = "+Drafts"
set trash         = "+Trash"

# ── Route through Tor SOCKS5 ──────────────────────────────────────────
set tunnel = "ncat --proxy 127.0.0.1:9050 --proxy-type socks5 %s %p"

# ── TLS — accept self-signed certificate ─────────────────────────────
set ssl_verify_host = no
set ssl_verify_dates = yes

# ── Editor ───────────────────────────────────────────────────────────
set editor = "nano"

# ── Index format ─────────────────────────────────────────────────────
set index_format = "%4C %Z %{%b %d} %-15.15F (%?l?%4l&%4c?) %s"
```

Launch NeoMutt:

```bash
neomutt
```

> Replace `<your-onion-address>` with the `.onion` hostname from Step 10.  
> `ncat` is from the `nmap` package: `sudo apt install -y nmap`

---

## Security Hardening Summary

| Layer | Measure | Detail |
|---|---|---|
| **Network** | Tor V3 Hidden Service | Server IP never disclosed; all connections anonymised |
| **SMTP** | Loopback binding only | `inet_interfaces = loopback-only` — no clearnet SMTP |
| **IMAP** | Loopback binding only | Dovecot listens on `127.0.0.1` only |
| **Authentication** | SASL via Dovecot | SHA512-CRYPT hashed passwords in passwd-file |
| **TLS** | Self-signed cert, TLSv1.2+ | Application-layer encryption on top of Tor |
| **Relay** | Open relay disabled | Only authenticated users can send mail |
| **Virus scanning** | ClamAV milter | Infected messages rejected before storage |
| **Brute force** | Fail2Ban | Auth failures trigger timed bans |
| **Webmail** | X-Frame-Options DENY | Clickjacking protection |
| **Webmail** | Referrer-Policy no-referrer | Prevents onion address leakage |
| **Admin API** | `/_synapse/admin` blocked | Only accessible from 127.0.0.1 |
| **Data directory** | Nginx blocks `/data` | RainLoop data never served publicly |
| **Domain** | None | No WHOIS, no registrar, no identity exposure |

---

## Maintenance

**Update virus signatures (daily via cron):**

```bash
# freshclam runs automatically as a daemon — verify:
sudo systemctl status clamav-freshclam
```

**Update RainLoop:**

```bash
cd /var/www/rainloop
sudo wget -qO rainloop-update.zip https://www.rainloop.net/repository/webmail/rainloop-community-latest.zip
sudo unzip -o rainloop-update.zip
sudo rm rainloop-update.zip
sudo chown -R www-data:www-data /var/www/rainloop
```

**Add a new mail user:**

```bash
# 1. Add mailbox directory
sudo mkdir -p /var/mail/vhosts/internal/newuser
sudo chown -R vmail:vmail /var/mail/vhosts/internal/newuser

# 2. Add to vmailbox and rebuild map
echo "newuser@internal    internal/newuser/" | sudo tee -a /etc/postfix/vmailbox
sudo postmap /etc/postfix/vmailbox

# 3. Add hashed password to Dovecot users file
echo "newuser@internal:$(doveadm pw -s SHA512-CRYPT -p 'password')" | sudo tee -a /etc/dovecot/users

# 4. Reload services
sudo systemctl reload postfix dovecot
```

**Check Fail2Ban banned IPs:**

```bash
sudo fail2ban-client status dovecot
sudo fail2ban-client status postfix-auth
```

**View mail queue:**

```bash
sudo postqueue -p          # show queue
sudo postqueue -f          # flush queue
sudo postsuper -d ALL      # clear all queued messages
```

**Back up the onion private key:**

```bash
sudo cat /var/lib/tor/mail_hidden_service/hs_ed25519_secret_key | base64 > mail_onion_key.b64
# Store offline — losing this key means losing your .onion address permanently
```

---

## Clearnet Alternative — Why We Didn't Use It

This section documents the clearnet approach for completeness and explains the decision to use Tor instead.

### How a clearnet private mail server works

A standard clearnet self-hosted mail server requires:

**1. A registered domain** — e.g. `privatemail.example.com` purchased from a registrar. You must create:
- An `A` record pointing to your server's public IP
- An `MX` record pointing to the mail hostname
- A `TXT` record for SPF: `v=spf1 ip4:<your-ip> -all`
- A DKIM `TXT` record with your public key
- A DMARC `TXT` record

**2. A VPS with a public static IP** — home networks cannot be used reliably:
```
Home network problems:
  ├── Port 25 blocked by residential ISP (virtually universal)
  ├── Dynamic IP — DNS records break every reconnect
  ├── CGNAT — your router is behind another NAT, port forwarding is impossible
  └── No PTR/rDNS — other mail servers reject your connections
```

**3. A valid TLS certificate** via Let's Encrypt:
```bash
# On a VPS with a real domain — works fine
sudo certbot --nginx -d mail.example.com
```

**4. Ongoing costs and trust:**
- Domain registration: ~$10–15/year
- VPS hosting: ~$5–20/month
- You trust the VPS provider to not inspect your data
- Your IP and domain are publicly visible in mail headers

### Why the Tor approach was chosen for this project

The objective was to simulate a **fully air-gapped private communication environment** with:

- Zero financial cost beyond the hardware already owned
- Zero dependency on third-party infrastructure
- Zero network configuration at the ISP or router level
- No publicly traceable identity (no domain, no IP, no WHOIS)
- Full operational control from a home machine

Tor solves every constraint at once. The `.onion` address is self-authenticating (derived from the server's ED25519 keypair), requires no registrar, resolves over the Tor network without DNS, and works through any NAT without any firewall or ISP cooperation.

The trade-off — that the server cannot exchange mail with external addresses — is acceptable and intentional for a private internal communication environment. All participants are known, all use Tor, and the system is not meant to integrate with the public email ecosystem.

> **Achievement:** A fully functional, authenticated, virus-scanned, brute-force-resistant private mail server was deployed and verified on a home network with no domain purchase, no port forwarding, no VPS, and no ISP cooperation — exclusively through Tor's hidden service infrastructure.

---

## Troubleshooting

**Postfix fails to start — address already in use:**

```bash
sudo ss -tlnp | grep ':25\|:587'
sudo postfix check
sudo journalctl -u postfix --since "5 min ago"
```

**Dovecot authentication errors:**

```bash
sudo doveadm auth test alice@internal yourpassword
sudo journalctl -u dovecot -f
# Check /var/log/mail.log for SASL errors
```

**ClamAV milter socket not found:**

```bash
sudo ls -la /var/spool/postfix/clamav/
sudo systemctl status clamav-milter
# Verify socket path matches smtpd_milters in main.cf
```

**RainLoop shows "Connection error":**

```bash
# Verify Nginx and PHP-FPM are running
sudo systemctl status nginx php8.1-fpm
# Check RainLoop logs
sudo cat /var/www/rainloop/data/_data_/_default_/logs/$(date +%Y-%m-%d).log
```

**Tor hidden service unreachable:**

```bash
sudo systemctl status tor
sudo journalctl -u tor --since "10 min ago"
sudo cat /var/lib/tor/mail_hidden_service/hostname  # confirm address still the same
```

**NeoMutt TLS handshake fails:**

```bash
# Test raw IMAP connection over Tor
ncat --proxy 127.0.0.1:9050 --proxy-type socks5 <your-onion> 993
# If connection opens, the issue is NeoMutt's ssl_verify_host setting
```

**Mail stuck in queue:**

```bash
sudo postqueue -p    # view
sudo mailq           # alias for above
sudo postcat -q <QUEUE_ID>   # inspect specific message
sudo postsuper -d <QUEUE_ID> # delete specific message
```

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

> Built as a proof that private communication infrastructure does not require money, third-party trust, or ISP cooperation.  
> Tor makes this possible. This project demonstrates it.