---
name: juicefs-oss
description: JuiceFS Community Edition (Open Source) documentation. Use for open source distributed file system, POSIX compatibility, metadata engines, and self-hosted deployments. NOT for JuiceFS Cloud/Enterprise.
---

# JuiceFS Community Edition (Open Source) Skill

**SCOPE: This skill covers ONLY JuiceFS Community Edition (Open Source).**

This is NOT for JuiceFS Cloud or JuiceFS Enterprise Edition. This skill provides comprehensive assistance with the self-hosted, open-source version of JuiceFS - a high-performance distributed file system designed for cloud environments with data-metadata separation architecture, POSIX compatibility, and object storage integration.

## When to Use This Skill

**Use this skill ONLY for JuiceFS Community Edition (Open Source) questions.**

This skill should be triggered when working with the self-hosted open source version for:

- **Self-hosting distributed file systems** - Deploying and mounting object storage (S3, MinIO, etc.) as POSIX-compliant file systems on your own infrastructure
- **Working with JuiceFS OSS architecture** - Understanding or implementing data-metadata separation patterns in the open source version
- **Configuring metadata engines** - Setting up Redis, MySQL, PostgreSQL, TiKV, SQLite, or other self-managed metadata databases
- **Self-hosted deployments** - Deploying JuiceFS Community Edition in custom infrastructure with full control
- **Big data & ML workflows** - Integrating open source JuiceFS with data pipelines, machine learning platforms, or analytics systems
- **Multi-region file access** - Enabling cross-platform, cross-region file system mounting with self-managed infrastructure
- **Replacing NFS/distributed FS** - Migrating from traditional network file systems to self-hosted JuiceFS
- **Optimizing storage costs** - Leveraging object storage economics with file system semantics using open source components
- **DevOps storage automation** - Building elastic, scalable self-hosted storage solutions

**NOT for:** JuiceFS Cloud, JuiceFS Enterprise Edition, or managed JuiceFS services. For those, use the juicefs-cloud skill instead.

## Key Concepts

### Architecture Overview

**Data-Metadata Separation:**
- JuiceFS splits files into chunks and stores them separately from their metadata
- **Data**: Stored in object storage (S3, MinIO, Ceph, etc.)
- **Metadata**: Stored in databases (Redis, MySQL, PostgreSQL, TiKV, SQLite)
- This separation enables massive scalability and flexibility

**POSIX Compatibility:**
- Full POSIX file system interface
- Mount and use like a local disk
- Compatible with existing applications without code changes
- Cross-platform support (Linux, macOS, Windows)

**Use Case Scenarios:**
1. **Big Data Storage** - Massive data sets for analytics and processing
2. **Machine Learning** - Training data, model storage, and experiment tracking
3. **Shared File Storage** - Multi-host, multi-region collaborative access
4. **Data Archiving** - Low-cost, long-term data retention
5. **DevOps Workloads** - CI/CD artifacts, container images, build caches

### Core Benefits

- **Elastic & Scalable** - Grows with your data without capacity planning
- **High Performance** - Optimized for large-scale I/O operations
- **Cost Effective** - Object storage pricing (~$0.02/GB/month)
- **Cloud Native** - Designed for cloud environments and containers
- **Open Source** - Apache 2.0 license, full control over deployment
- **Data Privacy** - Your data stays in your chosen storage
- **Zero Maintenance** - No need to manage availability, DR, monitoring, or scalability

## Quick Reference

### Common Patterns

#### 1. Basic JuiceFS Mount Command

```bash
# Mount a JuiceFS volume with Redis metadata engine
juicefs mount -d redis://localhost:6379/1 /mnt/jfs

# Mount with S3 backend (data) and MySQL metadata
juicefs mount -d mysql://user:pass@host/db /mnt/jfs
```

Mount a JuiceFS file system to a local directory with specified metadata engine.

#### 2. Create a New File System

```bash
# Format a new JuiceFS volume with Redis metadata
juicefs format \
  --storage s3 \
  --bucket https://mybucket.s3.amazonaws.com \
  redis://localhost:6379/1 \
  my-jfs-volume

# Format with local storage and SQLite metadata
juicefs format \
  --storage file \
  --bucket /var/jfs-storage \
  sqlite3://myjfs.db \
  local-volume
```

Initialize a new JuiceFS file system with object storage backend and metadata engine.

#### 3. Unmount a JuiceFS Volume

```bash
# Unmount JuiceFS volume
juicefs umount /mnt/jfs

# Force unmount
juicefs umount -f /mnt/jfs
```

Safely disconnect a mounted JuiceFS file system.

#### 4. Check File System Status

```bash
# Show mounted JuiceFS volumes
juicefs status /mnt/jfs

# Display detailed statistics
juicefs info /mnt/jfs

# Show real-time statistics
juicefs stats /mnt/jfs
```

Monitor and inspect JuiceFS file system health and performance.

#### 5. Metadata Engine Configuration Examples

```bash
# Redis (single instance)
redis://localhost:6379/1

# Redis Sentinel for high availability
redis://,sentinel1:26379,sentinel2:26379,sentinel3:26379/mymaster/1

# MySQL/MariaDB
mysql://username:password@(host:3306)/dbname

# PostgreSQL
postgres://user:password@host:5432/dbname?sslmode=disable

# TiKV (distributed)
tikv://pd1:2379,pd2:2379,pd3:2379

# SQLite (local development)
sqlite3://myjfs.db
```

Different metadata engine connection strings for various deployment scenarios.

#### 6. S3-Compatible Storage Configuration

```bash
# AWS S3
--storage s3 \
--bucket https://mybucket.s3.us-east-1.amazonaws.com

# MinIO
--storage s3 \
--bucket http://minio-server:9000/mybucket

# DigitalOcean Spaces
--storage s3 \
--bucket https://mybucket.nyc3.digitaloceanspaces.com

# Alibaba Cloud OSS
--storage oss \
--bucket https://mybucket.oss-cn-hangzhou.aliyuncs.com
```

Configure various object storage backends compatible with JuiceFS.

#### 7. Performance Tuning Options

```bash
# Mount with cache configuration
juicefs mount \
  --cache-dir /var/cache/jfs \
  --cache-size 102400 \
  --free-space-ratio 0.1 \
  redis://localhost:6379/1 \
  /mnt/jfs

# Adjust buffer and thread settings
juicefs mount \
  --buffer-size 300 \
  --prefetch 3 \
  --max-uploads 50 \
  redis://localhost:6379/1 \
  /mnt/jfs
```

Optimize JuiceFS performance with caching and concurrency settings.

#### 8. Background Mount (Daemon Mode)

```bash
# Run JuiceFS mount as background daemon
juicefs mount -d \
  --background \
  --log /var/log/juicefs.log \
  redis://localhost:6379/1 \
  /mnt/jfs

# Mount with systemd auto-start
juicefs mount -d \
  --no-syslog \
  redis://localhost:6379/1 \
  /mnt/jfs &
```

Run JuiceFS as a persistent background service.

#### 9. Data Migration and Sync

```bash
# Sync data between two JuiceFS volumes
juicefs sync /mnt/jfs1/data /mnt/jfs2/data

# Import data from local directory
juicefs sync /local/data jfs://myvolume/data

# Export data to S3
juicefs sync jfs://myvolume/data s3://backup-bucket/data
```

Transfer data between JuiceFS volumes or external storage systems.

#### 10. Gateway Mode (S3 API)

```bash
# Start S3-compatible gateway on port 9000
juicefs gateway redis://localhost:6379/1 localhost:9000

# Gateway with access credentials
export MINIO_ROOT_USER=admin
export MINIO_ROOT_PASSWORD=secret123
juicefs gateway redis://localhost:6379/1 localhost:9000
```

Expose JuiceFS as an S3-compatible API for applications expecting S3 interface.

## Reference Files

This skill includes comprehensive documentation in `references/` sourced directly from the official JuiceFS repository:

### Getting Started
- **[introduction-overview.md](references/introduction-overview.md)** - What is JuiceFS, why use it, core concepts and features overview
- **[architecture.md](references/architecture.md)** - Technical architecture, data-metadata separation, how JuiceFS works internally
- **[io-processing.md](references/io-processing.md)** - Deep dive into I/O processing, read/write operations, and performance optimization
- **[installation.md](references/installation.md)** - Installation guide for various platforms (Linux, macOS, Windows)
- **[standalone.md](references/standalone.md)** - Quick start guide for single-machine/local testing
- **[for-distributed.md](references/for-distributed.md)** - Setting up JuiceFS in distributed/production environments

### Configuration & Setup
- **[metadata-engines.md](references/metadata-engines.md)** - Comprehensive guide to all supported metadata engines (Redis, PostgreSQL, MySQL, TiKV, SQLite, etc.)
- **[object-storage.md](references/object-storage.md)** - How to configure various object storage backends (S3, MinIO, OSS, COS, etc.)
- **[command-reference.md](references/command-reference.md)** - Complete command-line reference for all JuiceFS commands

### Advanced Features
- **[cache.md](references/cache.md)** - Client-side caching mechanisms, configuration, and optimization strategies
- **[sync.md](references/sync.md)** - Data synchronization between JuiceFS and other storage systems
- **[gateway.md](references/gateway.md)** - S3-compatible gateway mode for exposing JuiceFS via S3 API
- **[quota.md](references/quota.md)** - Directory quotas and capacity management

### Operations & Management
- **[monitoring.md](references/monitoring.md)** - Monitoring setup, metrics collection, Grafana dashboards
- **[troubleshooting.md](references/troubleshooting.md)** - Common issues, debugging techniques, and solutions
- **[production-deployment.md](references/production-deployment.md)** - Best practices for production deployments
- **[encryption.md](references/encryption.md)** - Data encryption at rest and in transit
- **[faq.md](references/faq.md)** - Frequently asked questions and answers

Use the Read tool to access specific reference files when detailed information is needed.

## Working with This Skill

### For Beginners

**Start with these concepts:**
1. Read `references/introduction-overview.md` to understand what JuiceFS is and why to use it
2. Read `references/architecture.md` to understand data-metadata separation (key to understanding JuiceFS)
3. Review `references/installation.md` to install JuiceFS on your system
4. Follow `references/standalone.md` for a quick local setup
5. Choose your metadata engine from `references/metadata-engines.md` (Redis for simplicity, MySQL/PostgreSQL for production)
6. Select your object storage backend from `references/object-storage.md` (S3, MinIO, local file system)
7. Start with SQLite + local file storage for experimentation

**First Steps:**
```bash
# Install JuiceFS
curl -sSL https://d.juicefs.com/install | sh -

# Create a test file system with SQLite (no external dependencies)
juicefs format sqlite3://test.db test-fs

# Mount it
mkdir /tmp/jfs
juicefs mount sqlite3://test.db /tmp/jfs

# Use it like a normal directory!
echo "Hello JuiceFS" > /tmp/jfs/hello.txt
```

### For Production Deployments

**Key considerations:**
1. **Metadata Engine Selection**:
   - Redis: Best performance, requires persistence configuration
   - MySQL/PostgreSQL: Good balance, familiar tools
   - TiKV: Best for multi-datacenter, distributed scenarios

2. **Object Storage Backend**:
   - AWS S3: Best integration, most reliable
   - MinIO: Self-hosted, S3-compatible
   - Multi-cloud: Can use any S3-compatible storage

3. **High Availability**:
   - Use Redis Sentinel or Redis Cluster for HA metadata
   - Object storage (S3) is inherently highly available
   - Consider multiple JuiceFS mount points for client redundancy

4. **Performance Optimization**:
   - Configure local cache directory with adequate space
   - Tune `--cache-size` based on working set
   - Adjust `--max-uploads` for write-heavy workloads
   - Monitor with `juicefs stats` and `juicefs profile`

### For Integration & DevOps

**Common integration patterns:**

**Kubernetes:**
```yaml
# Use JuiceFS CSI Driver for persistent volumes
apiVersion: v1
kind: PersistentVolume
metadata:
  name: jfs-pv
spec:
  capacity:
    storage: 10Pi
  csi:
    driver: csi.juicefs.com
    volumeHandle: jfs-volume
```

**Docker:**
```bash
# Mount JuiceFS before container starts
docker run -v /mnt/jfs:/data myimage:latest
```

**Backup & DR:**
```bash
# Sync to cold storage for disaster recovery
juicefs sync jfs://prod-volume/ s3://backup-bucket/
```

**Big Data Platforms:**
- Hadoop: Configure as HDFS replacement
- Spark: Use as shared storage layer
- TensorFlow/PyTorch: Training data storage

### For Troubleshooting

**Common issues:**

1. **Mount fails** - Check metadata engine connectivity
2. **Slow performance** - Verify cache configuration and object storage latency
3. **Permission denied** - Ensure proper credentials for object storage
4. **Out of space** - Check cache-dir space, not JuiceFS volume (it's elastic!)

**Debug commands:**
```bash
# Enable debug logging
juicefs mount -d --debug redis://localhost:6379/1 /mnt/jfs

# Check system logs
journalctl -u juicefs

# Profile I/O operations
juicefs profile /mnt/jfs
```

## Resources

### references/
Organized documentation extracted from official JuiceFS sources. These files contain:
- Architecture explanations and design principles
- Detailed setup and configuration guides
- Best practices for production deployments
- Links to official documentation
- Table of contents for quick navigation

### scripts/
Add helper scripts here for common automation tasks such as:
- Automated mounting on system startup
- Health checks and monitoring scripts
- Backup and sync automation
- Performance benchmarking tools

### assets/
Add templates, boilerplate, or example configurations here:
- Systemd unit files for auto-mounting
- Kubernetes manifests and Helm charts
- Docker compose files for development
- Sample configuration files for various metadata engines

## Important: Community Edition Only

**This skill is EXCLUSIVELY for JuiceFS Community Edition (Open Source):**
- Self-hosted, bring-your-own infrastructure
- Self-managed metadata engines (Redis, MySQL, PostgreSQL, TiKV, SQLite, etc.)
- Self-managed object storage (S3, MinIO, local, Ceph, etc.)
- Free and open source (Apache 2.0 license)
- Community support via GitHub issues
- Manual setup, configuration, and maintenance
- Full control over deployment and data

**If you need help with JuiceFS Cloud or JuiceFS Enterprise Edition,** this is NOT the right skill. Use the `juicefs-cloud` skill instead for managed JuiceFS services.

## Common Architecture Patterns

### Pattern 1: Single-Node Development
```
Application → JuiceFS Mount → SQLite (metadata) + Local Storage (data)
```
Use for: Local development, testing, POC

### Pattern 2: Multi-Host Shared Storage
```
Host A → JuiceFS Mount ↘
                          Redis (metadata) + S3 (data)
Host B → JuiceFS Mount ↗
```
Use for: Team collaboration, shared datasets

### Pattern 3: High-Availability Production
```
Hosts → JuiceFS Mounts → Redis Sentinel Cluster (metadata) + S3 (data)
```
Use for: Production workloads, 99.9%+ uptime requirements

### Pattern 4: Multi-Region Access
```
Region A: Hosts → JuiceFS Mounts ↘
                                    TiKV (metadata) + S3 Multi-Region (data)
Region B: Hosts → JuiceFS Mounts ↗
```
Use for: Global teams, disaster recovery, multi-cloud

## Notes

- This skill covers ONLY JuiceFS Community Edition (Open Source)
- All documentation is sourced from the official open source JuiceFS repository
- Reference files preserve the structure and examples from source docs
- JuiceFS Community Edition is under active development - check https://juicefs.com/docs/community for updates
- Community support available on GitHub: https://github.com/juicedata/juicefs
- For managed services, see JuiceFS Cloud (use the `juicefs-cloud` skill instead)

## Data Privacy & Control

JuiceFS Community Edition is open source software with complete data control:
- **Data storage**: Your data chunks are stored in YOUR chosen object storage (you control the location)
- **Metadata storage**: Your metadata is stored in YOUR chosen database (you control access)
- **Self-hosted**: All components run in your infrastructure
- **No external dependencies**: All data stays within your control
- **Full transparency**: Apache 2.0 license, inspect all code on GitHub
- **No phone-home**: Community Edition does not send usage data anywhere
- **Complete control**: Unlike managed services, you control every aspect of deployment and operation

## Updating

To refresh this skill with updated Community Edition documentation:
1. Pull latest changes from the JuiceFS repository: `/Users/qing.j/Projects/jfs/repo/juicefs/`
2. Copy updated markdown files from `docs/en/` to the skill `references/` directory
3. Update SKILL.md to reference any new documentation files
4. Recommended: Check https://juicefs.com/docs/community for new Community Edition features

**Note:** Only update with Community Edition documentation. Do not mix in Cloud or Enterprise documentation.
