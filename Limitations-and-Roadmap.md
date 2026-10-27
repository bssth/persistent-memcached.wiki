# Limitations and Roadmap

pmcd is an experiment at the MVP stage. Everything below is known and deliberate for now.

## Done

1. ✅ Store + WAL + snapshots, text protocol (classic + meta), gRPC API.
2. ✅ Raft per shard (openraft 0.9): the WAL is the Raft log storage, snapshots are openraft snapshots.
3. ✅ Many shards per cluster: slots, forwarding, fan-out, failover.

## Current limitations

### Cluster

| Limitation | Consequence |
|---|---|
| **Static topology.** The slot map and shard placement are derived from the config at bootstrap. | Shard count, replication factor and node list cannot change on existing data. See [Operations](Operations#things-not-to-do). |
| **No slot migration** between shards. | No resharding; no rebalancing when nodes are added. |
| **No replica set changes** (Raft membership change). | A node cannot be added, removed or replaced safely. A node lost together with its disk cannot be rebuilt by a tested procedure. |
| **No follower reads.** | All reads of a shard go to its leader. |
| Bootstrap needs the first replica of each shard to start at least once. | On a brand-new cluster, shards whose first replica never started stay unavailable. |
| `cluster_id` does not include `max_item_size`. | Different values on different nodes go unnoticed and make replicas diverge. |

### Protocol and server

| Limitation | Consequence |
|---|---|
| **No eviction (LRU).** `memory_limit_mb` only rejects new data, and it is enforced per shard, not per node. | Plan memory per node as `shards_on_node × data per shard`. |
| **No pipelining of writes within one connection.** Requests on a connection run strictly one after another. | Per-connection write throughput is bounded by commit latency (with fsync, by disk fsync latency). Use several connections. |
| `gat`/`gats` and gRPC `Get` with `touch_exptime` touch keys one by one. | Slower for many keys. |
| Meta flag `E` (explicit CAS) is not supported. | `CLIENT_ERROR invalid flag`. |
| Handed-out lease tokens (`W`) are not stored in snapshots. | After a restart or snapshot install, a token may be handed out twice. |
| Partial `stats`: `stats items/slabs/sizes/conns` are empty, `stats reset` resets nothing, `get_expired`/`get_flushed`/`rusage_*` are zeros. | Monitoring tools that rely on them see zeros. |
| `verbosity` and `cache_memlimit` are accepted but change nothing. | |
| No binary protocol, UDP, unix sockets, TLS, authentication. | Run pmcd in a trusted network. |
| No Prometheus metrics. | Use `stats` and `Cluster.Status`. |
| No graceful connection draining on shutdown. | In-flight requests are cut off on SIGTERM (data stays safe). |
| Tested on Linux (including WSL2) only. | |

Full list of protocol differences: [Text Protocol](Text-Protocol#differences-from-memcached-1645).

## Roadmap (stage 4)

- **Slot map in a meta Raft group** and **slot migration between shards** — today the topology is fixed at bootstrap.
- **Replica set changes**: adding, removing and replacing replicas through Raft membership change.
- **Follower reads.**
- **Pipelining of writes within one connection.**
- **Prometheus metrics.**
- **TLS.**
