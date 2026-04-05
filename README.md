# NebulaCache

NebulaCache is a high-performance distributed in-memory cache built for low-latency and high-concurrency systems.

## Features

- Sub-millisecond latency (P99 < 5ms)
- Hybrid LRU-K + LFU eviction
- Automatic sharding & rebalancing
- TLS support
- Persistence (AOF + Snapshot)
- Prometheus metrics

## Installation

```bash
git clone https://github.com/aurora-labs/nebula-cache.git
cd nebula-cache
make build
```

## Quick Start

```bash
./nebula-cache --config configs/node.yaml
```bash
