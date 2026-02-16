# Self-Hosted Cloud Storage using Nextcloud + Docker + Cloudflare Tunnel Over VBox

## Overview

This project demonstrates how to deploy a secure, self-hosted cloud storage using Nextcloud running in Docker and exposed securely to the internet via Cloudflare Tunnel.

This setup allows remote access without port forwarding and works even when the server IP address changes.

## Features

* Self-hosted cloud storage (Nextcloud)
* Docker containerized deployment
* Secure remote access via Cloudflare Tunnel
* No port forwarding required
* Works across different networks
* Persistent storage using Docker volumes

## Technologies Used

* Nextcloud
* Docker
* Docker Compose
* MariaDB
* Cloudflare Tunnel
* Linux (Ubuntu Server)

## Screenshots

### Nextcloud Dashboard

![Nextcloud Dashboard](screenshots/nextcloud-dashboard.png)

### Cloudflare Tunnel Active

![Tunnel](screenshots/cloudflare-tunnel-active.png)

## Installation Summary

### 1. Install Docker

```
sudo apt update
sudo apt install docker.io docker-compose -y
```

### 2. Run Nextcloud

```
docker compose up -d
```

### 3. Setup Cloudflare Tunnel

```
cloudflared tunnel create nextcloud-tunnel
cloudflared tunnel route dns nextcloud-tunnel yourdomain.com
```

### 4. Start Tunnel

```
sudo systemctl start cloudflared
```

## Access

Local:

```
http://localhost:8080
```

Public:

```
https://ikoyara.dpdns.org
```

## Security Benefits

* No exposed ports
* Encrypted tunnel
* Hidden origin server IP
* Protected by Cloudflare

## Skills Demonstrated

* Docker containerization
* Self-hosting services
* Cloudflare Tunnel configuration
* Linux server administration
* Network configuration
* Troubleshooting production services
