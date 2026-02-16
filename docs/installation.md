# Nextcloud Installation Guide (Docker)

## Overview

This document explains how to install Nextcloud using Docker and Docker Compose.

---

## 1. Install Docker

Update system:

```
sudo apt update
```

Install Docker:

```
sudo apt install docker.io docker-compose -y
```

Enable Docker:

```
sudo systemctl enable docker
sudo systemctl start docker
```

Verify installation:

```
docker --version
docker compose version
```

---

## 2. Create Project Directory

```
mkdir nextcloud-docker
cd nextcloud-docker
```

---

## 3. Create docker-compose.yml

Create file:

```
nano docker-compose.yml
```

Paste configuration.

---

## 4. Run Containers

```
docker compose up -d
```

Verify:

```
docker ps
```

Expected containers:

* nextcloud-app
* nextcloud-db

---

## 5. Access Nextcloud

Open browser:

```
http://localhost:8080
```

Create admin account.

Database settings:

Database user:

```
nextcloud
```

Database password:

```
XXXXXXXXX
```

Database name:

```
nextcloud
```

Database host:

```
db
```

---

Installation completed.
