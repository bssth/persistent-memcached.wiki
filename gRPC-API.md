# gRPC API

The public API is the `pmc.v1.Memcache` service from [`proto/pmc/v1/memcache.proto`](https://github.com/bssth/persistent-memcached/blob/main/proto/pmc/v1/memcache.proto). It listens on `grpc_listen` (default `0.0.0.0:11212`), the same port as the internal node-to-node service `pmc.cluster.v1.Cluster`.

Semantics match the text protocol: any node accepts any key and forwards to the shard leader; CAS and exptime work the same way. Implementation: [`crates/pmcd/src/grpc.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/grpc.rs).

There is no TLS (plaintext HTTP/2). Server reflection is not enabled: clients and grpcurl need the proto file.

## Methods

| Method | Request → response | What it does |
|---|---|---|
| `Get` | `GetRequest` → `GetResponse` | Multi-key get. Only hits are returned, in request order. With `touch_exptime` it acts like `gat`. |
| `Set` | `SetRequest` → `SetResponse` | `set`/`add`/`replace`/`append`/`prepend`, optionally with CAS. |
| `Delete` | `DeleteRequest` → `DeleteResponse` | Delete, optionally with CAS. |
| `Incr`, `Decr` | `ArithRequest` → `ArithResponse` | Increment/decrement, optionally creating the item. |
| `Touch` | `TouchRequest` → `TouchResponse` | New exptime. |
| `FlushAll` | `FlushAllRequest` → `FlushAllResponse` | `flush_all` on every shard. |
| `Stats` | `StatsRequest` → `StatsResponse` | Node counters and cluster-wide item counts. |

## Messages

### Item

| Field | Type | Meaning |
|---|---|---|
| `key` | bytes | Key. |
| `value` | bytes | Value. |
| `flags` | uint32 | Client flags. |
| `cas` | uint64 | CAS (index of the Raft log entry). |
| `ttl` | int64 | Remaining TTL in seconds, `-1` = never expires. |

### Get

`GetRequest { repeated bytes keys = 1; optional int64 touch_exptime = 2; }` → `GetResponse { repeated Item items = 1; }`

- Without `touch_exptime`, keys are grouped by shard and read in parallel.
- With `touch_exptime`, each key is updated by a separate Raft write, one after another.

### Set

`SetRequest`:

| Field | Type | Meaning |
|---|---|---|
| `key` | bytes | 1–250 bytes. |
| `value` | bytes | |
| `flags` | uint32 | |
| `exptime` | int64 | memcached rules: 0 = never, ≤ 30 days = relative seconds, larger = unix time, < 0 = expired immediately. |
| `mode` | `StoreMode` | `SET` (0), `ADD` (1), `REPLACE` (2), `APPEND` (3), `PREPEND` (4). |
| `cas` | optional uint64 | If set: compare-and-swap. |

`SetResponse { StoreStatus status = 1; uint64 cas = 2; }`. `status`: `STORED` (0), `NOT_STORED` (1), `EXISTS` (2, CAS mismatch), `NOT_FOUND` (3). `cas` is the CAS of the stored item, 0 unless `STORED`.

### Delete

`DeleteRequest { bytes key = 1; optional uint64 cas = 2; }` → `DeleteResponse { DeleteStatus status = 1; }` with `DeleteStatus`: `DELETED` (0), `DELETE_NOT_FOUND` (1), `DELETE_EXISTS` (2, CAS mismatch).

### Incr / Decr

`ArithRequest`:

| Field | Type | Meaning |
|---|---|---|
| `key` | bytes | |
| `delta` | uint64 | |
| `initial` | optional uint64 | If set, a missing item is created with this value (like meta `ma N J`); the delta is not applied on creation. |
| `initial_exptime` | int64 | exptime of the created item. |

`ArithResponse { bool found = 1; uint64 value = 2; uint64 cas = 3; }`. On a miss without `initial`: `found: false`.

### Touch, FlushAll, Stats

- `TouchRequest { bytes key = 1; int64 exptime = 2; }` → `TouchResponse { bool found = 1; }`.
- `FlushAllRequest { int64 delay = 1; }` → `FlushAllResponse {}`. A negative delay is the same as 0.
- `StatsRequest {}` → `StatsResponse { map<string, string> stats = 1; }`: the node counters (as in text `stats`: `cmd_get`, `get_hits`, …) plus cluster-wide `curr_items`, `total_items`, `bytes`, and `version`.

## Errors

| gRPC status | When |
|---|---|
| `INVALID_ARGUMENT` | Empty key or key longer than 250 bytes; unknown `mode`. |
| `RESOURCE_EXHAUSTED` | Item larger than `max_item_size` (`object too large for cache`); `memory_limit_mb` exceeded (`out of memory storing object`). |
| `FAILED_PRECONDITION` | `Incr`/`Decr` on a non-numeric value. |
| `UNAVAILABLE` | The shard has no leader (election in progress, no quorum) or the leader node is unreachable. The request can be retried. |
| `INTERNAL` | Unexpected internal error. |

"Not found" and "CAS mismatch" are not gRPC errors; they are values of `status`/`found` in the response.

Unlike the text protocol, a too-large `Set` does not delete the old value of the key.

## Message size limits

| What | Limit |
|---|---|
| Incoming request to `pmc.v1.Memcache` | `max_item_size` + 64 KiB (≈ 1.06 MiB by default). A multi-key `Get` with a very large number of keys hits this limit. |
| `pmc.v1.Memcache` response | Not limited by the server. Many gRPC clients cap incoming messages at 4 MiB by default — raise the client limit for large multi-key `Get`s. |
| Node-to-node `pmc.cluster.v1.Cluster` | 256 MiB both ways. |

## grpcurl examples

`bytes` fields are base64 in JSON: `foo` → `Zm9v`, `bar` → `YmFy`. Run the commands from the repository root.

```bash
PROTO="-plaintext -import-path proto -proto pmc/v1/memcache.proto"

# set foo=bar for 60 seconds
grpcurl $PROTO -d '{"key":"Zm9v","value":"YmFy","exptime":60}' \
  127.0.0.1:11212 pmc.v1.Memcache/Set

# get
grpcurl $PROTO -d '{"keys":["Zm9v"]}' 127.0.0.1:11212 pmc.v1.Memcache/Get

# compare-and-swap: use the cas from the Get response
grpcurl $PROTO -d '{"key":"Zm9v","value":"YmF6","cas":"42"}' \
  127.0.0.1:11212 pmc.v1.Memcache/Set

# counter that is created on first use
grpcurl $PROTO -d '{"key":"Y3Ry","delta":"1","initial":"0"}' \
  127.0.0.1:11212 pmc.v1.Memcache/Incr

grpcurl $PROTO 127.0.0.1:11212 pmc.v1.Memcache/Stats
```

grpcurl omits fields with default values from its JSON output (for example `status: STORED`, which is 0); add `-emit-defaults` to see them. 64-bit integers are strings in JSON (`"42"`).

## Internal service `pmc.cluster.v1.Cluster`

[`proto/pmc/cluster/v1/cluster.proto`](https://github.com/bssth/persistent-memcached/blob/main/proto/pmc/cluster/v1/cluster.proto) carries node-to-node traffic; clients do not need it.

| Method | Purpose |
|---|---|
| `Raft` | Raft RPC of one shard: `APPEND`, `VOTE`, `SNAPSHOT`. The payload is openraft types in postcard. |
| `Execute` | A shard operation forwarded to the node that can execute it (usually the leader). |
| `Status` | JSON with the topology and per-shard Raft state, for operators. |

`Raft` and `Execute` check `cluster_id` and answer `FAILED_PRECONDITION` to a foreign cluster. `Status` can be called from anywhere:

```bash
grpcurl -plaintext -import-path proto -proto pmc/cluster/v1/cluster.proto \
  127.0.0.1:11212 pmc.cluster.v1.Cluster/Status
```

The JSON fields are described in [Operations](Operations#monitoring).
