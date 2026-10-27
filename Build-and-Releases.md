# Build and Releases

Two GitHub Actions workflows build pmcd:

| Workflow | Runs on | What it does |
|---|---|---|
| [`ci.yml`](https://github.com/bssth/persistent-memcached/blob/main/.github/workflows/ci.yml) | push to any branch, pull request from a fork | `cargo fmt --check`, `clippy -D warnings`, unit tests, release binaries for two architectures, Docker image build |
| [`release.yml`](https://github.com/bssth/persistent-memcached/blob/main/.github/workflows/release.yml) | push of a `v*` tag | tag check, the whole `ci.yml`, Docker image pushed to `ghcr.io`, GitHub Release with archives and `SHA256SUMS` |

A release is built by the same `build` job as ordinary CI. If the release build breaks, you see it
on the next branch push, not after you tag.

## Platforms

| Archive | Platform |
|---|---|
| `pmcd-<version>-x86_64-unknown-linux-gnu.tar.gz` | Linux x86_64, glibc 2.17+ |
| `pmcd-<version>-aarch64-unknown-linux-gnu.tar.gz` | Linux ARM64 (Graviton, Ampere, Raspberry Pi 4/5 with a 64-bit OS), glibc 2.17+ |

glibc 2.17 means CentOS 7, Ubuntu 14.04, Debian 8 and anything newer. The binary is linked
against glibc and uses its `malloc`, so it does not run on Alpine (musl) without `gcompat`:
build from source there.

There are no macOS or Windows builds. The code compiles on any unix, but it is not tested there.

Archive layout:

```
pmcd-0.1.0-x86_64-unknown-linux-gnu/
├── pmcd                  # the binary
├── README.md
└── examples/cluster/node1.toml
```

## CI

Every push runs three jobs:

* **fmt, clippy, tests**: `cargo fmt --all --check`,
  `cargo clippy --workspace --all-targets --locked -- -D warnings`, `cargo test --workspace --locked`.
  `target/` is cached with [Swatinem/rust-cache](https://github.com/Swatinem/rust-cache).
* **build**: a matrix over the two targets, built with
  [cargo-zigbuild](https://github.com/rust-cross/cargo-zigbuild). zig is the cross linker, and it can
  link against an old glibc. Both binaries are therefore built on one x86 runner, with no Docker
  and no ARM machines. The archives are uploaded as run artifacts (`pmcd-<target>`).
* **docker image**: runs after the other two. It packs the binaries from `build` into an image for
  `linux/amd64` and `linux/arm64` and checks that it builds. CI does not push the image anywhere.

A pull request from a branch of this repository is not checked separately: its push already was.
Pull requests from forks are checked.

`--locked` makes CI build exactly what `Cargo.lock` pins. If `Cargo.lock` is out of date, the build fails.

## Cutting a release

1. Bump the version in the root `Cargo.toml`:

   ```toml
   [workspace.package]
   version = "0.2.0"
   ```

2. Update `Cargo.lock`, or `--locked` will fail in CI:

   ```bash
   cargo check --workspace
   ```

3. Commit `Cargo.toml` and `Cargo.lock`, push, and wait for green CI.

4. Tag and push the tag:

   ```bash
   git tag v0.2.0
   git push origin v0.2.0
   ```

`release.yml` then:

1. checks that the tag equals `v` + the `pmcd` version from `Cargo.toml`, and fails if it does not;
2. runs the whole `ci.yml`: tests and both binaries, without a cache. The Docker image is pushed to
   `ghcr.io/bssth/persistent-memcached` with the tags `<version>` and `latest`;
3. computes `SHA256SUMS` and creates a GitHub Release with generated release notes.

A tag with a suffix (`v0.2.0-rc.1`, `v0.2.0-beta`) becomes a **pre-release**, and the image's
`latest` tag does not move.

After the first release, check the package visibility on your profile's *Packages* page. If the
package was created private, `docker pull` without logging in fails. Make it public once:
*Package settings → Change visibility*.

If a release for the tag already exists, `gh release create` fails. Delete the release (and the tag,
if needed) and re-run the workflow.

## Installing from a release

```bash
VERSION=0.2.0
TARGET=x86_64-unknown-linux-gnu   # or aarch64-unknown-linux-gnu
BASE=https://github.com/bssth/persistent-memcached/releases/download/v$VERSION

curl -LO "$BASE/pmcd-$VERSION-$TARGET.tar.gz"
curl -LO "$BASE/SHA256SUMS"
sha256sum -c SHA256SUMS --ignore-missing

tar xzf "pmcd-$VERSION-$TARGET.tar.gz"
"./pmcd-$VERSION-$TARGET/pmcd" --help
```

See [Quick Start](Quick-Start) and [Configuration](Configuration) to set it up.

## Docker

```bash
docker run -d --name pmcd -p 11211:11211 -p 11212:11212 -v pmcd-data:/data \
  ghcr.io/bssth/persistent-memcached:latest
```

The image:

| | |
|---|---|
| Base | `gcr.io/distroless/cc-debian13:nonroot`: glibc and libgcc only, no shell |
| User | `nonroot` (uid 65532) |
| Binary | `/usr/local/bin/pmcd` (`ENTRYPOINT`) |
| Default arguments | `--data-dir /data` (`CMD`) |
| Volume | `/data`: the WAL and snapshots of every shard |
| Ports | 11211 (text protocol), 11212 (gRPC: client API and node-to-node traffic) |

pmcd listens on `0.0.0.0` by default, so nothing needs changing inside a container. On
`docker stop` (SIGTERM) pmcd shuts down its Raft groups and exits.

To use your own config, mount it as a file. This replaces `CMD`, so pass `--data-dir` again:

```bash
docker run -d -v ./pmcd.toml:/etc/pmcd.toml:ro -v pmcd-data:/data \
  ghcr.io/bssth/persistent-memcached -c /etc/pmcd.toml --data-dir /data
```

In a cluster every node needs its own volume and its own `--node-id`. The `cluster.nodes[].grpc`
addresses must be reachable from the other nodes. In docker compose that means service names
(`pmcd2:11212`), not `127.0.0.1`.

The image has no shell, so it defines no `HEALTHCHECK`. Check liveness from outside: a TCP check on
port 11211, or the `version` command of the text protocol.

### Building the image

```bash
docker build -t pmcd .
```

This builds the last stage of the `Dockerfile` (`source`). It compiles pmcd in `rust:1-trixie` and
copies the binary into distroless.

The release image is built from the `prebuilt` stage instead. It compiles nothing and takes ready
binaries from `dist/linux/<arch>/pmcd`, so the arm64 image builds on an x86 runner without emulation:

```bash
docker buildx build --target prebuilt --platform linux/amd64,linux/arm64 -t pmcd .
```

## Building the release binaries locally

You need zig and cargo-zigbuild. The easiest way is pip, with the same versions as CI:

```bash
python3 -m venv ~/.cache/zigvenv
~/.cache/zigvenv/bin/pip install cargo-zigbuild==0.24.0 ziglang==0.17.0
export PATH=~/.cache/zigvenv/bin:$PATH

rustup target add x86_64-unknown-linux-gnu aarch64-unknown-linux-gnu
cargo zigbuild --release --locked -p pmcd --target x86_64-unknown-linux-gnu.2.17
cargo zigbuild --release --locked -p pmcd --target aarch64-unknown-linux-gnu.2.17
```

The binaries land in `target/<target>/release/pmcd` (the `.2.17` suffix is not part of the path).

For development you don't need zig: plain `cargo build --release` gives a binary for your system's glibc.

## Release profile

From the root `Cargo.toml`:

```toml
[profile.release]
lto = "thin"
codegen-units = 1
debug = "line-tables-only"
```

`line-tables-only` keeps line tables in the binary, so panic backtraces show files and line numbers.
Full debug info is not included.
