# prismmux

A Go + Docker + `tc netem` prototype for testing **k-path multipath onion routing** against Guard+Exit timing correlation, latency skew, reordering, and head-of-line blocking.

## Quick Init

```bash
mkdir -p prismmux && cd prismmux
git init
go mod init github.com/pkdiv/prismmux
```

> Note: Keep the module path unversioned (no `/v2` suffix) while iterating, and drive runtime config via OS environment variables or CLI flags.

## Project Layout

```text
prismmux/
├── cmd/node/main.go            # role switch: client | relay | exit | observer
├── internal/cell/              # fixed-size framing, AEAD wrap/unwrap
├── internal/router/            # single-path vs k-path fan-out, guard pinning
├── internal/reassembly/        # jitter buffer, per-leg timeouts, drop policy
├── internal/metrics/           # JSONL/CSV timing & correlation exporters
├── deploy/docker-compose.yml   # isolated leg networks + static IPs
└── scripts/netem-apply.sh      # per-leg latency, jitter, loss profiles
```

## Network Topology & `tc netem` Profiles

Use isolated Docker networks per leg so shaping doesn't bleed across paths:

- `net_client_guard` (`10.10.1.0/24`): `client` <-> `guard-a`, `guard-b`, `guard-c`
- `path_a` (`10.10.10.0/24`): `15ms` delay, `2ms` jitter
- `path_b` (`10.10.11.0/24`): `45ms` delay, `10ms` jitter, `0.5%` loss
- `path_c` (`10.10.12.0/24`): `90ms` delay, `25ms` jitter, occasional reorder/drop
- `net_mid_exit` (`10.10.20.0/24`): relays <-> `exit-a`, `exit-b`

Scope `CAP_NET_ADMIN` strictly to the shaping step, keep cells well below 1400 bytes to avoid veth/overlay fragmentation, and run `go test -race` on circuit reorder buffers.

## Weekend Checklist

1. Scaffold `internal/cell` with fixed-size AEAD cells (`XChaCha20-Poly1305` or `AES-GCM`).
2. Implement `k=1` baseline forwarding (`client` -> `guard` -> `middle` -> `exit`).
3. Bring up `docker-compose.yml` + `scripts/netem-apply.sh`.
4. Add `observer` JSONL logging (`ts_ns`, `role`, `circ_id`, `leg_id`, `bytes`) tagged with `run_id`, `k_paths`, and `netem_profile`.
5. Implement `k=2` fan-out + bounded jitter reassembly and compare p50/p95/p99 + correlation hit rates.
