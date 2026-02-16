# Cloudflare Tunnel Setup Guide

## Overview

Cloudflare Tunnel allows secure remote access without exposing ports.

---

## 1. Install cloudflared

```
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared-linux-amd64.deb
```

Verify:

```
cloudflared --version
```

---

## 2. Login to Cloudflare

```
cloudflared tunnel login
```

Authenticate via browser.

---

## 3. Create Tunnel

```
cloudflared tunnel create nextcloud-tunnel
```

Save tunnel ID.

---

## 4. Create config file

```
sudo nano /etc/cloudflared/config.yml
```

Example:

```
tunnel: YOUR-TUNNEL-ID

credentials-file: /root/.cloudflared/YOUR-TUNNEL-ID.json

ingress:
  - hostname: yourdomain.com
    service: http://localhost:8080
  - service: http_status:404
```

---

## 5. Route DNS

```
cloudflared tunnel route dns nextcloud-tunnel yourdomain.com
```

---

## 6. Install service

```
sudo cloudflared service install
```

Start service:

```
sudo systemctl start cloudflared
```

Enable auto start:

```
sudo systemctl enable cloudflared
```

---

## 7. Verify tunnel

```
cloudflared tunnel list
```

Check status:

```
systemctl status cloudflared
```

---

Tunnel setup completed.
