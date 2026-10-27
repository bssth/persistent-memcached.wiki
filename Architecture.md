# Architecture

pmcd is a persistent, replicated, sharded memcached. It is compatible with the plain memcached text protocol (classic + meta commands) and offers a gRPC API. The memcached binary protocol (deprecated upstream) is not supported.

## Layers

```mermaid
flowchart TD
    C1["memcached client<br/>(text, :11211)"] --> P["pmc-proto<br/>incremental parser"]
    C2["gRPC client<br/>(pmc.v1.Memcache, :11212)"] --> G["tonic service"]
    P --> R["Router<br/>key → slot → shard"]
    G --> R
    R -->|"shard leader is here"| S["Shard::execute"]
    R -->|"leader is on another node"| F["gRPC Cluster.Execute<br/>→ that node"]
    S -->|"read"| M["in-memory Store<br/>(pmc-store)"]
    S -->|"write"| RA["openraft: propose"]
    RA --> W["Raft log = WAL<br/>(segments, CRC32C)"]
    RA -->|"AppendEntries<br/>Cluster.Raft"| PEERS["shard replicas<br/>on other nodes"]
    W -->|"committed by a majority"| AP["StateMachine::apply"]
    AP --> M
    AP -->|"every snapshot_logs entries"| SN["snapshot → log truncation"]
```

Every shard on a node is a separate Raft group with its own log, its own snapshots and its own in-memory `Store`. All groups of a node share one gRPC port and one connection pool to the other nodes.

## Crates

| Crate | Contents | IO |
|---|---|---|
| [`pmc-store`](https://github.com/bssth/persistent-memcached/tree/main/crates/pmc-store) | `Item`, `Write{now, op}`/`Op`/`Reply`, the deterministic state machine `Store`, the snapshot format, the segmented WAL, memcached-style number parsing | files only |
| [`pmc-proto`](https://github.com/bssth/persistent-memcached/tree/main/crates/pmc-proto) | Incremental zero-copy parser for the text protocol (classic + meta) and the reply encoder | none |
| [`pmcd`](https://github.com/bssth/persistent-memcached/tree/main/crates/pmcd) | The binary: tokio server, gRPC (tonic), Raft (openraft), topology and slots, routing, stats | network, files |

Modules of `pmcd`:

| Module | Role |
|---|---|
| [`main.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/main.rs) | Flags, startup and shutdown order. |
| [`config.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/config.rs) | TOML config. |
| [`cluster.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/cluster.rs) | CRC16, slots, shard placement, `cluster_id`. |
| [`router.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/router.rs) | Where to run an operation: locally or forwarded; retries; fan-out. |
| [`shard.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/shard.rs) | A shard replica: Raft + `Store`, reads, writes, background maintenance. |
| [`raft/`](https://github.com/bssth/persistent-memcached/tree/main/crates/pmcd/src/raft) | openraft glue: log storage on top of the WAL, state machine with snapshots, network transport. |
| [`mc.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/mc.rs) | Text protocol server. |
| [`grpc.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/grpc.rs) | gRPC services: public `Memcache` and internal `Cluster`. |
| [`stats.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/stats.rs) | Counters for `stats`. |

## Core ideas

- **Log + snapshot.** The Raft log *is* the write-ahead log: segmented files with CRC32C framing. Periodically the whole state machine is dumped into a snapshot and the log before it is truncated. Startup = load the latest snapshot, then apply the committed log entries after it. Details: [Storage: WAL and Snapshots](Storage-WAL-and-Snapshots).
- **Deterministic state machine.** Every replica applies the same log, so `apply` never looks at local clocks. The leader stamps each command with its time; `apply_time = max(entry.now, last apply_time)` is monotonic and identical on all replicas. An item is expired when `exptime != 0 && exptime <= apply_time`. **CAS unique = index of the Raft entry** that last modified the item: unique, monotonic and deterministic without a separate counter. Details: [Replication: Raft](Replication-Raft#deterministic-apply).
- **Local, non-replicated state is kept apart.** Access metadata (`mg h`, `mg l`) is per replica. Physically removing expired items is a local cleanup that is safe because items dead at `apply_time` stay dead for every later write. The leader periodically writes `Tick` so time moves even without client writes.
- **Reads from the leader.** By default the shard leader answers from its in-memory state (fast, like memcached). `read_consistency = linearizable` adds a Raft read-index (`ensure_linearizable`) before each read — more expensive, but strict. Details: [Consistency, Time and CAS](Consistency-Time-and-CAS).
- **Hash slots.** 16384 slots, `slot = crc16(key) % 16384` as in Redis Cluster, with `{...}` hash tags. The map is static and derived from the config. Any node accepts any client; requests go to the shard leader over internal gRPC (`Cluster.Execute`, at most 3 hops). `get k1 k2 …` is split by shard in parallel and reassembled in request order; `flush_all` and `stats` fan out to all shards. Details: [Sharding and Routing](Sharding-and-Routing).
- **`cluster_id`.** A hash of the topology, carried by every node-to-node RPC. A node with a different configuration is rejected, so two clusters on the same addresses never mix their logs.

## Write path

Example: a client sends `set` to node 2, while node 1 leads the key's shard.

```mermaid
sequenceDiagram
    participant Cl as Client
    participant N2 as Node 2 (follower)
    participant N1 as Node 1 (shard leader)
    participant N3 as Node 3 (follower)
    Cl->>N2: set k 0 0 5 / hello
    N2->>N2: Router: slot(k) → shard s; local replica is not the leader
    N2->>N1: Cluster.Execute(shard s, Write(Store), hops=1)
    N1->>N1: memory limit check; client_write(Write{now, op})
    N1->>N1: WAL append + fsync
    par replication
        N1->>N2: Cluster.Raft APPEND
        N1->>N3: Cluster.Raft APPEND
    end
    N2-->>N1: ok (after fsync)
    N1->>N1: commit (majority) → apply → Reply::Stored{cas = log index}
    N1-->>N2: ExecuteReply
    N2-->>Cl: STORED
    N3-->>N1: ok
```

A read (`get`) takes the same route to the leader but does not touch the log: the leader answers from memory. In `linearizable` mode the leader first confirms its leadership with a quorum.

## Node startup order

1. Read the config, apply flags, validate the topology.
2. Bind **both** ports (gRPC and memcached) right away: a busy port fails before any data is touched.
3. Start gRPC first: other nodes need it to elect leaders while this node's shards are still opening.
4. Open local shards in parallel: the WAL (cutting a torn tail), Raft metadata, the latest snapshot. The first replica of a shard initializes its Raft group if it does not exist yet.
5. Start per-shard background maintenance (Tick, cleanup of expired items).
6. Start accepting memcached clients.

Shutdown: on SIGTERM or Ctrl-C the node shuts down its Raft groups and exits. `kill -9` is also safe — data is recovered from the WAL and snapshots, see [Storage](Storage-WAL-and-Snapshots#crash-recovery).

## Execution model

- Multi-threaded tokio runtime. One connection is one task; its requests run in order.
- `Store` has 256 stripes (`RwLock<hashbrown::HashMap>`) chosen by key hash. Reads of different keys do not block each other or writes to other stripes.
- WAL writes and fsync run in `block_in_place`; snapshot writing and expired-item cleanup run in `spawn_blocking`.
- One `append` call from openraft is one file write and one fsync for the whole batch. On followers a batch is up to 64 entries from a single `AppendEntries` (`max_payload_entries`), so under load one fsync covers many writes.

## Development stages

1. ✅ Store + WAL + snapshots, text protocol (classic + meta), gRPC API.
2. ✅ Raft per shard (openraft 0.9): the WAL is the Raft log storage, snapshots are openraft snapshots.
3. ✅ Many shards per cluster: slots, forwarding, fan-out, failover.
4. Next: keep the slot map in a meta Raft group and migrate slots between shards (today the topology is fixed at bootstrap), replica set changes, follower reads, pipelining of writes within one connection, Prometheus metrics, TLS. See [Limitations and Roadmap](Limitations-and-Roadmap).

## Further reading

- [Storage: WAL and Snapshots](Storage-WAL-and-Snapshots)
- [Replication: Raft](Replication-Raft)
- [Sharding and Routing](Sharding-and-Routing)
- [Consistency, Time and CAS](Consistency-Time-and-CAS)
