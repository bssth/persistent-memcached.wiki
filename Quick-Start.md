# Quick Start

## Build

You need Rust 1.85+ (edition 2024). `protoc` is not needed: the proto files are compiled by [protox](https://github.com/andrewhickman/protox) inside `build.rs`. There are no C dependencies.

```bash
git clone https://github.com/bssth/persistent-memcached.git
cd persistent-memcached
cargo build --release          # binary: target/release/pmcd
```

Prebuilt Linux binaries and a Docker image are described in [Build and Releases](Build-and-Releases).

### Building from WSL with sources on a Windows drive

If the repository lives under `/mnt/c/...` or `/mnt/d/...` and you build from WSL, use [`scripts/cargo.sh`](https://github.com/bssth/persistent-memcached/blob/main/scripts/cargo.sh) instead of `cargo`:

```bash
scripts/cargo.sh build --release
scripts/cargo.sh test
```

The script:
1. changes to the repository root;
2. if the path starts with `/mnt/` and `CARGO_TARGET_DIR` is not set, sets `CARGO_TARGET_DIR=$HOME/.cache/pmcd-target`. The target directory then lives on the WSL file system, which builds much faster and does not fill the Windows drive with gigabytes of artifacts;
3. sources `~/.cargo/env` if it exists.

The binary is then at `~/.cache/pmcd-target/release/pmcd`.

## Single node

```bash
pmcd --data-dir ./data
```

Without a config file pmcd runs as a one-node cluster:

| What | Value |
|---|---|
| memcached text | `0.0.0.0:11211` |
| gRPC | `0.0.0.0:11212` |
| Shards | 4 (each its own Raft group with one replica) |
| fsync | on |

Addresses and shard count can be changed with flags: `-l 127.0.0.1:11211 --grpc 127.0.0.1:11212 --shards 8`. All flags and config keys are in [Configuration](Configuration).

> The shard count is fixed at the first start on an empty `data_dir`. Do not change `--shards` on existing data: keys would map to other shards and appear to vanish. See [Operations](Operations#things-not-to-do).

Check with `nc`:

```bash
printf 'set greeting 0 0 5\r\nhello\r\nget greeting\r\n' | nc -q1 127.0.0.1 11211
# STORED
# VALUE greeting 0 5
# hello
# END
```

Or interactively: `telnet 127.0.0.1 11211`, then type `set greeting 0 0 5`, Enter, `hello`, Enter, `get greeting`.

To see persistence: write a key, `kill -9` the process, start it again with the same `--data-dir` — the key is still there.

## Local three-node cluster

[`scripts/cluster.sh`](https://github.com/bssth/persistent-memcached/blob/main/scripts/cluster.sh) starts three nodes on one machine from [`examples/cluster/node1.toml`](https://github.com/bssth/persistent-memcached/blob/main/examples/cluster/node1.toml): 6 shards, 3 replicas each.

```bash
scripts/cargo.sh build                 # cluster.sh uses the debug binary by default
scripts/cluster.sh start               # or: scripts/cluster.sh start --release
```

> `cluster.sh` looks for the binary in the same target directory that `scripts/cargo.sh` builds into (it asks `cargo metadata`, so `CARGO_TARGET_DIR` and the WSL rule above apply). A plain `cargo build` outside `/mnt/...` works too. If the binary is missing, the script says which build command to run. `restart` reuses the binary that `start` ran, debug or release.

| Node | memcached text | gRPC |
|---|---|---|
| 1 | `127.0.0.1:11211` | `127.0.0.1:11212` |
| 2 | `127.0.0.1:11221` | `127.0.0.1:11222` |
| 3 | `127.0.0.1:11231` | `127.0.0.1:11232` |

Data and logs go to `$PMCD_RUN` (default `/tmp/pmcd-cluster`): `node<N>/` is the node's `data_dir`, `node<N>.log` its log, `node<N>.pid` its PID.

```bash
printf 'set k 0 0 5\r\nhello\r\n' | nc -q1 127.0.0.1 11211    # write via node 1
printf 'get k\r\n'               | nc -q1 127.0.0.1 11231    # read via node 3: any node serves any key

scripts/cluster.sh kill 1        # SIGKILL node 1: its shards elect new leaders
printf 'get k\r\n' | nc -q1 127.0.0.1 11221                  # data is still available

scripts/cluster.sh restart 1     # the node catches up from the leaders' logs
scripts/cluster.sh stop          # SIGTERM to all nodes
```

How many shards a node leads is visible in `stats` (example output):

```bash
printf 'stats\r\n' | nc -q1 127.0.0.1 11211 | grep pmcd_
# STAT pmcd_node_id 1
# STAT pmcd_shards 6
# STAT pmcd_local_shards 6
# STAT pmcd_leader_shards 2
```

The full shard state (leader, term, log positions) is returned by the gRPC method `Cluster.Status`, see [Operations](Operations#monitoring).

## Next

- [Configuration](Configuration) — how to describe your own cluster.
- [Text Protocol](Text-Protocol) — what is supported and how pmcd differs from memcached.
- [Testing](Testing) — how to run the tests, including the comparison with real memcached.
