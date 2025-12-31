---
id: source-deploy
title: Source Deployment
sidebar_position: 1
---

# Source Deployment

This page explains how to build and deploy XAI from source code, suitable for customization or development debugging.

## Difference from Image Deployment

| Method | Description | Use Case |
|--------|-------------|----------|
| **Image Deployment** (default) | Uses pre-built Docker images | Production, quick deployment |
| **Source Deployment** | Builds images from local source | Development, customization |

## Source Deployment Steps

### 1. Clone Repository

```bash
git clone https://github.com/zzxym/xai.git
cd xai
```

For users in China:

```bash
git clone https://gitee.com/zzxym/xai.git
cd xai
```

### 2. Initialize Submodules

XAI service source code is managed as Git submodules in the `repos/` directory:

```bash
git submodule update --init --recursive
```

### 3. Run Source Installation

Use the `--source` parameter for source deployment:

```bash
./xai.sh install --source
```

For users in China, add `--cn` for mirrors:

```bash
./xai.sh install --source --cn
```

## Source Directory Structure

```
xai/
└── repos/
    ├── xai-api/        # Backend API service
    ├── xai-ai/         # AI inference service
    ├── xai-rag/        # RAG service
    ├── xai-platform/   # Platform management service
    ├── xai-web/        # Web console
    └── xai-widget/     # Widget component
```

## Build Specific Services

If you only modified one service, rebuild it individually:

```bash
# Build specific service
./xai.sh build api      # Build xai-api
./xai.sh build ai       # Build xai-ai
./xai.sh build rag      # Build xai-rag
./xai.sh build platform # Build xai-platform
./xai.sh build web      # Build xai-web
./xai.sh build widget   # Build xai-widget

# Build all services
./xai.sh build all
```

Restart services after building:

```bash
./xai.sh down
./xai.sh up --source
```

## Development Workflow

### Modify Code

1. Enter the service directory:
   ```bash
   cd repos/xai-api
   ```

2. Make your changes

3. Rebuild and restart:
   ```bash
   cd ../..
   ./xai.sh build api
   ./xai.sh down
   ./xai.sh up --source
   ```

### View Logs

```bash
# View all logs
docker compose logs -f

# View specific service logs
docker compose logs -f xai-api
```

### Enter Container for Debugging

```bash
docker compose exec xai-api bash
```

## Notes

1. **First build takes longer**: Source build requires downloading dependencies and compiling, may take 10-30 minutes initially

2. **Disk Space**: Source deployment requires more disk space for source code and build cache

3. **Network Requirements**: Build process needs to download dependency packages, ensure network connectivity

4. **Branch Sync**: If main repo is updated, remember to sync submodules:
   ```bash
   git pull
   git submodule update --recursive
   ```
