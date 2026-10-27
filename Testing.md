# Testing

| Level | What it checks | How to run |
|---|---|---|
| Unit tests | WAL, snapshots, the deterministic state machine, the parser, encoding, topology | `cargo test --workspace` |
| Differential test | Byte-for-byte replies compared with real memcached | `tests/compat/diff.py` |
| Crash recovery | Every acknowledged write survives `kill -9` | `tests/recovery.sh` |
| Cluster | Replication, forwarding, failover, catch-up of a restarted node | `tests/cluster_test.py` |

From WSL with sources on a Windows drive, use `scripts/cargo.sh` instead of `cargo` (see [Quick Start](Quick-Start#building-from-wsl-with-sources-on-a-windows-drive)).

## Unit tests

```bash
cargo test --workspace
```

39 tests:

| Crate | Tests | What |
|---|---|---|
| `pmc-store` | 21 | exptime rules; memcached-style number parsing; `Store`: CAS = log index, expiry against replicated time, negative exptime, CAS semantics, append/prepend keeping flags and reporting the combined size, incr/decr, immediate and delayed flush_all, cleanup of dead items, stale values and win tokens, image round trip, a replica restored from a snapshot answering like one that applied the log; snapshot round trip and corruption detection; WAL: append/read/reopen, cutting a torn tail, truncate and purge, truncating the whole log, out-of-order appends |
| `pmc-proto` | 13 | pipelined classic commands, leading spaces, incremental values, error replies as in memcached master, swallowing data after bad headers, `noreply` on errors, too-large items, long lines and HTTP, meta commands and meta errors, reply encoding, the return flags of `ms` |
| `pmcd` | 5 | CRC16 and slots against Redis reference values; shard placement and `cluster_id`, including `max_item_size`; the node-wide memory limit across shards |

WAL tests do real file IO in temporary directories, with fsync off, so they stay fast even on a slow disk.

## Comparison with memcached

[`tests/compat/diff.py`](https://github.com/bssth/persistent-memcached/blob/main/tests/compat/diff.py) sends the same raw byte streams to real memcached and to pmcd and compares the replies.

```bash
# 1. real memcached, e.g. 1.6.45 built from source
memcached -p 21211 -U 0 -l 127.0.0.1 &

# 2. pmcd
pmcd --data-dir /tmp/pmcd-compat --no-fsync -l 127.0.0.1:11211 --grpc 127.0.0.1:11212 &

# 3. the test
python3 tests/compat/diff.py --memcached 127.0.0.1:21211 --pmcd 127.0.0.1:11211
python3 tests/compat/diff.py --memcached … --pmcd … -v meta-basic meta-quiet   # selected cases, verbose
```

- Each case opens a fresh connection and starts with `flush_all`, so cases are independent.
- Values that legitimately differ are normalized: CAS numbers (`VALUE … <cas>`, `c<cas>`), the version string, `t<ttl>`.
- 37 cases cover set/get, multi-get order, add/replace, append/prepend, cas, delete, incr/decr including wrap-around and bad deltas, touch, gat, negative and past exptime, noreply, flush_all with and without delay, unknown commands, bad data chunks and lengths, empty values, over-long keys, requests split across packets, pipelining, and meta commands (basic, quiet mode, set modes, delete, arithmetic, errors, base64 keys, stale values and leases, the return flags of `ms` and its `s` after append/prepend and failed stores), verbosity, a `cas` with a missing argument.
- `KNOWN_DIFFERENCES` lists deliberate or upstream deviations: they are reported but do not fail the run. Currently one: `key-too-long` — memcached 1.6.45 sends a stray empty line after the error.
- Exit code 1 if any case outside `KNOWN_DIFFERENCES` differs.

Result against memcached **1.6.45**: 36 of 37 cases identical, the 37th is the known upstream difference. Against older versions (≤ 1.6.39, e.g. Ubuntu 22.04's 1.6.14) more cases differ because of the parser changes in 1.6.40 (`ERROR` vs `CLIENT_ERROR`, `HD ` with a trailing space, no `O`/`k` on `EN`); those are version differences, not pmcd bugs.

To add a case, add an entry to `CASES`: a name and a list of raw request chunks sent in order.

## Crash-recovery test

[`tests/recovery.sh`](https://github.com/bssth/persistent-memcached/blob/main/tests/recovery.sh) checks a single node:

1. Starts pmcd with `snapshot_logs = 500`, `keep_logs = 100` and 2 shards, so the run covers building snapshots, purging the log and loading from snapshot + log tail.
2. Writes 3000 keys, deletes every third, sets a counter and runs `incr counter 2` 500 times.
3. `kill -9`, restart.
4. Checks that every key has its exact value, deleted keys are gone, and the counter is 1000. Prints how many snapshots existed before the crash and how many were loaded.

```bash
tests/recovery.sh                      # the debug binary from the target dir scripts/cargo.sh builds into
tests/recovery.sh target/debug/pmcd    # or an explicit path
```

Environment: `PMCD_TEST_DIR` (default `/dev/shm/pmcd-recovery`), `PMCD_TEST_PORT` (default 11411; gRPC uses the next port). Needs `bash`, `python3`, `nc`, `timeout`.

## Cluster test

[`tests/cluster_test.py`](https://github.com/bssth/persistent-memcached/blob/main/tests/cluster_test.py) drives `scripts/cluster.sh` (three nodes, 6 shards, 3 replicas, memcached ports 11211/11221/11231):

1. Starts a clean cluster and waits for all nodes.
2. Writes 1000 keys via node 1 and reads them all from nodes 2 and 3.
3. `cas` with a stale unique fails cluster-wide; `incr` on a missing key is `NOT_FOUND`; increments through three different nodes add up.
4. Kills (SIGKILL) the node that leads the most shards, measures how long writes fail, checks that no acknowledged write was lost and writes 200 more keys.
5. Restarts the killed node and lets it catch up.
6. Kills another node: the restarted node now has to carry the quorum. Checks that all 1200 keys are readable through it.

```bash
PMCD_RUN=/dev/shm/pmcd-cluster python3 tests/cluster_test.py
```

Uses the debug binary from the target directory that `scripts/cargo.sh` builds into; build it first (`scripts/cargo.sh build`). Data on tmpfs (`/dev/shm`) avoids slow-disk effects.

Measured on a dev machine (WSL, all three nodes on one machine): writes of the test key resumed ~0.02 s after the first kill and ~1.53 s after the second; no acknowledged writes were lost.

## Benchmarks

There is no benchmark suite. The only measurement so far: a single node on a dev machine under WSL2 with `--no-fsync`, `set` latency p50 0.87 ms, p99 1.66 ms.
