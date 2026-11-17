# Tests — Talus

Latest verified run: **2026-11-17**, release **v0.8.6**, Linux x86_64, current
`master`.

```text
running 209 tests
test result: ok. 209 passed; 0 failed; 0 ignored
```

Command:

```bash
cargo test --lib --bins --tests
```

| Suite | Result |
|---|---|
| Library and binaries (`--lib --bins`) | 209 passed, 0 failed |
| Integration tests (`tests/`) | compiled; download test is `#[ignore]`d (needs network) |
| Benchmarks | compiled, not run in the unit pass |

Clippy is clean with `-D warnings` in CI, and `cargo fmt --check` passes.

## Licensing end-to-end

The licensing flow is verified against the production activation server:
activation, idempotent re-activation, seat limits, expiry, revocation, rate
limiting and a binary E2E run with the real `talus` binary. See
[TEST_REPORT_SECURE_LICENSING.md](https://github.com/Hartwell-Labs/talus-process-monitor/blob/master/docs/TEST_REPORT_SECURE_LICENSING.md).

## Download and publishing

The Cloudflare Worker that serves `download.hartwell-labs.pl` has its own Node
suite:

```bash
cd license-server && npm test
```

It covers public MIT streaming, Enterprise license gating, manifest ordering,
structured release changes, OIDC publishing authorization and byte ranges.

## Notes

`process-monitor-ebpf` targets `bpfel-unknown-none` and cannot be built or
tested on the host toolchain; `build.sh` handles that crate explicitly. The
userspace crate contains reviewed `unsafe` blocks in the eBPF syscall/interop
layer.

[← Talus Process Monitor overview](../talus-process-monitor.md)
· [Release notes](releases.md)
