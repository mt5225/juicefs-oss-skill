# JuiceFS Community Edition (Open Source) Skill

A Claude Code skill for working with JuiceFS Community Edition - a high-performance, open-source distributed file system designed for cloud environments.

## Overview

This skill provides comprehensive assistance with the self-hosted, open-source version of JuiceFS. It covers:

- **Self-hosting distributed file systems** with object storage backends (S3, MinIO, etc.)
- **Data-metadata separation architecture** understanding and implementation
- **Metadata engine configuration** (Redis, MySQL, PostgreSQL, TiKV, SQLite)
- **POSIX-compliant file system** deployment and optimization
- **Big data & ML workflows** integration
- **Multi-region file access** with self-managed infrastructure

## Scope

**IMPORTANT:** This skill covers ONLY JuiceFS Community Edition (Open Source).

This is NOT for JuiceFS Cloud or JuiceFS Enterprise Edition. For managed JuiceFS services, use the `juicefs-cloud` skill instead.

## Quick Start

```bash
# Install JuiceFS
curl -sSL https://d.juicefs.com/install | sh -

# Create a test file system with SQLite (no external dependencies)
juicefs format sqlite3://test.db test-fs

# Mount it
mkdir /tmp/jfs
juicefs mount sqlite3://test.db /tmp/jfs

# Use it like a normal directory
echo "Hello JuiceFS" > /tmp/jfs/hello.txt
```

## Key Features

- **Elastic & Scalable** - Grows with your data without capacity planning
- **High Performance** - Optimized for large-scale I/O operations
- **Cost Effective** - Leverage object storage pricing (~$0.02/GB/month)
- **Cloud Native** - Designed for cloud environments and containers
- **Open Source** - Apache 2.0 license, full control over deployment
- **POSIX Compatible** - Mount and use like a local disk
- **Data Privacy** - Your data stays in your chosen storage

## Architecture

JuiceFS uses a data-metadata separation architecture:

- **Data**: Stored as chunks in object storage (S3, MinIO, Ceph, etc.)
- **Metadata**: Stored in databases (Redis, MySQL, PostgreSQL, TiKV, SQLite)

This separation enables massive scalability and flexibility while maintaining POSIX compatibility.

## Common Use Cases

1. **Big Data Storage** - Massive datasets for analytics and processing
2. **Machine Learning** - Training data, model storage, and experiment tracking
3. **Shared File Storage** - Multi-host, multi-region collaborative access
4. **Data Archiving** - Low-cost, long-term data retention
5. **DevOps Workloads** - CI/CD artifacts, container images, build caches

## Documentation

The `references/` directory contains comprehensive documentation from the official JuiceFS repository, including:

- Architecture and design principles
- Installation and setup guides
- Metadata engine configuration
- Object storage backend setup
- Performance optimization
- Monitoring and troubleshooting
- Production deployment best practices

## Resources

- **Official Documentation**: https://juicefs.com/docs/community
- **GitHub Repository**: https://github.com/juicedata/juicefs
- **Community Support**: GitHub Issues

## License

This skill documents JuiceFS Community Edition, which is open source software licensed under Apache 2.0.
