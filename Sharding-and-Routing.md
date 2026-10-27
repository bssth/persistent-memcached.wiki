# Sharding and Routing

Code: [`crates/pmcd/src/cluster.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/cluster.rs) (slots and placement), [`crates/pmcd/src/router.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/router.rs) (routing).

## Slots

Same scheme as Redis Cluster:

- the key space is **16384 slots**;
- `slot = CRC16(key) % 16384`, where CRC16 is CCITT/XMODEM (polynomial `0x1021`, initial value 0). The reference values from the Redis spec are checked by a unit test: `CRC16("123456789") = 0x31C3`, `slot("foo") = 12182`;
- **hash tags**: if the key contains `{…}` with non-empty contents, only the contents of the first such pair of braces are hashed. `user:{42}:name` and `user:{42}:age` land in the same slot, and therefore in the same shard. Empty braces `{}` are not a tag — the whole key is hashed.

Hash tags help when a group of keys should live in one shard: a multi-key `get` over them then goes to one Raft group in a single request.

## Shard placement

The topology is static and derived from the `[cluster]` config identically on every node:

- **Shard slots.** Shard `s` out of `N` owns `[⌊s·16384/N⌋, ⌊(s+1)·16384/N⌋ − 1]`.
- **Shard replicas.** Nodes are sorted by `id` into a list `ids`. Replicas of shard `s` are `ids[(s + j) mod len(ids)]` for `j = 0 … r−1`, where `r = min(replication, number of nodes)` — that is, `r` consecutive nodes starting with the `s`-th, wrapping around.
- **The first replica** (`j = 0`) creates the shard's Raft group on the first start.

Example from [`examples/cluster/node1.toml`](https://github.com/bssth/persistent-memcached/blob/main/examples/cluster/node1.toml): 3 nodes, 6 shards, `replication = 3`:

| Shard | Slots | Replicas (first = initializer) |
|---|---|---|
| 0 | 0–2729 | 1, 2, 3 |
| 1 | 2730–5460 | 2, 3, 1 |
| 2 | 5461–8191 | 3, 1, 2 |
| 3 | 8192–10921 | 1, 2, 3 |
| 4 | 10922–13652 | 2, 3, 1 |
| 5 | 13653–16383 | 3, 1, 2 |

Every node holds all 6 shards, and the initial leaders usually end up two per node.

Example with 4 nodes, 4 shards and `replication = 3`: shard 0 has slots 0–4095 on nodes 1, 2, 3; shard 3 has slots 12288–16383 on nodes 4, 1, 2. Each node holds 3 of the 4 shards.

For an even spread, make the shard count a multiple of the node count. Many shards per node is fine: each group is lightweight, and leadership spreads more evenly across nodes.

## Routing

Every node has a `Router`. For an operation on shard `s` it does this:

```mermaid
flowchart TD
    A["operation on shard s"] --> B{"local replica<br/>of s?"}
    B -->|yes| C["execute locally"]
    C -->|"success / error"| R["reply"]
    C -->|"NotLeader {leader}"| D{"leader known<br/>and not me?"}
    B -->|no| H["leader = hint<br/>for shard s"]
    H --> D
    D -->|yes| F["Cluster.Execute → leader<br/>hops + 1"]
    D -->|no| G{"no local<br/>replica?"}
    G -->|yes| E["pick a replica of s<br/>round-robin"]
    G -->|"no: election running"| W
    E --> F
    F -->|success| U["remember the hint"] --> R
    F -->|"NotLeader / unreachable"| W["sleep 20·min(n,10) ms,<br/>retry (up to 30 attempts)"]
    W --> B
```

Details:

- **Leader hints.** For every shard a node remembers the last known leader. The hint is updated after a successful forward and from `NotLeader { leader }` replies. The next request to a shard without a local replica goes straight to the leader.
- **Forwarding.** `Cluster.Execute { shard, payload, hops, cluster_id }`, where `payload` is the operation (`ShardOp`) in postcard; timeout 10 s. The receiving node runs it through its own `Router` with the increased `hops`.
- **Loop protection.** At most 3 forwards (`MAX_HOPS`). A node that received a forwarded request does not retry: if the leader has changed, it returns `NotLeader` with a hint right away, and the **originating** node retries.
- **Retries.** The originating node makes up to 30 attempts (`MAX_ATTEMPTS`) with pauses of 20, 40, … 200 ms — about 5 seconds for a new leader to be elected. After that the client gets `SERVER_ERROR not the shard leader` (`UNAVAILABLE` in gRPC).
- **Followers do not serve reads.** A read on a follower returns `NotLeader`, and the request goes to the leader. See [Consistency](Consistency-Time-and-CAS#reads).

### Shard operations

| `ShardOp` | Purpose |
|---|---|
| `Write(Op)` | Any write: goes through Raft. |
| `Get { keys, bump }` | Read several keys of one shard. |
| `MetaGet { key, touch, vivify, recache, bump }` | `mg`: a local read, or a Raft write if the state must change. |
| `Stats` | Item counters of the shard. |

## Multi-get and fan-out

- **`get k1 k2 …`** (and gRPC `Get`): keys are grouped by shard, one `Get` is sent per shard, and all shards are queried **in parallel**. Replies are reassembled in the original key order. If any shard returns an error, the whole command fails.
- **`gat`/`gats`** and gRPC `Get` with `touch_exptime`: every key is a separate Raft write, one after another.
- **`flush_all`** goes to all shards in parallel; each shard writes `Flush` to its own log. This is **not atomic** across shards: if one shard is unavailable, the others are already flushed while the client gets an error.
- **`stats`** collects `curr_items`, `bytes`, `total_items` from all shards in parallel and sums them. If the node has a local replica of a shard, that replica's numbers are used (even if it is a follower); unavailable shards are skipped.
