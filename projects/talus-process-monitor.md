# 🛰️ Talus

**eBPF endpoint security agent for Linux — detect ransomware behavior, respond at the kernel edge.**

Talus traces `execve`, `openat`, `connect`, `accept`, `sendto` and `recvfrom`
syscalls at the kernel level using eBPF tracepoints, streams events into
userspace through per-CPU perf buffers, and surfaces them in a live terminal
FrankenTUI — while continuously scoring per-process file-open rates against
a sliding window to flag ransomware-style mass file access, and automatically
`SIGKILL`-ing offending processes.

> **Project status:** production-quality Rust + eBPF engineering showcase,
> shipped with a commercial licensing system — Ed25519-signed keys and a
> live activation backend on Cloudflare Workers + D1 (free tier).

## 📌 Current release — v0.8.6 (2026-11-16)

Artifacts (public, immutable, edge-cached):

```bash
curl -fLO https://download.hartwell-labs.pl/mit/0.8.6/talus-monitor
chmod +x talus-monitor
sudo ./talus-monitor monitor --auto-kill
```

v0.8.6 makes the burst detector evidence-gated:

- a plain high write rate is counted and shown but no longer alerts on its own;
  a burst needs a composite score of at least 35 (marker extension, ransom note
  plus spread, or destructive activity plus spread),
- read-only `openat` calls are tagged `EVENT_OPEN_READ` and no longer count
  towards the 1-second window, so scanners, indexers and backups stay calm,
- plain-burst verdicts for one PID collapse for 60 s,
- `.trial.dat` left the license integrity HMAC, ending bogus `CONFIG_TAMPERED`
  failures after the trial record was rewritten,
- default `--alert-threshold` is 200 opens/s.

Full detail: [Releases](releases.md) ·
[GitHub release](https://github.com/Hartwell-Labs/talus-process-monitor/releases/tag/v0.8.6) ·
[CHANGELOG](https://github.com/Hartwell-Labs/talus-process-monitor/blob/master/CHANGELOG.md).

---

## 🎯 What it does

| Capability | Description |
|---|---|
| **Kernel-level tracing** | `execve` and `openat` tracepoints attached on every online CPU |
| **Verifier-safe kernel code** | Userspace pointers read exclusively via `bpf_probe_read_user` — never dereferenced |
| **Zero-copy event pipeline** | Fixed-size `ProcessEvent` records streamed through per-CPU `PerfEventArray` buffers |
| **Live FrankenTUI** | 7-panel cyberpunk interface: events, processes, network, files, extensions, alerts, heatmap |
| **Sliding-window heuristic** | 1-second rolling window per PID; alerts when a process exceeds the configured open rate |
| **Multiple output modes** | Human TUI, newline-delimited JSON, plain text log, and a built-in self-diagnostic |
| **Lost-event accounting** | Perf-buffer overruns are counted and reported, never silently dropped |
| **Single static binary** | Full LTO, `panic = "abort"`, symbol-stripped release profile |

## ⚙️ Architecture

Kernel-side eBPF programs capture every `execve`/`openat` into a compact
`ProcessEvent` record pushed into a `PerfEventArray`. A dedicated userspace
reader thread opens one perf buffer per CPU, decodes events, and forwards
them over an MPSC channel to the monitor core, which feeds a 1-second sliding
window per PID and emits alerts when the threshold is crossed.

```
execve/openat ─► eBPF tracepoints ─► EVENTS (PerfEventArray)
                                        │  per-CPU perf buffers
                    reader thread ◄─────┘
                        │  MPSC channel
                   monitor core (sliding window + alerting)
                        │
              TUI / JSON / plain / diagnose
```

See the [full architecture](/projects/talus-process-monitor/architecture) for the complete design.

## 🚀 Quick start

```bash
# Community (MIT): prebuilt binary, embedded eBPF object
curl -fLO https://download.hartwell-labs.pl/mit/0.8.6/talus-monitor
chmod +x talus-monitor && sudo ./talus-monitor monitor

# Enterprise: guided installer (license or trial), systemd, dashboard
curl -fsSL https://raw.githubusercontent.com/Hartwell-Labs/talus-process-monitor/master/installer/install-talus.sh | sudo bash

# Community (MIT): source build
./install.sh                       # user-local install to ~/.local
./install.sh --system              # system-wide install to /usr/local

# Or build manually
./build.sh
sudo target/release/talus-monitor monitor
```

## 🖥️ Usage

```bash
sudo talus monitor                      # TUI (default when stdout is a terminal)
sudo talus monitor --alert-threshold 100 # raise alert threshold (opens/s)
sudo talus monitor --json | jq .        # machine-readable NDJSON
sudo talus monitor --plain              # plain text log
sudo talus monitor --diagnose           # 5-second end-to-end self-diagnostic
```

> The Community build exposes the same commands as `talus-monitor` (for
example, `sudo talus-monitor monitor --json`).

**TUI keys:** `q` / `Esc` / `Ctrl+C` quit · `p` pause/resume · `c` clear log ·
`↑/↓`/`j/k` scroll · `PgUp`/`PgDn` faster · `Home`/`End` jump.

## 🛡️ The ransomware heuristic

> **For every PID, keep a 1-second sliding window of modifying `openat` calls.
> A window at or above the threshold (default 200) is evidence, not yet a
> verdict: it alerts only when independent signals corroborate it.**

- Read-only opens are a separate event type (`EVENT_OPEN_READ`) and never count
  towards the window — recursive scans, indexers and archive readers stay quiet
- A plain burst needs a composite score of at least 35: a marker extension,
  a ransom note plus spread, or destructive activity plus spread
- Early verdicts (score ≥ 65 plus a marker or ransom note) can fire below the
  configured threshold; plain-burst verdicts for one PID are collapsed for 60 s
- Per-process isolation — no cross-process false positives
- `--alert-threshold 0` disables the threshold heuristic entirely

## ◆ Licensing & Editions

Talus ships in two editions. **Community** is free and MIT-licensed; the
**Enterprise** features (auto-kill, web dashboard, Kafka, ClickHouse,
MemGraph, C FFI) are unlocked by a paid license key.

| Layer | Implementation |
|---|---|
| **Signed keys** | `base64(payload).base64(Ed25519 signature)` — the binary embeds the *public* key only; the signing key never leaves the owner's machine |
| **Activation server** | Cloudflare Worker + shared Turso (libSQL) at `https://lic.hartwell-labs.pl` — verifies signatures server-side, enforces expiry, revocation and seat limits, rate-limits to 5 attempts / 5 min per machine. Primary and failover workers read the same database |
| **Seat control** | Authoritative in Turso (`max_seats`); moving a machine is `deactivate` → `activate`; re-activation of the same machine is idempotent |
| **Client hardening** | Local cache re-verified against the signed key on every load (fail-closed), SHA-256 trial integrity tag, downgrade protection, 30-day offline grace |
| **Trial** | 30-day Enterprise trial on first run |

```bash
talus license activate        # activate online (one key = one machine)
talus license show            # tier, expiry, seats, features
```

Pricing **amounts** are set per sale and never published in the repos —
see [`docs/pricing-tiers.md`](https://github.com/Hartwell-Labs/talus-process-monitor/blob/master/docs/pricing-tiers.md)
for the structure and [`docs/EULA.txt`](https://github.com/Hartwell-Labs/talus-process-monitor/blob/master/docs/EULA.txt)
for the license terms.

## 📦 Project layout

```text
talus-process-monitor/
├── src/                      # Userspace: monitor core, TUI, web, licensing
│   ├── main.rs               # CLI, mode selection, signal handling
│   ├── monitor.rs            # eBPF loading, perf reader, sliding window
│   ├── license.rs            # Ed25519 verification, activation, gating
│   ├── audit.rs              # Tamper-evident hash-chain audit log
│   └── tui.rs                # 7-panel FrankenTUI interface
├── process-monitor-ebpf/     # Kernel side (#![no_std], aya-ebpf)
├── installer/                # Talus Enterprise installer (TUI + --no-tui)
├── license-keygen/           # Owner-only keygen CLI (keys live outside the repo)
├── license-server/           # Cloudflare Worker: activation API + download host
├── pypi/                     # talus-process-monitor wrapper
├── talus-tauri/              # Desktop dashboard
├── go-web/                   # Local Go dashboard
├── scripts/                  # issue / revoke / list-activations / health-check
├── build.sh                  # Build script (nightly for eBPF, stable for userspace)
├── install.sh                # Community installer / uninstaller
└── ARCHITECTURE.md           # Full design document (incl. licensing subsystem)
```

## 🔧 Requirements

- Linux kernel **5.8+** (eBPF + tracepoint support)
- **root** (`CAP_BPF` / `CAP_SYS_ADMIN`) to load and attach eBPF programs
- Rust **nightly** + `rust-src` for the eBPF crate; **stable** for userspace
- `bpf-linker`, `clang`, C compiler; BTF (`/sys/kernel/btf/vmlinux`) recommended
