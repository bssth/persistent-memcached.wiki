# Replication: Raft per Shard

Every shard is a separate Raft group built on [openraft](https://github.com/databendlabs/openraft) `0.9.25` (feature `storage-v2`). The groups are independent: each has its own leader, term, log and snapshots. Leaders of different shards are spread across nodes, so writes load the cluster evenly, and a node failure only affects the shards it was leading.

Code: [`crates/pmcd/src/raft/`](https://github.com/bssth/persistent-memcached/tree/main/crates/pmcd/src/raft), [`crates/pmcd/src/shard.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/shard.rs).

## What goes into the log

```rust
// pmc-store/src/item.rs
pub struct Write { pub now: u64, pub op: Op }   // now = the leader's unix seconds

pub enum Op {
    Store  { mode, key, value, flags, exptime, cas, invalidate },  // set/add/replace/append/prepend/cas, ms
    Delete { key, cas, invalidate, exptime, remove_value },         // delete, md
    Arith  { key, incr, delta, cas, vivify, exptime },              // incr/decr, ma
    Touch  { key, exptime },                                        // touch, gat
    MetaGet{ key, touch, vivify, recache },                         // mg that changes state
    Flush  { delay },                                               // flush_all
    Tick,                                                           // advances time
}
```

openraft types (`declare_raft_types!`): entry data is `pmc_store::Write`, the response is `pmc_store::Reply`, `NodeId = u64`, the node is `NodeInfo { grpc, memcache }`, snapshot data is a file (`tokio::fs::File`).

The log holds the **intent** — the client's arguments plus the leader's time — not a computed value: append, incr and the CAS check are evaluated when the entry is applied. That is why all replicas must apply an entry identically.

## Deterministic apply

`Store::apply(index, &Write)` depends only on the current state, the entry index and the entry itself:

- **Time.** `apply_time = max(entry.now, previous apply_time)`. Shard time is monotonic and identical on all replicas, even if leaders' clocks differ or jump backwards. Relative TTLs are resolved against `apply_time`, and expiry during apply is checked against it too.
- **CAS** = the entry index. There is no separate counter.
- **No local clocks and no randomness** inside `apply`.
- **Exact digits for `incr`/`decr`.** memcached sometimes pads the number with spaces depending on reference counts; pmcd always stores exactly the digits.

What lives **outside** the replicated state:
- access information (`mg h`, `mg l`, `me la=`/`fetch=`) is local to a replica and not replicated;
- physically removing expired items is a local cleanup (see below) and does not affect the outcome of later writes.

Applying an entry also depends on `max_item_size`, so it is part of `cluster_id`: nodes with different limits reject each other instead of diverging (see [Configuration](Configuration#topology-rules)). Snapshots carry the complete item state, including the meta protocol's "token handed out" mark, so a replica restored from a snapshot is in exactly the state it would reach by applying the log (see [Text Protocol](Text-Protocol#leases-and-stale-values)).

## Write path

1. The node that received the request finds the key's shard. If its local replica is the leader, it handles the request; otherwise the request goes to the leader (see [Routing](Sharding-and-Routing#routing)).
2. The leader checks the memory limit (only for writes that add data) and calls `client_write(Write { now: unix_now(), op })`.
3. openraft writes the entry to its WAL (with fsync if enabled on that node) and sends `AppendEntries` to the followers, at most 64 entries per RPC.
4. Followers write the entry to their WAL (fsync per their own setting) and acknowledge.
5. Once the entry is on disk on a majority, it is committed. The leader applies it to the `Store` and answers the client with the result of `apply` (`Reply`). Followers apply it as they learn about the commit.

`client_write` returns after the entry is applied on the leader, so the next read from the leader sees the write.

## Snapshots through openraft

A pmcd snapshot is the openraft snapshot:

- `get_snapshot_builder` copies the list of live items between two applied entries (point in time);
- `build_snapshot` writes the file in the `PMCSNAP1` format; openraft's `SnapshotMeta` (last log id, membership, snapshot id) is stored in the file header;
- `install_snapshot` on a follower replaces the in-memory state with the received file;
- `get_current_snapshot` returns the latest file.

Policy: `SnapshotPolicy::LogsSinceLast(snapshot_logs)`; `keep_logs` entries stay in the log after a snapshot. Format and details: [Storage: WAL and Snapshots](Storage-WAL-and-Snapshots#snapshot).

## Background maintenance

Once a second, on every shard:

- **Tick.** Every 5 seconds the leader checks whether the replicated time lags the clock by more than 5 seconds (no writes for a while). If so, it writes `Op::Tick` to the log, so shard time advances even without client writes.
- **Cleanup.** 1/16 of the `Store` stripes are scanned (a full pass takes 16 seconds), and items dead as of `apply_time` — expired or killed by `flush_all` — are physically removed. This is safe to do locally and concurrently with apply: an item dead at `apply_time` stays dead for every future write.

## Network transport

Raft traffic goes through the internal gRPC service `pmc.cluster.v1.Cluster`, method `Raft`:

```protobuf
message RaftRequest {
  uint32 shard = 1;       // Raft group number
  RaftKind kind = 2;      // APPEND | VOTE | SNAPSHOT
  bytes payload = 3;      // openraft request in postcard
  uint64 cluster_id = 4;  // topology hash
}
```

- The reply is a postcard-encoded `WireResult`: `Ok(response)`, `Fatal(openraft fatal error)` or `Api(API error)`.
- All shards of a node use one gRPC port and one HTTP/2 connection per peer: channels are created lazily and reused. Connect timeout 2 s, HTTP/2 keep-alive every 10 s, `TCP_NODELAY`.
- The timeout of each RPC comes from openraft (`hard_ttl`). A transport error is reported to openraft as "unreachable", and openraft backs off before retrying.
- The message size limit is 256 MiB both ways: a batch of entries can carry many 1 MiB values.

### `cluster_id` check

Every `Raft` and `Execute` request carries `cluster_id`. The receiving node compares it with its own and answers `FAILED_PRECONDITION` on a mismatch. This way two clusters on the same addresses (or a leftover process from a previous run) cannot mix their Raft logs. This is not hypothetical: during testing, a stray single-node pmcd left on the same ports sent the cluster foreign Raft messages and openraft panicked. With `cluster_id` such requests are rejected.

## Group bootstrap

A group's membership is all replicas of the shard, all of them voters. The group is created by the shard's **first replica** (in placement order): at startup, if the group is not initialized yet, it calls `initialize` with all replicas. The other replicas start uninitialized and learn the membership from the leader. If initialization already happened, the call does nothing.

Consequence: on the very first start of a cluster the first replicas of all shards must come up. After that any node can go down and come back.

Changing a group's membership (adding or removing a replica) is not implemented — see [Limitations and Roadmap](Limitations-and-Roadmap).

## Timeouts

| Parameter | Default | Effect |
|---|---|---|
| `raft.heartbeat_ms` | 100 | How often the leader sends heartbeats. |
| `raft.election_min_ms` / `election_max_ms` | 500 / 1000 | How long a follower waits without hearing from the leader before starting an election. Determines failover time. |

## Node failure

- Shards led by the failed node lose their leader. After the election timeout the remaining replicas elect a new one, provided they are a majority (with `replication = 3` a shard survives losing one node).
- While the election is running, the node that received a request retries it: up to 30 attempts with pauses of 20, 40, … 200 ms (about 5 seconds in total), then it answers `SERVER_ERROR not the shard leader`.
- Shards where the failed node was a follower keep working without a pause.
- Acknowledged writes are not lost: they are already on disk on a majority.
- A returning node catches up with the leader from the log; if the leader has already deleted the needed part of the log, it receives a snapshot.

Measured with [`tests/cluster_test.py`](https://github.com/bssth/persistent-memcached/blob/main/tests/cluster_test.py) on a dev machine (WSL, three nodes on one machine, data on tmpfs): after killing the node that led the most shards, a write of the test key succeeded after ~0.02 s; after a second kill, after ~1.53 s, which matches the election timeout. No acknowledged write was lost in either case. Failover time for a given key depends on whether the killed node led that key's shard.
