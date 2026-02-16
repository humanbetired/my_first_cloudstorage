# Troubleshooting Guide

This section documents issues encountered and solutions.

---

## Issue 1: 502 Bad Gateway

Cause:

Tunnel cannot reach origin server.

Solution:

Verify Nextcloud container:

```
docker ps
```

Verify port:

```
curl http://localhost:8080
```

Restart tunnel:

```
sudo systemctl restart cloudflared
```

---

## Issue 2: Database Access Denied

Error:

```
SQLSTATE[HY000] [1045] Access denied
```

Cause:

Database password mismatch.

Solution:

Ensure docker-compose.yml uses correct password:

```
MYSQL_PASSWORD=yara
```

Restart containers:

```
docker compose down
docker compose up -d
```

---

## Issue 3: Tunnel not connecting

Check status:

```
cloudflared tunnel list
```

Check logs:

```
journalctl -u cloudflared -f
```

---

## Issue 4: Cannot access from internet

Cause:

DNS not configured.

Solution:

Verify DNS record exists in Cloudflare.

---

Troubleshooting completed.
