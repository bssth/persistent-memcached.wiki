# pmcd — persistent, replicated, sharded memcached

**pmcd** is a memcached-compatible server written in Rust. Data survives restarts and `kill -9`, every shard is replicated with Raft, and keys are spread across shards with hash slots. Clients connect to any node of the cluster using the plain memcached text protocol (classic and meta commands) or gRPC.

> **Status: experiment / MVP.** The code works and is covered by tests: unit tests, a differential test against real memcached, a crash-recovery test with `kill -9`, and a cluster test that kills leaders. It has not been run in production. The cluster topology is static and cannot be changed on a live cluster. See [Limitations and Roadmap](Limitations-and-Roadmap).

## Key properties

| Property | How |
|---|---|
| Persistence | A segmented write-ahead log with CRC32C plus periodic snapshots of the state. A torn log tail is cut off on startup. |
| Replication | One Raft group ([openraft](https://github.com/databendlabs/openraft) 0.9) per shard. A write is acknowledged once it is on disk on a majority of the shard's replicas. |
| Sharding | 16384 slots, `CRC16(key) % 16384`, `{...}` hash tags — the same scheme as Redis Cluster. |
| Any node is an entry point | If the shard leader lives on another node, the request is forwarded to it over internal gRPC. `get k1 k2 …` is split by shard and executed in parallel. |
| Protocols | memcached text (classic + meta `mg ms md ma mn me`) on port 11211; gRPC `pmc.v1.Memcache` on port 11212. |
| Compatibility | Targets memcached 1.6.40+. In the differential test 36 of 37 scenarios match memcached 1.6.45 byte for byte; the remaining one is a bug in memcached itself. |
| CAS | The index of the Raft log entry: unique within a shard, monotonic, survives restarts and leader changes. |
| Determinism | State changes only by applying the log. Time comes from the leader's timestamp in each entry, not from the replica's local clock. |

Deliberately missing: eviction (LRU) — pmcd is a store, not a cache — the memcached binary protocol and UDP.

## Wiki map

**Getting started**
- [Quick Start](Quick-Start) — build, single node, local three-node cluster.
- [Configuration](Configuration) — every TOML key, command-line flags, topology rules.
- [Build and Releases](Build-and-Releases) — CI, release binaries, Docker image.

**Protocols**
- [Text Protocol](Text-Protocol) — commands, meta flags, limits, differences from memcached.
- [gRPC API](gRPC-API) — the `pmc.v1.Memcache` service, grpcurl examples.

**Internals**
- [Architecture](Architecture) — layers, crates, request path, development stages.
- [Storage: WAL and Snapshots](Storage-WAL-and-Snapshots) — on-disk formats byte by byte, recovery.
- [Replication: Raft](Replication-Raft) — Raft per shard, determinism, transport.
- [Sharding and Routing](Sharding-and-Routing) — slots, shard placement, forwarding.
- [Consistency, Time and CAS](Consistency-Time-and-CAS) — what is guaranteed and what is not.

**Running and developing**
- [Operations](Operations) — start, stop, node failure, disk, logs, monitoring.
- [Testing](Testing) — unit tests, comparison with memcached, recovery and cluster tests.
- [Limitations and Roadmap](Limitations-and-Roadmap).

## Source

Repository: [bssth/persistent-memcached](https://github.com/bssth/persistent-memcached).
