# Text Protocol

pmcd speaks the plain memcached text protocol: classic commands and meta commands. The reference is the memcached master parser (1.6.40+). pmcd also accepts two harmless 1.6.38 forms: leading spaces on a line and `delete <key> 0`.

Code: parser — [`crates/pmc-proto/src/parse.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmc-proto/src/parse.rs) and [`meta.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmc-proto/src/meta.rs); execution — [`crates/pmcd/src/mc.rs`](https://github.com/bssth/persistent-memcached/blob/main/crates/pmcd/src/mc.rs).

Compatibility is checked by a differential test against real memcached, see [Testing](Testing#comparison-with-memcached).

## Connections

- Any node accepts any key: if the shard leader is elsewhere, the request is forwarded. See [Sharding and Routing](Sharding-and-Routing).
- Requests on one connection run **strictly in order**: the next one starts when the previous one is done. Replies are buffered and written in one batch once the input buffer is drained (or 256 KB have accumulated). Client-side pipelining works, but there is no parallelism within a connection; use several connections for throughput.
- A line may end with `\r\n` or `\n`.

## Classic commands

| Command | Replies | Notes |
|---|---|---|
| `get <key>+`, `gets <key>+` | `VALUE <key> <flags> <bytes>[ <cas>]` + data, then `END` | Keys are grouped by shard and read in parallel; replies keep the request order, misses are skipped. |
| `gat <exptime> <key>+`, `gats …` | as `get` | Updates the TTL of every hit. Each key is a separate Raft write, processed one after another. Counted in `cmd_touch`/`touch_hits`/`touch_misses`. |
| `set` `add` `replace` `append` `prepend` `<key> <flags> <exptime> <bytes> [noreply]` | `STORED`, `NOT_STORED` | `append`/`prepend` keep the old flags and exptime. |
| `cas <key> <flags> <exptime> <bytes> <cas> [noreply]` | `STORED`, `EXISTS`, `NOT_FOUND` | CAS 0 never matches. |
| `delete <key> [noreply]` | `DELETED`, `NOT_FOUND` | Extra tokens (including the legacy `0`) are ignored. |
| `incr`/`decr <key> <delta> [noreply]` | new value, `NOT_FOUND` | Unsigned 64-bit: `incr` wraps around, `decr` stops at 0. The stored value is the exact digits, no padding (see differences). |
| `touch <key> <exptime> [noreply]` | `TOUCHED`, `NOT_FOUND` | CAS is unchanged. |
| `flush_all [delay] [noreply]` | `OK` | Sent to every shard. Semantics: [Consistency](Consistency-Time-and-CAS#flush_all). |
| `version` | `VERSION 1.6.45-pmcd-<pmcd version>` | |
| `verbosity <n> [noreply]` | `OK` | The argument is validated but changes nothing. |
| `cache_memlimit <MB> [noreply]` | `OK` | The argument is validated like memcached does (`MEMLIMIT_TOO_SMALL …` below 8, `MEMLIMIT_ADJUST_FAILED …` above 10⁹), but the limit is **not** changed: it is set only in the config. |
| `stats [<sub>]` | `STAT …` + `END` | See below. |
| `shutdown [graceful]` | `SERVER_ERROR: shutdown not enabled` | Like memcached without `-A`. |
| `quit` | — | Sends pending replies and closes the connection. |

Anything else is `ERROR`. A line like `GET / HTTP/1.1` (the last token starts with `HTTP/`) closes the connection silently, as memcached does.

### exptime

| Value | Meaning |
|---|---|
| `0` | Never expires. |
| `1 … 2592000` | Relative seconds (2592000 = exactly 30 days is still relative). |
| `> 2592000` | Absolute unix time. If it is in the past, the item is expired immediately. |
| `< 0` | Expired immediately. The command still answers `STORED`/`TOUCHED`; the item is just invisible. |

Relative time is measured from the shard's replicated time, not from the clock of a particular replica. See [Consistency](Consistency-Time-and-CAS#time-and-ttl).

### noreply

If the last token is exactly `noreply`, the command sends nothing back — **errors included**, as in memcached. It works for `set add replace append prepend cas delete incr decr touch flush_all verbosity cache_memlimit`. In `get`/`gat`, `noreply` is just another key.

### Errors and what happens to the data block

| Situation | Reply | Data block |
|---|---|---|
| Line shorter than 4 bytes | `CLIENT_ERROR bad command line format` | — |
| Storage command with fewer than 5 tokens, `<bytes>` not a number or negative | `CLIENT_ERROR bad command line format` | **not** skipped: the data is parsed as the next command (memcached does the same) |
| Bad flags / exptime / cas, key longer than 250 bytes, `cas` without the CAS token | `CLIENT_ERROR bad command line format` | skipped (`<bytes>` + 2) |
| The data is not followed by `\r\n` | `CLIENT_ERROR bad data chunk` | exactly `<bytes>` + 2 bytes are consumed; the rest is parsed as commands |
| Item larger than `max_item_size` | `SERVER_ERROR object too large for cache` | skipped; for `set` and `ms` the old value of the key is deleted so stale data does not linger |
| `memory_limit_mb` exceeded | `SERVER_ERROR out of memory storing object` | — |
| Bad `delta` for `incr`/`decr` | `CLIENT_ERROR invalid numeric delta argument` | — |
| Non-numeric value for `incr`/`decr` | `CLIENT_ERROR cannot increment or decrement non-numeric value` | — |
| Bad exptime for `touch`/`gat`/`flush_all` | `CLIENT_ERROR invalid exptime argument` | — |
| Shard unavailable (no quorum, election longer than ~5 s) | `SERVER_ERROR not the shard leader` or `SERVER_ERROR cluster unavailable: …` | — |

The stored value for `incr`/`decr` is parsed like memcached's `safe_strtoull`: leading whitespace and a sign are allowed, only whitespace or the end may follow the digits, overflow is an error.

## Limits

| Limit | Value |
|---|---|
| Key length | 250 bytes (after base64 decoding for the meta `b` flag). |
| Item size | `key + value + 56 ≤ max_item_size` (1 MiB by default). The 56 is an estimate of per-item overhead. |
| `<bytes>` | `0 ≤ bytes ≤ 2³¹ − 3`. An empty value is fine. |
| Line without `\n` | More than 2048 bytes closes the connection silently. Lines starting with `get `/`gets ` (many keys) may be up to 8 MiB; memcached has no cap there. |
| Tokens in a meta command | 20 (`CLIENT_ERROR options flags are too long`). |
| Opaque (`O`) | 31 bytes after `O` (`CLIENT_ERROR opaque token too long`). |

## Meta commands

| Command | Syntax | Replies |
|---|---|---|
| `mg` | `mg <key> <flags>*` | `VA <len> <flags>` + data (with `v`), `HD <flags>`, `EN` (miss) |
| `ms` | `ms <key> <datalen> <flags>*` + data | `HD`, `NS`, `EX`, `NF` |
| `md` | `md <key> <flags>*` | `HD`, `NF`, `EX` |
| `ma` | `ma <key> <flags>*` | `HD`, `VA <len>` + number (with `v`), `NF`, `EX` |
| `mn` | `mn` | `MN` |
| `me` | `me <key>` | `ME <key> exp=<ttl> la=<seconds since last access> cas=<cas> fetch=<yes\|no> cls=1 size=<bytes>` or `EN` |

General rules, same as memcached:
- A flag is one character, sometimes with an argument attached: `T30`, `Oabc`.
- All meta commands share one flag table. A known flag that means nothing for the command is silently ignored; an unknown one is `CLIENT_ERROR invalid flag`. A repeated flag is `CLIENT_ERROR duplicate flag`. A flag that does not start with a letter or digit is `CLIENT_ERROR bad command line format`. For `ma`, every flag error except a bad mode is `CLIENT_ERROR invalid or duplicate flag`.
- Return flags are written in request order. `O` and `k` are echoed on **every** reply, including `EN`/`NF`/`NS`/`EX`.
- `ms` reports only `O`, `k`, `c` and `s`; other return flags (`f`, `t`, `h`, `l`) are accepted and ignored, as in memcached.
- After the return flags, `mg` appends `Z`, `X`, `W` (in that order).
- An error in `ms` skips the data block if `<datalen>` could be parsed.

### Flags

| Flag | Argument | Used by | Meaning |
|---|---|---|---|
| `b` | — | all | The key is base64-encoded. In replies, `k` is printed in base64 and followed by a separate ` b`. |
| `c` | — | mg ms ma | Return CAS: `c<cas>`. For `ms`, replies other than `HD` carry `c0`. |
| `f` | — | mg ma | Return client flags: `f<flags>`. |
| `h` | — | mg | `h0`/`h1`: whether the item was fetched before this request. |
| `k` | — | all | Return the key: `k<key>`. |
| `l` | — | mg | `l<secs>`: seconds since the previous access. |
| `O` | opaque | all | Echo the token as is. |
| `s` | — | mg ms ma | Return the value size: `s<bytes>`. For `ms`: the size of the stored value (after `MA`/`MP`, of the combined value), or of the value sent when nothing was stored (`NS`/`EX`/`NF`). |
| `t` | — | mg ma | Return the remaining TTL: `t<secs>`, `-1` = never expires. |
| `q` | — | all | Quiet mode: suppress the nominal reply — `EN` for `mg`, `HD` for `ms`/`md`, `HD`/`VA` for `ma`. Errors and other statuses are still sent. Idiom: a batch of `q` commands followed by `mn`. |
| `u` | — | mg | Do not record the access (`h`/`l` are not updated). |
| `v` | — | mg ma | Return the value (`VA` instead of `HD`). |
| `C` | u64 | mg ms md ma | `ms`/`md`/`ma`: only proceed if the CAS matches, otherwise `EX`. `mg`: if the CAS matches, the value is not returned ("fetch only if changed"). Ignored by `ms ME`. |
| `T` | ttl | mg ms md ma | `mg`: update the TTL (like touch). `ms`: exptime (default 0). `md`: TTL together with `I` or `x`. `ma`: update the TTL on success. |
| `N` | ttl | mg ms ma | Autovivify on miss. `mg`: create an empty item with this TTL and return it as a hit with `W`. `ms`: only in `MA`/`MP` mode. `ma`: create it with the value from `J`. |
| `R` | ttl | mg | Hand out `W` if the remaining TTL is below the argument and no token was handed out yet. Never fires for items without a TTL. |
| `F` | u32 | ms | Client flags (default 0). |
| `I` | — | ms md | `md`: do not delete; mark the item stale, give it a new CAS and clear the handed-out token. `ms` with `C`: if the given CAS is older than the current one, store anyway but mark the item stale. |
| `x` | — | md | Replace the value with an empty one, keeping the item: flags 0, TTL from `T` (default: never), CAS unchanged. |
| `M` | char | ms ma | Mode. `ms`: `S` set (default), `E` add, `R` replace, `A` append, `P` prepend. `ma`: `I`/`+` incr (default), `D`/`-` decr. Anything else is `CLIENT_ERROR invalid mode for ms M token` / `… ma M token`. |
| `J` | u64 | ma | Initial value on autovivify (default 0). The delta is not applied on the creating call. |
| `D` | u64 | ma | Delta (default 1). |
| `P`, `L` | any | all | Proxy routing hints; always ignored. |
| `E` | — | — | **Not supported**: `CLIENT_ERROR invalid flag`. In pmcd the CAS is the index of the Raft log entry, so a client cannot assign it. |

### Leases and stale values

Stampede protection works like memcached:

- `W` — you won the right to recache the value. Handed out when `mg N` created the item, when the `R` condition holds, or when the item is stale (`X`) and no token was handed out yet.
- `Z` — the token was already handed to someone else.
- `X` — the item is stale (after `md I` or `ms I`).
- The next regular `ms` replaces the item and clears `X`/`Z`.

An `mg` that changes state (`T`, `N` on a miss, handing out `W`) goes through the Raft log as a write. A plain `mg` is a local read on the leader.

The "token handed out" mark is part of the replicated item state and is stored in snapshots. A replica that restarts or installs a snapshot answers the next `mg` exactly like the others: `Z`, not a second `W`.

## stats

`stats` with no arguments:

| Field | Source |
|---|---|
| `pid`, `uptime`, `time`, `version` | process |
| `libevent` | always `tokio` |
| `pointer_size`, `threads` | platform (`threads` = number of available CPUs) |
| `rusage_user`, `rusage_system`, `max_connections` | placeholders: `0.000000`, `0.000000`, `0` |
| `curr_connections`, `total_connections`, `cmd_get`, `cmd_set`, `cmd_flush`, `cmd_touch`, `cmd_meta`, `get_hits`, `get_misses`, `get_expired`, `get_flushed`, `delete_misses`, `delete_hits`, `incr_misses`, `incr_hits`, `decr_misses`, `decr_hits`, `cas_misses`, `cas_hits`, `cas_badval`, `touch_hits`, `touch_misses`, `store_too_large`, `store_no_memory`, `bytes_read`, `bytes_written` | counters of **this node** (its connections). `cmd_get` counts keys, not commands. `get_expired` and `get_flushed` are always 0 for now. |
| `limit_maxbytes` | `memory_limit_mb` in bytes |
| `bytes`, `curr_items`, `total_items` | **cluster-wide**: summed over all shards |
| `evictions`, `reclaimed` | always 0 (no eviction) |
| `pmcd_node_id`, `pmcd_shards`, `pmcd_local_shards`, `pmcd_leader_shards` | node id, total shards, shards with a replica on this node, how many of them are led from here |

Sub-commands:

| Sub-command | Reply |
|---|---|
| `stats settings` | `maxbytes`, `item_size_max`, `cas_enabled yes`, `evictions off`, `client_flags_size 4` |
| `stats items`, `stats slabs`, `stats sizes`, `stats conns` | empty list (`END`) |
| `stats reset` | `RESET` (the counters are not actually reset) |
| anything else | `ERROR` (memcached accepts prefixes such as `stats re`; pmcd does not) |

## Differences from memcached 1.6.45

| Difference | Why |
|---|---|
| No eviction (LRU). With `memory_limit_mb`, new data is rejected with `SERVER_ERROR out of memory storing object`. | pmcd is a store: silently dropping data is not acceptable. |
| CAS is the index of the shard's Raft log entry, not a process-wide counter. | Unique and monotonic within a shard; survives restarts and leader changes without extra state. |
| Meta flag `E` is not supported. | A client-assigned CAS would break the "CAS = log index" invariant. |
| `decr` stores the exact digits. memcached sometimes pads a shorter result with spaces (`"10"` → `"9 "`). | memcached's padding depends on reference counts, i.e. it is non-deterministic; replicas must agree. |
| `stats items/slabs/sizes/conns` are empty, `stats reset` resets nothing, `rusage_*` are zeros. | There are no slabs; the rest is not implemented yet. |
| `verbosity` and `cache_memlimit` change nothing. | The memory limit is set in the config. |
| A `get`/`gets` line without `\n` is capped at 8 MiB. | Protection against an unbounded buffer. |
| No binary protocol, UDP, unix sockets, SASL or ASCII auth, `watch`, `lru_crawler`, `slabs …`, `lru …`, `extstore …`. | Out of scope (the binary protocol is deprecated in memcached). These commands answer `ERROR`. |

The only mismatch in the differential test is the `key-too-long` scenario: after the error for a `get` with an over-long key, memcached 1.6.45 sends a stray empty line. pmcd does not; this is a memcached bug, not a pmcd one.

Against memcached ≤ 1.6.39 there are more differences, caused by the parser changes in 1.6.40: `ERROR` instead of `CLIENT_ERROR` for a wrong argument count, `HD ` with a trailing space, no `O`/`k` on `EN`.
