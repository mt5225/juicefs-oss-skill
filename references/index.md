# JuiceFS Community Edition (Open Source) Documentation Index

**SCOPE: Community Edition Only** - This documentation is exclusively for the open source, self-hosted version of JuiceFS.

This directory contains comprehensive documentation extracted from the official JuiceFS open source repository. All documentation applies to JuiceFS Community Edition only and does not cover JuiceFS Cloud or Enterprise features.

## Getting Started

### Introduction & Architecture
- **[introduction-overview.md](introduction-overview.md)** - What is JuiceFS, core concepts, and why use it
- **[architecture.md](architecture.md)** - Technical architecture and data-metadata separation design
- **[io-processing.md](io-processing.md)** - I/O processing details and performance optimization

### Installation & Setup
- **[installation.md](installation.md)** - Installing JuiceFS on various platforms
- **[standalone.md](standalone.md)** - Quick start guide for local/single-machine setup
- **[for-distributed.md](for-distributed.md)** - Distributed and production environment setup

## Configuration

### Storage Configuration
- **[metadata-engines.md](metadata-engines.md)** - All supported metadata engines (Redis, PostgreSQL, MySQL, TiKV, SQLite, etc.)
- **[object-storage.md](object-storage.md)** - Object storage backend configuration (S3, MinIO, OSS, COS, etc.)

### Command Reference
- **[command-reference.md](command-reference.md)** - Complete CLI command reference

## Advanced Features

### Performance & Caching
- **[cache.md](cache.md)** - Client-side caching configuration and optimization

### Data Management
- **[sync.md](sync.md)** - Synchronizing data between JuiceFS and other storage
- **[gateway.md](gateway.md)** - S3-compatible gateway mode
- **[quota.md](quota.md)** - Directory quotas and capacity limits

## Operations & Production

### Monitoring & Troubleshooting
- **[monitoring.md](monitoring.md)** - Monitoring, metrics, and Grafana dashboards
- **[troubleshooting.md](troubleshooting.md)** - Common issues and debugging

### Best Practices
- **[production-deployment.md](production-deployment.md)** - Production deployment recommendations

### Security
- **[encryption.md](encryption.md)** - Data encryption at rest and in transit

## Help & FAQ
- **[faq.md](faq.md)** - Frequently asked questions

## Legacy
- **[introduction.md](introduction.md)** - Original introduction file (may be outdated, use introduction-overview.md instead)

---

**Note:** All documentation is sourced from the official JuiceFS Community Edition repository at `/Users/qing.j/Projects/jfs/repo/juicefs/docs/en`

**Important:** This is Community Edition documentation only. For JuiceFS Cloud or Enterprise, use the appropriate skill instead.

Last updated: 2025-10-19
