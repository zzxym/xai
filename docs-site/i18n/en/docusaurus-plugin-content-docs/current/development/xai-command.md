---
id: xai-command
title: XAI Commands
sidebar_position: 4
---

# XAI Commands

`xai.sh` is the main management script for XAI, providing all common commands for deployment, operations, and configuration.

## Command Overview

```bash
./xai.sh <command> [options]
```

## Basic Commands

### help

Display help information:

```bash
./xai.sh help
```

### install

First-time installation and start all services:

```bash
./xai.sh install [--source] [--cn]
```

| Option | Description |
|--------|-------------|
| `--source` | Build from source (instead of pre-built images) |
| `--cn` | Use China mirrors for acceleration |

Examples:

```bash
# Default install (using pre-built images)
./xai.sh install

# Source install
./xai.sh install --source

# Install with China mirrors
./xai.sh install --cn

# Combined options
./xai.sh install --source --cn
```

### up

Start all services (without initialization):

```bash
./xai.sh up [--source] [--cn]
```

Use after `down` to restart services.

### down

Stop and remove all containers:

```bash
./xai.sh down [--volumes]
```

| Option | Description |
|--------|-------------|
| `--volumes` | Also remove data volumes (**data will be lost**) |

### upgrade

Upgrade to latest version:

```bash
./xai.sh upgrade [--source] [--cn]
```

Automatically remembers the mode used during initial installation.

### doctor

Check health status of all services:

```bash
./xai.sh doctor
```

Output includes:

- Service running status
- Configuration checks
- Endpoint response tests

## Service Management Commands

### service

Manage core services:

```bash
./xai.sh service <start|stop|remove> [--source] [--cn]
```

| Subcommand | Description |
|------------|-------------|
| `start` | Start services |
| `stop` | Stop services |
| `remove` | Remove services |

### tools

Manage debug tools (Kafka UI, Adminer):

```bash
./xai.sh tools <start|stop>
```

| Subcommand | Description |
|------------|-------------|
| `start` | Start debug tools |
| `stop` | Stop debug tools |

### build

Build specific service from source:

```bash
./xai.sh build <service>
```

| Service | Description |
|---------|-------------|
| `api` | Build xai-api |
| `ai` | Build xai-ai |
| `rag` | Build xai-rag |
| `platform` | Build xai-platform |
| `web` | Build xai-web |
| `widget` | Build xai-widget |
| `all` | Build all services |

## Configuration Commands

### config

Domain and SSL certificate configuration:

```bash
./xai.sh config <subcommand> [args]
```

#### Domain Configuration

```bash
./xai.sh config web_domain <domain>      # Set Web domain
./xai.sh config widget_domain <domain>   # Set Widget domain
./xai.sh config api_domain <domain>      # Set API domain
./xai.sh config ws_domain <domain>       # Set WebSocket domain
```

#### SSL Configuration

```bash
./xai.sh config ssl_mode <auto|manual|none>   # Set SSL mode
./xai.sh config ssl_email <email>              # Set Let's Encrypt email
./xai.sh config ssl_manual <cert> <key> [domain]  # Install manual certificate
./xai.sh config setup_letsencrypt              # Request Let's Encrypt certificates
```

#### Other Config Commands

```bash
./xai.sh config apply   # Apply config (regenerate Nginx config)
./xai.sh config show    # Show current configuration
```

## Environment Variables

The one-click installation script supports these environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `REF` | Deploy version (branch/tag/commit) | `latest` |
| `DIR` | Installation directory | `./xai` |

Example:

```bash
REF=v1.0.0 DIR=/opt/xai curl -fsSL https://raw.githubusercontent.com/zzxym/xai/main/bootstrap.sh | bash
```

## Configuration Files

| File | Description |
|------|-------------|
| `.env` | Global environment variables |
| `envs/*.env` | Service environment variables |
| `data/.xai-install-mode` | Install mode memory |
| `data/.xai-domain-config` | Domain and SSL config |

## Data Directories

| Directory | Description |
|-----------|-------------|
| `data/postgres/` | PostgreSQL data |
| `data/redis/` | Redis data |
| `data/wukongim/` | WuKongIM data |
| `data/nginx/` | Nginx config and certificates |
| `data/uploads/` | Uploaded files |

## Usage Recommendations

1. **Production**: Use `./xai.sh install` with default image deployment
2. **Development**: Use `./xai.sh install --source` for source deployment
3. **China servers**: Add `--cn` for acceleration
4. **Troubleshooting**: Run `./xai.sh doctor` first to check status
