# Talus — Configuration

Runtime knobs for `talus monitor` and the persistent `config.conf` written by
`talus-config`. This page matches the community release **v0.8.6**.

## Download the binary

```bash
curl -fLO https://download.hartwell-labs.pl/mit/0.8.6/talus-monitor
chmod +x talus-monitor && sudo ./talus-monitor monitor
```

GitHub release assets ship with SHA-256 and SHA-512 checksums and a Sigstore
signature:

```bash
sha256sum -c checksums-sha256.txt

COSIGN_EXPERIMENTAL=1 cosign verify-blob talus-tui --signature talus-tui.sig
```

## Runtime detection flags

| Flag | Default | Purpose |
|---|---|---|
| `--alert-threshold <N>` | `200` | Burst threshold in modifying opens per 1s window. A window at or above N is evidence, not an automatic verdict: it alerts when the composite score reaches 35. `0` disables the threshold heuristic. Opens under `/proc`, `/sys` and `/dev` never count; `/dev/shm` does. |
| `--auto-kill` | off | Send `SIGKILL` to a process that produces a confirmed verdict (Enterprise). |
| `--filter-ext <EXT>` | all | Only show events matching one extension (e.g. `pdf`). |
| `--top-files <N>` | `8` | Number of files in the top-files list. |
| `--memlp` | off | Enable the MeMLP neural detection engine. |
| `--memlp-checkpoint <PATH>` | `~/.local/share/talus/memlp.json` | Load a checkpoint and save it on shutdown (requires `--memlp`). |
| `--web <ADDR>` | off | Start the dashboard and REST/WebSocket API (Enterprise). |
| `--json` | off | Newline-delimited JSON to stdout. |
| `--plain` | off | Plain-text log lines. |
| `--tui` | off | Force the TUI even when stdout is not a terminal. |
| `--diagnose` | off | Five-second self-diagnostic, then exit. |
| `--benchmark [SECS]` | off | Throughput benchmark with synthetic I/O load. |
| `-b, --bpf <PATH>` | embedded | Path to a pre-compiled eBPF object instead of the embedded one. |
| `--theme <NAME>` | terminal default | TUI background: `black`, `gray`, `white`, `navy`. |
| `--ignore-comm <NAME>` | none | Repeatable. Suppress burst alerts for this kernel `comm` (e.g. `rsync`). Events are still counted; only the alert is skipped. The comm is hidden from the process tree unless `--show-ignored` is passed. |
| `--show-ignored` | off | Keep suppressed processes visible in the process tree. |
| `--kafka-brokers <ADDR>` + `--kafka-topic <TOPIC>` | off | Kafka export (Enterprise). Both flags are required together. |
| `--clickhouse <URL>` | off | ClickHouse export (Enterprise). |
| `--memgraph <URL>` | off | Process graph export (Enterprise). |

## What counts as a burst in 0.8.6

The eBPF program distinguishes opens that can modify a file from reads:

- `EVENT_OPEN_READ` (type 11) covers plain `O_RDONLY` opens. They appear in the
  stream, totals and audit trail but never enter the burst window.
- `O_DIRECTORY` traversal is dropped in the kernel.
- Burst windows are per PID and per second. A plain burst needs a composite
  score of at least 35, where evidence is a ransomware marker extension (35–40),
  a ransom note plus any spread (35), or destructive activity plus spread (35).
- Early verdicts need a score of 65 plus a marker extension or ransom note in
  the window; they are exempt from the 60-second plain-burst cooldown.

## Suppress benign bursts

Two levers keep ordinary work quiet:

1. Keep `--alert-threshold` at `200` (the default). Backups, indexers,
   compilers and package installs rarely sustain 200 *modifying* opens/s for a
   full second, and when they do the burst still needs corroborating evidence.
2. Add noisy process names to `--ignore-comm` (repeatable, matched against the
   kernel `comm`). Ignored processes are still counted and audited; only their
   alert is skipped.

```bash
sudo talus monitor --tui --alert-threshold 200 \
  --ignore-comm rsync --ignore-comm cc1plus --ignore-comm node \
  --ignore-comm pgrep --ignore-comm quickshell
# add --show-ignored to keep the suppressed comms visible in the tree
```

## Persistent configuration (`config.conf`)

`talus-config` (also reachable as `talus config`) writes a flat `key = value`
file with `#` comments. The agent reads it at start-up and uses it as the
default for anything not typed on the command line. A service restart picks up
the saved values; the configurator does not need to run on every boot.

Path resolution, in order:

1. `$TALUS_CONFIG_DIR/talus/config.conf` (the variable is a base directory)
2. `$XDG_CONFIG_HOME/talus/config.conf`
3. `~/.config/talus/config.conf`

```text
# Written by `talus-config`
background = navy
alert_threshold = 200
output = tui
ignore_comm = rsync, cc1plus
auto_kill = true
memlp = true
```

Supported keys: `background`, `alert_threshold`, `output`, `filter_ext`,
`top_files`, `ignore_comm`, `show_ignored`, `memlp`, `memlp_checkpoint`, `bpf`,
`web`, `auto_kill`, `kafka_brokers`, `kafka_topic`, `clickhouse`, `memgraph`.
Unknown keys and malformed values are hard errors — the agent refuses to start
with a config nobody chose. Command-line flags win over the saved file for that
run.

## Environment variables

| Variable | Default | Notes |
|---|---|---|
| `TALUS_CONFIG_DIR` | — | Base directory for `config.conf`, license data and state. |
| `TALUS_LICENSE_SERVER` | `https://lic.hartwell-labs.pl` | Primary activation server. |
| `TALUS_LICENSE_SERVER_FAILOVER` | set | Comma-separated fallback endpoints. Empty string disables failover. |
| `TALUS_ALARM_WEBHOOK` | — | POST `text/plain` to this URL on each alert. |
| `TALUS_WEB_AUTH` | unset | When set to `1`, the dashboard requires a bearer token. |

## Storage paths

- `/var/lib/talus/` — state, MeMLP checkpoints, signed audit log.
- `~/.cache/talus/` — per-run metrics cache (rebuilt every run).
- `~/.local/share/talus/audit.log` — signed, append-only audit trail.
- `~/.config/talus/config.conf` — persistent configuration (see above).

See also: [Quickstart](quickstart.md) · [Release notes](releases.md) ·
[Fleet & licensing](fleet.md).

[← Talus Process Monitor overview](https://hartwell-labs.pl/talus-process-monitor/)
· Documentation: [https://wiki.hartwell-labs.pl/projects/talus-process-monitor/](https://wiki.hartwell-labs.pl/projects/talus-process-monitor/)
