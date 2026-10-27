# Operations

> pmcd is an experiment. This page describes how it behaves today and what is covered by tests. There are no procedures yet for replacing a node or changing the topology.

## Starting

```bash
pmcd -c /etc/pmcd/node.toml
```

Config: [Configuration](Configuration). The `[cluster]` section and `max_item_size` must be identical on all nodes; otherwise their `cluster_id` differs and they reject each other's traffic.

A normal start looks like this in the log:

```text
INFO initialized raft group shard=0 replicas=[1, 2, 3]          first replica only, first start only
INFO loaded snapshot path=… last=… items=…                      on restart, if a snapshot exists
INFO pmcd started cluster_id=… node=1 memcache=… grpc=… shards=6 local_shards=6 data=…
```

The node first binds both ports, so a busy port fails immediately without touching data. Then it starts gRPC, opens the shards and only then starts accepting memcached clients.

On the very first start of a cluster each shard is created by its first replica (see [Sharding](Sharding-and-Routing#shard-placement)). So every node that is the first replica of some shard must come up at least once — with at least as many shards as nodes, that is every node.

Example systemd unit (not part of the repository):

```ini
[Unit]
Description=pmcd
After=network-online.target

[Service]
ExecStart=/usr/local/bin/pmcd -c /etc/pmcd/node.toml
Restart=on-failure
LimitNOFILE=65536
Environment=RUST_LOG=info,openraft=warn

[Install]
WantedBy=multi-user.target
```

### Docker

A container image is published to `ghcr.io/bssth/persistent-memcached`. Tags, ports and volume layout are described in [Build and Releases](Build-and-Releases#docker). Keep `data_dir` on a persistent volume: the container file system is not durable storage.

## Stopping

- **SIGTERM or Ctrl-C** — the node logs `shutting down`, shuts down its Raft groups and exits. In-flight client requests are cut off: there is no graceful connection draining.
- **`kill -9`** — also safe for data: on the next start the torn WAL tail is cut, the snapshot is loaded and the log is replayed. Covered by `tests/recovery.sh`.

## Restarting a node

Start it again with the same config and the same `data_dir`. The node:

1. restores every shard from its snapshot and log;
2. contacts the leaders and catches up from the log;
3. if the leader has already deleted the needed part of the log (the node is more than `keep_logs` entries behind after a snapshot), receives the whole snapshot from the leader.

While the node was down, the other replicas served its shards. This is covered by `tests/cluster_test.py`: the restarted node catches up, and after another node is killed it carries the quorum and serves every key.

## Losing a node or a disk

- With `replication = 3` every shard survives losing one replica without data loss and, after a new leader is elected, without loss of availability.
- Losing two replicas of one shard makes the shard unavailable until one of them returns with its data.
- **Replacing a node with an empty disk has not been tested**, and pmcd has no Raft membership change. Starting a node with the same `id` on an empty `data_dir` is technically possible, but Raft is not designed for a node that forgot its vote and log — it is unsafe. For now the only reliable path is to bring the node back with its data.
- A damaged snapshot or a damaged middle of the WAL (not the tail) prevents the shard from opening: the node fails to start with `wal corrupted in …` or a snapshot error. There is no automatic rebuild of a replica from its peers.

## Disk and memory

**Memory.** All data of a shard is kept in memory on **every** replica. With `replication = 3` and three nodes, each node holds the whole data set. The accounted size per item is `key + value + 56` bytes; the real hash table overhead may differ. Building a snapshot needs little extra memory: a list of references to items is copied, not the items.

**Disk** per shard replica, roughly:

| What | How much |
|---|---|
| Snapshot | ≈ live data of the shard + 35 bytes of framing per item. While a new snapshot is being built, two exist briefly. |
| WAL | Entries since the last snapshot (up to `snapshot_logs`) plus `keep_logs` before it. Segments are deleted only whole, so add up to 64 MiB per shard. Each log entry carries the full value. |

With large values and a large `snapshot_logs`, the log can be much larger than the data: 100 000 entries of 100 KB each is ~10 GB of log per shard. Lower `snapshot_logs` for such workloads.

**fsync.** With `fsync = true`, write latency is bounded by the disk's fsync latency. On slow and virtual disks the difference is huge: on a dev machine under WSL2 one fsync took ≈ 470 ms. See [Storage](Storage-WAL-and-Snapshots#fsync-and-its-cost).

## Logging

pmcd logs to stdout via `tracing`. The level is set with `RUST_LOG`; the default is `info,openraft=warn`.

```bash
RUST_LOG=debug pmcd -c node.toml                  # everything in detail
RUST_LOG=info,openraft=info pmcd -c node.toml     # plus Raft events
```

Messages worth watching:

| Message | Level | Meaning |
|---|---|---|
| `cutting off damaged wal tail` | warn | A half-written WAL tail was cut at startup. Normal after `kill -9` or power loss. |
| `ignoring damaged metadata file` | warn | A metadata file (`vote`, `purged`, `committed`) failed its CRC and was ignored. A sign of disk trouble. |
| `failed to save committed index` | warn | Could not write the `committed` hint. Safe, but check the disk. |
| `built snapshot` / `installed snapshot` | info | A snapshot was built / received from the leader. |
| `request from a different cluster` | (in an RPC reply) | A peer with a different `[cluster]` section. Check the configs. |

## Monitoring

### `stats`

```bash
printf 'stats\r\n' | nc -q1 127.0.0.1 11211
```

On top of the standard memcached counters (see [Text Protocol](Text-Protocol#stats)):

| Field | Meaning |
|---|---|
| `pmcd_node_id` | Node id. |
| `pmcd_shards` | Total shards in the cluster. |
| `pmcd_local_shards` | Shards with a replica on this node. |
| `pmcd_leader_shards` | How many of them are led from this node. The sum over all nodes should equal `pmcd_shards`; if it is lower, some shards currently have no leader. |

Command counters are per node; `curr_items`/`bytes`/`total_items` are cluster-wide.

### `Cluster.Status`

The full shard state as seen by a node:

```bash
grpcurl -plaintext -import-path proto -proto pmc/cluster/v1/cluster.proto \
  127.0.0.1:11212 pmc.cluster.v1.Cluster/Status
```

The reply is a JSON string `{ "node_id": …, "shards": [ … ] }`. Per-shard fields:

| Field | Meaning |
|---|---|
| `id`, `replicas`, `slots` | Number, replicas, slot range `[first, last]`. |
| `local` | Whether this node has a replica. If not, the fields below are `null`. |
| `state` | Raft role of the replica: `Leader`, `Follower`, `Candidate`, … |
| `leader`, `term` | Current leader and term, as this replica sees them. |
| `last_applied` | Index of the last applied entry. |
| `log_first`, `log_last`, `log_bytes` | Index range and on-disk size of the WAL. |
| `items` | Items in the shard (including expired items not yet cleaned up). |

There are no Prometheus metrics yet.

## Backups

There is no backup tool and no tested restore procedure. What you can do today:

- **Cold backup.** Stop the node (SIGTERM), copy `data_dir` as a whole, start the node again. The copy is restored onto the same node: put it in `data_dir` and start the node with the same config.
- **Hot copy of snapshots.** A `*.snap` file appears atomically (rename after fsync), so any visible `.snap` is complete and verifiable by its CRC. But it reflects the state at snapshot time, without the log tail, and pmcd keeps only the latest one: copy it promptly, before a newer one replaces it.

In a cluster, replication itself protects against losing one node; backups are for operator mistakes and losing the whole cluster.

## Things not to do

| Action | What breaks |
|---|---|
| Change `cluster.shards` (or `--shards`) on existing data | Slots are remapped: keys end up in "foreign" shards and become invisible. The new shards are created empty. |
| Change `cluster.replication` or `cluster.nodes` on a live cluster | `cluster_id` changes, so nodes with the old config reject the new ones. Group membership is recorded in the Raft logs, and there is no membership change. |
| Use different `max_item_size` values on different nodes | It is part of `cluster_id`, so such nodes reject each other and shards lose quorum. To change it, restart all nodes with the new value. |
| Run two clusters with the same `cluster.name`, shards, replication and nodes | Their `cluster_id` is equal, so the protection against mixing logs does not kick in. Change `name`. |
| Delete or edit `vote`, `purged`, WAL segments or snapshots by hand | Breaks Raft guarantees: a node may vote twice or lose acknowledged writes. |
| Start a node with an empty `data_dir` in place of a lost one | See [Losing a node](#losing-a-node-or-a-disk). |
