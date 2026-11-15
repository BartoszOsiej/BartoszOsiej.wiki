# Tests — Talus

Latest run: **2026-09-17** (Linux, Rust 1.97). **95/95 unit tests pass**,
Clippy is clean with `-D warnings`, and `cargo fmt --check` passes.

## Unit tests

| Area | Tests | Result |
|---|---|---|
| Monitor core | 36 | ✅ |
| Licensing | 30 | ✅ |
| MeMLP detection | 17 | ✅ |
| Audit log | 6 | ✅ |
| Sandbox | 6 | ✅ |
| **Total** | **95** | ✅ 0 failed |

## Licensing end-to-end

The licensing flow is verified against the production activation server:
**18/18 HTTP scenarios** — activation, idempotent re-activation, seat limits,
expiry, revocation, rate limiting and a binary E2E run with the real `talus`
binary. See
[TEST_REPORT_SECURE_LICENSING.md](https://github.com/Hartwell-Labs/talus-process-monitor/blob/master/docs/TEST_REPORT_SECURE_LICENSING.md).

## Notes

`process-monitor-ebpf` targets `bpfel-unknown-none` and cannot be built or
tested on the host toolchain; `build.sh` handles that crate explicitly. The
userspace crate contains 52 reviewed `unsafe` blocks in the eBPF
syscall/interop layer.

## Reproduce

```bash
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt --check
```
