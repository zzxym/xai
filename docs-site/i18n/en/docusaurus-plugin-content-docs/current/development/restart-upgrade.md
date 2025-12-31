---
id: restart-upgrade
title: Restart and Upgrade
sidebar_position: 2
---

# Restart and Upgrade

This page explains how to manage XAI service start/stop and version upgrades.

## Service Management

### Start Services

```bash
./xai.sh up
```

Source mode:

```bash
./xai.sh up --source
```

### Stop Services

```bash
./xai.sh down
```

Stop and remove data volumes (**data will be lost**):

```bash
./xai.sh down --volumes
```

### Restart Services

```bash
./xai.sh down
./xai.sh up
```

### Restart Single Service

```bash
docker compose restart xai-api
```

## Version Upgrade

### Upgrade to Latest Version

```bash
./xai.sh upgrade
```

The `upgrade` command automatically:

1. Pulls latest code
2. Updates Docker images
3. Runs database migrations
4. Restarts all services

### Upgrade Command Options

```bash
./xai.sh upgrade [--source] [--cn]
```

| Option | Description |
|--------|-------------|
| `--source` | Build from source (instead of pre-built images) |
| `--cn` | Use China mirrors for acceleration |

### Install Mode Memory

`upgrade` remembers the mode used during initial installation. For example:

```bash
# Initial install with China mirrors
./xai.sh install --cn

# Subsequent upgrades auto-use --cn
./xai.sh upgrade
```

Configuration is saved in `./data/.xai-install-mode`.

## Uninstall

### Stop and Remove Services

```bash
./xai.sh uninstall
```

This command will:

1. Stop all containers
2. Remove containers
3. Ask whether to delete data

### Complete Cleanup

For complete cleanup of all data:

```bash
# Stop services
./xai.sh down --volumes

# Remove data directory
rm -rf ./data

# Remove config files
rm -f .env
rm -rf ./envs
```

## Backup and Restore

### Backup Data

Main data is stored in `./data` directory:

```bash
# Create backup
tar -czvf xai-backup-$(date +%Y%m%d).tar.gz ./data
```

### Restore Data

```bash
# Stop services
./xai.sh down

# Restore data
tar -xzvf xai-backup-20240101.tar.gz

# Start services
./xai.sh up
```

### Database Backup

Backup PostgreSQL database separately:

```bash
# Export database
docker compose exec postgres pg_dump -U xai xai > xai-db-backup.sql

# Restore database
docker compose exec -T postgres psql -U xai xai < xai-db-backup.sql
```

## Health Check

Check all service status:

```bash
./xai.sh doctor
```

Example output:

```
=========================================
  XAI Service Health Check
=========================================

  ✅ xai-api           running (healthy)
  ✅ xai-ai            running (healthy)
  ✅ xai-rag           running (healthy)
  ✅ xai-web           running
  ✅ postgres          running (healthy)
  ✅ redis             running (healthy)
  ✅ nginx             running

-----------------------------------------
Summary: 7/7 services healthy
```
