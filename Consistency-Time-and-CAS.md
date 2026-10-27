# Consistency, Time and CAS

## Summary

| Guarantee | Provided? |
|---|---|
| An acknowledged write survives the failure of a minority of the shard's replicas | Yes. With `fsync = true`, power loss too. |
| Writes to one key are ordered identically on all replicas | Yes: a single Raft log per shard. |
| Read-your-writes | Yes in normal operation: a write is applied on the leader before the reply, and reads go to the leader. |
| Linearizable reads | Only with `read_consistency = "linearizable"`. |
| Atomic multi-key operations | No. A multi-key `get` reads shards independently; `flush_all` is applied to each shard separately. |
| Transactions | No. Use CAS for conditional writes. |

## Writes

Every change goes through the Raft log of the key's shard: a write is acknowledged once it is on disk on a majority of replicas and applied on the leader. All replicas apply entries in the same order, and apply is deterministic (see [Replication](Replication-Raft#deterministic-apply)), so replicas converge to the same state.

If the client did not get a reply (timeout, dropped connection, `SERVER_ERROR` during an election), the write **may** have been applied. Retrying a non-idempotent operation (`incr`, `append`) may apply it twice. CAS usually helps.

## Reads

Followers do not answer reads; the shard leader always serves them.

| `read_consistency` | How | Risk |
|---|---|---|
| `leader` (default) | The node that believes it leads the shard answers from memory. | A short stale read is possible in two cases. **(1)** Network partition: the old leader has not yet noticed it was deposed while the new one already accepted writes. **(2)** Right after an election: the new leader has not yet applied the whole committed tail of the log. |
| `linearizable` | Before each read the leader confirms its leadership with a quorum and waits until the commit index is applied (Raft read-index, `ensure_linearizable`). | More expensive: an extra quorum round trip per shard read. A multi-key `get` over several shards does one confirmation per shard. |

An `mg` that changes state (`T`, `N` on a miss, handing out `W`) is a write and goes through the log in either mode.

## Time and TTL

### Replicated time

pmcd does not trust the replicas' local clocks:

1. The leader stamps every entry with its time: `Write { now: unix_now(), op }`.
2. On apply, shard time is `apply_time = max(entry.now, previous apply_time)`. It is monotonic and identical on all replicas.
3. A relative exptime becomes an absolute time computed from `apply_time`. On writes and any other modification, expiry is checked against `apply_time`.
4. When there are no writes, the leader writes `Tick` about every 5 seconds so shard time keeps moving.

### Reads and expiry

On reads an item is considered expired against `max(leader clock, apply_time)`. Otherwise, in a shard nobody writes to, a key would outlive its TTL until the next `Tick`. Applying the log still never looks at local clocks.

Expired items are physically removed by the background cleanup (a full pass over the shard takes ~16 seconds) based on `apply_time`. Until then they occupy memory and are counted in `bytes`/`curr_items` of `stats`, but reads do not see them.

### Clock skew

- The new leader's clock is **behind**: `apply_time` does not go back (it takes the maximum), but it stands still until the leader's clock catches up. TTLs of new writes count from that time, so keys live a bit longer.
- The new leader's clock is **ahead**: shard time jumps forward and items expire early, by the amount of skew.

Keep node clocks synchronized (NTP/chrony).

### The 30-day rule

As in memcached: an `exptime` above 2 592 000 seconds (30 days) is an absolute unix time; up to and including that, relative seconds; 0 means never; negative means expired immediately. The same rule applies to the `flush_all` delay.

## CAS

**CAS unique = index of the Raft log entry that last modified the item.**

- Unique and strictly increasing within a shard; a key lives in exactly one shard, so that is enough for CAS checks.
- Different shards may produce equal CAS values — comparing CAS values of different keys is meaningless (the same is true in memcached).
- Survives restarts and leader changes: the index is in the log and the snapshot; there is no separate counter.
- CAS 0 never matches: items always have CAS ≥ 1.

| Changes CAS | Does not change CAS |
|---|---|
| `set` `add` `replace` `append` `prepend` `cas`, `ms` | `get`/`gets`, `touch`, `gat`/`gats`, `mg T` |
| `incr`/`decr`, `ma` | `md x` (without `I`) |
| `md I` | |
| autovivify `mg N`, `ma N` | |

The meta flag `E` (assign a CAS explicitly) is not supported: a client-chosen CAS would break "CAS = entry index".

## flush_all

`flush_all [delay]` is sent to every shard; each shard writes `Flush { delay }` to its log and applies it like this:

- **No delay** (0 or negative): the shard records `flush_index` = the index of this entry. Everything with `cas < flush_index` is dead, i.e. everything written before the `flush_all`. Items written after it are alive, even within the same second.
- **With a delay**: the shard records the deadline `flush_at` (a delay above 30 days is an absolute time). After the deadline, items with `stored_at < flush_at` are dead — including items written while waiting, as in memcached. Items written after the deadline are alive.
- **Only one delayed flush is pending at a time**: a new `flush_all` replaces the old one. If the old deadline has already fired, it moves into `flush_floor` (items with `stored_at < flush_floor` are dead), so already flushed items do not come back.

All three values (`flush_index`, `flush_at`, `flush_floor`) are part of the replicated state and are stored in snapshots. Memory is reclaimed by the background cleanup.

`flush_all` is not atomic across shards: for a short time some shards are flushed and others are not. If some shard is unavailable, the client gets an error while the available shards are already flushed.

## Memory limit

`memory_limit_mb` protects against running out of memory; it is not an eviction mechanism:

- It covers the **whole node**: what counts is the sum over all shard replicas on the node, leaders and followers alike, since they all live in this node's RAM. `stats limit_maxbytes` reports the same number.
- The size is the sum of `key + value + 56` bytes over those items, including expired items not yet cleaned up.
- It is checked **before** the write, on the first node with a replica of the shard that the request passes through (usually the leader; a request that arrives at a follower may be rejected there), and only for operations that add data: storing a value, `ma N`/`mg N` autovivify. Deletes, `incr`/`decr` and `touch` always pass — a full shard can still free space.
- The check is "already above the limit?", without the size of the new write: the limit can be exceeded by one write.
- Reply: `SERVER_ERROR out of memory storing object` (gRPC `RESOURCE_EXHAUSTED`), counter `store_no_memory`.

## What pmcd does not guarantee

- **Stale reads in `leader` mode** — briefly, during a network partition or right after an election.
- **Exactly-once** for writes retried by the client.
- **Atomicity across shards**: a multi-key `get` is not a cluster snapshot but a set of independent reads.
- **Ordering of writes to different shards**: each shard has its own log; there is no global order.
- **Availability when a majority of a shard's replicas is lost**: such a shard is unavailable for both reads and writes until the quorum returns.
