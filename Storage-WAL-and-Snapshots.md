# Storage: WAL and Snapshots

Persistence is a write-ahead log plus snapshots, where the log is the shard's Raft log:

- **WAL** — an append-only journal of all changes, split into segments.
- **Snapshot** — a full dump of the shard state as of `last_applied`.
- **Startup** — load the latest snapshot and apply the log entries after it.
- After a snapshot the old part of the log is deleted.

All data lives in memory; the disk exists only for durability. Reads never touch the disk.

## `data_dir` layout

```text
<data_dir>/
├── shard-00000/
│   ├── log/
│   │   ├── wal/
│   │   │   ├── 00000000000000000001.wal     log segments; name = index of the first entry, 20 digits
│   │   │   └── 00000000000000412337.wal
│   │   ├── vote          current Raft vote (fsynced)
│   │   ├── purged        how far the log has been logically deleted (fsynced)
│   │   └── committed     a recent commit index, a hint for faster restarts (not fsynced)
│   └── snapshots/
│       └── 00000000000000400000-000003.snap snapshot; name = <last_applied, 20 digits>-<sequence>
├── shard-00001/
└── …
```

A `shard-NNNNN` directory exists only for shards that have a replica on this node. Temporary files (`*.tmp`, `recv-<nanos>.tmp`) are unfinished snapshots and metadata; they are removed when the shard is opened.

Code: [`pmc-store/src/wal.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmc-store/src/wal.rs), [`pmc-store/src/snapshot.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmc-store/src/snapshot.rs), [`pmcd/src/raft/log_store.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/raft/log_store.rs), [`pmcd/src/raft/state_machine.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/raft/state_machine.rs).

## WAL

### Record format

All integers are little endian.

```text
┌───────────────┬────────────────────────────────┬──────────────┬─────────────┐
│ u32 len       │ u32 crc32c(index_le ++ payload)│ u64 index    │ payload     │
│ (payload size)│                                │              │ len bytes   │
└───────────────┴────────────────────────────────┴──────────────┴─────────────┘
        16-byte header
```

- `payload` is a Raft log entry (`openraft::Entry`) serialized with [postcard](https://github.com/jamesmunns/postcard): the log id (term, leader, index) and the payload — a blank entry, a `Write { now, op }`, or a membership change.
- CRC32C covers both the index and the payload, so a record that ends up in the wrong place fails the check.
- Indexes are consecutive with no gaps. The maximum record size is 256 MiB.

### Segments

- A new segment starts once the current one reaches 64 MiB. With `fsync = true` the old segment is fsynced first, and the directory is fsynced after the new segment is created.
- A segment is named after the index of its first record: 20 digits with leading zeros, `.wal` extension.
- The offset of every live record is kept in memory, so a record is read by index directly (`pread` of the header and the payload), without scanning. Reads verify the CRC.

### Opening and the torn tail

On open, every segment is read in full, in order. Each record is checked: length within the limit, matching CRC, the expected index.

- A problem in the **last** segment is a half-written record from a crash. The file is truncated to the last complete record and the warning `cutting off damaged wal tail` is logged.
- A problem in **any other** segment, or a gap in indexes between segments, is the error `wal corrupted in …` and the shard does not open. That is not the result of a crash but disk corruption, and silently dropping data from the middle of the log is not acceptable.

### Truncation and purging

- **`truncate_from(i)`** — Raft discards an uncommitted tail (a conflict with the new leader's log). Segments starting at `i` or later are deleted; the segment holding `i` is cut.
- **`purge_to(i)`** — after a snapshot. Logically the log now starts at `i + 1`; physically only **whole** segments whose records are all ≤ `i` are deleted. The purge point is saved to the `purged` file (with fsync) **before** segments are deleted, and the purge is repeated up to that point on the next start.

## Snapshot

### Format

All integers are little endian.

```text
"PMCSNAP1"                 8 bytes, magic
u32 header_len
header                     postcard: SnapshotHeader
item × header.items
u32 crc32c                 CRC of all preceding bytes of the file
```

`SnapshotHeader`:

| Field | Meaning |
|---|---|
| `clocks.applied_index` | Index of the last applied entry. |
| `clocks.apply_time` | Replicated shard time, unix seconds. |
| `clocks.flush_index`, `clocks.flush_floor`, `clocks.flush_at` | `flush_all` state, see [Consistency](Consistency-Time-and-CAS#flush_all). |
| `items` | Number of items. |
| `meta` | Bytes opaque to `pmc-store`. pmcd stores openraft's `SnapshotMeta` (last log id, group membership, snapshot id) there, in postcard. |

Item:

```text
u16 key_len | key | u32 flags | u64 exptime | u64 cas | u64 stored_at | u8 bits | u32 value_len | value
```

| Field | Meaning |
|---|---|
| `exptime` | Absolute unix expiry time, 0 = never. |
| `cas` | Index of the log entry that last modified the item. |
| `stored_at` | Replicated time of the last modification (used by delayed `flush_all`). |
| `bits` | Meta protocol flags: 1 = stale. The "token handed out" flag (2) is not written to snapshots. |

Read limits: header up to 16 MiB, value up to 256 MiB. Items are loaded into memory as they are read and the CRC is compared at the end. A mismatch is an error: on startup the shard does not open; when installing a snapshot from the leader the installation fails.

### Building

- openraft policy: a snapshot is built every `snapshot_logs` entries since the previous one (100 000 by default).
- **Point in time.** Between two applied entries the list of live items is copied in memory. References (`Bytes`, reference-counted) are copied, not the data, so this is cheap and does not hold locks for long.
- The file is written in a separate blocking task while the log keeps being applied: `<id>.tmp` → write → fsync → rename to `<id>.snap` → fsync of the directory.
- After a successful write all other snapshots of the shard are deleted: **only the latest one is kept on disk**.
- Then openraft deletes the log up to `snapshot_index − keep_logs` (5000 entries remain by default, so a lagging replica can catch up from the log instead of downloading the snapshot).

### Sending a snapshot to a replica

If a follower is further behind than the log reaches, the leader sends it the snapshot over `Cluster.Raft` (`SNAPSHOT`) in chunks. The follower writes them to `recv-<nanos>.tmp`. At the end the file is fsynced, renamed to `<id>.snap`, loaded into memory in place of the current state, and older snapshots are deleted.

## Metadata files `vote`, `purged`, `committed`

Format: `postcard(value) | u32 crc32c`. Writes are atomic: `<name>.tmp` → rename.

| File | fsync | Purpose |
|---|---|---|
| `vote` | yes, file and directory, **always** (even with `fsync = false`) | Raft safety: a node must never vote twice in one term. |
| `purged` | yes, always | How much of the log is logically deleted. |
| `committed` | no, at most once per second | Only speeds up restarts; an older value is safe. Replacing the file on ext4 at every commit noticeably slowed writes down. |

A damaged metadata file (CRC mismatch) is ignored with the warning `ignoring damaged metadata file`.

## fsync and its cost

With `fsync = true` (the default) a write is acknowledged only after its WAL record went through `fdatasync` on a majority of the shard's replicas. This protects acknowledged data from power loss.

The cost is the disk's fsync latency for every batch of writes. It varies hugely with hardware:

| Where measured | What |
|---|---|
| dev machine, WSL2 (virtual disk on Windows) | one fsync ≈ 470 ms — extremely slow; on that disk tests ran with `--no-fsync` or on tmpfs |
| dev machine, WSL2, single node, `--no-fsync` | `set`: p50 0.87 ms, p99 1.66 ms |

On a normal NVMe/SSD fsync is usually orders of magnitude faster, but that has not been measured here.

With `fsync = false` (`--no-fsync`):
- a process crash (`kill -9`, panic) loses nothing: the records are already in the OS page cache;
- power loss or an OS crash may lose the latest writes on that node. In a cluster, an acknowledged write is lost only if that happens to a majority of the shard's replicas at once.

## Crash recovery

When each shard starts:

1. **WAL**: read all segments, verify CRCs, cut the torn tail of the last segment, repeat the purge up to the point in `purged`.
2. **Metadata**: read `vote` and `committed`.
3. **Snapshot**: load the latest `.snap`, verifying the CRC. The in-memory state is now exactly as of the snapshot.
4. **Replay**: openraft applies the log entries after the snapshot — immediately up to the saved `committed`, the rest once the leader confirms the commit. In a one-node cluster the node becomes leader by itself and commits its whole log.

Covered by [`tests/recovery.sh`](https://github.com/bssth/persistent-memcached/blob/main/tests/recovery.sh): 3000 keys, every third deleted, 500 `incr`s, `kill -9`, restart — every acknowledged write is there, the snapshot is loaded and the log tail is replayed. See [Testing](Testing#crash-recovery-test).

> If the only snapshot or the middle of the WAL is damaged, the shard does not start. In a cluster such a replica could in principle be rebuilt from the other replicas, but there is no tested procedure for that yet — see [Operations](Operations#losing-a-node-or-a-disk).
