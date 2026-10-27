# Configuration

pmcd reads one TOML file (`-c path/to/config.toml`). Without a file the defaults apply, which give a one-node cluster. Command-line flags override values from the file.

Source of truth: [`crates/pmcd/src/config.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/config.rs).

Every section uses `deny_unknown_fields`: a typo in a key name is a startup error, not a silently ignored setting.

## Top-level keys

| Key | Type | Default | Meaning |
|---|---|---|---|
| `node_id` | u64 | `1` | Id of this node. Must be > 0 and listed in `cluster.nodes`. |
| `data_dir` | path | `"data"` | Data directory: one `shard-NNNNN` subdirectory per local shard. See [Storage](Storage-WAL-and-Snapshots#data_dir-layout). |
| `memcache_listen` | string | `"0.0.0.0:11211"` | Address of the memcached text protocol. A host name is allowed. |
| `grpc_listen` | string | `"0.0.0.0:11212"` | Address of gRPC: the public API and node-to-node traffic (Raft, forwarding). Must be `IP:port`; host names are not accepted. |
| `max_item_size` | integer, bytes | `1048576` (1 MiB) | Maximum `key + value + 56 bytes` per item, like memcached `-I`. At least 1024. Part of `cluster_id`, so it **must be the same on all nodes**, see below. |
| `memory_limit_mb` | u64 | `0` | Memory limit for items on this node, 0 = unlimited. It covers all shard replicas on the node together, followers included. Above the limit, writes that add data get `SERVER_ERROR out of memory storing object`. See [Consistency](Consistency-Time-and-CAS#memory-limit). |
| `fsync` | bool | `true` | fsync the log before acknowledging a write. `false` is faster, but the latest writes may be lost on power failure. |
| `read_consistency` | `"leader"` \| `"linearizable"` | `"leader"` | `leader`: reads are served from the shard leader's memory. `linearizable`: before each read the leader confirms its leadership with a quorum (Raft read-index). See [Consistency](Consistency-Time-and-CAS#reads). |

## `[raft]`

Shared by all Raft groups of the node.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `heartbeat_ms` | u64 | `100` | Leader heartbeat interval. |
| `election_min_ms` | u64 | `500` | Lower bound of the randomized election timeout. |
| `election_max_ms` | u64 | `1000` | Upper bound. |
| `snapshot_logs` | u64 | `100000` | Build a shard snapshot after this many log entries since the previous one. |
| `keep_logs` | u64 | `5000` | Log entries kept after a snapshot, so a lagging replica can catch up from the log instead of downloading the whole snapshot. |

openraft validates the values (`Config::validate`): for example, the election timeout must be larger than the heartbeat and `election_min_ms` smaller than `election_max_ms`. An invalid combination is a startup error.

## `[cluster]`

| Key | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | `"pmcd"` | Cluster name; part of `cluster_id`. Different names keep two clusters on the same addresses from mixing their logs. |
| `shards` | u32 | `4` | Number of shards (Raft groups), 1 to 16384. |
| `replication` | integer | `3` | Replicas per shard, > 0. With fewer nodes, every node holds a replica. |
| `nodes` | array | `[]` | All nodes of the cluster. Empty means a one-node cluster of this node. |

### `[[cluster.nodes]]`

| Key | Type | Required | Meaning |
|---|---|---|---|
| `id` | u64 | yes | Node id. Duplicates are rejected. |
| `grpc` | string | yes | Address **other nodes** use to reach this node's gRPC listener. |
| `memcache` | string | no | Text protocol address. Informational only; not used for routing. |

If `nodes` is empty, pmcd adds itself: `id = node_id`, addresses from `grpc_listen` and `memcache_listen` with `0.0.0.0` replaced by `127.0.0.1`.

## Command-line flags

Source: [`crates/pmcd/src/main.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/main.rs).

| Flag | Overrides |
|---|---|
| `-c`, `--config <FILE>` | Path to the TOML file. Without it, defaults are used. |
| `--node-id <N>` | `node_id` |
| `--data-dir <DIR>` | `data_dir` |
| `-l`, `--listen <ADDR>` | `memcache_listen` |
| `--grpc <ADDR>` | `grpc_listen` (not the node's address in `cluster.nodes`!) |
| `--shards <N>` | `cluster.shards` |
| `--no-fsync` | `fsync = false` |
| `-h`, `--help` / `-V`, `--version` | Help and version. |

The flags make it easy to run several nodes from one config file; `scripts/cluster.sh` does exactly that.

## Example: three-node cluster

[`examples/cluster/node1.toml`](https://github.com/bssth/persistent-memcached/blob/main/examples/cluster/node1.toml):

```toml
node_id = 1
data_dir = "data/node1"
memcache_listen = "127.0.0.1:11211"
grpc_listen = "127.0.0.1:11212"
fsync = true
read_consistency = "leader"

[raft]
heartbeat_ms = 100
election_min_ms = 500
election_max_ms = 1000
snapshot_logs = 100000
keep_logs = 5000

[cluster]
name = "local-dev"
shards = 6
replication = 3

[[cluster.nodes]]
id = 1
grpc = "127.0.0.1:11212"
memcache = "127.0.0.1:11211"

[[cluster.nodes]]
id = 2
grpc = "127.0.0.1:11222"
memcache = "127.0.0.1:11221"

[[cluster.nodes]]
id = 3
grpc = "127.0.0.1:11232"
memcache = "127.0.0.1:11231"
```

Nodes 2 and 3 start from the same file:

```bash
pmcd -c examples/cluster/node1.toml
pmcd -c examples/cluster/node1.toml --node-id 2 --listen 127.0.0.1:11221 --grpc 127.0.0.1:11222 --data-dir data/node2
pmcd -c examples/cluster/node1.toml --node-id 3 --listen 127.0.0.1:11231 --grpc 127.0.0.1:11232 --data-dir data/node3
```

On real machines each node usually has its own file: only `node_id`, `data_dir` and `*_listen` differ, the `[cluster]` section is identical.

## Topology rules

The topology is **static**: it is derived entirely from `[cluster]` at startup and does not change while the cluster runs.

**`cluster_id`** is an FNV-1a hash of `cluster.name`, `cluster.shards`, `cluster.replication`, `max_item_size` and the node list (`id` and `grpc` of every node). It travels in every node-to-node request (`Cluster.Raft`, `Cluster.Execute`). A node with a different `cluster_id` answers `FAILED_PRECONDITION`: "request from a different cluster … check that [cluster] and max_item_size are the same on all nodes". The value is printed at startup: `pmcd started cluster_id=…`.

**Must be identical on all nodes:**

| What | Why |
|---|---|
| `cluster.name`, `cluster.shards`, `cluster.replication`, `cluster.nodes[*].id` and `.grpc` | They define the topology and make up `cluster_id`; otherwise nodes reject each other's traffic. |
| `max_item_size` | Applying a log entry checks the item size, so replicas with different limits would apply the same entry differently. It is part of `cluster_id`: a node with a different value is rejected instead of silently diverging. |
| `[raft]` | Not checked, but different timeouts within one group are a bad idea. |

`cluster_id` is not stored on disk. Changing `max_item_size` is therefore safe for the data: restart every node with the new value, and nodes with the old and the new value reject each other until all of them run the same one. Changing the topology values is a different matter, see the last paragraph.

**May differ:** `node_id`, `data_dir`, `memcache_listen`, `grpc_listen` (the listen address; the address other nodes use is in `cluster.nodes`), `fsync`, `memory_limit_mb`, `read_consistency`, `cluster.nodes[*].memcache`.

**Shard placement.** Nodes are sorted by `id`. Shard `s` lives on `replication` consecutive nodes starting with the `s`-th one (wrapping around) and owns the contiguous slot range `[s·16384/shards, (s+1)·16384/shards − 1]`. The first replica of a shard initializes its Raft group on the first start. Details and examples: [Sharding and Routing](Sharding-and-Routing).

**Do not change the topology on existing data**: a different shard count remaps slots, and the membership of each Raft group is recorded in its log. Slot migration and replica set changes do not exist yet — see [Limitations and Roadmap](Limitations-and-Roadmap).
